# Java → Docker → Amazon ECR → Amazon EKS: complete CI/CD guide

This example builds a Java 17 Spring Boot HTTP service, tests it in a multi-stage Docker build, pushes the resulting image to Amazon Elastic Container Registry (ECR), and deploys two replicas to Amazon Elastic Kubernetes Service (EKS). It includes **both** GitHub Actions and Azure DevOps pipelines; choose one. It assumes an existing EKS cluster and an AWS administrator who can configure IAM and cluster access.

> This is a learning/demo setup, not a complete production platform. The LoadBalancer may be publicly reachable and incurs AWS charges. Use TLS, network restrictions, scanning, protected environments, version pinning and a production ingress strategy before exposing real workloads.

## 1. Architecture and files

```text
Git push → CI runner → docker build (Maven tests + JAR) → docker push → ECR
                    → AWS authentication → kubectl apply → EKS Deployment → Service/LoadBalancer
```

* `src/main/resources/static/index.html` — responsive web UI served by Spring Boot.
* `pom.xml` — Spring Boot dependencies and Java version.
* `src/main/java/com/example/demo/DemoApplication.java` — REST endpoint at `/api/hello`. The UI is served at `/`.
* `src/test/.../DemoApplicationTest.java` — HTTP endpoint test.
* `Dockerfile` — build/test stage followed by a non-root Java runtime stage.
* `k8s/deployment.yaml` — two replicas, health checks, resource limits and LoadBalancer Service. Pipeline replaces its placeholder image before applying it.
* `.github/workflows/deploy.yml` — GitHub Actions pipeline.
* `azure-pipelines.yml` — Azure DevOps pipeline.

The image tag is the Git commit SHA. The sample can push the same tag again when rerunning a pipeline; for ECR tag immutability, use a unique build ID in the tag or reuse the already-pushed image. For stronger reproducibility use image digests and pinned base image/action digests.

## 2. Prerequisites and values

1. An AWS account, existing EKS cluster with healthy Linux worker nodes, sufficient CPU/memory, appropriate networking and a supported load balancer setup. This guide does not create the cluster. EKS nodes need ECR pull permissions and network access to ECR/S3 (or appropriate VPC endpoints and DNS). Ensure nodes match the image CPU architecture built by your runner; typical hosted runners produce `linux/amd64` images.
2. AWS CLI v2, `kubectl` within one minor version of your EKS control plane, Git, Docker and (for local Maven testing) JDK 17 and Maven 3.9+. Hosted runners must have AWS CLI, Docker and a compatible kubectl. GitHub workflow currently installs kubectl 1.30; change `version` to match your cluster. Azure task uses the runner's installed kubectl; install an appropriate version if needed.
3. AWS administrator access to create an ECR repository, identity provider, IAM role/policy, EKS access entry and Kubernetes namespace.
4. The CI runner must reach the EKS Kubernetes API endpoint. A public endpoint with restricted CIDRs may not allow hosted runners; use a securely networked self-hosted runner for private endpoints. The cluster's subnet tags/security groups/controller must support the chosen `LoadBalancer` implementation.

Run in an administrator's Bash shell, replacing values with your own:

```bash
export AWS_REGION=ap-south-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_REPOSITORY=eks-java-demo
export EKS_CLUSTER_NAME=my-eks-cluster
export K8S_NAMESPACE=demo
export ROLE_NAME=eks-java-ci-deploy
export ROLE_ARN="arn:aws:iam::${AWS_ACCOUNT_ID}:role/${ROLE_NAME}"
export REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
aws sts get-caller-identity
aws eks describe-cluster --region "$AWS_REGION" --name "$EKS_CLUSTER_NAME" --query 'cluster.{status:status,version:version,auth:accessConfig.authenticationMode}'
```

## 3. Create ECR and namespace

```bash
aws ecr create-repository --region "$AWS_REGION" --repository-name "$ECR_REPOSITORY" \
  --image-scanning-configuration scanOnPush=true
# If already present, don't recreate it.
aws eks update-kubeconfig --region "$AWS_REGION" --name "$EKS_CLUSTER_NAME"
kubectl get nodes
kubectl create namespace "$K8S_NAMESPACE"
# If the namespace already exists, skip the create command.
```

Create a Git repository containing the contents of this project at the repository root (`Dockerfile`, `pom.xml`, etc.). Don't commit credentials or kubeconfig.

## 4. AWS permissions shared by either CI option

The CI IAM role requires an identity policy for ECR push and EKS cluster discovery. Replace account ID, region, repository, and cluster in this policy, save as `ci-permissions.json`, and attach it to the role created under section 5 or 6. `GetAuthorizationToken` requires `Resource: *`; ECR image actions and EKS discovery are scoped.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect":"Allow","Action":"ecr:GetAuthorizationToken","Resource":"*"},
    {"Effect":"Allow","Action":["ecr:BatchCheckLayerAvailability","ecr:InitiateLayerUpload","ecr:UploadLayerPart","ecr:CompleteLayerUpload","ecr:PutImage","ecr:BatchGetImage"],"Resource":"arn:aws:ecr:ap-south-1:123456789012:repository/eks-java-demo"},
    {"Effect":"Allow","Action":"eks:DescribeCluster","Resource":"arn:aws:eks:ap-south-1:123456789012:cluster/my-eks-cluster"}
  ]
}
```

Example attachment after creating the role:

```bash
aws iam put-role-policy --role-name "$ROLE_NAME" --policy-name EcrPushEksDescribe \
  --policy-document file://ci-permissions.json
```

**IAM permission is not Kubernetes permission.** Separately grant the IAM role EKS access. The following uses EKS access entries and a namespace-scoped managed policy. Cluster authentication mode must be `API` or `API_AND_CONFIG_MAP`; an administrator must enable it if necessary after reviewing AWS migration guidance. If your cluster uses only legacy `aws-auth`, follow the EKS legacy mapping/RBAC documentation instead. Commands below run with cluster-administrator privileges, not from the CI job:

```bash
aws eks create-access-entry --region "$AWS_REGION" --cluster-name "$EKS_CLUSTER_NAME" \
  --principal-arn "$ROLE_ARN" --type STANDARD
aws eks associate-access-policy --region "$AWS_REGION" --cluster-name "$EKS_CLUSTER_NAME" \
  --principal-arn "$ROLE_ARN" \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
  --access-scope "type=namespace,namespaces=$K8S_NAMESPACE"
```

If an entry already exists, don't create it again; associate the policy to the existing entry. EKS permissions can take time to propagate. The EKS edit policy is broader than just this application; for production consider a custom Kubernetes Role and RoleBinding restricted to the needed resources and verbs. Node/cluster networking and its load balancer controller permissions are separate from the CI role.

## 5. Option A — GitHub Actions using OIDC

1. Push the project to a GitHub repository, using `main` as the deployment branch. Protect the branch and create a GitHub environment named **production** under repository Settings → Environments. Add required reviewers and restrict deployment branches as appropriate: the OIDC subject below trusts this environment, not the `main` branch itself.
2. In AWS IAM → Identity providers, add an OpenID Connect provider for `https://token.actions.githubusercontent.com` with audience `sts.amazonaws.com`, unless already present.
3. Create IAM role `$ROLE_NAME` with this web identity trust policy (replace account ID and `OWNER/REPOSITORY` with exact values):

```json
{
  "Version":"2012-10-17",
  "Statement":[{
    "Effect":"Allow",
    "Principal":{"Federated":"arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"},
    "Action":"sts:AssumeRoleWithWebIdentity",
    "Condition":{"StringEquals":{
      "token.actions.githubusercontent.com:aud":"sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub":"repo:OWNER/REPOSITORY:environment:production"
    }}
  }]
}
```

If your GitHub organization uses customized or immutable OIDC subject claims, match the actual subject instead. Do not use a broad wildcard. Attach the policy in section 4 and configure the EKS access entry there.
4. In GitHub repository Settings → Secrets and variables → Actions, create these **repository variables**:

| Variable | Example |
|---|---|
| `AWS_REGION` | `ap-south-1` |
| `ECR_REPOSITORY` | `eks-java-demo` |
| `EKS_CLUSTER_NAME` | `my-eks-cluster` |
| `K8S_NAMESPACE` | `demo` |

Create repository **secret** `AWS_ROLE_ARN` with the complete role ARN, for example `arn:aws:iam::123456789012:role/eks-java-ci-deploy`. No long-lived AWS access key is needed. Allow GitHub Actions to run and make sure the environment is configured. Push a commit to `main`, or open Actions → Build and deploy to EKS → Run workflow (select `main`). Approve the environment deployment if required. Review build/push/rollout logs.

## 6. Option B — Azure DevOps using AWS Toolkit and OIDC

1. Import the project into Azure Repos Git or connect the GitHub repository. Install the **AWS Toolkit for Azure DevOps** extension (version supporting OIDC; 1.15.0 or later) in the Azure DevOps organization.
2. Under Project settings → Service connections, create an **AWS** service connection named `aws-eks-deploy` (the exact name referenced by the YAML). Provide the intended AWS IAM role ARN, check **Use OIDC**, leave access key and secret empty, save and authorize the pipeline to use it. Restrict use of this connection. If setup requires the role first, create the role with the matching planned trust, then complete the connection.
3. Find your Azure DevOps organization **GUID** (not the organization display name). Follow AWS's OIDC instructions below to obtain the actual issuer, audience and subject from task logs if needed. In AWS IAM, create an OIDC provider for `https://vstoken.dev.azure.com/ORG_GUID` with audience `api://AzureADTokenExchange`. Create the role with this trust policy, replacing all placeholders with exact values. The names in `sub` are the Azure DevOps organization name, project name and service connection name:

```json
{
  "Version":"2012-10-17",
  "Statement":[{
    "Effect":"Allow",
    "Principal":{"Federated":"arn:aws:iam::123456789012:oidc-provider/vstoken.dev.azure.com/ORG_GUID"},
    "Action":"sts:AssumeRoleWithWebIdentity",
    "Condition":{"StringEquals":{
      "vstoken.dev.azure.com/ORG_GUID:aud":"api://AzureADTokenExchange",
      "vstoken.dev.azure.com/ORG_GUID:sub":"sc://ORG_NAME/PROJECT_NAME/aws-eks-deploy"
    }}
  }]
}
```

Use the exact issuer/audience/subject Azure actually emits; names and capitalization matter. Attach the IAM policy and grant EKS access as in section 4.
4. In Azure DevOps, Pipelines → New pipeline → select repository → Existing Azure Pipelines YAML → `/azure-pipelines.yml`. Before running, set pipeline variables `AWS_REGION`, `ECR_REPOSITORY`, `EKS_CLUSTER_NAME`, and `K8S_NAMESPACE` to the same values listed in section 5. Save and run on `main`; permit the service connection when prompted. The YAML uses Microsoft's hosted Ubuntu agent, which needs network access to the EKS API. For a private cluster use a self-hosted agent with Docker, AWS CLI and kubectl and replace the `pool` setting.
5. The AWS Shell Script task supplies short-lived AWS credentials to its shell. Review the task logs for build, push and rollout. Protect `main`, restrict service connection access, and add deployment approvals/checks appropriate for your environment. Unlike the GitHub workflow, this simple Azure pipeline does not serialize concurrent deployments; configure an exclusive deployment lock/stage for production.

## 7. Optional: run and push manually

From the project root, with Docker running and your own authorized AWS credentials:

```bash
# Maven runs inside the build; a failing test fails the image build.
docker build -t eks-java-demo:local .
docker run --rm -p 8080:8080 eks-java-demo:local
# In a second terminal:
curl http://localhost:8080/api/hello
curl http://localhost:8080/actuator/health
```

Open `http://localhost:8080/` in your browser for the UI. Expected `/api/hello` output: `{"message":"Hello from Java on Amazon EKS!"}`. Stop the container with Ctrl+C. To push and deploy manually, using an identity authorized for ECR and the namespace:

```bash
export IMAGE="$REGISTRY/$ECR_REPOSITORY:manual-$(git rev-parse --short HEAD)"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$REGISTRY"
docker tag eks-java-demo:local "$IMAGE"
docker push "$IMAGE"
aws eks update-kubeconfig --region "$AWS_REGION" --name "$EKS_CLUSTER_NAME"
sed "s|placeholder.invalid/eks-java-demo:initial|$IMAGE|g" k8s/deployment.yaml | kubectl -n "$K8S_NAMESPACE" apply -f -
kubectl -n "$K8S_NAMESPACE" rollout status deployment/eks-java-demo --timeout=300s
```

## 8. Verify, troubleshoot and roll back

```bash
kubectl -n "$K8S_NAMESPACE" get deployments,pods,services
kubectl -n "$K8S_NAMESPACE" describe deployment eks-java-demo
kubectl -n "$K8S_NAMESPACE" logs deployment/eks-java-demo --all-pods=true --tail=100
kubectl -n "$K8S_NAMESPACE" get service eks-java-demo -w
# Once EXTERNAL-IP/hostname appears, test:
curl http://LOAD_BALANCER_HOSTNAME/api/hello
# Visit http://LOAD_BALANCER_HOSTNAME/ in a browser to open the UI.
# Or avoid external exposure for debugging:
kubectl -n "$K8S_NAMESPACE" port-forward service/eks-java-demo 8080:80
# In another terminal: curl http://localhost:8080/api/hello; open http://localhost:8080/ for UI.
```

* **STS AccessDenied / OIDC error:** inspect issuer, exact audience and subject, role ARN, environment/service-connection authorization and trust policy. Protect whoever can edit the trusted workflow/service connection.
* **ECR denied:** check repository/region/account and CI role permissions. `ImagePullBackOff`: inspect `kubectl describe pod`; check node role or Fargate execution role permissions, image URI/architecture and network endpoints.
* **Unauthorized/Forbidden:** check `eks:DescribeCluster`, access entry/authentication mode, namespace scope, permissions and propagation; verify the runner reaches the API. Administrator `kubectl` success does not prove the CI role has access.
* **Pods pending/unhealthy:** check pod events/logs, node capacity/architecture, probes and memory limits. JVM startup can take longer on small nodes; adjust probes if justified.
* **Service external address pending:** check cluster load-balancer controller, subnets, IP capacity, IAM, security groups and events (`kubectl describe svc eks-java-demo -n demo`). It can take several minutes. Configure TLS and restrict access for real environments.
* **Roll back:** `kubectl -n "$K8S_NAMESPACE" rollout undo deployment/eks-java-demo` then `kubectl -n "$K8S_NAMESPACE" rollout status deployment/eks-java-demo`. A later CI run reapplies its image; roll back source or redeploy a known-good image to make recovery durable.

## 9. Cleanup and costs

Deleting the Service normally triggers load balancer deletion; confirm in AWS console that it is gone. EKS nodes/control plane, load balancer, public networking, ECR storage and data transfer can incur charges. From an authorized shell:

```bash
kubectl -n "$K8S_NAMESPACE" delete -f k8s/deployment.yaml
# Only if this namespace is dedicated to the demo:
kubectl delete namespace "$K8S_NAMESPACE"
# Destructive: deletes repository and all its images.
aws ecr delete-repository --region "$AWS_REGION" --repository-name "$ECR_REPOSITORY" --force
```

Separately remove demo access entries, IAM policies/roles, OIDC providers (only if no other workloads use them), and the cluster if it was created solely for this demo and no longer needed.

## References

* [AWS: create EKS access entries](https://docs.aws.amazon.com/eks/latest/userguide/create-standard-access-entry-policy.html)
* [AWS Toolkit for Azure DevOps and OIDC](https://github.com/aws/aws-toolkit-azure-devops)
* [AWS: GitHub OIDC IAM role setup](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
* [AWS: ECR image push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html)

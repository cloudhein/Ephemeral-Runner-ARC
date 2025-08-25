# Actions Runner Controller (ARC) - Ephemeral Self-Hosted Runners

This repository demonstrates the setup and configuration of GitHub Actions Runner Controller (ARC) for ephemeral self-hosted runners on Kubernetes.

## Overview

Actions Runner Controller (ARC) enables you to run GitHub Actions workflows on self-hosted runners in your Kubernetes cluster. This setup provides ephemeral runners that scale automatically based on workflow demand.

### Key Features

- **Ephemeral Runners**: Runners are created on-demand and destroyed after job completion
- **Auto-scaling**: Automatic scale-out and scale-in based on workflow requirements
- **Runner Scale Sets**: Homogeneous groupings of self-hosted runners with defined boundaries
- **Secure Authentication**: GitHub App or Personal Access Token authentication

## Architecture

### Update Strategies
- **Immediate**: Updates are applied immediately
- **Eventual**: Updates are applied gradually

### Runner Scale Set Nature
- Homogeneous grouping of self-hosted runners
- Each scale set has defined boundaries for scaling operations
- Heterogeneous setups require different runner scale sets

## Prerequisites

- Kubernetes cluster (tested on v1.24+)
- Helm 3.x
- GitHub repository access
- GitHub Personal Access Token (Classic) or GitHub App

## Installation

### 1. Install Actions Runner Controller

Pull the controller chart:
```bash
helm pull oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller --untar
```

Install the controller:
```bash
helm install arc \
    --namespace arc-systems \
    --create-namespace \
    -f ARC-values.yml \
    oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```

Verify installation:
```bash
helm list -A
kubectl get all -n arc-systems
```

Expected output:
```
NAME            NAMESPACE       REVISION        STATUS          CHART                                   APP VERSION
arc             arc-systems     1               deployed        gha-runner-scale-set-controller-0.12.1  0.12.1
```

### 2. Verify Custom Resource Definitions (CRDs)

Check that ARC CRDs are installed:
```bash
kubectl get crds | grep actions.github.com
```

You should see:
- `autoscalinglisteners.actions.github.com`
- `autoscalingrunnersets.actions.github.com`
- `ephemeralrunners.actions.github.com`
- `ephemeralrunnersets.actions.github.com`

## Authentication Setup

### GitHub Personal Access Token (Classic)

Create a secret for GitHub API authentication:
```bash
kubectl create secret generic pre-defined-secret \
    --namespace=arc-runners \
    --from-literal=github_token=<your-token>
```

**Required Token Permissions:**
- `repo` (for private repositories)
- `public_repo` (for public repositories)
- `admin:repo_hook`
- `admin:org_hook` (for organization-level runners)

## Runner Scale Set Configuration

### 1. Install Runner Scale Set

Pull the runner scale set chart:
```bash
helm pull oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set --untar
```

Create namespace:
```bash
kubectl create ns arc-runners
```

Install the runner scale set:
```bash
helm install arc-runner-set \
    --namespace arc-runners \
    -f runner-ss-values.yml \
    oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

### 3. Verify Runner Scale Set Installation

After successful installation, the AutoScalingRunnerSet Controller automatically calls the GitHub APIs to create a runner scale set and deploys a listener pod:

```bash
kubectl get pods -n arc-systems
NAME                                     READY   STATUS    RESTARTS   AGE
arc-gha-rs-controller-769c8bf975-qs6jp   1/1     Running   0          64m
runner-scaleset-01-754b578d-listener     1/1     Running   0          27s
```

**What happens here:**
- The **ARC controller** (`arc-gha-rs-controller`) manages the overall runner scale set lifecycle
- The **listener pod** (`runner-scaleset-01-754b578d-listener`) is automatically created by ARC to:
  - Listen for GitHub Actions job events
  - Communicate with GitHub APIs
  - Trigger runner pod creation/deletion based on job demand

### 2. Configuration Values (runner-ss-values.yml)

Key configuration parameters include:

```yaml
# GitHub repository configuration
githubConfigUrl: "https://github.com/your-org/your-repo"

# Authentication
githubConfigSecret: pre-defined-secret

# Scaling configuration
minRunners: 1
maxRunners: 10

# Runner scale set name
runnerScaleSetName: "runner-scaleset-01"

# Optional: HTTP Proxy
# proxy:
#   http: "http://proxy.example.com:8080"
#   https: "https://proxy.example.com:8080"

# Optional: Container mode
# containerMode:
#   type: "dind"
#   options:
#     privileged: true

# Optional: Custom runner image
# template:
#   spec:
#     containers:
#     - name: runner
#       image: "custom-runner-image:latest"

# Optional: Service Account and RBAC
# serviceAccount:
#   create: true
#   name: "custom-service-account"
```

## Monitoring and Verification

### Check Installation Status
```bash
# List all Helm releases
helm list -A

# Check controller pods
kubectl get pods -n arc-systems

# Check runner pods
kubectl get all -n arc-runners
```

### Scaling Behavior

**Initial State** (with `minRunners: 1`):
```bash
kubectl get all -n arc-runners
NAME                                        READY   STATUS    RESTARTS   AGE
pod/runner-scaleset-01-z6dxf-runner-bdv57   1/1     Running   0          4m25s
```
*Shows 1 runner pod in ready state as per minRunners configuration*

**During Job Execution** (Auto Scale-Out):
When GitHub Actions jobs are triggered, ARC automatically scales out additional runner pods based on job demand:

```bash
kubectl get all -n arc-runners
NAME                                        READY   STATUS    RESTARTS   AGE
pod/runner-scaleset-01-z6dxf-runner-4wp9n   1/1     Running   0          25s
pod/runner-scaleset-01-z6dxf-runner-bdv57   1/1     Running   0          21m
pod/runner-scaleset-01-z6dxf-runner-x6dwj   1/1     Running   0          25s
```
*Shows 3 total runners: 1 minimum runner + 2 additional runners created for job demand*

**After Job Completion** (Auto Scale-In):
After the pipeline jobs finish, ARC automatically scales down by removing the additional pods:

```bash
kubectl get all -n arc-runners
NAME                                        READY   STATUS    RESTARTS   AGE
pod/runner-scaleset-01-z6dxf-runner-x6dwj   1/1     Running   0          4m56s
```
*Returns to minimum runner count (minRunners: 1) after job completion*

### Job Demand Scaling Pattern

The scaling behavior follows this pattern:
1. **Baseline**: Maintains `minRunners` count for immediate job availability
2. **Scale-Out**: Creates additional ephemeral runners within seconds when jobs are queued
3. **Job Execution**: Each job runs on a dedicated ephemeral runner pod
4. **Scale-In**: Removes ephemeral runners after job completion, keeping only minimum runners
5. **Cleanup**: Ephemeral runner pods are terminated and resources are freed

## Workflow Usage

In your GitHub Actions workflow, specify the runner scale set:

```yaml
name: Test Workflow
on: [push, pull_request]

jobs:
  test:
    runs-on: runner-scaleset-01  # Your runner scale set name
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: echo "Running on self-hosted runner!"
```

## Troubleshooting

### Common Issues

1. **Runners not appearing in GitHub**:
   - Verify GitHub token permissions
   - Check authentication secret
   - Review controller logs

2. **Scaling issues**:
   - Verify min/max runner configuration
   - Check resource quotas in namespace
   - Review autoscaling listener logs

3. **Pod creation failures**:
   - Check node resources
   - Verify RBAC permissions
   - Review container image accessibility

### Useful Commands

```bash
# Check controller logs
kubectl logs -n arc-systems deployment/arc-gha-rs-controller

# Check listener logs
kubectl logs -n arc-systems -l app.kubernetes.io/name=gha-rs-controller

# Check runner pod logs
kubectl logs -n arc-runners <runner-pod-name>

# Describe runner scale set
kubectl describe runners -n arc-runners
```

## Security Considerations

- Use least-privilege GitHub tokens
- Implement network policies for runner pods
- Consider using GitHub Apps instead of PATs for enhanced security
- Regularly rotate authentication secrets
- Monitor runner resource usage and set appropriate limits

## Cleanup

To remove the installation:

```bash
# Remove runner scale set
helm uninstall arc-runner-set -n arc-runners

# Remove controller
helm uninstall arc -n arc-systems

# Remove namespaces
kubectl delete ns arc-runners arc-systems
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test your changes with a real workflow
4. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## References

- [Actions Runner Controller Documentation](https://github.com/actions/actions-runner-controller)
- [GitHub Actions Self-Hosted Runners](https://docs.github.com/en/actions/hosting-your-own-runners)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
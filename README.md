# Coworking Space Service Project

### Cluster Configuration

- The project uses an Amazon EKS cluster named `udacity-cluster`.
- The infrastructure was provisioned using AWS CloudFormation.
- The cluster runs on managed node groups in the `us-east-1` region.

### Deployment Process

1. **Dockerization**: The application was containerized using a Dockerfile.
2. **CI/CD**: AWS CodeBuild was configured to automatically build and push the image to Amazon ECR.
3. **Database**: A PostgreSQL database service was deployed within the cluster.
4. **Environment Management**: ConfigMaps were used for non-sensitive data, and Secrets were used for database credentials.
5. **Orchestration**: Kubernetes manifests were applied using `kubectl` to create deployments and services.
6. **Accessibility**: The application is exposed via a LoadBalancer service with an external IP.


# ADR-004: AWS ECS Fargate

## Status
Accepted

## Context
The application requires container deployment
without managing operating system hosts.

## Decision
Use Amazon ECS with AWS Fargate.

## Alternatives
- EC2
- ECS Fargate
- EKS

## Rationale
- Managed container compute.
- No EC2 host administration.
- ECS service health management.
- Easier initial operations than Kubernetes.

## Consequences
Task networking and IAM roles must be configured.
Container images must be stored in ECR.
Infrastructure costs must be monitored.

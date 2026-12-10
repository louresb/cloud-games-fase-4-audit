# FIAP Cloud Games - Audit Service (Phase 4)

Centralized audit service that consumes integration events from the other domains and maintains an append-only history in Amazon DynamoDB. Records can be queried by tenant, event type, or correlation identifier.

## Objectives

- Maintain a trail of relevant changes and events.
- Isolate records by `TenantId`.
- Enable reconstruction of distributed flows by `CorrelationId`.
- Preserve the original payload and source metadata.

## Architecture

```text
Users -------+
Catalog -----+--> RabbitMQ --> Audit Service --> DynamoDB
Payments ----+                       |
                                     +--> REST API
```

The service uses RabbitMQ with MassTransit to consume events. In the local environment, DynamoDB runs through LocalStack; on AWS, the table is provisioned by Terraform from the orchestration repository.

## DynamoDB table

| Attribute | Usage |
|---|---|
| `TenantId` | Partition key |
| `SortKey` | ISO timestamp + identifier, allowing sorting |
| `EventType` | Partition key of the `gsi_event_type` index |
| `CorrelationId` | Partition key of the `gsi_correlation` index |
| `SourceService` | Service that originated the event |
| `AggregateId` | Related entity |
| `PayloadJson` | Original payload |
| `CreatedAt` | Creation date |

The table uses on-demand billing (`PAY_PER_REQUEST`).

## Endpoints

| Method | Endpoint | Usage |
|---|---|---|
| `GET` | `/api/audit?tenantId=FIAP&from=...&to=...&limit=50` | Queries recent events by tenant |
| `GET` | `/api/audit/correlation/{correlationId}` | Reconstructs a distributed flow |
| `GET` | `/api/audit/event/{eventType}` | Filters by event type |
| `GET` | `/health/live` | Liveness probe |
| `GET` | `/health/ready` | Readiness probe |

## Local execution

Start LocalStack, RabbitMQ, and Loki through the [orchestration repository](https://github.com/louresb/cloud-games-fase-4-orchestration-aws):

```bash
docker compose -f ../cloud-games-fase-4-orchestration-aws/docker-compose.infra.yaml up -d
```

Then run the API:

```bash
dotnet run --project src/Fiap.CloudGames.Audit.Api
```

With `DynamoDb:AutoCreateTable=true`, the service creates the local table on the first run.

## Kubernetes and AWS

The manifests in `k8s/` define Deployment, Service, ConfigMap, Secret, and HPA. Deployment uses rolling updates with `maxUnavailable: 0` and `maxSurge: 1`.

On AWS:

- The table is defined in `terraform/dynamodb.tf` in the orchestration repository.
- DynamoDB access uses IAM Roles for Service Accounts (IRSA).
- Secrets are retrieved from AWS Secrets Manager through External Secrets.
- The image is published to Amazon ECR and can be deployed to Amazon EKS through the deployment workflow.

## Related repositories

- [Orchestration](https://github.com/louresb/cloud-games-fase-4-orchestration-aws)
- [Users](https://github.com/louresb/cloud-games-fase-4-users)
- [Catalog](https://github.com/louresb/cloud-games-fase-4-catalog)
- [Payments](https://github.com/louresb/cloud-games-fase-4-payments)
- [Notifications](https://github.com/louresb/cloud-games-fase-4-notifications)

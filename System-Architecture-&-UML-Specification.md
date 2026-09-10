# TelemetryPulse: System Architecture & UML Specification

## 1. Domain Class Diagram (Hexagonal Architecture)

The system isolates pure vehicle domain logic from external cloud providers using ports and adapters.

```mermaid
classDiagram
    direction TB

    package "Domain" {
        class TelemetryPayload {
            <<record>>
            +String vehicleId
            +Instant timestamp
            +double speedKmh
            +double engineTempCelsius
            +double batterySoC
            +double latitude
            +double longitude
            +validate() void
            +hasOverheatingRisk() boolean
            +hasCriticalBattery() boolean
        }

        class VehicleState {
            <<entity>>
            +String vehicleId
            +Instant lastUpdated
            +double currentSpeed
            +double currentTemp
            +double currentBattery
            +String status
        }
    }

    package "Ports (Contracts)" {
        class QueueConsumer {
            <<interface>>
            +pollBatch(int batchSize) List~TelemetryPayload~
        }
        class VehicleStateRepository {
            <<interface>>
            +saveState(VehicleState state) void
            +findState(String vehicleId) VehicleState
        }
        class TelemetryArchiveStorage {
            <<interface>>
            +archiveBatch(List~TelemetryPayload~ payloads) void
        }
    }

    package "Service Layer" {
        class TelemetryIngestionService {
            -QueueConsumer consumer
            -VehicleStateRepository stateRepo
            -TelemetryArchiveStorage archiveStorage
            +processIngestionBatch() int
        }
    }

    package "Adapters (AWS SDK v2)" {
        class SqsQueueConsumer {
            -SqsClient sqsClient
        }
        class DynamoDbStateRepository {
            -DynamoDbClient dynamoClient
        }
        class S3ArchiveStorage {
            -S3Client s3Client
        }
    }

    TelemetryIngestionService --> QueueConsumer
    TelemetryIngestionService --> VehicleStateRepository
    TelemetryIngestionService --> TelemetryArchiveStorage
    TelemetryIngestionService ..> TelemetryPayload
    TelemetryIngestionService ..> VehicleState

    SqsQueueConsumer ..|> QueueConsumer
    DynamoDbStateRepository ..|> VehicleStateRepository
    S3ArchiveStorage ..|> TelemetryArchiveStorage
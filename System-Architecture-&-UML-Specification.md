# TelemetryPulse: System Architecture & UML Specification

## 1. Domain Class Diagram (Hexagonal Architecture)
The system isolates pure vehicle domain logic from external cloud providers using ports and adapters.

<img width="1622" height="450" alt="class-diagram" src="https://github.com/user-attachments/assets/4fc17475-46db-463d-a7be-6c1d3c55895e" />


## 2. Ingestion Sequence Diagram
Traces how an asynchronous payload moves through decoupling queues, domain processing, and dual-tier cloud storage.

<img width="881" height="527" alt="sequence-diagram" src="https://github.com/user-attachments/assets/09250123-bb5d-4088-ade3-1ba71c6453cf" />

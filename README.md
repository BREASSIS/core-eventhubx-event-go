# 🌀 EventHubX

[![Build Status](https://img.shields.io/github/actions/workflow/status/<usuario>/core-eventhubx-event-go/build.yml?branch=main)](https://github.com/<usuario>/core-eventhubx-event-go/actions)
[![Coverage](https://img.shields.io/codecov/c/github/<usuario>/core-eventhubx-event-go)](https://codecov.io/gh/<usuario>/core-eventhubx-event-go)
[![License](https://img.shields.io/github/license/<usuario>/core-eventhubx-event-go)](LICENSE)
[![Go](https://img.shields.io/badge/Go-1.21-blue)](https://golang.org/)

---

## 🚀 Overview

**EventHubX** é um **hub de eventos distribuído** implementado em **Go**, projetado para:

- Orquestrar **eventos e mensagens** entre microserviços e sistemas distribuídos  
- Suportar **Kafka, RabbitMQ e Redis Streams** de forma escalável  
- Garantir **consistência eventual, retry e ordenação de eventos**  
- Servir como backbone de comunicação para **CoreVault, GoBridge, TraceMatrix e outros módulos**  

EventHubX é ideal para **arquiteturas event-driven complexas**, permitindo comunicação confiável e desacoplada.

---

## 🏗 Architecture

```mermaid
graph TD
    Services[Producers / Consumers] -->|Publish/Subscribe| EventHubX[EventHubX Core]
    EventHubX -->|Dispatch| Messaging[Kafka / RabbitMQ / Redis Streams]
    EventHubX -->|Monitor| Observability[Metrics / Logging]
    Observability -->|Dashboards| Grafana[Grafana / Prometheus]

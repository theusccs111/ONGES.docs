# Messaging

## Visao Geral

O ecossistema utiliza **RabbitMQ** com **MassTransit** para troca assincrona de mensagens.

## Filas de Mensagens

Todas as comunicacoes assincronas usam filas (queues) do RabbitMQ:

| Fila | Produtor | Consumidor | Finalidade |
|------|----------|------------|------------|
| `donations-queue` | `ONGES.Donate.Api` | `ONGES.Donate.Consumer` | Recebimento de doacoes |
| `campaigns-queue` | `ONGES.Donate.Consumer` | `ONGES.Campaign.Consumer` | Atualizacao de campanhas |

## ONGES Campaign

O servico de campanhas publica eventos de dominio para outros consumidores.

### Padrao de nome de fila

O nome da fila e o nome da classe do evento.

### Eventos conhecidos

- `CampaignCreatedDomainEvent`
- `CampaignUpdatedDomainEvent`
- `CampaignCancelledDomainEvent`
- `CampaignAmountRaisedUpdatedDomainEvent`
- `CampaignCompletedDomainEvent`

## ONGES.Donate

O `ONGES.Donate` usa mensageria em dois pontos:

1. `Api -> Consumer`
2. `Consumer -> ONGES Campaign`

## Fluxo interno de doacao

### Fila de entrada

- `donations-queue`

### Payload interno

```json
{
  "donationId": "guid",
  "campaignId": "guid",
  "donorUserId": "guid",
  "amount": 150.00,
  "requestedAt": "datetime"
}
```

## Atualizacao de campanha a partir do Donate

### Fila de destino

- `campaigns-queue`

### Payload publicado

```json
{
  "CampaignId": "550e8400-e29b-41d4-a716-446655440000",
  "Amount": 500.00,
  "DonatedAt": "2026-04-03T10:30:00Z"
}
```

## Fluxo de Mensagens

```mermaid
sequenceDiagram
    participant U as Usuario
    participant D as ONGES.Donate.Api
    participant RMQ as RabbitMQ
    participant DC as ONGES.Donate.Consumer
    participant CC as ONGES.Campaign.Consumer
    participant CAM as ONGES Campaign API

    U->>D: POST /v1/donations
    D->>RMQ: Publish to donations-queue
    RMQ->>DC: Deliver message
    DC->>RMQ: Publish to campaigns-queue
    RMQ->>CC: Deliver message
    CC->>CAM: Update campaign amount
```

## Observacoes

- a mensageria usa **RabbitMQ** com **MassTransit**
- o consumo da mensagem de atualizacao pelo `ONGES.Campaign.Consumer` deve estar alinhado com o contrato publicado
- nome da fila e contrato devem ser mantidos consistentes entre produtor e consumidor

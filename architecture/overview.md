# Overview

## Objetivo

Este ecossistema implementa uma plataforma distribuida para:

- autenticacao e gestao de usuarios
- gestao de campanhas
- recebimento e processamento de doacoes

Os servicos principais sao:

- `ONGES.Users.Api`
- `ONGES` Campaign
- `ONGES.Donate`

## Visao Geral da Arquitetura

```mermaid
flowchart LR
    Client["Cliente / Postman"] --> Users["ONGES.Users.Api"]
    Client --> Campaign["ONGES Campaign API"]
    Client --> DonateApi["ONGES.Donate.Api"]

    DonateApi --> Campaign
    DonateApi --> RMQ["RabbitMQ"]
    DonateConsumer["ONGES.Donate.Consumer"] --> RMQ
    DonateConsumer --> DonateDb[("db-onges-donate")]

    CampaignConsumer["ONGES.Campaign.Consumer"] --> RMQ
    CampaignConsumer --> CampaignDb[("db-onges-campaign")]

    Users --> UsersDb[("db-onges-user")]
```

## Arquitetura em Camadas

```mermaid
flowchart TB
    subgraph Users["ONGES.Users.Api"]
        UsersApi["Api"]
        UsersApp["Application"]
        UsersDomain["Domain"]
        UsersInfra["Infrastructure"]
        UsersApi --> UsersApp --> UsersDomain
        UsersApp --> UsersInfra
    end

    subgraph Campaign["ONGES Campaign"]
        CampaignApi["Api"]
        CampaignApp["Application"]
        CampaignDomain["Domain"]
        CampaignInfra["Infrastructure"]
        CampaignConsumer["Consumer"]
        CampaignApi --> CampaignApp --> CampaignDomain
        CampaignApp --> CampaignInfra
        CampaignConsumer --> CampaignApp
    end

    subgraph Donate["ONGES.Donate"]
        DonateApi["Api"]
        DonateConsumer["Consumer"]
        DonateApp["Application"]
        DonateDomain["Domain"]
        DonateInfra["Infrastructure"]
        DonateApi --> DonateApp --> DonateDomain
        DonateConsumer --> DonateApp
        DonateApp --> DonateInfra
    end

    UsersInfra --> UsersDb[("db-onges-user")]
    CampaignInfra --> CampaignDb[("db-onges-campaign")]
    CampaignConsumer --> CampaignDb
    DonateInfra --> DonateDb[("db-onges-donate")]
    DonateInfra --> RMQ["RabbitMQ"]
    CampaignInfra --> RMQ
```

## Responsabilidades dos Servicos

- `ONGES.Users.Api`: cadastro, autenticacao, emissao de JWT e administracao de usuarios
- `ONGES` Campaign: criacao, consulta, atualizacao e cancelamento de campanhas
- `ONGES.Campaign.Consumer`: processamento assincrono de atualizacoes de campanhas (consome mensagens de doacao)
- `ONGES.Donate.Api`: recebimento de solicitacoes de doacao
- `ONGES.Donate.Consumer`: processamento assincrono de doacoes e publicacao de atualizacao para campanhas

## Padrao Arquitetural

Os repositorios seguem o mesmo padrao em camadas:

- `Api`
- `Application`
- `Domain`
- `Infrastructure`

No `ONGES.Donate`, existe ainda um projeto adicional:

- `Consumer`

## Dependencias Externas

- SQL Server
- RabbitMQ (com MassTransit)
- Kubernetes
- Docker

## Autenticacao

O mecanismo de autenticacao e centralizado no `ONGES.Users.Api`.

Os demais servicos validam o JWT emitido por ele usando:

- `Issuer: ONGES.Users`
- `Audience: API`

## Referencias

- [services.md](/C:/projects/FIAP/Fase-5/docs/architecture/services.md)
- [data-stores.md](/C:/projects/FIAP/Fase-5/docs/architecture/data-stores.md)
- [messaging.md](/C:/projects/FIAP/Fase-5/docs/architecture/messaging.md)
- [deployment.md](/C:/projects/FIAP/Fase-5/docs/architecture/deployment.md)

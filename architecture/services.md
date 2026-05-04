# Services

## ONGES.Users.Api

### Responsabilidade

Responsavel por:

- cadastro de usuarios
- autenticacao
- emissao de token JWT
- administracao de usuarios

### Entradas principais

- `POST /v1/users`
- `POST /v1/auth/auth`
- `GET /v1/auth/auth-check`
- `GET /v1/users/{id}`
- `GET /v1/users`
- `PUT /v1/users/role`
- `PUT /v1/users/activate/{id}`
- `DELETE /v1/users/deactivate/{id}`
- `DELETE /v1/users/{id}`

### Dependencias

- `db-onges-user`
- JWT config
- Mongo/Event Store configurado no projeto

### Observacoes

- o endpoint de registro cria usuario inicialmente como `Doador`
- rotas administrativas exigem perfil `Gestor`

## ONGES Campaign

### Responsabilidade

Responsavel por:

- criar campanhas
- listar campanhas
- consultar campanha por id
- atualizar campanhas
- cancelar campanhas
- expor painel de transparencia

### Entradas principais

- `POST /v1/campaigns`
- `GET /v1/campaigns`
- `GET /v1/campaigns/{id}`
- `PUT /v1/campaigns/{id}`
- `DELETE /v1/campaigns/{id}`
- `GET /v1/transparency/campaigns`

### Dependencias

- `db-onges-campaign`
- RabbitMQ (MassTransit)
- JWT emitido por `ONGES.Users.Api`

### Observacoes

- criacao, atualizacao e cancelamento exigem perfil `Gestor`
- consulta por id e transparencia sao abertas

## ONGES.Campaign.Consumer

### Responsabilidade

Responsavel por:

- consumir mensagens de atualizacao de doacoes
- atualizar o valor arrecadado das campanhas no banco

### Entradas principais

- fila `campaigns-queue`

### Saidas principais

- atualiza registro em `db-onges-campaign`

### Dependencias

- `db-onges-campaign`
- RabbitMQ (MassTransit)

### Observacoes

- Worker que escuta a fila de atualizacoes de campanhas
- Consome mensagens publicadas pelo `ONGES.Donate.Consumer`

## ONGES.Donate.Api

### Responsabilidade

Responsavel por:

- receber doacoes autenticadas
- validar se a campanha existe
- validar se a campanha esta ativa
- publicar a solicitacao para processamento assincrono
- listar doacoes

### Entradas principais

- `POST /v1/donations`
- `GET /v1/donations`

### Dependencias

- `db-onges-donate`
- RabbitMQ (MassTransit)
- `ONGES Campaign`
- JWT emitido por `ONGES.Users.Api`

### Observacoes

- `POST /v1/donations` exige autenticacao
- `GET /v1/donations` e aberto

## ONGES.Donate.Consumer

### Responsabilidade

Responsavel por:

- consumir mensagens internas de doacao
- persistir doacoes no banco
- publicar mensagem de atualizacao de campanha

### Entradas principais

- fila `donations-queue`

### Saidas principais

- grava registro em `db-onges-donate`
- publica mensagem para atualizacao de campanha na fila `campaigns-queue`

## Relacao entre servicos

```mermaid
flowchart LR
    Users["ONGES.Users.Api"] --> Donate["ONGES.Donate.Api"]
    Users --> Campaign["ONGES Campaign"]
    Donate --> Campaign
    Donate --> DonateConsumer["ONGES.Donate.Consumer"]
    DonateConsumer --> CampaignConsumer["ONGES.Campaign.Consumer"]
    CampaignConsumer --> Campaign
```

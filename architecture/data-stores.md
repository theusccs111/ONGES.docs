# Data Stores

## Visao Geral

Cada servico possui banco proprio.

Essa separacao reduz acoplamento e segue a responsabilidade de cada microservico.

## Bancos de Dados SQL Server

| Banco | Servico dono | Finalidade |
|---|---|---|
| `db-onges-user` | `ONGES.Users.Api` | usuarios, autenticacao e administracao |
| `db-onges-campaign` | `ONGES` Campaign | campanhas e estado financeiro das campanhas |
| `db-onges-donate` | `ONGES.Donate` | registros de doacoes |

## db-onges-user

### Servico responsavel

- `ONGES.Users.Api`

### Conteudo esperado

- usuarios
- perfil (`Doador` ou `Gestor`)
- status ativo/inativo

### Tabela principal

- `Users`

## db-onges-campaign

### Servico responsavel

- `ONGES` Campaign

### Conteudo esperado

- campanhas
- meta financeira
- valor arrecadado
- status da campanha

### Tabela principal

- `Campaigns`

## db-onges-donate

### Servico responsavel

- `ONGES.Donate`

### Conteudo esperado

- doacoes recebidas
- usuario doador
- campanha relacionada
- valor doado
- status de processamento

### Tabela principal

- `Donations`

## Regra Arquitetural

- cada servico acessa apenas seu proprio banco
- um servico nao deve consultar diretamente as tabelas do outro
- integracoes entre servicos devem ocorrer por API ou mensageria

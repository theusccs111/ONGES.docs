# Deployment

## Visao Geral

O ambiente foi preparado para execucao com:

- Docker
- Docker Compose
- Kubernetes

## Docker

Projetos com Dockerfile:

- `ONGES.Users.Api`
- `ONGES.Campaign.API`
- `ONGES.Campaign.Consumer`
- `ONGES.Donate.Api`
- `ONGES.Donate.Consumer`

## Docker Compose

O `ONGES.Donate` possui `docker-compose.yml` para subir:

- `ONGES.Donate.Api`
- `ONGES.Donate.Consumer`
- SQL Server

Arquivo:

- [docker-compose.yml](/C:/projects/FIAP/Fase-5/ONGES.Donate/docker-compose.yml)

## Kubernetes

Os manifests foram organizados na pasta:

- [k8s](/C:/projects/FIAP/Fase-5/k8s)

### Estrutura

- `users/api`
- `campaign/api`
- `campaign/consumer`
- `donate/api`
- `donate/consumer`
- `only_local`

### Recursos utilizados

- `Namespace`
- `ConfigMap`
- `Secret`
- `Deployment`
- `Service`
- `Ingress`
- `HorizontalPodAutoscaler`
- `PersistentVolumeClaim`

## Namespaces

- `onges-users`
- `onges-campaign`
- `onges-donate`

## Infra local

Arquivo de apoio para SQL Server local:

- [sqlserver.yaml](/C:/projects/FIAP/Fase-5/k8s/only_local/sqlserver.yaml)

## Scripts

- [aplicar_k8s_files.bat](/C:/projects/FIAP/Fase-5/k8s/aplicar_k8s_files.bat)
- [aplicar_k8s_local_files.bat](/C:/projects/FIAP/Fase-5/k8s/aplicar_k8s_local_files.bat)
- [clean_custer.bat](/C:/projects/FIAP/Fase-5/k8s/clean_custer.bat)

## Observacoes

- os manifests usam imagens placeholder no formato `your-registry/...:latest`
- os secrets de banco foram configurados com as connection strings Azure fornecidas
- o ingress raiz usa `ExternalName` services para rotear entre namespaces diferentes

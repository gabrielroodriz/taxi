# 🚕 Taxi: back-end de corridas com Clean Architecture

API de um app de corridas (estilo Uber), construída para praticar **Clean Code, Clean Architecture e TDD**. O foco aqui é o design do código, não a interface.

> Conteúdo baseado no curso **Clean Code e Clean Architecture** da [Branas.io](https://branas.io).

## Casos de uso

- `Signup`: cadastro de passageiro ou motorista, com validação de CPF
- `GetAccount`: consulta de conta
- `RequestRide`: passageiro solicita uma corrida
- `AcceptRide`: motorista aceita a corrida
- `StartRide`: início da corrida
- `GetRide`: consulta da corrida

## Conceitos aplicados

- **Ports and Adapters** (arquitetura hexagonal)
- **SOLID**, com destaque para SRP, ISP e DIP
- **Repository / DAO** separando domínio e banco (`AccountRepository`, `RideDAO`)
- **Inversão de dependência**: o caso de uso não conhece o Postgres
- **TDD**: testes de unidade, de integração e de API

Diagramas e anotações de estudo estão em [`/resources`](./resources).

## Tecnologias

- Node.js + **TypeScript**
- Express
- PostgreSQL (`pg-promise`) via Docker
- **Jest** + **Sinon** (stubs, spies e mocks)

## Como rodar

```bash
# Banco de dados
docker compose up -d
psql -h localhost -U postgres -d app -f create.sql

# API e testes
cd backend/ride
yarn
yarn jest
```

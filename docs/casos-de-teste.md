# Casos de Teste - API ReqRes (Agent Sandbox)

Este documento descreve cada caso de teste da colecao, o que ele valida e o resultado esperado.

A API usada e o **Agent Sandbox** da ReqRes (`https://reqres.in/agent/v1`), que e gratuito, nao exige autenticacao (100 requisicoes/dia por IP) e oferece dados ricos: paginacao por cursor, recursos aninhados, objetos monetarios e cenarios de erro propositais.

## Pasta: Saude e Usuarios

### 1. GET - Health check
- **Endpoint:** `GET /agent/v1/health`
- **Validacoes:**
  - Status 200
  - Tempo de resposta abaixo de 2000ms
  - Campo `data.status` igual a "healthy"
  - Resposta contem informacoes de rate-limit
- **Tipo:** Caminho feliz (monitoramento)

### 2. GET - Listar usuarios (paginacao por cursor)
- **Endpoint:** `GET /agent/v1/users?limit=5`
- **Validacoes:**
  - Status 200
  - Retorna no maximo 5 usuarios (respeita o `limit`)
  - Cada usuario tem ID no formato ULID com prefixo `usr_`
  - Cada usuario possui email valido
  - Metadados de paginacao presentes (`has_more`, `next_cursor`)
- **Observacao:** Guarda o ID do primeiro usuario em uma variavel para a proxima requisicao.
- **Tipo:** Caminho feliz (leitura com paginacao)

### 3. GET - Buscar usuario por ID
- **Endpoint:** `GET /agent/v1/users/{{user_id}}`
- **Validacoes:**
  - Status 200
  - ID retornado igual ao solicitado
  - Usuario possui objeto `profile` aninhado com `avatar_url`
  - Status do usuario e um valor valido
- **Observacao:** Demonstra **encadeamento de requisicoes** usando a variavel capturada na requisicao anterior.
- **Tipo:** Caminho feliz (leitura individual)

## Pasta: Pedidos

### 4. GET - Listar pedidos
- **Endpoint:** `GET /agent/v1/orders?limit=3`
- **Validacoes:**
  - Status 200
  - Retorna lista nao vazia
  - Cada pedido tem ID com prefixo `ord_` e dados do cliente
  - Valor total tem estrutura monetaria correta (`amount`, `currency`, `formatted`)
  - Cada pedido possui ao menos um item de linha
- **Tipo:** Caminho feliz (leitura de dados relacionais)

## Pasta: Autenticacao

### 5. POST - Login com sucesso
- **Endpoint:** `POST /agent/v1/auth/login`
- **Corpo:** email + password
- **Validacoes:**
  - Status 200
  - Retorna token de sessao do tipo Bearer
  - Token tem prazo de expiracao (`expires_in` > 0)
  - Dados do usuario autenticado presentes
- **Tipo:** Caminho feliz (autenticacao)

## Pasta: Cenarios de Erro

### 6. GET - Erro de validacao (422)
- **Endpoint:** `GET /agent/v1/scenarios/validation-error`
- **Validacoes:**
  - Status 422
  - `error` igual a "validation_error"
  - `field_errors` detalha erros por campo
  - Resposta inclui `request_id` para rastreabilidade
- **Tipo:** Caso de erro

### 7. GET - Rate limit excedido (429)
- **Endpoint:** `GET /agent/v1/scenarios/rate-limited`
- **Validacoes:**
  - Status 429
  - `error` igual a "rate_limited"
  - `retry_after` informa quando tentar novamente
- **Tipo:** Caso de erro

## Resumo

| # | Requisicao | Metodo | Status esperado | Tipo |
|---|-----------|--------|-----------------|------|
| 1 | Health check | GET | 200 | Feliz |
| 2 | Listar usuarios | GET | 200 | Feliz |
| 3 | Buscar usuario por ID | GET | 200 | Feliz |
| 4 | Listar pedidos | GET | 200 | Feliz |
| 5 | Login com sucesso | POST | 200 | Feliz |
| 6 | Erro de validacao | GET | 422 | Erro |
| 7 | Rate limit excedido | GET | 429 | Erro |

**Total:** 7 requisicoes, 29 assercoes.

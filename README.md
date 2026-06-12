# API Testing - ReqRes (Postman + Newman)

[![API Tests](https://github.com/hianlauderson-dot/api-testing-reqres/actions/workflows/api-tests.yml/badge.svg)](https://github.com/hianlauderson-dot/api-testing-reqres/actions/workflows/api-tests.yml)

Projeto pratico de **testes automatizados de API REST** usando Postman para modelar as requisicoes e Newman para executa-las via linha de comando, gerando relatorios de evidencia.

A API testada e o **Agent Sandbox** da [ReqRes](https://reqres.in) (`https://reqres.in/agent/v1`): uma API publica, gratuita e sem autenticacao, com dados realistas (paginacao por cursor, recursos aninhados, objetos monetarios e cenarios de erro propositais).

## O que este projeto demonstra

- Modelagem de uma colecao Postman organizada em pastas por dominio
- Testes de **caminho feliz** (GET, POST) e de **casos de erro** (422, 429)
- Validacao de status code, tempo de resposta, formato de campos e estrutura de dados
- **Encadeamento de requisicoes** (capturar um ID de uma resposta e usar na proxima)
- Execucao automatizada com Newman e geracao de **relatorios HTML e JSON** como evidencia

## Estrutura do projeto

```
api-testing-reqres/
├── collection/          Colecao Postman (.json) com as requisicoes e testes
├── environments/        Variaveis de ambiente (URL base)
├── evidencias/          Relatorios de execucao gerados pelo Newman (HTML e JSON)
├── docs/                Documentacao detalhada dos casos de teste
├── package.json         Scripts de execucao e dependencias
└── README.md
```

## Pre-requisitos

- [Node.js](https://nodejs.org) (versao 18 ou superior)
- Newman e o reporter HTML (instalados via npm)

## Como executar

1. Instale as dependencias:

   ```bash
   npm install
   ```

   > Caso prefira instalar globalmente: `npm install -g newman newman-reporter-htmlextra`

2. Rode os testes. Ha quatro scripts disponiveis:

   | Comando | O que faz |
   |---------|-----------|
   | `npm test` | Executa os testes mostrando o resultado no terminal |
   | `npm run test:html` | Executa e gera relatorio HTML em `evidencias/relatorio.html` |
   | `npm run test:json` | Executa e gera relatorio JSON em `evidencias/relatorio.json` |
   | `npm run test:full` | Executa e gera os relatorios HTML e JSON |

3. Abra `evidencias/relatorio.html` no navegador para ver o relatorio visual.

## Casos de teste

A colecao possui **7 requisicoes** com **29 assercoes**, organizadas em 4 pastas:

| Pasta | Requisicao | Metodo | Status |
|-------|-----------|--------|--------|
| Saude e Usuarios | Health check | GET | 200 |
| Saude e Usuarios | Listar usuarios | GET | 200 |
| Saude e Usuarios | Buscar usuario por ID | GET | 200 |
| Pedidos | Listar pedidos | GET | 200 |
| Autenticacao | Login com sucesso | POST | 200 |
| Cenarios de Erro | Erro de validacao | GET | 422 |
| Cenarios de Erro | Rate limit excedido | GET | 429 |

Detalhes completos de cada caso em [`docs/casos-de-teste.md`](docs/casos-de-teste.md).

Para entender todo o processo de construcao do projeto passo a passo, veja o [Manual Completo](docs/MANUAL.md).

## Resultado da ultima execucao

```
iterations: 1 executed, 0 failed
requests:   7 executed, 0 failed
assertions: 29 executed, 0 failed
total run duration: ~2.2s
average response time: 234ms
```

Todos os testes passaram. As evidencias estao em [`evidencias/`](evidencias/).

## Como usar a colecao no Postman (opcional)

Se quiser explorar visualmente no aplicativo Postman:

1. Abra o Postman
2. **Import** → selecione `collection/reqres-api-tests.postman_collection.json`
3. **Import** → selecione `environments/reqres.postman_environment.json`
4. Selecione o ambiente "ReqRes - Ambiente" no canto superior direito
5. Use **Run collection** para executar todos os testes de uma vez

## Integracao Continua (CI/CD)

Este projeto usa **GitHub Actions** para rodar os testes automaticamente a cada `push` ou `pull request` na branch `main`. A configuracao esta em [`.github/workflows/api-tests.yml`](.github/workflows/api-tests.yml).

A cada execucao, o workflow:
1. Instala o Node.js e as dependencias
2. Executa os testes com Newman
3. Publica os relatorios como **artifact** (baixavel na aba "Actions" do repositorio)

O status da ultima execucao aparece na badge no topo deste README.

## Tecnologias

- [Postman](https://www.postman.com) - modelagem de requisicoes e testes
- [Newman](https://github.com/postmanlabs/newman) - executor de linha de comando
- [newman-reporter-htmlextra](https://github.com/DannyDainton/newman-reporter-htmlextra) - relatorios HTML

## Licenca

MIT

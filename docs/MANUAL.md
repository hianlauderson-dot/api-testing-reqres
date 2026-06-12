# Manual Completo - Projeto de Testes de API

Este manual explica, do zero e passo a passo, todo o processo de construcao deste projeto de testes de API. Foi escrito de forma didatica, para quem esta comecando. Ao final, voce vai entender nao so **o que** foi feito, mas **por que** cada decisao foi tomada.

---

## Sumario

1. [Conceitos basicos](#1-conceitos-basicos)
2. [Visao geral do projeto](#2-visao-geral-do-projeto)
3. [Ferramentas utilizadas](#3-ferramentas-utilizadas)
4. [Passo 1 - Preparacao do ambiente](#4-passo-1---preparacao-do-ambiente)
5. [Passo 2 - Escolha e descoberta da API](#5-passo-2---escolha-e-descoberta-da-api)
6. [Passo 3 - Criacao da colecao de testes](#6-passo-3---criacao-da-colecao-de-testes)
7. [Passo 4 - Entendendo os testes (assercoes)](#7-passo-4---entendendo-os-testes-assercoes)
8. [Passo 5 - Execucao com Newman e evidencias](#8-passo-5---execucao-com-newman-e-evidencias)
9. [Passo 6 - Versionamento com Git](#9-passo-6---versionamento-com-git)
10. [Passo 7 - Publicacao no GitHub](#10-passo-7---publicacao-no-github)
11. [Passo 8 - Automacao com GitHub Actions (CI/CD)](#11-passo-8---automacao-com-github-actions-cicd)
12. [Glossario](#12-glossario)
13. [Comandos de referencia rapida](#13-comandos-de-referencia-rapida)

---

## 1. Conceitos basicos

Antes de tudo, vamos alinhar os termos fundamentais.

### O que e uma API
Uma **API** (Interface de Programacao de Aplicacoes) e a "ponte" que permite que dois sistemas conversem. Pense num garcom de restaurante: voce (um programa) faz um **pedido** (request), o garcom leva ate a cozinha (servidor) e traz de volta a **resposta** (response) - geralmente em formato **JSON** (um texto estruturado com os dados).

### O que e uma API REST
REST e um estilo de API que usa os metodos do protocolo HTTP para operar sobre "recursos" (usuarios, pedidos, etc.):
- **GET** - ler/buscar dados
- **POST** - criar algo novo
- **PUT / PATCH** - atualizar algo existente
- **DELETE** - remover algo

### O que e testar uma API
E verificar se a API responde corretamente. Um teste de API checa coisas como:
- O **status code** veio certo? (ex: 200 = sucesso, 404 = nao encontrado)
- Os **dados** retornados estao corretos e no formato esperado?
- A resposta veio em um **tempo aceitavel**?
- Os **casos de erro** sao tratados como deveriam?

### O que sao "evidencias"
Sao as **provas** de que os testes foram executados e qual foi o resultado. Servem para mostrar a um professor, recrutador ou cliente. Neste projeto, as evidencias sao relatorios gerados automaticamente (HTML e JSON).

---

## 2. Visao geral do projeto

O objetivo foi construir um **projeto pratico de portfolio** que demonstra a habilidade de testar uma API de ponta a ponta, com automacao e versionamento profissional.

O fluxo completo foi:

```
Preparar ambiente
        ↓
Escolher e explorar a API (ReqRes)
        ↓
Criar a colecao de testes (Postman)
        ↓
Executar os testes e gerar evidencias (Newman)
        ↓
Versionar o projeto (Git)
        ↓
Publicar no GitHub
        ↓
Automatizar a execucao (GitHub Actions / CI)
```

### Estrutura final de pastas

```
api-testing-reqres/
├── .github/workflows/   Configuracao do robo de automacao (CI)
├── collection/          A colecao Postman (requisicoes + testes)
├── environments/        Variaveis de ambiente (URL base)
├── evidencias/          Relatorios de execucao (HTML e JSON)
├── docs/                Documentacao (casos de teste e este manual)
├── package.json         Scripts de execucao e dependencias
├── package-lock.json    Trava as versoes exatas das dependencias
├── .gitignore           Define o que NAO vai para o repositorio
└── README.md            Apresentacao do projeto
```

---

## 3. Ferramentas utilizadas

| Ferramenta | Para que serve | Por que usamos |
|---|---|---|
| **Node.js** | Plataforma que executa JavaScript fora do navegador | E o motor que roda o Newman |
| **npm** | Gerenciador de pacotes do Node | Instala dependencias e roda scripts |
| **Postman** | Modela requisicoes e escreve testes (formato `.json`) | Padrao de mercado para APIs |
| **Newman** | Versao do Postman para linha de comando | Permite automacao e geracao de evidencias |
| **newman-reporter-htmlextra** | Gera relatorios HTML bonitos | Evidencia visual |
| **Git** | Controle de versao (historico de mudancas) | Profissionalismo e rastreabilidade |
| **GitHub** | Hospedagem do repositorio na nuvem | Portfolio publico |
| **GitHub CLI (gh)** | Controla o GitHub pelo terminal | Automatiza criacao do repositorio |
| **GitHub Actions** | Automacao na nuvem (CI/CD) | Roda os testes sozinho a cada mudanca |

---

## 4. Passo 1 - Preparacao do ambiente

O primeiro passo de qualquer projeto e verificar o que ja existe instalado, para nao instalar coisas a toa.

### O que foi verificado

Rodamos comandos de versao para checar cada ferramenta:

```bash
node --version    # v24.16.0  ✓
npm --version     # 11.13.0   ✓
git --version     # 2.54.0    ✓
newman --version  # 6.2.2     ✓
gh --version      # nao instalado (resolvido depois)
```

> **Detalhe tecnico:** o terminal usado e o **PowerShell** (Windows). Nele, varios comandos em sequencia sao separados por ponto-e-virgula (`;`), e **nao** por `&` como no CMD. Esse foi o motivo de um primeiro erro que corrigimos trocando o separador.

Tambem confirmamos que o Git ja tinha **nome e email configurados** (necessario para registrar quem fez cada commit):

```bash
git config --global user.name    # hperes
git config --global user.email   # hperes@apdata.com.br
```

E que o gerador de relatorios HTML estava instalado:

```bash
npm list -g newman-reporter-htmlextra   # 1.23.1  ✓
```

**Licao:** sempre verifique o ambiente antes de comecar. Economiza tempo e evita erros.

---

## 5. Passo 2 - Escolha e descoberta da API

### A escolha
Como nao havia uma API definida, escolhemos uma **API publica e gratuita** para praticar, sem precisar montar servidor nenhum. A escolhida foi a **ReqRes** (`https://reqres.in`), muito usada para aprendizado por cobrir todos os metodos HTTP.

### O imprevisto (e a licao mais importante do projeto)
Ao rodar os primeiros testes, **todos falharam com erro 401 (Unauthorized)**. Investigando, descobrimos que a ReqRes havia mudado: os endpoints classicos (`/api/users`) passaram a exigir uma **chave de API paga**.

Esse e um cenario REAL do dia a dia de um testador: **a API muda e voce precisa se adaptar.**

### A solucao
Pesquisando a documentacao atual da ReqRes, descobrimos um conjunto novo de endpoints: o **Agent Sandbox** (`/agent/v1/*`), que e:
- **Gratuito** e **sem autenticacao** (ate 100 requisicoes por dia)
- Com **dados mais ricos** (paginacao por cursor, objetos aninhados, valores monetarios)
- Com **cenarios de erro propositais** (perfeitos para testar tratamento de falhas)

Antes de escrever os testes, **exploramos cada endpoint** com o comando `curl` para ver o formato real das respostas. Isso e fundamental: so da para validar dados que voce conhece.

Endpoints adotados:

| Endpoint | O que retorna |
|---|---|
| `GET /agent/v1/health` | Status de saude da API |
| `GET /agent/v1/users` | Lista de usuarios (paginada) |
| `GET /agent/v1/users/:id` | Um usuario especifico |
| `GET /agent/v1/orders` | Pedidos com dados relacionais |
| `POST /agent/v1/auth/login` | Login com token de sessao |
| `GET /agent/v1/scenarios/validation-error` | Erro 422 proposital |
| `GET /agent/v1/scenarios/rate-limited` | Erro 429 proposital |

---

## 6. Passo 3 - Criacao da colecao de testes

Uma **colecao** Postman e um arquivo `.json` que organiza as requisicoes. Criamos a colecao com 7 requisicoes agrupadas em 4 pastas tematicas:

1. **Saude e Usuarios** - health check, listar e buscar usuarios
2. **Pedidos** - listar pedidos
3. **Autenticacao** - login
4. **Cenarios de Erro** - erros 422 e 429

### Variaveis
Para nao repetir a URL em toda requisicao, usamos uma **variavel** `{{base_url}}` = `https://reqres.in`. Se a URL mudar, altera-se em um lugar so. As variaveis ficam tanto na colecao quanto no arquivo de **environment** (`environments/ReqRes.postman_environment.json`).

### Encadeamento de requisicoes
Um recurso avancado que aplicamos: a requisicao "Listar usuarios" **guarda o ID** do primeiro usuario numa variavel (`user_id`), e a requisicao seguinte "Buscar usuario por ID" **reutiliza** esse ID. Isso simula um fluxo real onde uma chamada depende da anterior.

```javascript
// Na listagem, guardamos o ID:
pm.collectionVariables.set('user_id', dados[0].id);

// Na busca, usamos na URL: /agent/v1/users/{{user_id}}
```

---

## 7. Passo 4 - Entendendo os testes (assercoes)

Cada requisicao tem um bloco de **testes** escritos em JavaScript. Cada teste e uma **assercao**: uma afirmacao que precisa ser verdadeira. Se for falsa, o teste falha.

A estrutura basica de um teste no Postman/Newman:

```javascript
pm.test('Descricao do que esta sendo testado', function () {
    // a verificacao em si
    pm.response.to.have.status(200);
});
```

### Tipos de validacao que usamos

**1. Status code** - o codigo de resposta veio certo?
```javascript
pm.test('Status code e 200', function () {
    pm.response.to.have.status(200);
});
```

**2. Tempo de resposta** - a API respondeu rapido?
```javascript
pm.test('Tempo de resposta abaixo de 2000ms', function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

**3. Conteudo de um campo** - o valor esta correto?
```javascript
pm.test('API reporta status healthy', function () {
    const json = pm.response.json();
    pm.expect(json.data.status).to.eql('healthy');
});
```

**4. Formato com expressao regular** - o dado segue o padrao?
```javascript
// Verifica que o ID tem o formato usr_ seguido de 26 caracteres
pm.test('ID no formato ULID com prefixo usr_', function () {
    json.data.forEach(function (user) {
        pm.expect(user.id).to.match(/^usr_[0-9A-Z]{26}$/);
    });
});
```

**5. Estrutura de objetos** - os campos esperados existem?
```javascript
pm.test('Valor total tem estrutura monetaria correta', function () {
    pm.expect(order.totals.total).to.have.all.keys('amount', 'currency', 'formatted');
});
```

### Caminho feliz vs. caso de erro
- **Caminho feliz**: quando tudo da certo (status 200, dados presentes).
- **Caso de erro**: quando esperamos uma falha controlada. Ex: o cenario `validation-error` DEVE retornar 422. Se retornasse 200, o teste falharia - porque o comportamento esperado e o erro.

Testar casos de erro e tao importante quanto o caminho feliz: garante que a API falha de forma previsivel.

---

## 8. Passo 5 - Execucao com Newman e evidencias

O **Newman** roda a colecao pela linha de comando. Configuramos atalhos (scripts) no `package.json`:

| Comando | O que faz |
|---|---|
| `npm test` | Roda os testes mostrando o resultado no terminal |
| `npm run test:html` | Roda e gera relatorio **HTML** |
| `npm run test:json` | Roda e gera relatorio **JSON** |
| `npm run test:full` | Roda e gera **HTML + JSON** |

Exemplo do comando completo por tras do `test:full`:

```bash
newman run collection/ReqRes-API-Tests.postman_collection.json \
  -e environments/ReqRes.postman_environment.json \
  -r cli,htmlextra,json \
  --reporter-htmlextra-export evidencias/relatorio.html \
  --reporter-json-export evidencias/relatorio.json
```

Traduzindo cada parte:
- `newman run <colecao>` - qual colecao rodar
- `-e <environment>` - qual arquivo de variaveis usar
- `-r cli,htmlextra,json` - quais formatos de relatorio gerar (terminal, HTML, JSON)
- `--reporter-...-export` - onde salvar cada relatorio

### Resultado obtido
```
requests:   7 executados, 0 falharam
assertions: 29 executadas, 0 falharam
duracao total: ~2.2s
tempo medio de resposta: 234ms
```

As **evidencias** ficaram salvas em `evidencias/`:
- `relatorio.html` - relatorio visual (abrir no navegador)
- `relatorio.json` - dados estruturados da execucao

---

## 9. Passo 6 - Versionamento com Git

O **Git** registra o historico de mudancas do projeto. Os comandos usados:

```bash
git init -b main      # inicia o repositorio na branch "main"
git add .             # prepara TODOS os arquivos para o commit
git commit -m "..."   # registra um "ponto de salvamento" com uma mensagem
```

### O arquivo .gitignore
Define o que **nao** deve ir para o repositorio. O principal item e a pasta `node_modules/` (as dependencias baixadas), que e pesada e pode ser recriada a qualquer momento com `npm install`.

```
node_modules/
*.log
.vscode/
```

> **Decisao importante:** a pasta `evidencias/` NAO foi ignorada, justamente porque os relatorios sao parte do que queremos versionar como prova dos testes.

### O ciclo do dia a dia
Sempre que fizer mudancas:
```bash
git add .
git commit -m "descricao do que mudou"
git push
```

---

## 10. Passo 7 - Publicacao no GitHub

Para colocar o projeto na nuvem, usamos o **GitHub CLI** (`gh`).

### Instalacao
Como o `gh` nao estava instalado, usamos o gerenciador de pacotes do Windows:
```bash
winget install --id GitHub.cli --source winget
```
> Houve um erro inicial com a fonte `msstore` (problema de certificado SSL). Resolvemos especificando `--source winget`, que apontou direto para a fonte correta.

### Login
```bash
gh auth login
```
O login e **interativo**: escolhe-se GitHub.com → HTTPS → autenticacao pelo navegador. O terminal exibe um codigo (ex: `XXXX-XXXX`) que e colado na pagina `https://github.com/login/device` apos fazer login na conta.

### Criacao do repositorio e envio
Com um unico comando, criamos o repositorio publico e enviamos todo o codigo:
```bash
gh repo create api-testing-reqres --public --source=. --remote=origin --push \
  --description "Projeto pratico de testes automatizados de API REST..."
```

Traduzindo:
- `--public` - repositorio publico (portfolio)
- `--source=.` - usa a pasta atual como fonte
- `--remote=origin` - cria a conexao chamada "origin" com o GitHub
- `--push` - ja envia os commits

**Resultado:** repositorio publicado em
`https://github.com/hianlauderson-dot/api-testing-reqres`

---

## 11. Passo 8 - Automacao com GitHub Actions (CI/CD)

### O que e CI/CD
**CI** (Integracao Continua) significa que, a cada mudanca enviada, um "robo" roda os testes automaticamente na nuvem. Assim voce descobre na hora se algo quebrou, sem depender de rodar manualmente.

### Como funciona
Criamos o arquivo `.github/workflows/api-tests.yml`. O GitHub le essa pasta especial e executa o que estiver configurado nela.

```yaml
name: API Tests

on:                       # QUANDO rodar
  push:
    branches: [ main ]    # a cada envio para a main
  pull_request:
    branches: [ main ]    # a cada pull request
  workflow_dispatch:      # botao para rodar manualmente

jobs:
  testes-api:
    runs-on: ubuntu-latest    # roda numa maquina Linux na nuvem
    steps:
      - uses: actions/checkout@v4          # baixa o codigo
      - uses: actions/setup-node@v4        # instala o Node
        with:
          node-version: '20'
      - run: npm install                   # instala dependencias
      - run: npm run test:full             # roda os testes
      - uses: actions/upload-artifact@v4   # salva as evidencias
        if: always()                       # mesmo se um teste falhar
        with:
          name: evidencias-testes
          path: evidencias/
```

### Cada etapa explicada
1. **checkout** - copia o codigo do repositorio para a maquina virtual
2. **setup-node** - instala o Node.js versao 20
3. **npm install** - baixa Newman e o reporter
4. **npm run test:full** - executa os testes e gera os relatorios
5. **upload-artifact** - guarda os relatorios para download (na aba "Actions" do GitHub). O `if: always()` garante que as evidencias sejam salvas mesmo quando algum teste falha - exatamente quando voce mais precisa ve-las.

### package-lock.json
Tambem geramos esse arquivo com `npm install --package-lock-only`. Ele **trava as versoes exatas** de cada dependencia, garantindo que o robo instale exatamente o mesmo que voce tem na sua maquina (builds reproduziveis).

### Onde ver os resultados
No GitHub, aba **Actions**. Cada execucao mostra se passou (verde) ou falhou (vermelho), e permite baixar as evidencias.

---

## 12. Glossario

| Termo | Significado |
|---|---|
| **API** | Ponte que permite sistemas conversarem |
| **Endpoint** | Um "endereco" especifico da API (ex: `/agent/v1/users`) |
| **Request** | Pedido enviado a API |
| **Response** | Resposta devolvida pela API |
| **Status code** | Codigo numerico do resultado (200, 404, 422...) |
| **JSON** | Formato de texto estruturado para dados |
| **Colecao** | Conjunto organizado de requisicoes no Postman |
| **Assercao** | Uma verificacao que deve ser verdadeira |
| **Environment** | Conjunto de variaveis (ex: URL base) |
| **Commit** | Ponto de salvamento no historico do Git |
| **Push** | Enviar commits para o GitHub |
| **CI/CD** | Automacao que roda testes a cada mudanca |
| **Artifact** | Arquivo gerado pelo CI e disponibilizado para download |
| **ULID** | Tipo de identificador unico (ex: `usr_PTKF9X...`) |

---

## 13. Comandos de referencia rapida

```bash
# Rodar os testes localmente
npm test                 # so no terminal
npm run test:full        # gera HTML + JSON em evidencias/

# Ciclo Git do dia a dia
git add .
git commit -m "descricao da mudanca"
git push

# Ver status do login no GitHub
gh auth status

# Abrir o repositorio no navegador
gh repo view --web
```

---

## Codigos de status HTTP usados no projeto

| Codigo | Significado | Onde aparece |
|---|---|---|
| **200** | OK - sucesso | Health, listagens, login |
| **401** | Nao autorizado | (erro inicial que motivou o pivot) |
| **422** | Dados invalidos | Cenario validation-error |
| **429** | Muitas requisicoes | Cenario rate-limited |

---

**Resumo final:** partimos de um ambiente, escolhemos e exploramos uma API, criamos testes automatizados, geramos evidencias, versionamos com Git, publicamos no GitHub e automatizamos tudo com CI/CD. Esse e o ciclo completo de um projeto profissional de testes de API.

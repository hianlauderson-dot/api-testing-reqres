# 🎯 API Testing - ReqRes
## Apresentação do Projeto

---

## 📊 Sumário Executivo

**Projeto:** Automação de Testes de API REST  
**Status:** ✅ Ativo e Funcional  
**Cobertura:** 7 Requisições | 29 Assercões  
**Tecnologia:** Postman + Newman + GitHub Actions  
**Resultado:** 100% de sucesso nas execuções

---

## 🎓 O Que é Este Projeto?

Um **projeto prático de testes automatizados** que demonstra como:

✅ Modelar requisições HTTP em Postman  
✅ Criar testes e validações robustas  
✅ Executar testes via linha de comando com Newman  
✅ Gerar relatórios de evidência profissionais  
✅ Integrar testes com CI/CD (GitHub Actions)  
✅ Automatizar validações de API REST

---

## 🌐 A API Testada

**ReqRes** - `https://reqres.in/agent/v1`

Uma API pública, gratuita e sem autenticação ideal para aprendizado:

- ✅ Dados realistas
- ✅ Paginação por cursor
- ✅ Múltiplos recursos
- ✅ Suporta GET, POST, PUT, DELETE
- ✅ Retorna respostas variadas (200, 404, 422, 429)

**Perfeita para demonstrar:**
- Testes de sucesso (caminho feliz)
- Testes de erro e validações
- Encadeamento de requisições
- Rate limiting

---

## 📋 Casos de Teste

### 📌 Total: 7 Requisições | 29 Assercões

#### 🏥 **SAÚDE E USUÁRIOS** (3 testes)

| # | Requisição | Método | Status | O que testa |
|---|-----------|--------|--------|-----------|
| 1 | Health Check | GET | 200 | Disponibilidade da API |
| 2 | Listar Usuários | GET | 200 | Retorno de lista com paginação |
| 3 | Buscar Usuário por ID | GET | 200 | Encadeamento de requisições |

**Validações:**
- Status code correto
- Estrutura de resposta
- Campos obrigatórios
- Tipo de dados

---

#### 📦 **PEDIDOS** (1 teste)

| # | Requisição | Método | Status |
|---|-----------|--------|--------|
| 4 | Listar Pedidos | GET | 200 |

**Validações:**
- Array com estrutura correta
- IDs e timestamps válidos

---

#### 🔐 **AUTENTICAÇÃO** (1 teste)

| # | Requisição | Método | Status |
|---|-----------|--------|--------|
| 5 | Login com Sucesso | POST | 200 |

**Validações:**
- Token retornado
- Campos de resposta válidos

---

#### ⚠️ **CENÁRIOS DE ERRO** (2 testes)

| # | Requisição | Método | Status | O que testa |
|---|-----------|--------|--------|-----------|
| 6 | Erro de Validação | GET | 422 | Tratamento de erros de entrada |
| 7 | Rate Limit Excedido | GET | 429 | Comportamento sob rate limit |

**Validações:**
- Mensagens de erro apropriadas
- Códigos de erro corretos
- Headers de retry

---

## 🏗️ Arquitetura

```
api-testing-reqres/
│
├── 📁 collection/
│   └── reqres-api-tests.postman_collection.json
│       ├─ 7 requisições
│       ├─ 29 assercões
│       └─ Scripts de pré/pós-requisição
│
├── 📁 environments/
│   └── reqres.postman_environment.json
│       ├─ URL base (https://reqres.in/agent/v1)
│       ├─ Variáveis globais
│       └─ Tokens e IDs dinâmicos
│
├── 📁 evidencias/
│   ├─ relatorio.html (visual)
│   └─ relatorio.json (dados brutos)
│
├── 📁 docs/
│   ├─ APRESENTACAO.md (este arquivo)
│   ├─ MANUAL.md (guia completo)
│   └─ casos-de-teste.md (detalhes técnicos)
│
├── 📁 .github/workflows/
│   └─ api-tests.yml (CI/CD)
│
├── package.json (dependências e scripts)
└── README.md (documentação principal)
```

---

## 🚀 Como Executar

### Pré-requisitos
- Node.js 18+
- npm

### Instalação (1 minuto)
```bash
npm install
```

### Execução (3 segundos)
```bash
# Terminal simples
npm test

# Com relatório HTML
npm run test:html

# Com relatório JSON
npm run test:json

# Ambos os relatórios
npm run test:full
```

### Visualizar Relatório
Abra `evidencias/relatorio.html` no navegador para dashboard visual completo.

---

## 📊 Resultado Atual

```
✅ iterations: 1 executada, 0 falhas
✅ requests:   7 executadas, 0 falhas
✅ assertions: 29 executadas, 0 falhas

⏱️  Tempo total: ~2.2 segundos
📈 Tempo médio por requisição: 234ms
```

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Propósito |
|-----------|--------|----------|
| **Postman** | - | Modelagem de requisições e testes |
| **Newman** | 6.2.2 | Executor CLI dos testes |
| **newman-reporter-htmlextra** | 1.23.1 | Geração de relatórios HTML profissionais |
| **Node.js** | 18+ | Runtime JavaScript |
| **GitHub Actions** | - | Integração contínua (CI/CD) |

---

## 🔄 Integração Contínua (CI/CD)

### GitHub Actions Workflow

**Arquivo:** `.github/workflows/api-tests.yml`

**Dispara automaticamente quando:**
- ✅ Push na branch `main`
- ✅ Pull request criado/atualizado

**Etapas de execução:**
1. Setup Node.js 18+
2. Instalar dependências (`npm install`)
3. Executar testes (`npm run test:full`)
4. Publicar relatórios como artifacts
5. Exibir badge de status no README

**Badge de Status:**
[![API Tests](https://github.com/hianlauderson-dot/api-testing-reqres/actions/workflows/api-tests.yml/badge.svg)](https://github.com/hianlauderson-dot/api-testing-reqres/actions/workflows/api-tests.yml)

---

## 💡 Recursos Demonstrados

### ✅ Boas Práticas de Teste

1. **Organização**
   - Pastas por domínio
   - Nomenclatura clara
   - Estrutura consistente

2. **Cobertura**
   - Caminho feliz (happy path)
   - Casos de erro
   - Validações de status code
   - Validações de estrutura

3. **Encadeamento**
   - Capturar IDs de respostas
   - Reutilizar em requisições seguintes
   - Simular fluxos reais

4. **Automação**
   - Execução local via CLI
   - Execução remota (CI/CD)
   - Geração de relatórios
   - Histórico de execuções

### 🎯 Validações Incluídas

```javascript
// Status code
pm.expect(pm.response.code).to.equal(200);

// Tempo de resposta
pm.expect(pm.response.responseTime).to.be.below(1000);

// Estrutura de dados
pm.expect(jsonData).to.have.property('id');

// Arrays
pm.expect(jsonData.data).to.be.an('array');

// Tipos
pm.expect(jsonData.email).to.be.a('string');

// Mensagens de erro
pm.expect(jsonData.message).to.include('validation');
```

---

## 📈 Benefícios

| Benefício | Impacto |
|-----------|--------|
| **Automatização** | Economiza tempo em testes manuais |
| **Confiabilidade** | Garante consistência das respostas |
| **Rastreabilidade** | Evidências de cada execução |
| **Integração** | Funciona com pipelines CI/CD |
| **Manutenção** | Fácil de atualizar e expandir |
| **Conhecimento** | Referência de boas práticas |

---

## 🎓 Casos de Uso

✅ **Aprendizado**
- Entender testes de API
- Explorar Postman + Newman
- Aprender CI/CD com GitHub Actions

✅ **Desenvolvimento**
- Template para novos projetos
- Base para automação de testes
- Integração em pipeline DevOps

✅ **Qualidade**
- Validação de respostas
- Regressão de APIs
- Rate limit testing

---

## 📚 Documentação Completa

Para detalhes técnicos e instruções passo a passo:

- 📄 **[README.md](../README.md)** - Visão geral do projeto
- 🛠️ **[MANUAL.md](MANUAL.md)** - Guia completo de construção
- 📋 **[casos-de-teste.md](casos-de-teste.md)** - Especificação de cada teste
- 🎯 **[APRESENTACAO.md](APRESENTACAO.md)** - Este documento

---

## 🔗 Links Úteis

| Recurso | Link |
|---------|------|
| **ReqRes API** | https://reqres.in |
| **Postman** | https://www.postman.com |
| **Newman** | https://github.com/postmanlabs/newman |
| **Repositório** | https://github.com/hianlauderson-dot/api-testing-reqres |

---

## 📞 Informações do Projeto

- **Autor:** hperes
- **Licença:** MIT
- **Versão:** 1.0.0
- **Data de Criação:** 2 dias atrás
- **Última Atualização:** 2 dias atrás

---

## ✨ Próximas Melhorias Possíveis

- [ ] Aumentar cobertura para outros métodos (PUT, DELETE)
- [ ] Adicionar autenticação com tokens JWT
- [ ] Expandir testes de performance
- [ ] Integrar com ferramentas de relatório (Allure)
- [ ] Adicionar testes de carga com k6
- [ ] Slack/Email notifications para falhas
- [ ] Dashboard centralizado de métricas

---

## 🎬 Conclusão

Um **projeto demonstrativo completo** que mostra como implementar **testes de API automatizados** de forma profissional, mantível e integrada com DevOps.

**Status:** ✅ Pronto para produção como template ou referência.

---

**Criado com ❤️ por hianlauderson-dot**

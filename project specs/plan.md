# Planning: Plataforma Serverless de Coleta e Indexação de Vagas

## Objetivo

Desenvolver uma plataforma capaz de coletar automaticamente vagas de emprego publicadas por empresas previamente cadastradas, normalizar os dados, filtrar vagas relevantes e disponibilizar os resultados através de APIs Serverless para consumo por um frontend estático.
Toda a arquitetura deverá privilegiar componentes gratuitos, desacoplados e de baixa manutenção.

---

## Objetivos Funcionais

A plataforma deverá ser capaz de:

* monitorar empresas cadastradas;
* detectar automaticamente qual plataforma de recrutamento está sendo utilizada;
* utilizar o scraper adequado;
* descobrir todas as vagas disponíveis;
* acessar individualmente cada vaga;
* extrair informações relevantes;
* normalizar todos os dados em um único formato;
* aplicar filtros por palavras-chave;
* persistir os resultados;
* disponibilizar os dados através de APIs REST;
* executar coletas automáticas periodicamente.

---

## Arquitetura

```text
                    GitHub Actions
                 (Scheduler + Runner)

                         │

                         ▼

                Processo de Coleta

                         │

                Detect Platform

                         │

          ┌──────────────┼──────────────┐

          ▼              ▼              ▼

     Greenhouse      Workday        Generic

          │              │              │

          └──────────────┼──────────────┘

                         ▼

               Descoberta de vagas

                         ▼

              Extração detalhada

                         ▼

               Normalização

                         ▼

               Filtro de vagas

                         ▼

             PostgreSQL (Supabase)

                         ▲

                         │

          API Serverless (Vercel)

                         ▲

                         │

           Frontend (GitHub Pages)
```

---

## Stack Tecnológica

### Frontend

* React
* Vite
* GitHub Pages

---

### Banco

Supabase PostgreSQL

Responsável por:

* persistência
* consultas
* filtros
* histórico

---

### API

Vercel Functions

Framework:

FastAPI utilizando adapter ASGI para ambiente serverless (ou, alternativamente, funções nativas em Python caso a aplicação permaneça simples).

Responsável apenas por:

* leitura do banco
* filtros
* gerenciamento das empresas cadastradas

A API **não executará scraping**.

---

### Processo de Coleta

Python 3.13

Bibliotecas:

* Playwright
* BeautifulSoup
* lxml
* SQLAlchemy
* Pydantic

Este processo será executado exclusivamente pelo GitHub Actions.

---

## Responsabilidades

### GitHub Actions

Executar automaticamente:

* coleta periódica
* atualização das vagas
* persistência

Também deverá permitir execução manual.

---

### API Serverless

Responsável apenas por:

* GET /jobs
* GET /jobs/{id}
* GET /companies
* POST /companies
* PATCH /companies
* DELETE /companies

Nenhum endpoint executará scraping.

---

### Frontend

Consumirá exclusivamente a API.

Nenhuma comunicação direta com o banco.

---

## Estrutura do Repositório

```text
/

frontend/

crawler/

api/

shared/

database/

.github/

    workflows/

        crawler.yml

infra/

docs/

tests/
```

---

## Fluxo da Coleta

GitHub Actions inicia.

↓

Carrega empresas cadastradas.

↓

Para cada empresa:

Detecta plataforma.

↓

Seleciona Adapter.

↓

Descobre vagas.

↓

Visita cada vaga.

↓

Extrai informações.

↓

Normaliza.

↓

Filtra.

↓

Persiste no PostgreSQL.

↓

Finaliza execução.

---

## Workflow GitHub Actions

Arquivo

```text
.github/workflows/crawler.yml
```

Disparadores

```yaml
schedule:

workflow_dispatch:
```

Frequência sugerida

```text
a cada 6 horas
```

Passos

1. Checkout

2. Setup Python

3. Instala dependências

4. Instala navegadores Playwright

5. Executa crawler

6. Atualiza Supabase

7. Publica logs

---

## Cadastro de Empresas

Tabela

Companies

Campos

```text
id

name

careers_url

enabled

forced_adapter

created_at

updated_at
```

O campo

forced_adapter

permite sobrescrever a detecção automática quando necessário.

---

## Platform Detector

Responsável por identificar automaticamente qual adapter utilizar.

Critérios

* domínio
* scripts
* meta tags
* endpoints
* estrutura HTML

Resultado

```text
Greenhouse

Lever

Ashby

Workday

Oracle

SuccessFactors

Generic
```

Caso nenhuma plataforma seja identificada:

↓

Generic Adapter.

---

## Adapter Interface

Todos os adapters deverão implementar exatamente a mesma interface.

```python
class BaseAdapter:

    async def discover_jobs()

    async def collect_job(job_url)
```

---

## Adapters

Implementar inicialmente

* Greenhouse

* Lever

* Ashby

* Workday

* Oracle

* SAP SuccessFactors

* Generic

Todos retornam exatamente o mesmo modelo.

---

## Generic Adapter

Responsável por páginas desconhecidas.

Utiliza heurísticas como:

* links contendo "careers"
* listas de vagas
* botões
* headings
* estrutura HTML

Não garante sucesso.

---

## Modelo de Dados

Job

```text
id

company_id

title

url

description

benefits

location

work_mode

department

seniority

score

active

created_at

updated_at

last_seen
```

---

## Work Mode

Normalizar para

```text
REMOTE

HYBRID

ONSITE

UNKNOWN
```

---

## Benefícios

Campo opcional.

Tipo

```python
list[str] | None
```

---

## Descoberta

Cada adapter retorna

```python
JobReference

title

url

location
```

A coleta detalhada ocorrerá posteriormente.

---

## Extração

Cada vaga deverá extrair

* título

* descrição

* localização

* modalidade

* benefícios

* departamento

* senioridade

* data publicação

quando disponíveis.

---

## Normalização

Todos os adapters deverão produzir exatamente o mesmo objeto.

```python
Job
```

---

## Filtro

Arquivo

```yaml
keywords:
    positive:
        - product manager
        - product owner
        - ai
        - analytics
        - platform

    negative:
        - sales
        - recruiter
        - marketing
```

---

## Score

Exemplo

```text
Product Manager +5

Product Owner +5

AI +3

Analytics +2

Sales -5

Marketing -5
```

Persistir apenas vagas acima do score mínimo configurável.

---

## Deduplicação

Prioridade

1.

Empresa + URL

2.

Empresa + Título

---

## Persistência

Inserir novas vagas.

Atualizar vagas existentes.

Marcar vagas inexistentes como

```text
active = false
```

Jamais excluir imediatamente.

---

## API

### GET

/jobs

Filtros

* empresa

* modalidade

* score mínimo

* keyword

* senioridade

* paginação

---

### GET

/jobs/{id}

Retorna detalhes completos.

---

### GET

/companies

---

### POST

/companies

---

### PATCH

/companies/{id}

---

### DELETE

/companies/{id}

---

## Logs

Registrar

* empresa

* adapter

* duração

* vagas encontradas

* vagas atualizadas

* erros

Os logs deverão ser publicados na execução do GitHub Actions.

---

## Tratamento de Erros

Falha em uma empresa

↓

não interrompe as demais.

Falha em uma vaga

↓

registrar

↓

continuar.

---

## Retry

Máximo

3 tentativas

Backoff exponencial.

---

## Performance

Processar vagas em paralelo.

Máximo

10 páginas simultâneas.

Configurável.

---

## Testes

### Unitários

* detector

* adapters

* normalizador

* filtros

* score

---

### Integração

Executar contra páginas reais conhecidas.

---

### End-to-End

Fluxo completo

GitHub Actions

↓

Scraping

↓

Persistência

↓

API

↓

Frontend

---

## Critérios de Aceite

* Arquitetura totalmente desacoplada entre coleta e consulta.
* Coleta executada exclusivamente pelo GitHub Actions.
* API Serverless sem responsabilidade de scraping.
* Frontend hospedado no GitHub Pages.
* Persistência em PostgreSQL (Supabase).
* Detecção automática da plataforma de recrutamento.
* Arquitetura baseada em adapters.
* Generic Adapter como fallback.
* Normalização completa dos dados.
* Filtro configurável por palavras-chave.
* Atualização incremental das vagas.
* APIs documentadas via OpenAPI.
* Cobertura mínima de testes para detector, adapters e API.

---

## Melhorias Futuras

### Curto Prazo

* Cache de páginas durante uma execução.
* Uso de APIs públicas das plataformas quando disponíveis.
* Detecção automática de mudanças estruturais nas páginas.
* Exportação CSV e JSON.

### Médio Prazo

* Notificações por e-mail e Discord.
* Busca semântica utilizando embeddings.
* Classificação por LLM.
* Dashboard administrativo.

### Longo Prazo

* Histórico completo de alterações das vagas.
* Monitoramento em tempo real.
* Estatísticas por empresa.
* Sistema de recomendações personalizado.

---
title: The Factory
short_title: The Factory
---

# The Factory

**The Factory** é o braço operacional da
[Software Factory](00_index.md): o processo, os padrões e os rituais que
transformam necessidades científicas do BINGO-PB em software com qualidade
verificável.

:::{admonition} **Em uma frase**
:class: tip

Toda entrega entra por uma porteira clara, tem contrato documentado, passa por
revisão por pares e CI, gera artefato reproduzível e sai com documentação e
licença — como em uma fábrica de software profissional, adaptada à rotina
acadêmica.
:::

## Princípios

1. **Problema científico primeiro** — nenhum projeto nasce de tecnologia pela
   tecnologia; há um usuário e uma decisão científica ou operacional por trás.
2. **Contratos explícitos** — interfaces (portas/adaptadores), formatos de
   arquivo (ex.: SDHDF) e APIs são documentados antes da implementação.
3. **Qualidade é verificável** — lint, tipos, testes, cobertura e CI são
   porta de entrada, não opcionais.
4. **Reprodutibilidade** — ambientes e builds com `uv` + `pyproject.toml`,
   versões declaradas, dados com hash e proveniência.
5. **Documentação viva** — mkdocs/MyST em níveis padronizados, ADRs para
   decisões arquiteturais e README com badges.
6. **Revisão por pares** — todo código passa por *code review*; conhecimento não
   fica em uma pessoa.
7. **Licença e crédito claros** — GPL-3.0-or-later por padrão, cabeçalho de
   copyright em todos os módulos e `CITATION.cff`.
8. **Mentoria** — cada estudante tem uma contraparte docente e uma contraparte
   técnica.

## Fluxo de trabalho

```mermaid
flowchart LR
    I["Intake<br/>demanda científica"] --> T["Triagem<br/>escopo e prioridade"]
    T --> E["Especificação<br/>issue + ADR"]
    E --> D["Design<br/>arquitetura + contrato"]
    D --> C["Implementação<br/>branch + commits"]
    C --> R["Revisão<br/>PR + CI verde"]
    R --> |"ajustes"| C
    R --> L["Release<br/>versão + changelog"]
    L --> O["Operação<br/>deploy + monitoramento"]
    O --> |"feedback"| I
```

### 1. Intake

- Toda demanda entra como **issue** com: problema, contexto, critério de aceite
  e, quando possível, um responsável científico.
- Demandas externas (outras equipes, operação, artigos) são triadas junto com a
  liderança técnica.
- Tarefas boas para iniciantes recebem rótulos `good first issue` e
  `documentation`.

### 2. Triagem e backlog

- O backlog é organizado por projeto, com colunas `Backlog`, `Ready`,
  `In progress`, `Review` e `Done`.
- Trabalhos maiores são decompostos em entregas de até 2 semanas.
- Dependências externas (hardware, dados, acesso) são explicitadas como
  bloqueios.

### 3. Especificação e design

- Decisões arquiteturais relevantes geram um **ADR** (`docs/adr/000N-titulo.md`)
  com contexto, decisão, alternativas e consequências.
- Interfaces entre módulos são definidas como contratos (protocolos, esquemas
  JSON/Pydantic, formatos de arquivo).
- Mudanças de escopo passam por nova issue ou ADR, não por alteração silenciosa.

### 4. Implementação e revisão

- Fluxo por *branch* + *pull request*; commits pequenos e descritivos.
- Revisão obrigatória de pelo menos um par (ou liderança técnica).
- Proteção de `main`: CI verde e revisão aprovada.
- Padrão de idioma: código, docstrings, nomes e documentação técnica em inglês
  (documentos de projeto/apresentação podem ser em português).

### 5. Release e operação

- Versionamento semântico com **versionamento dinâmico** (derivado de tags ou
  metadado).
- Changelog e notas de release; artefatos publicados quando aplicável.
- Deploy e operação documentados (systemd, Docker, scripts), com telemetria e
  logs.

## Padrões técnicos obrigatórios

Baseados nas diretrizes da colaboração (`agents.md`):

| Área | Padrão |
|---|---|
| Linguagem | Python 3.10+ (evitar a última versão; suportar faixa estável) |
| Build/ambiente | `uv` preferencial; `pyproject.toml` obrigatório |
| Versão | versionamento dinâmico |
| Tipagem | anotações em todos os módulos, preferindo tipos primitivos |
| Lint/format | `ruff check` + `ruff format` no CI |
| Tipos | `mypy` no CI |
| Testes | `pytest` (unitários e de integração) com cobertura reportada |
| Logging | `logging` estruturado; **sem f-string direta em chamadas de log** |
| Licença | GPL-3.0-or-later (salvo exceção explícita) |
| Cabeçalho | SPDX + bloco BINGO Collaboration; **caminho relativo do arquivo na 1ª linha** |
| Documentação | pasta `docs/` com mkdocs/MyST nos níveis padronizados abaixo |
| Diagramas | Mermaid de alto nível (arquitetura, fluxos, **UML estrutural**); cada ficha inclui UML de alto nível e discussão de casos de uso |
| CI/CD | GitHub Actions com lint, tipos e testes em toda push/PR |
| README | descrição, instalação, uso e badges apropriados |
| Citação | `CITATION.cff` conforme modelo da colaboração |
| Decisões | ADRs versionados no repositório |

### Estrutura de documentação (`docs/`)

- **Introduction**
- **Installation**
- **QuickStart**
- **HowTos**
- **Tutorials**
- **Design** — objetivo/notas para desenvolvedores; arquitetura/tech stack;
  diagramas de alto nível; características de qualidade de código; features;
  entrypoints; logging; persistência; planned features
- **API**

### Portões de qualidade (quality gates)

| Portão | Ferramenta | Critério |
|---|---|---|
| Formatação e lint | `ruff` | zero erros |
| Tipos | `mypy` | zero erros no escopo configurado |
| Testes | `pytest` | todos passam; cobertura não regride |
| CI | GitHub Actions | workflow verde |
| Revisão | pull request | ≥ 1 aprovação |
| Documentação | mkdocs/MyST | build sem erros e níveis atendidos |
| Cabeçalho/licença | pre-commit local | presente em todos os módulos |
| ADR | repositório | decisões relevantes registradas |

## Métricas de qualidade de software

As fichas de projeto em [Software Projects](02_software_projects/index.md)
resumem, para cada projeto, o estado das seguintes métricas:

- **tamanho e maturidade**: versão, classificador de desenvolvimento, LOC e
  número de pacotes/arquivos;
- **testes**: número de arquivos/funções de teste, cobertura e estratégia;
- **qualidade estática**: presença e estado de `ruff`, `mypy` e pre-commit;
- **CI/CD**: workflows existentes e versões testadas;
- **documentação**: mkdocs/MyST, ADRs, docstrings e diagramas;
- **dívida técnica**: itens conhecidos, migrações pendentes e riscos.

O registro é vivo: atualizar a ficha faz parte do encerramento de cada entrega
relevante.

## Estrutura padrão de repositório

```text
<repo>/
├── pyproject.toml          # build, deps, ferramentas (uv)
├── uv.lock
├── README.md               # descrição, instalação, uso, badges
├── LICENSE                 # GPL-3.0-or-later
├── CITATION.cff
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── docs/                   # mkdocs ou MyST (níveis padronizados)
│   ├── index.md
│   ├── installation.md
│   ├── design/
│   └── adr/
├── src/<pacote>/           # código-fonte
├── tests/                  # testes
└── notebooks/              # exemplos e análises (quando aplicável)
```

## Rituais e cadência

| Ritual | Frequência | Participantes | Saída |
|---|---|---|---|
| Sincronização | semanal (30 min) | estudantes, liderança técnica | impedimentos e plano da semana |
| Demonstração | quinzenal (45 min) | fábrica + contraparte científica | incremento utilizável |
| Triagem de backlog | semanal/quinzenal | liderança técnica | issues priorizadas |
| Revisão arquitetural | sob demanda | liderança + docente | ADR |
| Retrospectiva | mensal | fábrica | melhorias de processo |

## Onboarding de estudantes

1. Ler a ficha do projeto escolhido em
   [Software Projects](02_software_projects/index.md) e a seção de design em
   `docs/`.
2. Preparar o ambiente (`uv sync`, `pre-commit install`, rodar `pytest`).
3. Resolver uma `good first issue` com revisão.
4. Escolher uma trilha de competências (ver tabela abaixo) e definir objetivo
   de médio prazo com o orientador.

| Trilha | Competências de Ciência da Computação | Exemplos de atuação |
|---|---|---|
| **Qualidade e arquitetura** | Engenharia de Software, Algoritmos, Estruturas de Dados | refatoração, testes, contratos, ADRs |
| **Sistemas e dados** | Bancos de Dados, Sistemas Distribuídos, Redes | catálogo, ORM/migrações, pipelines de ingestão |
| **Embarcados e aquisição** | Arquitetura de Computadores, Sistemas Operacionais, Embarcados | firmware, serial, UDP/SPEAD, drivers |
| **Computação científica** | Cálculo Numérico, HPC, Processamento de Sinais | TOD, espectrômetros, Dask/MPI, xarray |
| **Visualização e interfaces** | IHC, Computação Gráfica, Web | Panel/HoloViews, dashboards, web UI |
| **IA e automação** | Inteligência Artificial, Compiladores (AST/parsing) | assistentes de código, análise estática |
| **Infraestrutura** | Redes, Sistemas Operacionais, Segurança | CI/CD, containers, Nginx, Prometheus |

## Como propor um novo projeto

1. Abrir uma issue com título, problema, público-alvo e resultados esperados.
2. Preencher a ficha mínima: objetivo, arquitetura, tech stack, hardware,
   features, *entrypoints*, dívida técnica, competências, licença, contratos,
   riscos, diagrama UML de alto nível e casos de uso.
3. A fábrica avalia esforço, dependências e encaixe no portfólio.
4. Se aprovado, cria-se o repositório a partir do template e registra-se o
   projeto em [Software Projects](02_software_projects/index.md).

## Roadmap da fábrica

- **Fase 1 (curto prazo)** — consolidar este processo, abrir repositórios
  públicos prioritários, criar CI mínimo nos projetos ativos e formalizar a
  parceria com o curso.
- **Fase 2 (médio prazo)** — padronizar mkdocs/MyST, criar templates de
  repositório e pipeline, publicar primeiro piloto com estudantes.
- **Fase 3 (longo prazo)** — operar o portfólio como fábrica permanente, com
  trilhas formativas, releases regulares e métricas acompanhadas por semestre.

## Artefatos de fábrica

- configurações
- templates
- cookiecutter
- dados de validação E2E
- notebooks
- containers
- engines de uso geral
- processors de uso geral
- loggers
- housekeeping strings
- ADRs

## Produtos de Software

- pacote
- registro em **zenodo**
- gh-pages do projeto
- registro de software INPI

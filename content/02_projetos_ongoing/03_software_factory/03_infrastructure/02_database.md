---
title: Banco de Dados
short_title: Banco de Dados
---

# Banco de Dados

Frente de modelagem e implementação do **banco de dados de controle e operação
do Uirapuru** (e catálogo único do ecossistema BINGO-PB).

:::{admonition} **Objetivo**
:class: important

Construir um **catálogo único** que responda, de forma auditável: *quais
produtos vieram de quais execuções, com qual hardware, e o arquivo ainda tem o
mesmo hash?* — integrando os projetos do ecossistema e a produção científica do
grupo.
:::

## Escopo e fronteiras

| Artefato | Papel atual |
|---|---|
| `uirapuru_catalog` (repo `uirapuru`) | **dono canônico do schema** — SQLModel + Alembic |
| `bingo_sdhdf_files` (repo do engine) | esboço antigo, nunca implantado — deve ser retirado |
| `bingo_sdhdf_catalog` | GUI FastAPI/Jinja2 — precisa ser repontada para o schema canônico |
| `adsb` | produtor de telemetria (SQLAlchemy async; `aircraft_reports`, `health_checks`) |
| `arduino-sensors-stream` | produtor de telemetria (`sensor_readings` JSONB) |
| `callisto`, `rfstream` | produtores de produtos e metadados (FITS/HDF5, CU8 + sidecar + `catalog.json`) |
| `RadioSkySimSuite` | simulações — entram na mesma cadeia de *lineage* |

**Fora de escopo:** séries temporais de alta taxa (sensores, ADS-B), que
permanecem em seus próprios stores; o catálogo guarda referência e metadados.

## Princípios de modelagem

1. **Um fato, um dono.** O arquivo SDHDF é autoritativo; o catálogo guarda
   *cache* ancorado no hash (`sdhdf_sha256`).
2. **O conteúdo é a identidade.** Artefatos (`.fpg`, scripts, YAML, PDF, SDHDF)
   são identificados por `sha256 UNIQUE`.
3. **Tempo é `timestamptz` (UTC)** — nunca `datetime` ingênuo.
4. **Nomenclatura:** tabela singular `snake_case`; PK `<entidade>_id`; unidade
   no nome da coluna (`_deg`, `_m`, `_k`, `_bytes`, `_hz`).
5. **FK explícita na deleção:** `CASCADE` para fatos filhos, `RESTRICT` para
   inventário, `SET NULL` para atribuição opcional.
6. **Sem ciclo de FK**; linha canônica em `product(run_id, kind='sdhdf')`.
7. **Enums como `str` + CHECK** (não usar `ENUM` nativo do PostgreSQL).
8. **JSONB só para payload externo/heterogêneo** — nunca para fato consultável.
9. **Nunca coluna anulável em chave única.**

## Contextos delimitados (bounded contexts)

- **Identidade, portfólio e divulgação:** `person`, `account`, `membership`,
  `project`, `software_app`, `app_release`, `paper`, `event`, `presentation`,
  `tag`.
- **Inventário, modos e execução:** `site`, `facility`, `antenna`, `feed`,
  `receiver`, `backend`, `host`, `instrument`, `component`,
  `component_measurement`, `firmware`, `register_map`, `backend_mode`,
  `config_profile`, `observation_request`, `session_run`, `run_pass`,
  `runtime_snapshot`.
- **Produtos e proveniência:** `product`, `product_location`, `product_lineage`,
  `pipeline_run`, `pipeline_run_io`, `release`.

```mermaid
erDiagram
    PERSON ||--o{ ACCOUNT : "autentica-se em"
    PERSON ||--o{ MEMBERSHIP : "participa de"
    PROJECT ||--o{ MEMBERSHIP : "tem membros"
    PROJECT ||--o{ SOFTWARE_APP : "mantem"
    SOFTWARE_APP ||--o{ APP_RELEASE : "publica versoes"
    INSTRUMENT ||--o{ COMPONENT : "contem"
    INSTRUMENT ||--o{ SESSION_RUN : "executa"
    OBSERVATION_REQUEST ||--o{ SESSION_RUN : "origina"
    SESSION_RUN ||--o{ PRODUCT : "produz"
    PRODUCT ||--o{ PRODUCT_LINEAGE : "deriva de"
```

O ERD completo (cinco contextos) está no ADR-0014 e na análise preliminar
`docs/design/01_database-model-plan.md` do repositório
[BINGO-PB/uirapuru](https://github.com/BINGO-PB/uirapuru).

## Tarefas

:::{admonition} **Desenho do banco de dados**
:class: important dropdown

- [x] Consolidar análise preliminar e ERD alvo (ADR-0014, 2026-12-01).
- [x] Definir princípios de modelagem, nomenclatura e tipos.
- [ ] Definir a política de retenção e de acesso (perfis de leitura/escrita).
- [ ] Validar o modelo com os produtores de telemetria (`adsb`,
  `arduino-sensors-stream`) e de produtos (`callisto`, `rfstream`).
:::

:::{admonition} **Modelagem ORM**
:class: important dropdown

- [x] Implementar tabelas + adapters + CLI + migrações `0005`–`0007` em
  `src/uirapuru_catalog`.
- [ ] Repontar `bingo_sdhdf_catalog` para o schema canônico (hoje importa
  `bingo_sdhdf_files`).
- [ ] Retirar o esboço antigo `bingo_sdhdf_files` (nunca implantado).
- [ ] Definir política de reabertura de produto e índices de consulta.
:::

:::{admonition} **Implementação**
:class: important dropdown

- [ ] Aplicar migrações em PostgreSQL de produção/homologação.
- [ ] Configurar CI com PostgreSQL descartável.
- [ ] Implementar *connection pooling*.
- [ ] Integrar os registradores (`RunRegistrarPort`, `ProductRegistrarPort`,
  `DeviceRegistrarPort`).
- [ ] Documentar operação, backup e restauração do banco.
:::

## Referências

- [ADR-0014 — One catalog for the ecosystem](https://github.com/BINGO-PB/uirapuru) (repo `uirapuru`)
- Esboço original: `content/db.md` do repositório guarda-chuva
- [UirapuruTelescope](../02_software_projects/05_uirapuru_telescope.md) — ficha do projeto
- [Modelo de dados Uirapuru — plano ERD](https://github.com/BINGO-PB/uirapuru)

:::{admonition} **Situação em 2026-12-01**
:class: note

P2–P7 implementados em `src/uirapuru_catalog` (tabelas + adapters + CLI +
migrações `0005`–`0007` + testes). P1 (onde vive a GUI) ainda pendente de
decisão; o repo do engine tem arquivos deletados no working tree local e
`bingo_sdhdf_catalog` ainda importa `bingo_sdhdf_files`.
:::

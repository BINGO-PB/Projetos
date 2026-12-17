---
title: Softwares da equipe BINGO-PB
short_title: Softwares BINGO-PB
author: Equipe BINGO-PB
---

# Softwares da equipe BINGO-PB

Dez projetos de software que cobrem a cadeia completa de um radiotelescópio
de single dish: **simulação** do céu de rádio, **aquisição** de banda larga,
**espectrômetros** de baixo custo, **operação do telescópio**, **formato de
dados**, **instrumentação de calibração**, **monitoramento de RFI/ADS-B**,
**sensores de bancada**, **automação de testes RF (FieldFox)** e
**assistente de IA do backend SKARAB**.

Cada ficha em [Software Projects](index.md) traz descrição, funcionalidades,
planejamento, *tech stack*, grau de maturidade, licença, público-alvo,
contratos, riscos, **diagrama UML de alto nível** e **discussão de casos de
uso**. Os seis capítulos detalhados [01](01_radioskysimsuite.md) a
[06](06_radiohorn.md) aprofundam os principais projetos; a situação atual dos
repositórios está em [Repositórios](07_sincronizacao_repositorios.md) e a
revisão das fichas em [Revisão das Fichas](08_revisao_fichas.md).

| # | Projeto | Papel | Runtime | Estado declarado | Maturidade |
|---|---|---|---|---|---|
| 1 | [RadioSkySimSuite](01_radioskysimsuite.md) | Simulação/análise do céu (TOD + HEALPix) | Python 3.11–3.14 | `1 - Planning` (de fato muito além) | Alpha avançado, maior volume |
| 2 | [minicorneta_cz (rfstream)](02_minicorneta_cz.md) | Aquisição RF + HI 21 cm | Python ≥ 3.10 + C | `1.0.0` | Mais fechado; campo pendente |
| 3 | [BINGO_SDHDF](03_bingo_sdhdf.md) | Motor do formato SDHDF v4.0 | Python 3.11–3.13 | `0.1.0` – Pre-Alpha | Biblioteca sólida; rollout pendente |
| 4 | [pyCallistoSpectrometer](04_pycallistospectrometer.md) | Daemon e-Callisto + unidade de calibração | Python ≥ 3.10 + Arduino C++ | `1.0.0` – Production/Stable | Estável no escopo; firmware em RE |
| 5 | [UirapuruTelescope](05_uirapuru_telescope.md) | Operação do telescópio Uirapuru (SKARAB) | Python 2.7 + 3.11+ | `0.1.0` | Dois stacks, migração em curso |
| 6 | [RadioHorn](06_radiohorn.md) | Espectrômetro Minihorn + console científico | Python ≥ 3.11 | `0.3.0` – Alpha (branch ativa) | Interface sobre rfstream + SDHDF; legado preservado |
| 7 | [ADS-B Receiver](index.md#ads-b-receiver) | Recepção ADS-B/RTL-SDR e monitoramento de RFI | Python ≥ 3.10 | `0.1.0` | Serviço assíncrono com PostgreSQL e web UI |
| 8 | [ArduinoSensorsRemote](index.md#arduinosensorsremote) | Aquisição de sensores de bancada (LNA) | Python + Arduino C++ | `0.1.0` | Em operação de bancada |
| 9 | [BINGO_SKARAB_AI](index.md#bingo-skarab-ai) | Assistente de IA para o backend SKARAB | Python/Flask + Docker | em uso | Produção interna; CI de compilação |
| 10 | [pyFieldFox](index.md#pyfieldfox) | Automação de testes de receptor RF FieldFox/SCPI | Python ≥ 3.10 | `1.0.0` | Campanhas, simulador e relatórios; MIT |

## Visão de conjunto

```mermaid
flowchart LR
    SIM["RadioSkySimSuite<br/>simula o ceu e o TOD"]
    HORN["RadioHorn<br/>orquestra instrumentos e observacoes"]
    CAL["pyCallistoSpectrometer<br/>receptor e-Callisto + calibracao"]
    MINI["minicorneta_cz<br/>rfstream: RTL-SDR e HI 21 cm"]
    UIR["UirapuruTelescope<br/>SKARAB: controla e adquire"]
    SDHDF["BINGO_SDHDF<br/>formato de dados"]
    SIM -.->|"previsao e analise"| UIR
    HORN -.->|"controle de observacao"| CAL
    HORN -.->|"controle de observacao"| MINI
    CAL -->|"produtos"| SDHDF
    MINI -->|"produtos"| SDHDF
    UIR -->|"produtos SDHDF"| SDHDF
    SIM -.->|"mapas e TOD de referencia"| SDHDF
```

## Como usar

- Os arquivos são **MyST Markdown** (frontmatter `title`) e vivem no site
  `BINGO-PB/Projetos`, em
  `content/02_projetos_ongoing/03_software_factory/02_software_projects/`
  — os blocos ```mermaid``` são renderizados nativamente.
- Os números de LOC, testes e datas vêm da inspeção do código e dos planos de
  cada repositório, com revisão de estado em dezembro/2026, não de
  estimativas.

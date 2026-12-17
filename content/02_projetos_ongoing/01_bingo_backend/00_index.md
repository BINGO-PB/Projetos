---
title: Bingo Backend
short_title: Bingo Backend
---

# Bingo Backend

O backend digital do BINGO é a placa **SKARAB** (CASPER, Virtex-7 XC7VX690T com
mezanino ADC4x3G), que digitaliza a banda de 375 MHz e emite o espectrômetro
como *stream* SPEAD por 40GbE. Esta frente reúne o firmware/FPGA, o caminho de
dados, as especificações do cluster do sítio e o levantamento de literatura.

:::{admonition} **Visão rápida**
:class: note

- **Hardware:** SKARAB + ADC4x3G (3 GSps), DDC em ~1120 MHz, 40GbE.
- **Transporte:** SPEAD v4 em UDP/40GbE (em validação ponta a ponta).
- **Software relacionado:** ferramenta de campo e aplicações de aquisição em
  [Uirapuru](../02_uirapuru/00_index.md) e o formato de dados em
  [Software Projects](../03_software_factory/02_software_projects/index.md).
- **Repositórios BINGO-PB relacionados:**
  [skarab_docs](https://github.com/BINGO-PB/skarab_docs) (público),
  [skarab_stacks](https://github.com/BINGO-PB/skarab_stacks) (público),
  [uirapuru](https://github.com/BINGO-PB/uirapuru) (privado) e
  [BINGO_SKARAB_AI](https://github.com/BINGO-PB/BINGO_SKARAB_AI) (privado).
:::

## Documentos

| Documento | Conteúdo |
|---|---|
| [SKARAB — descrição do projeto](01_intro.md) | problema, histórico, equipe e hardware |
| [Roadmap de pipeline](00_pipelineserver.md) | níveis 0–3, do setup ao processamento |
| [Comparação de backends digitais](02_directions.md) | FAST, GBT, Parkes, SRT, MeerKAT, etc. |
| [BINGO Backend Cluster — Design D-lite](01_specifications/BINGO_Backend_Cluster_Design_D-lite.md) | arquitetura e BOM do datacenter do sítio |
| [System overview](01_specifications/03_system_overview.md) | visão de sistema do cluster |
| [Especificação](01_specifications/02_specification.md) | especificação do backend |
| [Especificações 02](01_specifications/04_specifications_02.md) | complemento de especificações |
| [Literatura consolidada](01_specifications/01_literature/00_table.md) | tabela de pipelines e backends |
| [Minutas de reunião](00_meeting_minutes/00.md) | registro de decisões |

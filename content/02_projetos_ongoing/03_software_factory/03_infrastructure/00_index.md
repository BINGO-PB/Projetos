---
title: Infrastructure
short_title: Infrastructure
---

# Infrastructure

A frente de **Infrastructure** da [Software Factory](../00_index.md) reúne o que
é infraestrutura comum ao ecossistema BINGO-PB: servidores, redes, bancos de
dados, automação da operação e observabilidade. O objetivo é que os projetos de
software tenham um ambiente estável, reproduzível e monitorável.

:::{admonition} **Índice**
:class: important

1. [DevOps](01_devops/00_index.md) — máquinas `bingo-01`/`bingo-02`, NFS e
   montagens, autenticação, backups, Nginx modular e Prometheus.
2. [Banco de dados](02_database.md) — modelo de dados do catálogo/operação do
   Uirapuru, modelagem ORM e implementação.
3. [Controle e automação](03_control_automation.md) — orquestração e
   *fail-safe* das operações do Uirapuru e exposição de métricas de hardware.
:::

| Frente | Escopo | Estado |
|---|---|---|
| [DevOps](01_devops/00_index.md) | reestruturar `bingo-01`/`bingo-02`, rede local, autenticação, backups, entrada HTTP, telemetria | levantamento e plano de tarefas |
| [Banco de dados](02_database.md) | catálogo único de controle/operação do Uirapuru, ORM e migrações | schema e migrações em implementação |
| [Controle e automação](03_control_automation.md) | automação de operações com recuperação de falhas e métricas de dispositivos | especificação e protótipos |

:::{admonition} **Princípios**
:class: note

- **Infraestrutura como código** e configuração versionada.
- **Menor privilégio** e autenticação centralizada.
- **Reprodutibilidade** (containers e ambientes declarados).
- **Observabilidade** (logs, métricas, alertas) em todos os dispositivos.
- **Recuperação automática** de falhas previsíveis.
:::

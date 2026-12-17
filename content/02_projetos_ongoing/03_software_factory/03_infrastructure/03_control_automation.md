---
title: Controle e Automação
short_title: Controle e Automação
---

# Controle e Automação

Frente responsável por automatizar a operação do radiotelescópio Uirapuru com
segurança (*fail-safe* e recuperação de falhas) e por expor métricas de saúde
dos dispositivos que compõem a estação.

:::{admonition} **Objetivo**
:class: important

Permitir que uma observação do Uirapuru seja iniciada, monitorada e encerrada
de forma automatizada, com **recuperação de falhas** (*crash recovery*) e
**observabilidade** de Arduino, Raspberry Pi, desktops e SKARABs.
:::

## Tarefas

:::{admonition} **Automação das operações do Uirapuru com failsafe**
:class: important dropdown

- [ ] Orquestrar início, parada e reinício das etapas (controle → aquisição →
  gravação → produto SDHDF) via `uirapuru_orchestrator`.
- [ ] Implementar *fail-safe*: estado desejado, supervisão (systemd/supervisor),
  *health checks* e reinício automático em falha.
- [ ] Implementar *crash recovery*: detectar interrupção, retomar ou encerrar
  a sessão de forma consistente e registrar a proveniência do produto.
- [ ] Definir política de alertas (e-mail/chat/painel) e registro de eventos.
- [ ] Validar cenários de falha (queda de rede, perda de stream UDP, falha de
  disco, travamento de processo).
:::

:::{admonition} **Métricas de funcionamento dos dispositivos**
:class: important dropdown

- [ ] **Arduino:** expor leituras de sensores (temperatura, tensão, corrente)
  — ver projeto [ArduinoSensorsRemote](../02_software_projects/index.md).
- [ ] **Raspberry Pi:** CPU, memória, temperatura, disco, estado do serviço e
  do dongle RTL-SDR (watchdog do `adsb`).
- [ ] **Desktops/servidores:** carga, memória, disco, rede, estado dos serviços
  (Prometheus node exporter).
- [ ] **SKARABs:** versões/registradores, estado dos ADCs (`acc_cnt`),
  taxa/pacotes do stream SPEAD e erros de recepção.
- [ ] Definir formato de métricas, nomes e *endpoints*; integrar ao Prometheus
  da frente de [DevOps](../01_devops/00_index.md).
:::

## Arquitetura proposta

```mermaid
flowchart LR
    subgraph DISP["Dispositivos"]
        ARD["Arduino / sensores"]
        RPI["Raspberry Pi + RTL-SDR"]
        SKB["SKARAB ADC4x3G"]
        PC["Desktops / servidores"]
    end
    ARD -->|"JSON serial"| ARDM["arduino-sensors-stream<br/>exporter"]
    RPI -->|"watchdog + telemetria"| ADSB["adsb receiver"]
    SKB -->|"SPEAD 40GbE"| UIR["uirapuru_control / acquire"]
    PC -->|"node exporter"| PROM["Prometheus"]
    ARDM --> PROM
    ADSB --> PROM
    UIR --> PROM
    PROM --> DASH["Dashboards + alertas"]
    UIR --> ORCH["Orquestrador + fail-safe"]
    ORCH --> |"start / stop / restart"| UIR
```

## Interfaces e dependências

- **Operação do telescópio:** `uirapuru_control`, `uirapuru_acquire`,
  `uirapuru_record`, `uirapuru_orchestrator` (ver
  [UirapuruTelescope](../02_software_projects/05_uirapuru_telescope.md)).
- **Métricas/observabilidade:** Prometheus e exporters; integração com a frente
  de [DevOps](../01_devops/00_index.md).
- **Catálogo/proveniência:** registros de execução e produto no banco de dados
  canônico (ver [Banco de dados](../02_database.md)).
- **Instrumentos de campo:** `skarab_read_versions`, `udp_flow_monitor.py` e
  relatório `data/sessao_<UTC>.json` da ferramenta de campo do Uirapuru.

---
title: RadioHorn
author: Equipe BINGO-PB
---

# RadioHorn (Minihorn)

> Repositório: [`BINGO-PB/RadioHorn`](https://github.com/BINGO-PB/RadioHorn)
> (público), branch padrão `main`, versão `0.3.0`, tag `v0.3.0`.

## Visão geral

O **Minihorn** é o espectrômetro de radioastronomia com **console científico
em Panel/HoloViews** que reutiliza dois projetos da organização: o
[`rfstream`](02_minicorneta_cz.md) para aquisição e DSP (protocolo CU8 sobre
UDP, fontes `fake://`, `uhd://`/USRP e host com `rfstreamd`) e o
[`BINGO_SDHDF`](03_bingo_sdhdf.md) para gravação incremental de observações
em SDHDF v4.0 (`beam_0/band_0/astronomy_data`, metadados, `history` e
`software_versions`). Não existe mais um mock próprio nem um segundo formato
HDF5: a interface exibe e grava dados do mesmo pipeline.

A árvore `src/radioastro` mantém organização DDD/ports-and-adapters
(domínio `instrument`, `observation`, `data_product`, `simulation`,
*value objects*; aplicação; adaptadores de infraestrutura; interfaces do
*viewer*). O legado `src/legacy/radiotelescope` (orquestrador distribuído
com múltiplos hosts/*devices*, pipelines GNU Radio, HDF5/MPI e PostgreSQL)
é preservado como referência histórica/functional.

## Funcionalidades

- **Console científico Panel** — abas de Planejamento, Controle SDR, Tempo
  Real (hoje desabilitada), Mapa Celeste, Observações e Console de
  diagnóstico/logs; layout responsivo com design system próprio.
- **Aquisição via `rfstream`** — `RFStreamController` sobre
  `rfstream.ObservationService`/`RFClient`; alvos `fake://`,
  `uhd://<endereço>` (USRP) e host remoto com `rfstreamd`; plano de controle
  configure/start/stop/status; recuperação após overflow; snapshots
  `xarray`.
- **Registro SDHDF** — `SdhdfRecorder` grava a observação em `.hdf`
  (SDHDF v4.0) e finaliza com `UTC_END`/`OBSERVATION_STATUS`; o arquivo só é
  criado quando a observação começa.
- **Planejamento e céu** — apontamento Alt/Az e FWHM, gráfico polar, mapa
  celestial com Skyfield/geoviews (Mollweide) e efeméride local `de421.bsp`.
- **Descoberta de hardware** — `rfstream.discovery` varre sub-redes, UHD e
  hosts SSH para localizar RTL-SDR/`rfstreamd`/USRP; o console apenas exibe
  os rótulos.
- **Visualização e análise** — waterfall, curvas de luz, fatias de
  espectro, baseline ARPLS, detecção de RFI por MAD, histogramas e
  simulação de espectro/feixe HI; adaptadores para cubos HI de laboratório
  (FITS/HEALPix) e calibração (metadados SKY/COLD/WARM/HOT).
- **Operação sem hardware** — fonte `fake://` e testes offline; comandos
  `radioastro-viewer`, `radioastro-stop` (com `--status`) e
  `radioastro-lab`.

## Planejado / pendente

- Calibração física efetiva (`SKY/COLD/WARM/HOT` deixa de ser só metadado),
  validação com dados reais de campo e catálogo de produtos.
- Revisar o caminho GNU Radio/UHD nativo (a aquisição oficial é a do
  `rfstream`) e ampliar testes de integração UI → `rfstream` → SDHDF.

## Tech stack

| Camada | Tecnologias |
|---|---|
| Linguagem / build | Python ≥ 3.11; setuptools; MIT; `uv` workspace com `rfstream` e `bingo_sdhdf` irmãos |
| Aquisição / DSP | `rfstream` (CU8/UDP, `fake://`, `uhd://`, `rfstreamd` remoto), GNU Radio 3.10/USRP/UHD opcionais, `gr_uirapuru` legado |
| Formato de dados | `bingo-sdhdf` (SDHDF v4.0, variante BINGO), `h5py` |
| Domínio / dados | Pydantic v2, Astropy, xarray (+ Dask), NumPy, SciPy, Skyfield, astropy-healpix |
| Visualização | Panel, HoloViews, geoviews, Datashader, Bokeh, Matplotlib, design system próprio |
| Mensageria / banco | ZeroMQ (legado), SQLModel/PostgreSQL (legado e histórico), arquivos HDF5 |
| Qualidade | pytest (+cov, xdist), ruff, black, flake8, isort, mypy, pre-commit; workflow `ci-cd.yml`; Sphinx/MyST |

## Maturidade

A versão atual está em **`0.3.0` — Alpha**, com ~12,3 mil linhas Python em
`src/radioastro` (53 arquivos), 17 arquivos / ~170 funções de teste e
console funcional sobre a aquisição `rfstream` e o formato SDHDF. O legado
`src/legacy/radiotelescope` permanece no repositório como referência.

## Arquitetura

```mermaid
flowchart TB
    subgraph UI["Interfaces - console Panel"]
        PLAN["Aba Planejamento"]
        SDS["Aba Controle SDR"]
        SKY["Aba Mapa Celeste"]
        OBS["Aba Observações"]
        LOGS["Aba Console / logs"]
    end
    subgraph APP["Aplicação"]
        HUB["LiveDataHub"]
        CTRL["RFStreamController"]
        CAL["Calibração / simulacao HI"]
    end
    subgraph ADAPTERS["Infraestrutura / adaptadores"]
        RFS["RFStreamAdapter<br/>rfstream"]
        SDH["SdhdfRecorder / SdhdfProvider<br/>bingo_sdhdf"]
        SKF["SkyfieldProvider"]
        LAB["LabHICube / LabHealpixCube"]
        GR["GNURadioAdapter (opcional)"]
    end
    subgraph DOM["Domínio"]
        VO["Observatory, TimeRange,<br/>FrequencyRange, AngularRange"]
        MOD["Instrument, Observation,<br/>DataProduct, Simulation"]
    end
    subgraph LEGACY["src/legacy/radiotelescope"]
        LORQ["Orquestrador distribuído,<br/>handlers GNU Radio/HDF5/MPI"]
    end
    PLAN --> VO
    SDS --> CTRL
    CTRL --> RFS
    CTRL --> SDH
    CTRL --> HUB
    HUB --> SKY
    SKY --> SKF
    OBS --> SDH
    CAL --> LAB
    CAL --> GR
    RFS --> MOD
    SDH --> MOD
    GR -.->|"referência histórica"| LORQ
```

## Licença e repositório

Licença **MIT**. Repositório público
[`BINGO-PB/RadioHorn`](https://github.com/BINGO-PB/RadioHorn) (branch padrão
`main`), com `CITATION.cff` e CI. Ficha completa em
[Software Projects](index.md#radiohorn).

## UML de alto nível

```mermaid
classDiagram
    class ViewerApp {
        +run()
        +stop()
    }
    class PlanningTab
    class ControlPanel
    class ConsoleTab
    class Dashboard
    class SkyMapViewer
    class HistoryPanel
    class LiveDataHub {
        +publish(snapshot)
        +latest()
    }
    class RFStreamConfig {
        +str target
        +float publish_hz
        +int history_rows
    }
    class RFStreamController {
        +connect()
        +configure(settings)
        +start(recorder)
        +stop()
        +poll() SpectrumSnapshot
    }
    class SdhdfRecorder {
        +start()
        +append(dataset)
        +finalize()
    }
    class SdhdfProvider
    class SkyfieldProvider {
        +calculate_track(time_range, observer)
    }
    class LabHICube
    class LabHealpixCube
    class RFStreamAdapter
    class SdhdfAdapter
    class CalibrationApp
    class HISimulation {
        +FeixeGaussiano beam
        +EspectroSimulado spectrum
    }
    class Observatory
    class TimeRange
    class FrequencyRange
    class AngularRange
    class WaterfallProcessor
    ViewerApp --> PlanningTab
    ViewerApp --> ControlPanel
    ViewerApp --> ConsoleTab
    ViewerApp --> Dashboard
    ViewerApp --> SkyMapViewer
    ViewerApp --> HistoryPanel
    ViewerApp --> LiveDataHub
    ControlPanel --> RFStreamController
    ControlPanel --> RFStreamConfig
    RFStreamController --> RFStreamAdapter
    RFStreamController --> SdhdfRecorder
    RFStreamController --> LiveDataHub
    SdhdfRecorder --> SdhdfAdapter
    SdhdfRecorder --> SdhdfProvider
    SdhdfAdapter --> Observatory
    SkyMapViewer --> SkyfieldProvider
    PlanningTab --> TimeRange
    PlanningTab --> FrequencyRange
    PlanningTab --> AngularRange
    HISimulation --> WaterfallProcessor
    LabHICube --> CalibrationApp
    LabHealpixCube --> CalibrationApp
```

## Casos de uso

| Ator | Caso de uso principal | Saída |
|---|---|---|
| Operador / cientista | Planejar observação | alvo, apontamento, faixa tempo/frequência e visibilidade |
| Operador | Descobrir/selecionar fonte RF | fontes locais/UHD/RTL-SDR diagnosticadas |
| Operador | Configurar e controlar aquisição | status de centro, taxa, ganho, amostras e perda |
| Operador / cientista | Acompanhar espectro/waterfall em tempo real | snapshots e gráficos no console |
| Operador | Gravar observação em SDHDF | `.hdf` criado/finalizado com metadados e status |
| Cientista | Inspecionar observações anteriores | produtos SDHDF recuperados pelo histórico |
| Cientista | Simular espectro/feixe HI e analisar cubos de laboratório | espectro/feixe e cubos FITS/HEALPix consultados |
| Operador / suporte | Diagnosticar logs e falhas | console com mensagens e recuperação de overflow |
| Desenvolvedor / educador | Operar sem hardware | pipeline `fake://` → SDHDF validado |

*Fluxo:* abrir o console, descobrir/escolher a fonte, configurar no painel
Controle SDR, iniciar (cria o HDF), gravar/visualizar snapshots e parar
finalizando o SDHDF e o histórico. *Exceções:* sem hardware usar `fake://`;
overflow dispara recuperação; efemérides ausentes exigem `de421.bsp` local;
erros de configuração/SDHDF aparecem no Console. *Sucesso:* sessão visível
e arquivo SDHDF consistente, reabrível na aba Observações.

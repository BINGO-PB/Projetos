---
title: Software Projects
short_title: Software Projects
---

# Software Projects

Portfólio de projetos de software da Software Factory (BINGO-PB). Cada ficha
segue a mesma estrutura mínima, para facilitar comparação, onboarding de
estudantes e planejamento.

:::{admonition} **Campos de cada ficha**
:class: note

- **Nome do Projeto**
- **Objetivo**
- **Métricas de qualidade de software**
- **Arquitetura**
- **Tech Stack**
- **Hardware com interface com o projeto**
- **Principais características**
- **Features planejadas**
- **Entrypoints**
- **Dívida técnica**
- **Repositório**
- **Competências necessárias (Curso de Ciência da Computação)**
- **Licença**
- **Público-alvo e usuários**
- **Interfaces e contratos**
- **Riscos e restrições**
- **Diagrama UML (alto nível)**
- **Casos de uso**
:::

:::{admonition} **Política de repositórios BINGO-PB**
:class: important

- Todo projeto do portfólio deve referenciar um repositório em
  `https://github.com/BINGO-PB/<nome>`.
- Os **10 projetos do portfólio** possuem repositório **público** na
  organização `BINGO-PB`, com licença, `CITATION.cff`, badges e workflow de
  CI/CD.
- A organização `BINGO-PB` mantém 34 repositórios no total (23 públicos, 11
  privados e 1 arquivado), incluindo submódulos e projetos relacionados.
- A tabela atualizada de repositórios está em
  [Repositórios](07_sincronizacao_repositorios.md); a revisão das fichas
  está em [Revisão das Fichas](08_revisao_fichas.md).
:::

### Competências de referência (curso de Ciência da Computação)

As competências listadas nas fichas seguem as áreas formativas usuais de um
curso de Ciência da Computação:

| Competência | O que se espera do estudante |
|---|---|
| Programação e Estruturas de Dados | escrever código correto, idiomático e eficiente em Python/C/Arduino |
| Algoritmos e Complexidade | analisar custo, escolher estruturas e desenhar algoritmos |
| Arquitetura de Computadores e Sistemas Embarcados | entender FPGA, ADC, microcontroladores, memória e barramentos |
| Sistemas Operacionais | processos, serviços, systemd, drivers, filesystems, containers |
| Redes de Computadores | protocolos, sockets, UDP/TCP, roteamento e segurança de rede |
| Bancos de Dados | modelagem relacional, ORM, migrações, consultas e transações |
| Engenharia de Software | requisitos, arquitetura, testes, revisão, versionamento e documentação |
| Sistemas Distribuídos e Concorrência | mensageria, orquestração, tolerância a falhas, MPI |
| Computação Científica e HPC | processamento de sinais, arrays, Dask/MPI, formatos científicos |
| Inteligência Artificial | LLM, análise estática/AST, extração de conhecimento |
| Interação Humano-Computador e Visualização | painéis, gráficos interativos e usabilidade |
| Segurança da Informação | autenticação/OAuth, segredos, menor privilégio, backups |

## Índice rápido

| # | Projeto | Repositório | Visibilidade | Estado |
|---|---|---|---|---|
| 1 | [CallistoSpectrometer](#callistospectrometer) | `BINGO-PB/CallistoSpectrometer` | público | 1.0.0 |
| 2 | [rfstream (MiniCorneta)](#rfstream-minicorneta) | `BINGO-PB/rfstream` | público | 1.0.0 |
| 3 | [BINGO_SDHDF](#bingo-sdhdf) | `BINGO-PB/BINGO_SDHDF` | público | 0.1.0 (pre-alpha) |
| 4 | [UirapuruTelescope](#uirapurutelescope) | `BINGO-PB/uirapuru` | público | 0.1.0 |
| 5 | [RadioSkySimSuite](#radioskysimsuite) | `BINGO-PB/RadioSkySimSuite` (+ 9 submódulos) | público | alpha avançado |
| 6 | [RadioHorn](#radiohorn) | `BINGO-PB/RadioHorn` | público | 0.3.0 (alpha) |
| 7 | [ADS-B Receiver](#ads-b-receiver) | `BINGO-PB/adsb-receiver` | público | 0.1.0 |
| 8 | [ArduinoSensorsRemote](#arduinosensorsremote) | `BINGO-PB/ArduinoSensorsRemote` | público | 0.1.0 (em operação) |
| 9 | [BINGO_SKARAB_AI](#bingo-skarab-ai) | `BINGO-PB/BINGO_SKARAB_AI` | público | em uso |
| 10 | [pyFieldFox](#pyfieldfox) | `BINGO-PB/pyFieldFox` | público | 1.0.0 |

Detalhes aprofundados dos seis principais projetos estão nos capítulos
[01_radioskysimsuite](01_radioskysimsuite.md) a
[06_radiohorn](06_radiohorn.md) e na
[visão de conjunto](00_overview.md). As
[notas de qualidade da equipe (2026)](09_team_quality_notes.md) registram os
padrões de código adotados.

As fichas incluem licença, público-alvo, contratos, riscos, diagrama UML de
alto nível e discussão de casos de uso. A situação atual dos repositórios
está em [Repositórios](07_sincronizacao_repositorios.md).

---

(callistospectrometer)=
## CallistoSpectrometer

:::{admonition} **CallistoSpectrometer** — daemon e-Callisto + Calibration Unit
:class: attention dropdown
:icon: true

**Nome do Projeto:** `CallistoSpectrometer` (daemon `callisto` / callisto_reborn).

**Objetivo:** substituir o daemon C original dos receptores **e-Callisto** por
um daemon Python assíncrono compatível com o protocolo serial e os arquivos de
configuração legados, gravando produtos em FITS/HDF5 e publicando espectros em
streaming; inclui a **Calibration Unit** em Arduino.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão / status | `1.0.0` — Production/Stable (classificador do pacote) |
| Testes | 30 arquivos de teste / ~207 funções `test_*` (verificação 2026-12-16) |
| Histórico | 57 commits |
| Qualidade estática | `ruff`, `mypy`, `pytest`, pre-commit |
| CI/CD | GitHub Actions (badge no README) |
| Documentação | README, `docs/configurations.md`, templates de cabeçalho JSON, `TODO.md` |

**Arquitetura:** arquitetura **hexagonal** (`domain` / `application` /
`ports` / `adapters`), com runtime `asyncio` para o protocolo serial do
receptor (9600 8N1) e porta TCP de controle. Os produtos saem por *writers*
plugáveis (FITS e HDF5 com cabeçalhos gerados de templates JSON) e, de forma
opcional, por **ZeroMQ PUB**. A Calibration Unit é controlada por comandos
seriais próprios (`callisto-calibration`), com matriz de relés e Peltier.

**Tech Stack:** Python ≥ 3.10; `pyserial` + `pyserial-asyncio`; Pydantic v2 /
`pydantic-settings`; `pyzmq` (extra); `astropy`; `h5py`; NumPy; `pytest`.

**Hardware com interface com o projeto:** receptor e-Callisto (faixa 45–870 MHz,
FI2 10,7 MHz, LO 27 MHz); Calibration Unit em Arduino (relés RY1–RY4, Peltier);
porta serial e porta TCP de controle.

**Principais características:** daemon `callisto --config`; modos de medição
(idle, calibração 2, gravação contínua 3, OV 8); escritores FITS e HDF5;
stream ZeroMQ PUB; scheduler compatível com `scheduler.cfg`; diagnósticos
`--verify-config` / `--verify-hw`; CLIs de calibração e frequências.

**Features planejadas:** API HTTP/REST (`src/callisto/api/` reservado);
notebooks científicos; consolidação do firmware corrigido da Calibration Unit;
integração da comutação da CalU ao caminho de observação.

**Entrypoints:** `callisto` (`callisto.cli:main`),
`callisto-calibration` (`callisto.calibration_cli:main`),
`callisto-frequencies` (`callisto.frequency_cli:main`), `python -m callisto`.

**Dívida técnica:** suíte de testes pequena para o rótulo
*Production/Stable*; firmware original da Calibration Unit corrompido (versão
corrigida obtida por engenharia reversa); `TODO.md` com pendências; diretório
de API HTTP ainda vazio; notebooks previstos não preenchidos.

**Repositório:** [BINGO-PB/CallistoSpectrometer](https://github.com/BINGO-PB/CallistoSpectrometer)
(**público**) · branch padrão `master`.

**Competências necessárias (Ciência da Computação):** Programação e Estruturas
de Dados; Sistemas Operacionais; Sistemas Embarcados / Arquitetura de
Computadores; Redes de Computadores; Engenharia de Software (arquitetura
hexagonal, testes); Computação Científica / Processamento de Sinais;
Bancos de Dados (formatos FITS/HDF5).

**Licença:** GPL-3.0-only (`pyproject.toml` e `LICENSE`).

**Público-alvo e usuários:** operadores do receptor e-Callisto e da bancada
de calibração, cientistas de radioastronomia solar, equipe de instrumentação
e pipelines a jusante (BINGO/KUNLUN).

**Interfaces e contratos:** arquivos `callisto.cfg`, `scheduler.cfg` e
`frqXXXXX.cfg`; protocolo serial 9600 8N1 do receptor; porta TCP textual de
controle (`start`, `stop`, `overview`, `overview-continuous`, `quit`);
produtos FITS e HDF5 com cabeçalhos gerados de templates JSON; publicação
opcional ZeroMQ PUB; CLIs `callisto`, `callisto-calibration`,
`callisto-frequencies`.

**Riscos e restrições:** depende de hardware serial real para entrar em
RUNNING; firmware original da Calibration Unit estava corrompido e há versão
recuperada por engenharia reversa; suíte pequena para o rótulo
*Production/Stable*; API HTTP ainda vazia; sem publicação das observações
locais no repositório.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class Config {
        +str serialport
        +int filetime
        +int net_port
        +str output_format
        +str zmq_pub_endpoint
    }
    class Buffer {
        +bytes data
        +int size
        +int timestamp
    }
    class OVSItem {
        +float freq
        +int value
    }
    class Firmware {
        +str versionstr
        +bool data10bit
        +bool eeprom_info
    }
    class ScheduleEntry {
        +int t
        +int action
        +int focuscode
    }
    class SerialBackendPort {
        <<interface>>
        +start(port, baudrate)
        +stop()
        +read_char(timeout)
        +write(payload)
    }
    class DataWriterPort {
        <<interface>>
        +write(buffer, timestamp)
        +save_overview(items, timestamp)
    }
    class AsyncSerialBackend
    class DataWriterEngine {
        +str output_format
        +write_data_buffer(buf, ts)
        +save_overview_hdf5(points, ts)
    }
    class ZmqPublisher
    class CalibrationController
    class PythonDaemon {
        +run()
    }
    class ControlProtocol {
        +start()
        +stop()
        +overview()
        +overview_continuous()
    }
    PythonDaemon --> Config
    PythonDaemon --> Firmware
    PythonDaemon --> ScheduleEntry
    PythonDaemon --> SerialBackendPort
    PythonDaemon --> DataWriterPort
    PythonDaemon --> ControlProtocol
    AsyncSerialBackend ..|> SerialBackendPort
    DataWriterEngine ..|> DataWriterPort
    DataWriterEngine --> Buffer
    DataWriterEngine --> OVSItem
    DataWriterEngine --> ZmqPublisher
    CalibrationController --> SerialBackendPort
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Operador / cientista | UC-01 Iniciar o daemon (`callisto --config`) | configuração e handshake serial validados; receptor em execução ou recusa registrada no log |
| Operador / agendador | UC-02 Executar o agendamento (`scheduler.cfg`) | modos idle, calibração (2), gravação contínua (3) e overview (8) aplicados no horário previsto |
| Operador / cientista | UC-03 Adquirir e gravar espectro | arquivo FITS ou HDF5 com cabeçalho e metadados consistentes |
| Operador | UC-04 Gerar overview espectral pontual/contínuo | pontos `OVSItem` gravados/inspecionados |
| Pipeline BINGO/KUNLUN | UC-05 Consumir stream em tempo real via ZeroMQ PUB | frames publicados no endpoint configurado |
| Operador de bancada | UC-06 Controlar a Calibration Unit | comutação Sky/Cold/Warm/Hot e controle de relés/Peltier via `callisto-calibration` |
| Operador / suporte | UC-07 Diagnosticar configuração e hardware (`--verify-config`, `--verify-hw`) | relatório de consistência antes da operação |
| Operador remoto | UC-08 Controlar aquisição pela porta TCP | início, parada e overview sob demanda |

*Fluxo principal:* carregar configuração e agenda, validar o handshake serial,
programar o receptor e, a cada varredura, decodificar o buffer e entregá-lo
aos escritores e ao publicador ZMQ. *Exceções:* falta de resposta do
receptor impede o estado RUNNING e registra o motivo em `callisto.log`;
falhas de configuração são detectadas por `--verify-config`; a Calibration
Unit precisa do firmware corrigido para operação automatizada. *Critério de
sucesso:* arquivo FITS/HDF5 válido e/ou frames ZMQ recebidos dentro do modo
programado.
:::

---

(rfstream-minicorneta)=
## rfstream (MiniCorneta)

:::{admonition} **rfstream** — aquisição RF, gravação reproduzível e HI 21 cm
:class: attention dropdown
:icon: true

**Nome do Projeto:** `rfstream` (stack da bancada **MiniCorneta** / `minicorneta_cz`).

**Objetivo:** oferecer uma stack mínima e completa de aquisição, transporte e
análise de RF de baixo custo: Raspberry Pi + RTL-SDR em 2,4 MS/s, daemon em C
enviando CU8 por UDP, cliente Python e análise de HI 21 cm.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão | `1.0.0` (roadmap fases 0–10 concluídas) |
| Tamanho | ~14 mil linhas Python + daemon em C |
| Testes | 29 arquivos de teste / ~407 funções `test_*` (verificação 2026-12-16) |
| Validação de hardware | 60 s a 2,4 MS/s, 288 MB de UDP, **0 pacotes perdidos** |
| Qualidade estática | `pytest`, `ruff` (pinado `>=0.16.9,<0.17`), `mypy` |
| CI/CD | GitHub Actions |
| Documentação | `docs/` (ARCHITECTURE, DATA_MODEL, DESIGN, HARDWARE, PROTOCOL, ROADMAP) + MyST |

**Arquitetura:** o daemon `rfstreamd` (C + `librtlsdr`) lê CU8 nativo do
RTL-SDR e envia datagramas UDP com protocolo **RFStream v1** (cabeçalho de 40
bytes; `sequence`, `sample_index`, frequência, taxa, formato). O cliente Python
`RFClient`/`RFStream` abstrai fontes UDP, arquivo e *fake* (ruído branco +
gaussiana) e delega a processadores plugáveis: gravação crua + *sidecar* JSON,
espectrômetro em `xarray`, ou fluxo GNU Radio headless (PFB) gerando HDF5 com
UTC absoluto. Sobre esses produtos rodam *baselines* e análise de banda/HI
(LSRK).

**Tech Stack:** Python ≥ 3.10; NumPy; C + `librtlsdr`; systemd; protocolo
RFStream v1 sobre UDP e controle JSON em TCP; GNU Radio 3.10; `xarray`,
`h5py`; Astropy; `arpls`; HoloViews/Panel (extras); `pytest`, `ruff`, `mypy`.

**Hardware com interface com o projeto:** Raspberry Pi 3B+, dongle RTL-SDR
(2,4 MS/s), fonte/antena de bancada; previsto USRP (`GNURadioProcessor`).

**Principais características:** `RFClient` com máquina de estados; gravação
reproduzível com catálogo atômico (`ObservationCatalog` / `catalog.json`);
medições nomeadas e calibração hot/cold; espectrômetro e fluxo GNU Radio;
`remove_peaks`, `bandpass_response`, `bandpass_window`; suporte a operação sem
hardware (`rfstream-fakeserver`).

**Features planejadas:** campanha de validação de campo; *waterfall* ao vivo em
Panel; espectrogramas *chunked* com Dask; calibração de ganho absoluto;
produtos de polarização/canal duplo; timestamps GPS/PPS.

**Entrypoints:** `rfstreamd` (daemon C), `rfstream-fakeserver`
(`rfstream.fakeserver:main`), fluxo `python/gnuflow/minicorneta.py`, exemplos
`examples/remote_fake_xarray.py`, targets `make` de deploy/flow-check.

**Dívida técnica:** campanha de hardware em campo não encerrada;
*waterfall* e espectrogramas longos adiados para pós-v1.0; calibração
absoluta e polarização pendentes.

**Repositório:** [BINGO-PB/rfstream](https://github.com/BINGO-PB/rfstream)
(**público**) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Redes de Computadores
(protocolo binário/UDP); Sistemas Operacionais (systemd, daemon); Sistemas
Embarcados (Raspberry Pi, RTL-SDR); Processamento Digital de Sinais /
Computação Científica; Programação e Estruturas de Dados (C e Python);
Engenharia de Software (testes, empacotamento).

**Licença:** MIT (`LICENSE` e `pyproject.toml`).

**Público-alvo e usuários:** operadores da bancada/estação MiniCorneta,
pesquisadores de HI 21 cm, desenvolvedores de aplicações que usam a
acumulação RF (ex.: Minihorn/RadioHorn) e estudantes de processamento de
sinais/redes.

**Interfaces e contratos:** protocolo RFStream v1 sobre UDP (cabeçalho de 40
bytes + CU8/CI16); plano de controle JSON em TCP; contrato Python
`RFStream`/`StreamBlock`; gravação crua `.cu8` + *sidecar* JSON; catálogo
`catalog.json`; produtos espectrais `xarray`/HDF5; fluxo GNU Radio
headless; CLI `rfstream-fakeserver` e targets `make`.

**Riscos e restrições:** campanha de campo ainda não encerrada; dependência
de GNU Radio/UHD no caminho de processamento; perda de pacotes UDP precisa
ser monitorada (campo `lost_packets`); sem hardware, usar fonte *fake*.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class StreamBlock {
        +ndarray samples
        +int sample_index
        +float sample_rate
        +float center_frequency
        +int lost_packets
    }
    class RFStream {
        <<abstract>>
        +start()
        +stop()
        +read(nsamples) StreamBlock
        +iter_blocks(block_samples)
    }
    class Processor {
        <<protocol>>
        +process(block, metadata)
    }
    class RFClient {
        +connect()
        +configure(settings)
        +observe(duration, processor)
    }
    class ObservationService {
        +configure()
        +start()
        +stop()
        +status()
    }
    class Observation {
        +metadata ObservationMetadata
        +read(n)
        +iter_blocks(n)
    }
    class ObservationCatalog {
        +register(name, observation)
        +spectrum(name)
    }
    class Recorder {
        +write(block)
        +close()
    }
    class Spectrometer {
        +process(block)
    }
    class GNURadioProcessor
    class HDF5SpectrumWriter
    class DiscoveryService {
        +discover_sources()
        +inspect_host()
    }
    class UdpStream
    class FakeStream
    class FileStream
    class UHDBackend
    RFClient --> RFStream
    RFClient --> ObservationService
    RFStream <|-- UdpStream
    RFStream <|-- FakeStream
    RFStream <|-- FileStream
    RFStream <|-- UHDBackend
    RFStream --> StreamBlock
    Spectrometer ..|> Processor
    GNURadioProcessor ..|> Processor
    Recorder ..|> Processor
    Recorder --> Observation
    ObservationCatalog --> Observation
    ObservationCatalog --> Spectrometer
    Spectrometer --> HDF5SpectrumWriter
    GNURadioProcessor --> HDF5SpectrumWriter
    DiscoveryService --> UdpStream
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Operador / cientista | UC-01 Registrar observação | arquivo `.cu8` + sidecar JSON com metadados e contagem de perda de pacotes |
| Operador | UC-02 Catalogar e recuperar medições por nome | `catalog.json` atualizado e espectro recuperável via `ObservationCatalog.spectrum` |
| Operador | UC-03 Executar calibração hot/cold | medidas nomeadas e resultado em temperatura (K) |
| Cientista | UC-04 Processar espectro/waterfall | dataset `xarray` ou HDF5 gerado pelo `Spectrometer`/fluxo GNU Radio |
| Cientista | UC-05 Analisar banda e HI 21 cm | remoção de picos/baseline, largura de banda, velocidade LSRK e visualização |
| Desenvolvedor | UC-06 Operar sem hardware | fonte fake/`rfstream-fakeserver` e `make flow-check` funcionando |
| Operador de campo | UC-07 Descobrir fonte RF (RTL-SDR/UDP/USRP) | fonte `DiscoveredSource` selecionável e diagnosticada |
| Equipe | UC-08 Validar campanha de campo | 60 s a 2,4 MS/s sem perda de pacotes e relatório de calibração |

*Fluxo principal:* selecionar a fonte (`udp://`, arquivo ou `fake://`),
configurar taxa/frequência, iniciar o stream, ler `StreamBlock`s e entregar
a um processador (gravação, espectrômetro ou fluxo GNU Radio), fechando o
arquivo/sidecar. *Exceções:* lacunas de sequência incrementam
`lost_packets`; ausência de hardware usa fonte fake para desenvolvimento;
o fluxo UHD depende de bindings do UHD; a campanha de campo permanece como
validação pendente. *Critério de sucesso:* observação reproduzível com
metadados completos e análise espectral consistente.
:::

---

(bingo-sdhdf)=
## BINGO_SDHDF

:::{admonition} **BINGO_SDHDF** — motor do formato SDHDF v4.0
:class: attention dropdown
:icon: true

**Nome do Projeto:** `BINGO_SDHDF` (pacote `bingo_sdhdf`, aplicações satélites
`bingo_sdhdf_files` e `bingo_sdhdf_catalog`).

**Objetivo:** implementar o ciclo completo de criação, leitura, escrita,
validação e introspecção de arquivos **SDHDF v4.0** com variante BINGO,
servindo como formato/proveniência comum aos produtos do Uirapuru, Callisto,
rfstream e simulações.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão / status | `0.1.0` — Pre-Alpha (fases 0–9 e 11–13 entregues) |
| Testes | ~185 testes (226 funções `test_*`), `pytest --cov` |
| Qualidade estática | `ruff`, `mypy`, pre-commit |
| CI/CD | GitHub Actions em Python 3.11, 3.12 e 3.13 |
| Documentação | mkdocs-material; ADRs 0001–0008; rastreabilidade de requisitos |
| Licença | BSD-3-Clause |

**Arquitetura:** arquitetura **hexagonal** com modelos de domínio em
**Pydantic v2** gerados a partir de **JSON Schemas** versionados (fonte única
da verdade; variantes por composição/overlay). *Ports* em
`typing.Protocol` e adapters para HDF5 (`h5py`, *dimension scales*), netCDF4
(opcional) e a linha legada `sdhdf_27` (Python 2.7). A escrita usa
`SdhdfRecordSink` *chunked* com `history` por bloco, compressão gzip/bitshuffle
e MPI *best-effort*; há aplicações satélites para catálogo e GUI.

**Tech Stack:** Python 3.11–3.13; Hatchling; Pydantic v2; JSON Schema; `h5py`;
gzip/bitshuffle; `mpio`/MPI; netCDF4 (extra); FastAPI + Jinja2;
SQLModel + Alembic + PostgreSQL; Typer; ruff, mypy, pytest, pre-commit;
GitHub Actions; mkdocs-material.

**Hardware com interface com o projeto:** acessório — formato de arquivo
consumido/produzido por SKARAB/Uirapuru, Callisto e rfstream; biblioteca de
software executada no host de controle/processamento.

**Principais características:** SDHDF v4.0 + variante BINGO; *lazy datasets*
para *waterfalls* grandes; proveniência (`history`, `software_versions`);
escrita *chunked*/paralela; export netCDF4; `bingo_sdhdf_files` (CLI +
catálogo SQLModel/PostgreSQL) e `bingo_sdhdf_catalog` (API JSON `/api/v1`,
login por sessão).

**Features planejadas:** Fase 10 — validação BINGO com dados reais, *pilot* e
*handover*; Fase 11 — CI com PostgreSQL descartável, ALT/AZ por *beam*,
política de reabertura, *connection pooling*, consumidor do *loop* de
aquisição; Fases 12–13 — *parser* SPEAD real, validação SKARAB/FPG,
supervisão por systemd, *writer* multiprocesso.

**Entrypoints:** biblioteca `bingo_sdhdf`; CLI `bingo-sdhdf-files run`;
aplicação web `bingo_sdhdf_catalog` (FastAPI); API de domínio/fábrica
(`factory.py`).

**Dívida técnica:** status pre-alpha com validação em dados reais e *rollout*
abertos; linha legada Python 2.7 congelada; CI ainda sem PostgreSQL
descartável; `bingo_sdhdf_catalog` importa `bingo_sdhdf_files` (schema antigo
a retirar).

**Repositório:** [BINGO-PB/BINGO_SDHDF](https://github.com/BINGO-PB/BINGO_SDHDF)
(**público**) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Engenharia de Software
(arquitetura hexagonal, ADRs, versionamento); Bancos de Dados (PostgreSQL,
Alembic); Sistemas Distribuídos / Concorrência (MPI); Computação Científica
(HDF5, compressão); Programação e Estruturas de Dados; Desenvolvimento Web
(FastAPI).

**Licença:** BSD-3-Clause (exceção explícita à política padrão GPL-3 de
`agents.md`; manter decisão registrada no repositório e no `CITATION.cff`).

**Público-alvo e usuários:** aplicações de aquisição (Uirapuru, Callisto,
rfstream, Minihorn), analistas científicos que leem/produzem produtos SDHDF,
administradores do catálogo e desenvolvedores de pipelines.

**Interfaces e contratos:** schemas JSON SDHDF v4.0 + variante BINGO
(`schemas/` embutidos no wheel); arquivos HDF5 `.hdf`; export netCDF4; API
Python com `factory.py` e portas `Protocol`; CLI `bingo-sdhdf-files run`;
aplicação web/API JSON `/api/v1` (`bingo_sdhdf_catalog`); catálogo
PostgreSQL/SQLModel/Alembic; linha legada `sdhdf_27` interoperável no nível
de arquivo.

**Riscos e restrições:** status pre-alpha com validação em dados reais e
*rollout* abertos; linha legada Python 2.7 congelada; CI ainda sem
PostgreSQL descartável; sobreposição de schema entre `bingo_sdhdf_files` e
o catálogo canônico do Uirapuru (ver
[Banco de dados](../03_infrastructure/02_database.md)); branch
`feat/streaming-writer` com alterações locais a investigar.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class SdhdfSchema {
        +GroupSchema root
        +DatasetSchema datasets
        +str variant
    }
    class SdhdfDocument {
        +GroupNode root
        +dict metadata
        +list history
        +dict software_versions
    }
    class LazyDataset {
        +tuple shape
        +str dtype
        +materialize()
    }
    class SchemaRepositoryPort {
        <<interface>>
        +load(name) SdhdfSchema
    }
    class StorageReaderPort {
        <<interface>>
        +open(path)
        +read_dataset(path)
    }
    class StorageWriterPort {
        <<interface>>
        +create(path, document)
        +write(document)
    }
    class StorageAppenderPort {
        <<interface>>
        +append_waterfall(data, timestamps)
        +append_table_rows(table, rows)
        +set_table_field(table, field, value)
    }
    class HistoryRecorderPort {
        <<interface>>
        +record_history(entry)
    }
    class JsonSchemaRepository
    class Hdf5Reader
    class Hdf5Writer
    class Hdf5Appender
    class NetcdfExporter
    class HistoryRecorder
    class SdhdfBuilder
    class ValidationReport
    class RepairReport
    class CatalogApp
    JsonSchemaRepository ..|> SchemaRepositoryPort
    Hdf5Reader ..|> StorageReaderPort
    Hdf5Writer ..|> StorageWriterPort
    Hdf5Appender ..|> StorageAppenderPort
    HistoryRecorder ..|> HistoryRecorderPort
    SdhdfDocument --> SdhdfSchema
    SdhdfDocument --> LazyDataset
    SdhdfBuilder --> SdhdfDocument
    SdhdfBuilder --> SdhdfSchema
    Hdf5Writer --> StorageWriterPort
    Hdf5Appender --> SdhdfDocument
    HistoryRecorder --> StorageAppenderPort
    NetcdfExporter --> SdhdfDocument
    CatalogApp --> ValidationReport
    CatalogApp --> RepairReport
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Engenheiro de aquisição | UC-01 Criar arquivo SDHDF a partir de pasta de observação | arquivo `.hdf` com metadados, ALT/AZ, UTC_END e hashes |
| Cientista / validador | UC-02 Validar documento contra o schema | `ValidationReport` sem erros ou lista de problemas |
| Cientista | UC-03 Ler/inspecionar waterfall e metadados | dados lazy/eager e proveniência recuperados corretamente |
| Aplicação de aquisição | UC-04 Anexar integrações/histórico incrementalmente | arquivo cresce sem reescrever o waterfall e mantém eixo de tempo/contagem coerentes |
| Analista | UC-05 Exportar para netCDF4 | arquivo netCDF4 equivalente para interoperabilidade |
| Administrador / cientista | UC-06 Catalogar e consultar observações/produtos | registros no PostgreSQL e consulta pela GUI/API `/api/v1` |
| Operador | UC-07 Reparar arquivo interrompido | layout reconstruído e estado do arquivo regularizado |
| Sistema legado / análise | UC-08 Ler ou produzir arquivo pela linha `sdhdf_27` | interoperabilidade de arquivo com Python 2.7/3.x |

*Fluxo principal:* uma aplicação cria o documento a partir do schema e dos
metadados, anexa integrações periodicamente (atualizando tempo,
`NUMBER_OF_INTEGRATIONS` e `history`) e finaliza com `UTC_END`/status. *Exceções:*
arquivo antigo com layout contíguo não suporta append e deve ser migrado por
`repair --rebuild-layout`; eixo de tempo inconsistente é recusado; falha no
meio da sessão deixa marcador de finalização ausente, detectável por
inspeção/reparo. *Critério de sucesso:* produto validável, rastreável e
legível pelas duas linhas de produto.
:::

---

(uirapurutelescope)=
## UirapuruTelescope

:::{admonition} **UirapuruTelescope** — operação do telescópio Uirapuru (SKARAB)
:class: attention dropdown
:icon: true

**Nome do Projeto:** `UirapuruTelescope` (`uirapuru`).

**Objetivo:** configurar, adquirir e registrar dados do radiotelescópio
**Uirapuru** com backend SKARAB: ferramenta de campo (firmware, ADCs, clock,
acumulação, destino do stream) e aplicações de observação que produzem arquivos
SDHDF com proveniência.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão | `0.1.0` (ferramenta de campo validada em hardware, sessão 2026-09-20) |
| Tamanho | ~23,6 mil linhas Python em `src/` |
| Testes | ~300 funções de teste |
| Qualidade estática | `pytest` (+cov), `ruff`, `mypy`, pre-commit; teste de arquitetura |
| CI/CD | GitHub Actions (inclui CI de camadas) |
| Evidência de campo | SPEAD v4 a 19,7–60,7 MB/s; picos ~36,8 dB em 970–1107 MHz |
| Documentação | mkdocs + ADRs (0007/0010/0011), contratos JSON |

**Arquitetura:** dois stacks deliberadamente separados — a **ferramenta de
campo** validada (Python 2.7 + `casperfpga`, `make`) e as **aplicações do
telescópio** (Python 3.11+, hexagonal com *ports* em `Protocol` e *composition
root*), ligadas por uma costura explícita de contrato JSON de resultado e
relatórios de sessão. O pacote `uirapuru_control` faz scheduler/estado/
telemetria; `uirapuru_acquire` recebe o stream SPEAD; `uirapuru_record` grava
SDHDF; `uirapuru_orchestrator` coordena; `uirapuru_catalog` mantém o catálogo
SQLModel/Alembic (ver [Banco de dados](../03_infrastructure/02_database.md)).

**Tech Stack:** Python ≥ 3.11; `uv` workspace + Hatchling; Typer;
`spead2`; sockets UDP/unix; PyYAML; SQLModel + Alembic + PostgreSQL
(`psycopg`); `bingo-sdhdf`/`bingo-sdhdf-files[db]`; ferramenta de campo
Python 2.7 + `casperfpga` (fork Peralex), `make`, DHCP/NAT (`dnsmasq` +
`nftables`), 40GbE; ruff, mypy, pytest, pre-commit, mkdocs, ADRs.

**Hardware com interface com o projeto:** SKARAB ADC4x3G (Virtex-7, DDC
~1120 MHz), mezanino ADC, rede 40GbE, rede local de instrumentos
`192.168.10.0/24` (DHCP + NAT), console serial.

**Principais características:** ferramenta de campo (`make`, leitura de
versões, parsing de `.fpg`, `udp_flow_monitor.py`, relatório de sessão);
aplicações de controle/aquisição/gravação/orquestração; catálogo de sítios,
*facilities*, projetos, pessoas, *runs*, produtos e proveniência.

**Features planejadas:** fechar compatibilidade do venv de campo (faltam
`matplotlib`/`fitsio`, `progska.so` GLIBC 2.33); padronizar `/share` na máquina
da SKARAB; expor operações SKARAB na CLI do `uirapuru-telescope`; documentar
console serial; *parser* SPEAD real e validação de hardware; leitura de
metadados SDHDF para o catálogo.

**Entrypoints:** targets `make` (`session`, `skarab_read_versions`,
`udp_flow_monitor.py`, `fpg_registers_doc`); CLIs `uirapuru_control`,
`uirapuru_acquire`, `uirapuru_record`, `uirapuru_orchestrator`,
`uirapuru-catalog`.

**Dívida técnica:** convivência de dois stacks (Python 2.7 → 3.11+ em
migração); dependências do venv de campo; sincronização por `scp`; lacunas de
documentação do console serial; *parser* SPEAD real pendente.

**Repositório:** [BINGO-PB/uirapuru](https://github.com/BINGO-PB/uirapuru)
(**público**); relacionados:
[BINGO-PB/UIRAPURU2025](https://github.com/BINGO-PB/UIRAPURU2025) e
[BINGO-PB/uirapuru_first_light](https://github.com/BINGO-PB/uirapuru_first_light)
(privados) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Sistemas Embarcados /
Arquitetura de Computadores; Redes de Computadores (40GbE, UDP, DHCP/NAT);
Sistemas Operacionais; Sistemas Distribuídos; Bancos de Dados
(SQLModel/Alembic); Engenharia de Software; HPC/Computação Científica
(SPEAD, SDHDF).

**Licença:** MIT (`LICENSE` inclui ressalva delimitando material de
terceiros — scripts Peralex, clones externos e manuais do fornecedor).

**Público-alvo e usuários:** operadores e engenheiros de campo do telescópio
Uirapuru, cientistas que solicitam e analisam observações, equipe de
DevOps/infraestrutura e administradores do catálogo.

**Interfaces e contratos:** targets `make`/`mk/*.mk`; relatório de sessão
JSON `data/sessao_<UTC>.json`; stream SPEAD v4 sobre UDP/40GbE; contrato
JSON entre ferramenta de campo (Python 2.7) e aplicações (Python 3.11+);
requisição de observação em TOML/JSON; arquivos SDHDF; catálogo
PostgreSQL/SQLModel/Alembic; CLIs `uirapuru_control`, `uirapuru_acquire`,
`uirapuru_record`, `uirapuru_orchestrator`, `uirapuru-catalog`.

**Riscos e restrições:** convivência deliberada de Python 2.7 e 3.11+;
segredos locais (`.env`, `.token`, `Xilinx.lic`) que não podem ser
versionados; dependências do venv de campo (`progska.so` GLIBC 2.33);
sincronização por `scp`; parser SPEAD real e validação de hardware
pendentes.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class ObservationRequest {
        +str target
        +str schedule
        +dict parameters
    }
    class Scheduler {
        +schedule()
        +cancel()
    }
    class ControlStack {
        +start()
        +stop()
        +status()
    }
    class Orchestrator {
        +run(request)
        +stop()
    }
    class SkarabController {
        <<port>>
        +configure()
        +start_spead()
        +stop()
    }
    class FrameSource {
        <<port>>
        +read_frames()
    }
    class StreamServer {
        <<port>>
        +serve(frame)
    }
    class StreamReceiverPort {
        <<port>>
        +receive_frames()
    }
    class SdhdfSinkPort {
        <<port>>
        +append(spectrum, timestamp)
        +close()
    }
    class RunRegistrarPort {
        <<port>>
        +register_run(run)
        +register_product(product)
    }
    class AcquisitionFlow {
        +run()
    }
    class SpeadFrameSource
    class BramFrameSource
    class UdpStreamReceiver
    class UnixStreamReceiver
    class SdhdfRecordSink
    class CatalogRunRegistrar
    class UirapuruCatalog {
        +sites()
        +facilities()
        +projects()
        +runs()
        +products()
        +provenance()
    }
    class SessionReport {
        +utc
        +result
        +artifacts
    }
    Orchestrator --> ControlStack
    Orchestrator --> StreamReceiverPort
    Orchestrator --> SdhdfSinkPort
    ControlStack --> Scheduler
    ControlStack --> SkarabController
    AcquisitionFlow --> FrameSource
    AcquisitionFlow --> StreamServer
    SpeadFrameSource ..|> FrameSource
    BramFrameSource ..|> FrameSource
    UdpStreamReceiver ..|> StreamReceiverPort
    UnixStreamReceiver ..|> StreamReceiverPort
    SdhdfRecordSink ..|> SdhdfSinkPort
    CatalogRunRegistrar ..|> RunRegistrarPort
    CatalogRunRegistrar --> UirapuruCatalog
    SdhdfRecordSink --> RunRegistrarPort
    ControlStack --> SessionReport
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Operador de campo | UC-01 Inspecionar/documentar a SKARAB | versões e mapa de registradores/documentação do `.fpg` gerados |
| Operador de campo | UC-02 Configurar pipeline e iniciar emissão SPEAD | placa configurada (ADC, clock, acumulação) e stream ativo |
| Operador de campo | UC-03 Executar sessão de campo (`make session`) | relatório `sessao_<UTC>.json` com evidências da execução |
| Operador / cientista | UC-04 Adquirir dados (`uirapuru_acquire`) | frames SPEAD/BRAM recebidos, inclusive em modo `--simulate` |
| Operador / cientista | UC-05 Gravar produto SDHDF (`uirapuru_record`) | arquivo SDHDF com integrações e proveniência registrados |
| Operador | UC-06 Orquestrar observação completa (`uirapuru_orchestrator`) | controle, aquisição e gravação iniciados/parados em ordem segura |
| Administrador / cientista | UC-07 Catalogar e consultar sítios, runs e produtos | registros no PostgreSQL com hashes e relações de linhagem |
| Suporte / cientista | UC-08 Verificar catálogo/produtos (`uirapuru-catalog verify`) | inconsistências e hashes conferidos |
| Desenvolvedor | UC-09 Executar pipeline E2E sem hardware | aquisição simulada + gravação SDHDF + catálogo em SQLite |

*Fluxo principal:* a requisição de observação agenda a sessão; o
orquestrador sobe a gravação, configura/inicia a aquisição na SKARAB,
recebe os frames, grava o SDHDF incrementalmente e registra *run*/produto
no catálogo com hashes e relatório de sessão. *Exceções:* falha de rede ou
stream UDP interrompe a sessão de forma consistente e registra o estado;
placas/venv Python 2.7 sem `progska` exigem correção de ambiente;
`--simulate` permite validar o fluxo sem hardware. *Critério de sucesso:*
produto SDHDF válido + registro de proveniência + relatório de sessão
consistentes.
:::

---

(radioskysimsuite)=
## RadioSkySimSuite

:::{admonition} **RadioSkySimSuite** — simulação e análise do céu de rádio
:class: attention dropdown
:icon: true

**Nome do Projeto:** `RadioSkySimSuite` (pacote raiz `radioskysim`).

**Objetivo:** simular e analisar o céu de rádio visto por um radiotelescópio
single-dish em modo de trânsito: feixe, geometria de apontamento, satélites
(TLE), fontes locais (Sol), catálogos de radiofontes (TAP/astroquery) e
síntese de TOD + mapas HEALPix.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Estado | Alpha avançado (metadado declara `1 - Planning`) |
| Tamanho | ~58 mil linhas de produção em 437 arquivos (mais ~31 mil de testes) |
| Testes | ~1.700 funções de teste; CI verde (lint + testes de meta-pacote/pacotes) |
| Qualidade estática | `pytest`, `ruff`, `mypy` |
| CI/CD | GitHub Actions |
| Documentação | Sphinx + MyST + Mermaid; `docs/architecture/` |
| Empacotamento | `uv` workspace com 9 pacotes independentes |

**Arquitetura:** arquitetura **hexagonal (ports & adapters)**, desacoplada de
um monólito em **9 distribuições** em `packages/*` (submódulos git) gerenciadas
como `uv` workspace; o pacote raiz `radioskysim` é *composition root* + CLI/GUI
+ extras. Domínios: TOD, SkyMap, Beam, Sources e Waterfall, com providers
Healpy/PySM3/HiPS, repositório HDF5/Zarr e persistência PostgreSQL
(SQLModel/SQLAlchemy) via docker compose.

**Tech Stack:** Python 3.11–3.14; `uv` workspace; Hatchling + hatch-vcs (MIT);
xarray + Dask; NumPy, SciPy, Astropy, astroquery, Skyfield, SGP4, georinex;
healpy, PySM3, pyccl, camb, reproject, cartopy; Pydantic v2, SQLModel,
SQLAlchemy, PostgreSQL; HDF5/`h5netcdf`, Zarr; Panel, HoloViews, hvplot,
Datashader, Bokeh, Matplotlib; pytest, ruff, mypy, Sphinx/MyST/Mermaid,
GitHub Actions.

**Hardware com interface com o projeto:** sem interface direta (simulação);
consome/produz dados compatíveis com os produtos SDHDF/HDF5 do Uirapuru/BINGO;
executa em workstations/cluster Linux.

**Principais características:** síntese de TOD com orquestrador configurável,
batches e controle de memória (Dask); geração/análise de mapas HEALPix;
domínio de feixe e painel de visualização; satélites GNSS, Sol e catálogos;
pacote autônomo de *waterfall*; CLI `radioskysims` (`skymap`, `tod`,
`tod jobs`), CLIs de pacote (`radioskysim-sources`, `gnss4astro`), fachada de
notebook e GUI Panel.

**Features planejadas:** F1 — UX dos *entrypoints* (startup, `--telescope`,
cores, `--help`, unificar CLIs); F2 — dívida DDD/engenharia (violações de
camada, refatoração de `sim_orchestrator.py`, `simulation.py`,
`resource_processor.py`); F3 — evoluções científicas (*waterfall* com eventos,
TLE vs RINEX, ingestão NVSS, banda completa PySM3); release `dev → main`;
padronizar localização de dados/plots.

**Entrypoints:** `radioskysims` (`skymap`, `tod`, `tod jobs`),
`radioskysim-sources`, `gnss4astro`, fachada de notebook e GUI Panel.

**Dívida técnica:** violações de camada `application → infrastructure` e
`domain → application`; módulos grandes a refatorar; metadado desatualizado;
release inicial pendente; inconsistências de UX nos CLIs.

**Repositório:** [BINGO-PB/RadioSkySimSuite](https://github.com/BINGO-PB/RadioSkySimSuite)
(**público**) e 9 submódulos na organização (`BINGO-PB/radioskysims-*` e
`BINGO-PB/GNSStools4Astro`), todos públicos e com licença MIT · branch
padrão `main`.

**Competências necessárias (Ciência da Computação):** Programação e Algoritmos
(complexidade, processamento de grandes volumes); Computação Científica/HPC
(Dask, paralelismo, memória); Bancos de Dados; Engenharia de Software/DDD e
arquitetura em camadas; Interação Humano-Computador/Visualização; Computação
Gráfica (mapas/mapas celestes); modelagem e simulação.

**Licença:** MIT (pacote raiz e pacotes do workspace).

**Público-alvo e usuários:** cientistas e analistas de simulação do céu,
operadores/instrumentistas que precisam planejar apontamentos e avaliar o
feixe, estudantes de computação científica e pesquisadores que usam
satélites GNSS/RINEX e catálogos de radiofontes.

**Interfaces e contratos:** workspace `uv` com 9 pacotes; CLI `radioskysims`
(`skymap`, `tod`, `tod jobs`), `radioskysim-sources`, `gnss4astro`; fachada
de notebook; GUI Panel; datasets HDF5/Zarr e mapas HEALPix/FITS;
configuração TOML/`settings.toml`; banco PostgreSQL via SQLModel; acesso
TAP/astroquery (NVSS, Specfind), TLE/SpaceTrack e RINEX/RBMC; contrato de
TOD/`xarray`.

**Riscos e restrições:** metadado declara `1 - Planning` apesar do estágio
avançado; violações de camada e módulos grandes em refatoração; release
`dev → main` pendente;
consumo de memória/dados requer Dask e batches; dependência de serviços
externos (catálogos TAP, TLE, RINEX) com necessidade de cache/degradação.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class SimulationContext {
        +RadiotelescopeSpec telescope
        +TimeRange time_range
        +FrequencyRange frequency_range
        +list sources
    }
    class SimulationOrchestrator {
        +run(context)
        +save_result(result)
        +load_result(id)
    }
    class SimulationResult {
        +Dataset tod
        +SimulationEvents events
        +dict metadata
    }
    class Beam {
        +BeamProfile profile
        +BeamProperties properties()
        +evaluate(freq, angle)
    }
    class BeamLoaderPort {
        <<interface>>
        +load(path) Beam
    }
    class CSVBeamLoader
    class AnalyticalBeamLoader
    class Radiotelescope {
        +list antennas
        +Observer observer
        +Pointing pointing()
    }
    class Observer
    class Antenna
    class SignalSource {
        <<protocol>>
        +signal(time, frequency)
    }
    class Satellite {
        +str norad_id
        +str constellation
        +OrbitalElement element
    }
    class SatelliteManager {
        +create_from_constellations(names)
        +build(time_range, freq_range)
    }
    class RadioSource
    class SkyMapManager {
        +generate(factory)
        +analyze(dataset)
        +persist(handle)
    }
    class SkyMapHandle
    class Waterfall {
        +WaterfallMetadata metadata
        +load()
        +analyze_events()
    }
    class VisualizerPort {
        <<interface>>
        +plot(data, metadata)
    }
    class PanelVisualizer
    class Database
    class JobRepository
    SimulationOrchestrator --> SimulationContext
    SimulationOrchestrator --> SimulationResult
    SimulationOrchestrator --> SignalSource
    SimulationOrchestrator --> Database
    SimulationOrchestrator --> JobRepository
    SimulationContext --> Radiotelescope
    SimulationContext --> Beam
    Radiotelescope --> Antenna
    Radiotelescope --> Observer
    CSVBeamLoader ..|> BeamLoaderPort
    AnalyticalBeamLoader ..|> BeamLoaderPort
    RadioSource ..|> SignalSource
    Satellite ..|> SignalSource
    SatelliteManager --> Satellite
    SkyMapManager --> SkyMapHandle
    SkyMapManager --> Database
    SimulationResult --> Waterfall
    Waterfall --> VisualizerPort
    PanelVisualizer ..|> VisualizerPort
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Cientista / operador | UC-01 Configurar radiotelescópio, feixe e observador | `SimulationContext` consistente (Uirapuru ou perfil configurado) |
| Cientista | UC-02 Executar simulação de TOD | dataset TOD em batches, com controle de memória e eventos |
| Cientista | UC-03 Gerar/analisar mapas HEALPix | mapa a partir de PySM3/HiPS/Healpix, estatísticas e cache |
| Instrumentista | UC-04 Carregar/avaliar padrão de feixe | `Beam` com FWHM, directividade e resposta angular/frequência |
| Cientista | UC-05 Simular satélites GNSS | tracks e sinais a partir de TLE ou RINEX (GNSStools4Astro) |
| Cientista | UC-06 Ingerir fontes (Sol, catálogos TAP/NVSS) | fontes locais e de catálogo disponíveis para síntese |
| Cientista | UC-07 Analisar waterfall | detecção de eventos, baseline e SED, com visualização |
| Cientista / admin | UC-08 Persistir e recuperar simulações | resultados no PostgreSQL e arquivos HDF5/Zarr rastreáveis |
| Cientista | UC-09 Visualizar em notebook/Panel | painéis interativos de TOD, mapa, feixe e waterfall |
| Operador / desenvolvedor | UC-10 Executar jobs em lote via CLI | `radioskysims tod jobs` gerencia execução e status |

*Fluxo principal:* montar o contexto (telescópio, tempo, frequência,
fontes, feixe), executar `SimulationOrchestrator` com processamento em
batches/Dask, gerar TOD e/ou mapa, persistir resultados e metadados e
visualizar. *Exceções:* falha de acesso a TAP/SpaceTrack deve usar cache ou
degradar com erro claro; falta de memória é mitigada por batches e
configuração; violações de camada são dívida técnica rastreada nas frentes
F1/F2/F3. *Critério de sucesso:* resultado reproduzível, com proveniência e
gráficos coerentes.
:::

---

(radiohorn)=
## RadioHorn

:::{admonition} **RadioHorn** — suíte de radioastronomia e espectrômetro Minihorn
:class: attention dropdown
:icon: true

**Nome do Projeto:** `RadioHorn` (repositório `BINGO-PB/RadioHorn`; pacote
`minihorn` / `src/radioastro`; versão `0.3.0`).

**Objetivo:** oferecer o **espectrômetro Minihorn** e um **console científico**
(Panel/HoloViews) com planejamento, controle SDR, visualização e registro de
observações em SDHDF v4.0, reutilizando o `rfstream` para aquisição/DSP
(fontes `fake://`, `uhd://`/USRP ou host com `rfstreamd`) e o `bingo_sdhdf`
para persistência; o legado `src/legacy/radiotelescope` permanece como
referência histórica do orquestrador distribuído.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão / status | `0.3.0` — Alpha |
| Tamanho | ~12,3 mil linhas em `src/radioastro` (53 arquivos Python); legado preservado em `src/legacy` |
| Testes | 17 arquivos / ~170 funções `test_*` (verificação 2026-12-16) |
| Qualidade estática | `pytest`, `ruff`, `black`, `flake8`, `isort`, `mypy`, pre-commit |
| CI/CD | workflow `ci-cd.yml` no repositório |
| Documentação | README com setup `uv`, livro “Introdução à Radioastronomia” e `settings.toml` documentado |
| Visualizador | Console Panel com abas de Planejamento, Controle SDR, Tempo Real (desabilitada), Mapa Celeste, Observações e Console |

**Arquitetura:** a linha atual é uma montagem em camadas sobre dois
projetos da organização: `rfstream` fornece o protocolo CU8/UDP, fontes
`fake://`/`uhd://`/host, DSP e catálogo; `bingo_sdhdf` grava arquivos
`.hdf` no formato SDHDF v4.0 (`beam_0/band_0/astronomy_data`, metadados,
`history` e `software_versions`). O `RFStreamController` e o
`LiveDataHub` coordenam o plano de controle (configure/start/stop/status) e
distribuem *snapshots* `xarray`; `SdhdfRecorder` registra a observação;
adaptadores cuidam de Skyfield, descoberta de hardware, cubos HI de
laboratório e aquisição GNU Radio opcional. A árvore de domínio
(`instrument`, `observation`, `data_product`, `simulation`, *value objects*)
permanece organizada em DDD/ports-and-adapters, e o legado
`src/legacy/radiotelescope` é mantido como referência funcional.

**Tech Stack:** Python ≥ 3.11; setuptools; `uv` workspace com `rfstream` e
`bingo_sdhdf` como irmãos; `rfstream` e `bingo-sdhdf` como dependências;
Panel + HoloViews + geoviews + Datashader, Matplotlib; Pydantic v2/Astropy;
xarray + Dask, NumPy, SciPy, h5py, Skyfield, astropy-healpix; GNU Radio 3.10
e USRP/UHD opcionais (`uhd://`, `pyuhd`, `gr_uirapuru` legado); ZeroMQ
legado; astroquery; pytest/ruff/black/flake8/isort/mypy/pre-commit;
Sphinx/MyST.

**Hardware com interface com o projeto:** USRP/UHD e SDR via `rfstream`
(`uhd://`), RTL-SDR/`rfstreamd` em host remoto (`raspberry.local`,
`192.168.10.x`), corneta Minihorn; receptor Callisto e Calibration Unit no
legado; fonte simulada `fake://` para operação sem hardware.

**Principais características:** console científico com planejamento de
apontamento e visibilidade, controle SDR em tempo de execução, mapa celeste
com Skyfield/Mollweide, histórico e console de diagnóstico/logs;
`RFStreamController` com recuperação após overflow e *snapshots* `xarray`;
gravação incremental SDHDF com `UTC_END`/`OBSERVATION_STATUS`;
`rfstream.discovery` para achar hosts/UHD/RTL-SDR; simulação de HI,
calibração (por enquanto metadados SKY/COLD/WARM/HOT) e visualização de
espectros/waterfall; scripts `bootstrap.sh` para montar o workspace.

**Features planejadas:** validação com dados reais de campo e catálogo de
produtos; calibração física efetiva (não apenas metadados); ampliar testes
de integração UI→rfstream→SDHDF; revisar dependência GNU Radio/UHD opcional
e o legado.

**Entrypoints:** `radioastro-viewer` (console Panel em
`http://localhost:5006`), `radioastro-stop` (`--status`/`--stop`),
`radioastro-lab` (adaptador de cubos HI de laboratório); módulos
`src/radioastro/application`, `interfaces/viewer` e adaptadores; legado em
`src/legacy/radiotelescope`.

**Dívida técnica:** calibração física e catálogo de produtos pendentes;
caminho GNU Radio nativo não é usado pela interface.

**Repositório:** [BINGO-PB/RadioHorn](https://github.com/BINGO-PB/RadioHorn)
(**público**) · branch padrão `main` · tag `v0.3.0`.

**Competências necessárias (Ciência da Computação):** Processamento Digital
de Sinais; Sistemas Distribuídos (scheduler, mensageria ZMQ); Arquitetura de
Computadores/Sistemas Embarcados (USRP, SDR); Engenharia de Software
(DDD, ports & adapters, refatoração); Bancos de Dados; Redes; Visualização/IHC.

**Licença:** MIT (`LICENSE`; pacote `minihorn`).

**Público-alvo e usuários:** equipe de radioastronomia e operadores de
SDR/USRP do Minihorn, cientistas de HI 21 cm, educadores e estudantes que
usam o console para ensino/observação.

**Interfaces e contratos:** `settings.toml` (e variáveis `MINIHORN_*`); alvo
`rfstream` `fake://`, `uhd://<endereço>` ou host com `rfstreamd`; snapshots
`xarray` e `SpectrumSnapshot`; arquivos SDHDF `.hdf` em
`data/observations/`; efemérides Skyfield (`de421.bsp`); CLI
`radioastro-viewer`/`radioastro-stop`; HTTP da aplicação Panel (5006).

**Riscos e restrições:** forte acoplamento de versões entre este repositório,
`rfstream` e `bingo_sdhdf` (workspace/`bootstrap.sh`); branch padrão `main`
promovida para a linha ativa; dependência de
UHD/GNU Radio para hardware real; sem hardware, apenas `fake://`; a
calibração física ainda não altera os dados, apenas metadados.

**Diagrama UML (alto nível):**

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
    class RFSourcesAdapter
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

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Operador / cientista | UC-01 Planejar observação | alvo, apontamento, faixa de tempo/frequência e visibilidade definidos |
| Operador | UC-02 Descobrir e selecionar fonte RF | fontes locais/UHD/RTL-SDR listadas e diagnóstico disponível |
| Operador | UC-03 Configurar e controlar aquisição | centro, taxa, ganho, amostras e perda de pacotes visíveis; start/stop seguros |
| Operador / cientista | UC-04 Acompanhar espectro/waterfall em tempo real | snapshots e gráficos atualizados via `LiveDataHub` |
| Operador | UC-05 Gravar observação em SDHDF | arquivo `.hdf` criado ao iniciar, finalizado com `UTC_END`/status ao parar |
| Cientista | UC-06 Inspecionar observações anteriores | histórico e produtos SDHDF recuperados por `SdhdfProvider` |
| Cientista | UC-07 Simular espectro/feixe HI e analisar cubos de laboratório | espectro/feixe modelados e cubos FITS/HEALPix consultados |
| Operador / suporte | UC-08 Diagnosticar logs e falhas | mensagens no Console; recuperação após overflow reportada |
| Desenvolvedor / educador | UC-09 Operar sem hardware | pipeline `fake://` → snapshots → SDHDF validado |

*Fluxo principal:* abrir o console, escolher/descobrir a fonte RF,
configurar no painel Controle SDR, iniciar a observação (cria o HDF), gravar
e visualizar snapshots, e parar finalizando o SDHDF e registrando histórico.
*Exceções:* sem hardware real, usar `fake://`; overflow de fila dispara
recuperação; efemérides ausentes precisam de `de421.bsp` local; erro de
configuração/SDHDF é registrado no Console. *Critério de sucesso:* sessão
com dados visíveis/gravados e arquivo SDHDF consistente, podendo ser
reaberto na aba Observações.
:::

---

(ads-b-receiver)=
## ADS-B Receiver

:::{admonition} **ADS-B Receiver** — rastreamento de aeronaves e monitoramento de RFI
:class: attention dropdown
:icon: true

**Nome do Projeto:** `adsb-receiver` (`adsb` / ADSB4BINGO).

**Objetivo:** receber, decodificar e persistir dados **ADS-B** de aeronaves com
RTL-SDR conectado a um Raspberry Pi, provendo rastreamento em tempo real e
monitoramento de tráfego aéreo para correlação com RFI.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão | `0.1.0` |
| Tamanho | 19 arquivos Python / ~3,2 mil linhas em `src/` (verificação 2026-12-16) |
| Testes | 8 arquivos / ~75 funções `test_*` (`pytest`, `pytest-asyncio`, `pytest-cov`) |
| Qualidade estática | `ruff`, `mypy` (disallow_untyped_defs), `black` configurados |
| Tipagem | anotações completas (PEP 484) |
| Documentação | `docs/` em mkdocs-material (`index`, `installation`, `recovery`, `web-ui`) |
| CI/CD | GitHub Actions (`ci.yml`) |

**Arquitetura:** serviço Python assíncrono (`aiohttp`) que consome o stream
TCP/JSON do `dump1090-fa` no Raspberry Pi, normaliza os dados em modelos
Pydantic e persiste em PostgreSQL (SQLAlchemy async + `psycopg`). O deploy e a
operação do Pi são remotos via `AsyncSSH`; um *watchdog* local
(`adsb_watchdog.py`) verifica dongle, serviço e fluxo de dados, reiniciando o
`dump1090-fa` e resetando a porta USB em caso de falha. Uma web UI local
(OpenStreetMap) exibe aeronaves ao vivo, telemetria do Pi e as últimas linhas
do banco.

**Tech Stack:** Python ≥ 3.10; Hatchling; `asyncssh`; `pydantic-settings`;
`psycopg[binary]`; `sqlalchemy[asyncio]`; `aiohttp`; `pytest`,
`pytest-asyncio`, `pytest-cov`, `ruff`, `mypy`, `black`; mkdocs-material;
Raspberry Pi OS; `dump1090-fa`.

**Hardware com interface com o projeto:** RTL-SDR (dongle USB), Raspberry Pi,
antena de 1090 MHz, servidor PostgreSQL.

**Principais características:** instalação remota do `dump1090-fa` no Pi;
streaming TCP/JSON; persistência PostgreSQL; web UI local com mapa OSM;
gerenciamento/detecção do RTL-SDR; *crash recovery* com *watchdog*; logs JSON;
tipagem completa; testes; documentação.

**Features planejadas:** empacotar/systemd para operação; integrar exposição
de métricas com a frente de
[Controle e Automação](../03_infrastructure/03_control_automation.md).

**Entrypoints:** `python -m adsb` / `src/main.py`, `src/webapp.py`,
`src/pi/adsb_watchdog.py`.

**Dívida técnica:** sem `[project.scripts]` no `pyproject.toml`;
ampliação de cobertura de testes.

**Repositório:** [BINGO-PB/adsb-receiver](https://github.com/BINGO-PB/adsb-receiver)
(**público**) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Redes de Computadores
(TCP, streaming); Sistemas Operacionais (Linux, systemd, USB); Sistemas
Embarcados (Raspberry Pi, RTL-SDR); Bancos de Dados (PostgreSQL, ORM
assíncrono); Engenharia de Software (serviços assíncronos, testes); Segurança
(SSH, watchdog).

**Licença:** MIT (`LICENSE` e `pyproject.toml`; autor/copyright `BINGO-PB`).

**Público-alvo e usuários:** equipe BINGO-PB responsável por monitoramento de
RFI e infraestrutura da estação, operadores que acompanham tráfego aéreo e
telemetria do Raspberry Pi, pesquisadores que correlacionam eventos ADS-B com
dados do telescópio.

**Interfaces e contratos:** stream TCP/JSON do `dump1090-fa` no Raspberry Pi
(`aircraft.json`, porta de saída TCP configurável); SSH remoto via
`AsyncSSH`; `settings.toml`/`settings.local.toml`; tabelas PostgreSQL
`aircraft_reports` e `health_checks` (SQLAlchemy async + `psycopg`); HTTP/JSON
API e web UI local na porta 8080 (`/health`, posições/estatísticas);
`adsb-watchdog` instalado como serviço no Pi.

**Riscos e restrições:** ausência de `[project.scripts]`; dependência de
hardware RTL-SDR/Raspberry Pi e acesso SSH; `settings.local.toml` e dados de
posição de aeronaves não devem ser versionados sem política de privacidade.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class Settings {
        +str raspberry_host
        +str database_url
        +int rtlsdr_device_index
        +int rtlsdr_frequency
    }
    class RaspberryConnection {
        +exec(command)
        +upload(local, remote)
        +close()
    }
    class PiClient {
        +connected()
        +read_json(path)
    }
    class Dump1090Service {
        +install()
        +restart()
        +status()
    }
    class RTLSDRDevice {
        +detect_devices()
        +reset_usb_device()
    }
    class WatchdogService {
        +deploy()
    }
    class AircraftSource {
        +fetch_reports()
    }
    class IngestionService {
        +add_relative_position(aircraft)
        +rows_to_store(reports)
    }
    class TelemetryService {
        +parse_telemetry(stdout)
        +snapshot()
    }
    class HealthCheckService
    class AircraftReport {
        +str icao
        +float lat
        +float lon
        +float altitude
        +str timestamp
    }
    class HealthCheck {
        +str service
        +str status
        +str timestamp
    }
    class AircraftStore {
        +insert_reports(rows)
        +latest_reports(limit)
        +latest_positions()
        +stats()
    }
    class AppState
    class WebApp {
        +create_app(settings)
    }
    class Watchdog {
        +check(config)
        +recover(config, state, status)
        +run_loop(config)
    }
    class State
    class Status
    IngestionService --> AircraftSource
    IngestionService --> AircraftStore
    AircraftStore --> AircraftReport
    AircraftStore --> HealthCheck
    WebApp --> AppState
    AppState --> AircraftStore
    AppState --> TelemetryService
    TelemetryService --> PiClient
    AircraftSource --> PiClient
    PiClient --> RaspberryConnection
    Dump1090Service --> RaspberryConnection
    RTLSDRDevice --> RaspberryConnection
    HealthCheckService --> RaspberryConnection
    WatchdogService --> RaspberryConnection
    Watchdog --> State
    Watchdog --> Status
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Operador / instalador | UC-01 Provisionar o Raspberry Pi | `dump1090-fa`, watchdog e chave SSH configurados |
| Sistema / RTL-SDR | UC-02 Receber e decodificar ADS-B | relatórios de aeronaves obtidos do stream do Pi |
| Operador / analista | UC-03 Persistir histórico em PostgreSQL | `aircraft_reports` e `health_checks` gravados sem duplicação indevida |
| Operador / analista | UC-04 Visualizar aeronaves ao vivo e histórico | web UI com mapa OSM/Leaflet, telemetria e últimas linhas do banco |
| Operador | UC-05 Consultar saúde e estatísticas | `/health` e endpoints JSON refletem serviços, dongle, fluxo e banco |
| Operador / sistema | UC-06 Recuperar falha do dongle/serviço | watchdog reinicia `dump1090-fa`/serviço e reseta USB quando necessário |
| Operador | UC-07 Detectar e gerenciar RTL-SDR | dispositivo USB identificado/resetado |
| Desenvolvedor | UC-08 Testar e evoluir o serviço | testes unitários com `pytest` e documentação mkdocs |

*Fluxo principal:* o Pi recebe RF em 1090 MHz, o `dump1090-fa` decodifica e
expõe o stream; o serviço no host (ou cliente SSH/HTTP) lê as aeronaves,
enriquece com posição relativa à estação, persiste no PostgreSQL e serve a
web UI/API. *Exceções:* queda de SSH ou do fluxo de dados é detectada pelo
watchdog/health check, que tenta reiniciar o serviço e resetar o dongle; se o
banco estiver indisponível a UI degrada sem esconder o erro. *Critério de
sucesso:* aeronaves visíveis no mapa e histórico consultável com telemetria
de saúde atualizada.
:::

---

(arduinosensorsremote)=
## ArduinoSensorsRemote

:::{admonition} **ArduinoSensorsRemote** — aquisição de sensores de bancada
:class: attention dropdown
:icon: true

**Nome do Projeto:** `ArduinoSensorsRemote` (diretório `arduino-sensors-stream`).

**Objetivo:** capturar e transmitir continuamente leituras de sensores
conectados a um Arduino (temperatura, umidade, tensão e corrente — ex.:
monitoramento de LNAs) para um Raspberry Pi e um controlador remoto, com
gravação redundante, persistência PostgreSQL, métricas Prometheus e
ferramentas de pós-processamento de campanhas.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Versão / estado | `0.1.0` — integração de bancada em operação |
| Tamanho | 25 arquivos Python / ~3,9 mil linhas em `ArduinoSensorsStream/` |
| Testes | 16 arquivos / ~190 funções `test_*` (`pytest`) |
| Qualidade estática | `pyproject.toml` com `pytest`; CI no GitHub Actions (`ci.yml`) |
| Documentação | README extenso (LNA, campanhas, health, PostgreSQL/Prometheus, systemd, deploy) + relatório LaTeX/PDF e notebooks |
| Deploy | systemd de usuário (`arduino-sensors-listener`, `arduino-sensors-publisher`), `docker-compose.monitoring.yml` |

**Arquitetura:** o repositório contém o firmware Arduino (`lna_case.ino`) e o
pacote Python `ArduinoSensorsStream`, executado em duas pontas. No Raspberry
Pi, o `PayloadServer` lê o serial JSON (`SerialJSONReader`, `DHT11Reader`,
`INA3221Reader`), anexa o objeto `health` (alimentação do Pi, serial,
interfaces, gravação) e publica leituras/heartbeats via `TCPPublisher`; um
`LocalRecorder` grava redundância em pendrive. No host, o `SensorStreamApp`
recebe via `TCPReceiver`, expõe métricas Prometheus (`MetricsServer`), grava
NDJSON (`tools/log_stream.py`) e persiste médias em janelas alinhadas no
PostgreSQL (`WindowAccumulator`/`WindowAggregator`/`PostgresStorage`).
`ArduinoDeployer` e `RaspberryDeployer` fazem implantação remota; `tools/`
agrega, funde dias e analisa campanhas.

**Tech Stack:** Python (Raspberry Pi); C++/Arduino (firmware `.ino`);
comunicação serial JSON; PostgreSQL; Prometheus; deployers Python.

**Hardware com interface com o projeto:** Arduino Uno, sensor DHT11, sensor
INA219/INA3221, Raspberry Pi, caixa de LNA com sensores, alimentação 5V/12V.

**Principais características:** coleta serial JSON com watchdog de porta
(reabertura após timeouts); sensores DHT11 e INA3221; agregação e saúde
(`health.raspberry`/`health.arduino`); publicador TCP com heartbeat e
detecção de *stall*; gravação redundante no Pi e no host; fusão de dias sem
duplicatas; métricas Prometheus; médias PostgreSQL por janela de 10 min;
deploy de firmware/payload e serviços systemd; notebooks/relatórios de
campanhas LNA.

**Features planejadas:** consolidar caminhos de deploy; ampliar cobertura de
testes; validar limites de temperatura/tensão do LNA em campo e integração
com o catálogo/Controle e Automação.

**Entrypoints:** `raspberry/payload/server.py` (serviço),
`raspberry/deployer.py`, `arduino/deployer.py`, `metrics/prometheus.py`,
`storage/postgres.py`; firmware `arduino/lna_case/lna_case.ino`.

**Dívida técnica:** artefatos de execução/logs ficam fora do git; caminhos de
deploy no README ainda citam a estrutura de produção; diagnósticos de
alimentação são estimativas do bandgap interno, não certificação física.

**Repositório:** [BINGO-PB/ArduinoSensorsRemote](https://github.com/BINGO-PB/ArduinoSensorsRemote)
(**público**) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Sistemas Embarcados e
Arquitetura de Computadores; Sistemas Operacionais; Redes; Bancos de Dados;
Engenharia de Software; DevOps/Observabilidade (Prometheus); Programação
(C++/Python).

**Licença:** MIT (`LICENSE` e `pyproject.toml`).

**Público-alvo e usuários:** equipe de instrumentação e bancada de LNA,
operadores de campanhas de caracterização, equipe de DevOps/observabilidade
e pesquisadores que analisam dados térmicos/elétricos.

**Interfaces e contratos:** firmware Arduino enviando JSON por serial
115200 baud; publicador TCP no Raspberry (`0.0.0.0:5556`, heartbeats a cada
3 s); listener no host com `/metrics` Prometheus (porta 9090); PostgreSQL
(`sensor_readings`, `sensor_aggregates`, senha via `SENSOR_DB_PASSWORD`);
arquivos NDJSON por dia; `settings.toml`; CLI
`arduino-sensors-stream` (`deploy-arduino`, `deploy-raspberry`,
`stop-raspberry`, `listen`); ferramentas `tools/log_stream.py`,
`tools/merge_days.py`, `tools/deploy_prod.py`, `tools/aggregate_day.py`,
`tools/analyze_day.py`, `tools/plot_day.py`.

**Riscos e restrições:** dependência de acesso SSH ao Pi e de `arduino-cli`;
o período de campanha pode ser longo (gravação contínua e espaço em disco);
medições de saúde são indicativas; segredo do banco deve ficar em variável de
ambiente.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class Settings {
        +dict arduino
        +dict raspberry
        +dict sensors
        +dict database
        +dict streaming
    }
    class ArduinoDeployer {
        +install_libraries()
        +deploy(sketch)
    }
    class RaspberryDeployer {
        +deploy_payload()
        +deploy_arduino(config)
        +start_server(config)
        +stop_server()
    }
    class SerialJSONReader {
        +read()
    }
    class DHT11Reader
    class INA3221Reader
    class PayloadServer {
        +run()
        +build_health()
    }
    class TCPPublisher {
        +start()
        +publish(reading)
        +heartbeat()
    }
    class LocalRecorder {
        +record(reading)
    }
    class SensorStreamApp {
        +start()
        +stop()
    }
    class TCPReceiver {
        +connect()
        +receive()
    }
    class WindowAccumulator
    class WindowAggregator {
        +add(reading)
        +flush()
    }
    class PostgresStorage {
        +insert_raw(reading)
        +upsert_aggregate(window)
    }
    class MetricsServer {
        +serve()
    }
    ArduinoDeployer --> Settings
    RaspberryDeployer --> Settings
    PayloadServer --> SerialJSONReader
    SerialJSONReader <|-- DHT11Reader
    SerialJSONReader <|-- INA3221Reader
    PayloadServer --> TCPPublisher
    PayloadServer --> LocalRecorder
    SensorStreamApp --> TCPReceiver
    SensorStreamApp --> WindowAggregator
    SensorStreamApp --> MetricsServer
    WindowAggregator --> WindowAccumulator
    WindowAggregator --> PostgresStorage
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Operador / instalador | UC-01 Gravar firmware e configurar sensores do Arduino | sketch `lna_case` e bibliotecas DHT/INA instaladas |
| Operador | UC-02 Implantar payload no Raspberry Pi | payload atualizado e serviço iniciado (`--skip-arduino` preserva sketch) |
| Arduino / Raspberry | UC-03 Adquirir leituras e publicar em tempo real | leituras JSON com `health` enviadas por TCP com heartbeat |
| Operador / sistema | UC-04 Gravar dados no host e backup local no Pi | NDJSON no host + gravação redundante no pendrive |
| Operador | UC-05 Fundir dias e analisar campanhas | dados sem duplicatas, tabelas/figuras e relatório |
| Operador / DevOps | UC-06 Monitorar métricas e persistir médias | `/metrics` no Prometheus e janelas no PostgreSQL |
| Operador | UC-07 Gerenciar serviço e recuperar falhas | unidades systemd ativas; porta serial reaberta após timeouts; deploy reinicia listener |
| Pesquisador | UC-08 Validar cadeia de alimentação do LNA | comparação com datasheet, limites e alertas de temperatura/tensão |

*Fluxo principal:* o Arduino amostra sensores a cada 1 s e envia JSON; o
payload no Pi agrega, verifica saúde, publica por TCP e grava localmente; o
listener no host recebe, grava NDJSON, expõe Prometheus e acumula janelas
para o PostgreSQL; ferramentas pós-processam as campanhas. *Exceções:* sem
leitura do serial por 20 s a porta é reaberta; sem cliente TCP o publisher
continua ativo e o heartbeat sinaliza atraso; se o host cair, o pendrive do
Pi mantém os dados e `merge_days.py` reconcilia; falta de senha do banco
aborta o deploy antes de parar o serviço. *Critério de sucesso:* métricas
disponíveis, dados persistidos em ambos os destinos e relatório de campanha
gerado.
:::

---

(bingo-skarab-ai)=
## BINGO_SKARAB_AI

:::{admonition} **BINGO_SKARAB_AI** — assistente de IA para o backend SKARAB
:class: attention dropdown
:icon: true

**Nome do Projeto:** `BINGO_SKARAB_AI` (SKARAB BINGO AI Assistant).

**Objetivo:** fornecer um assistente inteligente para analisar e compreender a
arquitetura, o firmware e os módulos Python do backend digital do BINGO
(SKARAB), com chat interativo, análise de código e controle de acesso.

**Métricas de qualidade de software:**

| Métrica | Valor |
|---|---|
| Estado | em uso interno (produção no container Docker) |
| Tamanho | 3 arquivos Python / ~1,1 mil linhas em `AI_agent/` (verificação 2026-12-16) |
| Testes | sem suíte de testes automatizada; CI verifica compilação |
| Qualidade estática | `compileall` no CI (`ci.yml`) |
| Documentação | README, `DEPLOYMENT.md`, `SETUP_GUIDE.md`, `warning.md`, `docker/README.md` |
| Infraestrutura | Docker + Gunicorn + Nginx; healthcheck no compose |

**Arquitetura:** backend Flask (`AI_agent/server.py`) com integração GitHub
OAuth (Authlib), sessões e proxy fixo; `ai_backend.py` encapsula o cliente do
serviço de LLM (DeepSeek API); `analyzer.py` percorre o repositório, usa `ast` e
expressões regulares para extrair funções/classes/documentação e gera
`project_analysis.json`, que serve de contexto para o assistente. A camada web
usa templates HTML/JS em `AI_agent/templates/`; o deploy é containerizado
(volumes read-only para `bitstream`, `src` e `Nota_tecnica_SKARAB`).

**Tech Stack:** Python; Flask 2.3.3; `requests`; `flask-cors`;
`python-dotenv`; Pygments; Gunicorn; Authlib; API DeepSeek; Docker Compose;
Nginx; HTML/JS.

**Hardware com interface com o projeto:** sem interface física; consome os
artefatos do backend SKARAB (bitstreams `.fpg`/`.slx`, `src`, nota técnica).

**Principais características:** análise de código com AST; chat interativo sobre
os arquivos do projeto; GitHub OAuth; métricas de uso de API/tokens; avisos de
custo/privacidade; deploy conteinerizado com healthcheck; integração em rede
Docker interna.

**Features planejadas:** suíte de testes; versionamento de pacote e
configuração; revisão de segurança (chaves de API, sessões); índice de
documentação/embeddings; ampliação da nota técnica e uso como ferramenta de
onboarding.

**Entrypoints:** `python AI_agent/server.py`; Gunicorn `server:app`;
`python AI_agent/analyzer.py` (gera `project_analysis.json`); `docker compose`
(`docker/docker-compose.yml`); scripts `docker/deploy.sh`.

**Dívida técnica:** sem suíte de testes automatizada (CI cobre compilação);
dependências antigas pinadas; documentação mista PT/EN; forte dependência de
serviço externo (DeepSeek) e custo por token; estado/uso em memória;
`.env.example` presente (segredo real não versionado).

**Repositório:** [BINGO-PB/BINGO_SKARAB_AI](https://github.com/BINGO-PB/BINGO_SKARAB_AI)
(**público**) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Inteligência Artificial
(LLM, embeddings, engenharia de prompt); Compiladores/Análise Estática
(AST/parsing); Engenharia de Software; Desenvolvimento Web (Flask, OAuth);
Segurança da Informação; DevOps (Docker/Nginx); Interação Humano-Computador.

**Licença:** MIT (`LICENSE` e `CITATION.cff`).

**Público-alvo e usuários:** membros da colaboração `BINGO-PB` que
desenvolvem/operam o backend SKARAB, novos colaboradores em *onboarding* e
administradores do serviço.

**Interfaces e contratos:** aplicação Flask servida por Gunicorn/Nginx;
autenticação GitHub OAuth restrita ao time `bingo-pb`; API DeepSeek
(`API_BASE_URL`/`API_KEY`) para chat e streaming; arquivo
`project_analysis.json` gerado pelo analisador AST/regex; volumes Docker
read-only para `bitstream/`, `src/` e `Nota_tecnica_SKARAB/`; endpoints de
árvore de arquivos, leitura/serviço de assets, logs, estatísticas de
uso/tokens e perguntas; healthcheck no Docker Compose.

**Riscos e restrições:** dependência de API externa paga (custo por token) e
de conectividade; ausência de suíte de testes automatizada; estado/sessões e
estatísticas em memória; dependências antigas; dados do projeto/SKARAB são
privados; segredos (`AI_agent/.env`) devem permanecer fora do git;
documentação mista PT/EN.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class FlaskApp {
        +index()
        +file_tree()
        +serve_assets(filename)
        +ask_question()
        +ask_question_stream()
        +logs()
        +stats_endpoint()
    }
    class Auth {
        +auth_login()
        +auth_callback()
        +auth_logout()
        +auth_me()
    }
    class ProjectAnalyzer {
        +analyze_python_file(path)
        +analyze_tex_file(path)
        +analyze_text_file(path)
        +analyze_directory(path)
        +analyze_project()
        +save_analysis(file)
    }
    class ProjectAnalysis {
        +dict files
        +dict functions
        +dict classes
        +str documentation
    }
    class AIAssistant {
        +load_analysis()
        +read_file_content(path)
        +find_relevant_file(query)
        +prepare_context(query, files)
        +build_prompt(query, context)
        +query_ai(query)
        +query_ai_stream(query)
    }
    class DeepSeekAPI {
        +chat(messages)
        +stream(messages)
    }
    class UsageStats {
        +tokens_in
        +tokens_out
        +requests
    }
    class DockerDeploy {
        +compose()
        +healthcheck()
    }
    class GitHubOAuth
    FlaskApp --> Auth
    Auth --> GitHubOAuth
    FlaskApp --> AIAssistant
    FlaskApp --> ProjectAnalysis
    FlaskApp --> UsageStats
    ProjectAnalyzer --> ProjectAnalysis
    AIAssistant --> ProjectAnalysis
    AIAssistant --> DeepSeekAPI
    AIAssistant --> UsageStats
    FlaskApp --> DockerDeploy
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Membro BINGO-PB | UC-01 Autenticar com GitHub OAuth | acesso liberado apenas para o time autorizado; sessão criada |
| Administrador / dev | UC-02 Analisar o repositório SKARAB | `project_analysis.json` com funções, classes e documentação extraídas |
| Membro BINGO-PB | UC-03 Navegar árvore, arquivos e nota técnica | arquivos do backend/bitstream/documentação servidos em modo leitura |
| Membro BINGO-PB | UC-04 Perguntar ao assistente (com/sem streaming) | resposta contextualizada sobre o código/firmware, com citações de arquivos |
| Membro BINGO-PB | UC-05 Consultar uso de tokens/API e logs | métricas e logs visíveis para controle de custo |
| Administrador | UC-06 Implantar/atualizar com Docker Compose | containers saudáveis, healthcheck OK e volumes read-only |
| Usuário | UC-07 Ver avisos de custo/privacidade | alerta exibido antes/durante o uso |

*Fluxo principal:* o membro autentica via GitHub, seleciona arquivos ou faz
uma pergunta; o `AIAssistant` carrega `project_analysis.json`, seleciona
trechos relevantes, monta o contexto/prompt e consulta a API DeepSeek,
retornando a resposta (ou stream) e registrando uso. *Exceções:* falha de
autenticação bloqueia a área; indisponibilidade/cota da API externa retorna
erro ao usuário; arquivos muito grandes são truncados; segredos nunca são
incluídos no repositório. *Critério de sucesso:* resposta correta com
contexto do projeto, acesso restrito e custo rastreável.
:::

---

(pyfieldfox)=
## pyFieldFox

:::{admonition} **pyFieldFox** — automação de testes de receptor RF FieldFox N9912A
:class: attention dropdown
:icon: true

**Nome do Projeto:** `pyFieldFox` (pacote Python `pyFieldFox`, CLI
`pyfieldfox`/`uirapuru-tests`).

**Objetivo:** automatizar campanhas de teste de receptores RF com o
analisador de espectro **Keysight FieldFox N9912A via SCPI (LAN)**:
medições de VSWR, S21 e Spectrum Analysis, com campanhas declarativas em JSON,
instrumento simulado, catálogo de componentes, armazenamento CSV/JSON,
relatórios e figuras.

**Métricas de qualidade de software:** versão `1.0.0`; Python ≥ 3.10;
21 arquivos Python / ~11,4 mil linhas em `src/`; ~124 funções/classes de teste
unitário (`pytest`/`unittest`); licença **MIT** (`LICENSE`); `ruff`/`black`
configurados; CI no GitHub Actions (`ci.yml`).

**Arquitetura:** aplicação Python em camadas simples: cliente SCPI com
transporte TCP (`SCPIClient`, `SocketTransport`), construtor de comandos
(`SCPICommandBuilder`), modo simulador (`SimulatedInstrument`), modelo de
campanha/etapas (`Campaign`, `CampaignStep`, `CampaignRunner`,
`MeasurementConfig`), medições e resultados (`Measurements`, `VSWRResult`,
`S21Result`, `SpectrumResult`, `YFactorResult`), persistência/relatórios
(`data_storage`, `report`, `figures`, `analysis`), catálogo de componentes
(`PartsBook`), layout Mermaid e painel/notebooks (ipywidgets).

**Tech Stack:** Python ≥ 3.10; `typer` + `click`; `numpy`, `matplotlib`;
SCPI sobre socket TCP; JSON/CSV; Jupyter/ipywidgets; `pytest`, `black`.

**Hardware com interface com o projeto:** Keysight FieldFox N9912A (LAN,
porta SCPI 5025); simulador interno (`src/fieldfox_sim.py`) para operar sem
hardware.

**Principais características:** CLI com execução etapa a etapa; campanhas
JSON parametrizáveis (faixa, RBW/VBW, pontos, detector, tempo/sweeps);
simulador e verificação de comandos SCPI; catálogo `data/parts.json`;
diagrama Mermaid do layout; fusão de datasets por componente; relatórios e
quatro figuras automáticas; notebooks de campanha/painel.

**Features planejadas:** ampliar cobertura de testes; publicação do pacote;
integração com o fluxo de campanhas do Uirapuru/Controle e Automação;
revisão de entrypoints e documentação.

**Entrypoints:** `python -m src.main` (e `src/main.py`), `pyfieldfox`,
`uirapuru-tests`, `src/fieldfox_sim.py`, notebooks em `notebooks/`.

**Dívida técnica:** dependências de notebook não fazem parte do runtime
principal; muitos arquivos de dados/figuras gerados localmente; documentação
ainda concentrada em README/plan.

**Repositório:** [BINGO-PB/pyFieldFox](https://github.com/BINGO-PB/pyFieldFox)
(**público**) · branch padrão `main`.

**Competências necessárias (Ciência da Computação):** Programação e
Estruturas de Dados; Redes de Computadores (TCP/SCPI); Sistemas Operacionais;
Engenharia de Software (testes, campanhas declarativas); Computação
Científica/Processamento de Sinais (RF, VSWR, S21, espectro); Visualização e
IHC (painéis/notebooks).

**Licença:** **MIT** (`LICENSE`, `pyproject.toml` e `CITATION.cff`).

**Público-alvo e usuários:** engenheiros e operadores de RF/instrumentação
do BINGO-PB, equipe de bancada do Uirapuru e estudantes de medições de
instrumentação.

**Interfaces e contratos:** comandos SCPI sobre socket TCP; configuração
`config.ini`; campanhas JSON em `campaigns/*.json`; catálogo
`data/parts.json`; resultados CSV + metadados JSON; relatórios/figuras;
CLIs e notebooks.

**Riscos e restrições:** dependência de hardware FieldFox ou do simulador;
variação de tempo de aquisição por etapa; perda de dados se a sessão for
interrompida sem persistência; dados de campanha podem ser grandes.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class SCPIConfig {
        +str host
        +int port
        +float timeout
    }
    class Transport {
        <<protocol>>
        +send(command)
        +recv()
    }
    class SocketTransport
    class SCPIClient {
        +query(command)
        +write(command)
        +check_errors()
    }
    class SimulatedInstrument {
        +query(command)
        +write(command)
    }
    class SCPICommandBuilder
    class Campaign {
        +list steps
        +dict metadata
        +from_json(path)
    }
    class CampaignStep {
        +str label
        +str kind
        +MeasurementConfig config
    }
    class CampaignRunner {
        +run()
        +run_step(step)
        +stop()
    }
    class MeasurementConfig {
        +float start_hz
        +float stop_hz
        +float duration_sec
        +int sweeps
    }
    class Measurements {
        +vswr(config)
        +s21(config)
        +spectrum(config)
        +yfactor(config)
    }
    class VSWRResult
    class S21Result
    class SpectrumResult
    class YFactorResult
    class PartsBook {
        +load(path)
        +find(label)
    }
    class DataStorage
    class Report
    class Figures
    SocketTransport ..|> Transport
    SCPIClient --> Transport
    SCPIClient --> SCPICommandBuilder
    SCPIClient --> SimulatedInstrument
    Campaign --> CampaignStep
    CampaignStep --> MeasurementConfig
    CampaignRunner --> Campaign
    CampaignRunner --> Measurements
    Measurements --> SCPIClient
    Measurements --> VSWRResult
    Measurements --> S21Result
    Measurements --> SpectrumResult
    Measurements --> YFactorResult
    CampaignRunner --> DataStorage
    CampaignRunner --> Report
    CampaignRunner --> Figures
    CampaignRunner --> PartsBook
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Engenheiro de RF / operador | UC-01 Configurar sessão e conectar ao FieldFox | conexão SCPI validada (real ou simulada) |
| Operador | UC-02 Carregar/definir campanha declarativa | etapas, faixas, RBW/VBW e janelas de aquisição carregadas |
| Operador | UC-03 Executar medição VSWR/S21/espectro/Y-factor | resultados persistidos em CSV/JSON com metadados |
| Operador | UC-04 Executar campanha etapa a etapa | troca de cabos controlada, fila de etapas e critérios passa/falha |
| Analista | UC-05 Gerar relatório e figuras | relatório JSON/texto e figuras automáticas |
| Analista | UC-06 Fundir/comparar datasets por componente | tabela comparativa e seleção de melhor/pior resultado |
| Desenvolvedor | UC-07 Operar sem instrumento físico | simulador FieldFox e verificação de comandos SCPI |
| Operador | UC-08 Visualizar layout da observação | diagrama Mermaid e painel ipywidgets |

*Fluxo principal:* carregar configuração/campanha, conectar ao instrumento
(ou simulador), executar cada etapa com aquisição configurada, persistir
resultados e gerar relatório/figuras. *Exceções:* timeout/erro SCPI é
registrado e pode reprovar a etapa; ausência de instrumento usa o simulador;
interrupção do operador oferece continuar/pular/abortar. *Critério de
sucesso:* campanha concluída com resultados persistidos, relatório e
critérios de aceite avaliados.
:::

---

(subsistemas-e-projetos-relacionados)=
## Subsistemas e projetos relacionados

- **CalibrationUnit4Callisto** — subsistema de hardware/firmware integrado ao
  [CallistoSpectrometer](#callistospectrometer) (Arduino, relés RY1–RY4,
  Peltier, comandos seriais).
- **SKARAB_Dev / ferramenta de campo** — subsistema de controle e aquisição
  descrito em [UirapuruTelescope](#uirapurutelescope) (Python 2.7 +
  `casperfpga` + `make`).
- **SKARAB stacks e docs** — `BINGO-PB/skarab_stacks` e `BINGO-PB/skarab_docs`
  (públicos): containers de desenvolvimento e documentação do hardware SKARAB.
- **bingoPCAPS** — contém modelos e resultados de simulação eletromagnética
  em Ansys AEDT/HFSS
  (`cornetauirapuru`), não um software de rede nem a aplicação “paperless-AI”;
  deve ser reclassificado/arquivado fora da área de projetos de software.
- **pyFieldFox** — tem ficha própria acima ([pyFieldFox](#pyfieldfox)).

(gnsstools4astro)=
### GNSStools4Astro

:::{admonition} **GNSStools4Astro** — dados GNSS/RINEX para radioastronomia
:class: attention dropdown
:icon: true

**Nome do Projeto:** `GNSStools4Astro` (`gnsstools4astro`; companion do
RadioSkySimSuite).

**Objetivo:** baixar dados RINEX (OBS/NAV) de estações GNSS, extrair
satélites e construir tracks a partir de efemérides de transmissão, estimar
PSD/EIRP e link budget por constelação para avaliar sinais GNSS de interesse
radioastronômico.

**Métricas de qualidade de software:** `0.1.0`, Python 3.11–3.14; ~9 arquivos
de teste / 65 funções `test_*`; `pytest`, `ruff`, `mypy`; licença MIT.

**Arquitetura:** DDD/ports-and-adapters seguindo o tech stack do
RadioSkySim: domínio (`satellite`, `rinex`, `signal`, `station`,
`link_budget`, `analytic_psd`, `constellations`), aplicação/ports,
infraestrutura e CLI `gnss4astro`; integração opcional com
`radioskysims-core`/`radioskysims-sources` para banco e download.

**Tech stack e interfaces:** Python ≥ 3.11; Pydantic, httpx, Astropy/
Skyfield, xarray/NumPy; RINEX OBS/NAV, efemérides de transmissão, catálogo
GNSS (`signals.json`/`gnss_norad.json`); pacote `gnsstools4astro`.

**Repositório e situação:** [`BINGO-PB/GNSStools4Astro`](https://github.com/BINGO-PB/GNSStools4Astro)
(público, branch padrão `main`, com `LICENSE` MIT e `CITATION.cff`) e
submódulo do RadioSkySim.

**Diagrama UML (alto nível):**

```mermaid
classDiagram
    class RinexRequest {
        +str station
        +date start
        +date end
        +RinexVersion version
    }
    class RinexDownloadService {
        +download_obs(request)
        +download_nav(request)
    }
    class RinexReader {
        +read_obs(path)
        +read_nav(path)
    }
    class BroadcastEphemeris
    class Satellite {
        +str norad_id
        +str constellation
    }
    class RinexSatelliteManager {
        +for_station(station, date, cache)
        +download_nav()
        +download_obs()
        +build(time_range, freq_range)
        +estimate_link_budget(obs_path)
    }
    class RinexAssembled {
        +Dataset tracks
        +Dataset signals
    }
    class SignalEstimator {
        +estimate(constellation)
    }
    class EstimateLinkBudgetUseCase {
        +summarize(estimates)
    }
    class GNSS4AstroCLIUseCases {
        +run()
    }
    RinexDownloadService --> RinexRequest
    RinexDownloadService --> RinexReader
    RinexReader --> BroadcastEphemeris
    RinexSatelliteManager --> RinexDownloadService
    RinexSatelliteManager --> Satellite
    RinexSatelliteManager --> RinexAssembled
    SignalEstimator --> RinexAssembled
    EstimateLinkBudgetUseCase --> SignalEstimator
    GNSS4AstroCLIUseCases --> RinexSatelliteManager
```

**Casos de uso:**

| Ator | Caso de uso | Resultado esperado |
|---|---|---|
| Cientista / operador | UC-01 Baixar RINEX de uma estação | arquivos OBS/NAV baixados ou recuperados do cache |
| Cientista | UC-02 Gerar tracks de satélites | `RinexAssembled` com posições/tempos por satélite |
| Cientista | UC-03 Estimar PSD/EIRP e link budget | resumo por banda/constelação para avaliar interferência |
| Desenvolvedor | UC-04 Executar CLI `gnss4astro` | pipeline reproduzível em lote |
| RadioSkySimSuite | UC-05 Consumir tracks/sinais GNSS | fontes GNSS integradas à simulação de TOD |

*Fluxo principal:* baixar/ler RINEX, propagar efemérides com Skyfield,
montar tracks e sinais e estimar link budget/PSD, com cache local.
*Exceções:* estação/RINEX indisponível usa cache ou retorna erro de
download; integração opcional com RadioSkySim degrada se o pacote não
estiver presente. *Critério de sucesso:* tracks e estimativas reproduzíveis
para o intervalo solicitado.
:::

(repositorios-dos-projetos)=
## Repositórios dos projetos

Os 10 projetos do portfólio têm repositórios públicos na organização
`BINGO-PB`, com licença, `CITATION.cff`, badges e CI/CD. A tabela completa,
com links, visibilidade, branch padrão e licença, está em
[Repositórios](07_sincronizacao_repositorios.md).

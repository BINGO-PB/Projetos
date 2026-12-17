---
title: pyCallistoSpectrometer — callisto_reborn
author: Equipe BINGO-PB
---

# pyCallistoSpectrometer — `callisto_reborn`

## Visão geral

Substitui o daemon C original dos receptores **e-Callisto** por um **daemon
Python assíncrono**, mantendo a compatibilidade do protocolo serial e dos
arquivos de configuração legados (`callisto.cfg`, `scheduler.cfg`,
`frqXXXXX.cfg`). O software é organizado em **arquitetura hexagonal**
(`domain` / `application` / `ports` / `adapters`), escreve os produtos em
**FITS** e **HDF5** com cabeçalhos definidos a partir de templates JSON e, de
forma opcional, publica cada quadro por **ZeroMQ PUB** para pipelines a jusante
(BINGO/KUNLUN) e *viewers* em tempo real.

O `callisto_reborn` é a metade de **hardware**: a **Calibration Unit** em Arduino
(também reescrita/reverse-engineered) que comuta, por relés e Peltier, entre
**céu, antena A2 (referência fria), fonte morna e fonte quente**, dando ao
receptor a referência necessária para a calibração.

## Funcionalidades

- **Daemon** — `callisto --config <arquivo>`; runtime assíncrono que valida o
  *handshake* serial e recusa entrar em RUNNING se o hardware não responde
  (motivo no `callisto.log`).
- **Modos de medição** — Stop/idle, **calibração (2)**, **gravação contínua (3)**
  e **OV — spectral overview (8)**, além dos códigos de foco/FPU (LHCP, RHCP,
  polarizações lineares, fontes de ruído de 10 a 30 dB ENR, Peltier, gases
  criogênicos).
- **Escritores** — FITS e HDF5 com cabeçalhos gerados de
  `docs/fitsheader.json` e `docs/hdf5atrrbs.json`.
- **Streaming** — `ZmqPublisher` (PUB) com *frame layout* documentado; exemplo
  de cliente GUI (`examples/zmq_viewer.py`, PyQt5 + pyqtgraph).
- **Agendamento** — scheduler compatível com os `scheduler.cfg` legados.
- **Unidade de calibração (hardware)** — matriz de relés RY1–RY4
  (`Sky`, `Antenna A2 – Cold`, `Hot`, `Warm`), comandos `Tcold`, `Tsky`,
  `Twarm`, `Thot`, `Pheat`/`Pcool`/`Poff`, `con0`/`con1`, `Tnom`, `Ttol`, `UR`,
  `tcu`, `U28`, `V?`, `RESET`; comunicação 9600 8N1.

## Planejado / pendente

- **API HTTP/REST** (`src/callisto/api/`) — diretório reservado para uso futuro.
- **Notebooks científicos** — previstos na estrutura, ainda vazios.
- **Firmware da Calibration Unit** — o `.hex` queimado estava corrompido; há
  uma versão corrigida obtida por *reverse engineering*
  (`calibration_fixed.bin/.hex`), com `cal_working.md` documentando os comandos
  que respondem.
- Integrar a comutação da unidade de calibração ao caminho da aplicação (no
  legado isso vivia em um `TCPSerialClient`).

## Tech stack

| Camada | Tecnologias |
|---|---|
| Software | Python ≥ 3.10; `pyserial` + `pyserial-asyncio`; Pydantic v2 / pydantic-settings; `pyzmq` (extra); astropy; h5py; NumPy; pytest |
| Arquitetura | Hexagonal (`domain`/`application`/`ports`/`adapters`), com fachadas de compatibilidade no topo do pacote |
| Produtos | FITS e HDF5 com templates JSON de cabeçalho; *stream* ZeroMQ PUB |
| Hardware | Arduino (C++): `Calibration_Unit.ino`, `CtrlRelais_V1.ino`; conversão/RE de firmware em Python (`extract_hex.py`, `reverse_engineering.py`) |
| Instrumento | Receptor e-Callisto, faixa 45–870 MHz, FI2 10,7 MHz, LO 27 MHz |

## Maturidade

O pacote declara **1.0.0** e `Development Status :: 5 - Production/Stable`
(MIT), com **13 arquivos de teste / 25 funções** e 21 commits — ou seja,
**estável e completo no escopo do daemon**, embora a suíte seja pequena para o
rótulo de *Production/Stable*.

O lado de hardware está **validado em bancada**: a tabela de relés e os comandos
de calibração funcionam conforme o `cal_working.md`. O que resta é o firmware
corrigido (o original está corrompido) e a integração do comutador ao fluxo de
observação.

## Arquitetura

```mermaid
flowchart LR
    CFG["callisto.cfg + scheduler.cfg + frqXXXXX.cfg"] --> DAEMON
    CLI["CLI - callisto --config"] --> DAEMON
    TCP["porta de controle TCP"] --> DAEMON
    DAEMON["daemon callisto - Python asyncio<br/>hexagonal: domain, application, ports, adapters"]
    DAEMON -->|"serial 9600 8N1"| REC["receptor e-Callisto"]
    CAL["Calibration Unit - Arduino<br/>reles RY1-RY4 e Peltier"] -->|"Sky / Cold / Warm / Hot"| REC
    DAEMON --> FITS[("FITS")]
    DAEMON --> H5[("HDF5")]
    DAEMON -->|"ZeroMQ PUB"| CONS["pipelines BINGO / KUNLUN e viewer PyQt"]
```

## Licença e repositório

Licença **GPL-3.0-only**. Repositório público
[`BINGO-PB/CallistoSpectrometer`](https://github.com/BINGO-PB/CallistoSpectrometer)
(branch padrão `master`), com CI. Ficha completa em
[Software Projects](index.md#callistospectrometer).

## UML de alto nível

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

## Casos de uso

| Ator | Caso de uso principal | Saída |
|---|---|---|
| Operador / cientista | Iniciar daemon e validar handshake | receptor em execução ou recusa logada |
| Agendador | Executar modos de medição (idle/cal/contínuo/OV) | varreduras no horário previsto |
| Operador / cientista | Adquirir e gravar espectro | FITS/HDF5 com cabeçalho válido |
| Operador | Gerar overview pontual/contínuo | pontos `OVSItem` |
| Pipeline BINGO/KUNLUN | Consumir stream ZeroMQ | frames em tempo real |
| Operador de bancada | Controlar Calibration Unit | comutação Sky/Cold/Warm/Hot e relés/Peltier |
| Suporte | Diagnosticar config/hardware | relatório `--verify-config`/`--verify-hw` |
| Operador remoto | Controlar aquisição via TCP | start/stop/overview/quit |

*Fluxo:* carregar configuração/agenda, validar serial, programar receptor e
entregar cada varredura aos escritores/ZMQ. *Exceções:* sem resposta do
receptor o daemon não entra em RUNNING e registra o motivo; CalU depende
do firmware corrigido. *Sucesso:* produto FITS/HDF5 válido e/ou stream ZMQ
recebido no modo programado.

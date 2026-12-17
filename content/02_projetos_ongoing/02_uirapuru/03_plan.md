# Plano — Análise do Backend Digital (Uirapuru / SKARAB)

> Integra a análise do backend digital ao projeto Uirapuru. O backend é a SKARAB
> (CASPER, Virtex-7 XC7VX690T, mezanino ADC4x3G): digitaliza a banda de 375 MHz
> (DDC ~1120 MHz) e emite o espectrômetro como *stream* SPEAD por 40 GbE.

## Objetivo

Caracterizar o espectrômetro SKARAB e validar ponta-a-ponta o *stack* Uirapuru
(SPEAD → `uirapuru_acquire`/`uirapuru_record` → SDHDF) usando sinais sintéticos
gerados por um **USRP N200 + GNU Radio**, controlado por script Python dirigido
por arquivo de configuração.

## Decisões alinhadas (ciclo atual)

| Escolha | Decisão |
|---|---|
| Escopo | Caracterização do backend **+** validação ponta-a-ponta |
| Fonte do sinal | USRP N200 + GNU Radio (script Python config-driven) |
| Plano de frequências | Banda de 375 MHz em torno de ~1120 MHz (DDC) |
| Matriz de teste | decimação ∈ {4, 8} × n_fft ∈ {1024, 2048, 4096, 8192} |
| Híbridos | Combinações de **polarização** (X, Y, circular) |
| Sinais prioritários | L2C, tom gaussiano (leakage), shot noise |
| Entregáveis | Notebooks Jupyter + scripts GNU Radio reutilizáveis |
| Arquivo de configuração | TOML |
| Shot noise | Poisson na amplitude (estatística de contagem) |
| Geração do L2C | Digital (GNU Radio) |
| Tabela de `freq_bin` | Confirmar no design `.fpg` antes de fixar |

## Contexto original (requisitos do sinal)

- gerar um flow gnuradio para controlar um ettus usrp n200 via script python configurado com arquivo que contem blocos de sinais.
    - cada bloco de sinal contem frequencia central, sampling frequency e estrutura do sinal para ser transmitido, alem de configurações do hw.
    - cada bloco tem uma indicação do tempo que deve rodar
    - todos os blocos podem ser colocados em loop com controle de tempo.
    - Sinal L2C e E5 
    - Tom gaussiano de largura equivalente ao freq_bin do backend com frequencia deslocada do sinal do bloco por um freq_bin
    - Amplitude do sinal na metade da amplitude do satelite
    - ruido termico
    - shot noise

- este sinal deverá alimetar a skarab em diferentes configurações de decimação, n_fft e combinações diferentes de híbridos

---

## Etapa 0 — Levantamento dos parâmetros da SKARAB

Levantar do *design* FPGA (mapa de registradores / `.fpg`) os valores que fixam
o **freq_bin** por configuração, pois todo o teste (largura e offset do tom
gaussiano) depende dele.

- `f_s,ADC` = 3 GSps (mezanino ADC4x3G).
- `f_s,efetivo` = `f_s,ADC` / decimação (a confirmar com o DDC ~1120 MHz do INPE).
- `freq_bin` = `f_s,efetivo` / n_fft.

✅ **Alinhado**
- Confirmar a fórmula exata de `f_s,efetivo` no design atual (`.fpg`) **antes** de fixar a tabela.

🔗 **Decisões a alinhar nesta etapa**
- Tabela de `freq_bin` para cada par (decimação, n_fft) da matriz — fixar como referência única do teste (após a confirmação do `.fpg`).
- Polarizações disponíveis: quais entradas de radiômetro correspondem a X, Y e circular no pseudo-correlator.

## Etapa 1 — Gerador de sinal (GNU Radio + USRP N200)

Implementar o *flow* GNU Radio dirigido por arquivo de configuração com **blocos
de sinal**; cada bloco tem:

- frequência central, *sampling frequency*, estrutura do sinal e config de HW;
- duração própria;
- possibilidade de loop com controle de tempo.

Sinais a implementar (prioritários): **L2C**, **tom gaussiano** (largura =
`freq_bin`, deslocado de +1 `freq_bin` em relação ao sinal do bloco) e **shot
noise**.

✅ **Alinhado**
- Formato do arquivo de configuração: **TOML**.
- Shot noise: **Poisson na amplitude** (estatística de contagem).
- L2C: **gerado digitalmente no GNU Radio**.

🔗 **Decisões a alinhar nesta etapa**
- Estrutura exata de cada bloco (campos obrigatórios/opcionais, defaults).
- Parâmetros do shot noise (taxa/nível e como mapear para amplitude).
- Níveis de amplitude: referência "amplitude do satélite" e atenuação para o tom (metade) — como calibrar?

## Etapa 2 — Caminho de RF e calibração de nível

Definir o caminho físico USRP → SKARAB e a referência de amplitude, garantindo
que o tom entre com a amplitude pretendida (metade da amplitude do satélite) e
que o nível não sature o ADC.

🔗 **Decisões a alinhar nesta etapa**
- Atenuação/ganho entre USRP e entrada da SKARAB (valores e quem valida).
- Referência de amplitude: tensão (dBm) na entrada do ADC ou valor digital pós-DDC?
- Procedimento de verificação de saturação/linearidade antes da varredura.

## Etapa 3 — Matriz de varredura da SKARAB

Varredura **decimação ∈ {4, 8} × n_fft ∈ {1024, 2048, 4096, 8192} × polarização
∈ {X, Y, circular}** (2 × 4 × 3 = 24 configurações), com cada sinal prioritário.

🔗 **Decisões a alinhar nesta etapa**
- Rodar as 24 combinações completas ou um subconjunto prioritário?
- Tempo de integração por configuração e número de repetições (estatística).
- Ordem da varredura e automação (um único script que percorre a matriz?).

## Etapa 4 — Caracterização do backend (métricas)

Para cada configuração, medir:

- **Resolução espectral**: `freq_bin` medido vs. teórico.
- **Leakage entre canais**: resposta ao tom gaussiano deslocado de +1 `freq_bin`
  (largura e cauda espectral, rejeição fora do canal).
- **Faixa dinâmica / linearidade**: amplitude do tom vs. resposta do espectrômetro.
- **Ruído (shot noise)**: nível de fundo e estatística do espectro integrado.

🔗 **Decisões a alinhar nesta etapa**
- Métricas quantitativas e tolerâncias de aceite (ex.: leakage < −X dB no canal vizinho).
- Critério de reprodutibilidade (quantas capturas por ponto, janelas de tempo).

## Etapa 5 — Validação ponta-a-ponta do *stack* Uirapuru

Alimentar a SKARAB com os sinais sintéticos e percorrer o *stack*: SPEAD →
`uirapuru_acquire` → `uirapuru_record` → **SDHDF**, conferindo que o produto
final contém o sinal injetado.

🔗 **Decisões a alinhar nesta etapa**
- Quais produtos validar (espectro integrado, cabeçalho/proveniência, hashes)?
- Definir um *golden dataset* (sinal + configuração) para regressão.
- Onde as capturas de validação serão armazenadas.

## Etapa 6 — Entregáveis e registro

- **Notebooks Jupyter** de análise (caracterização + validação).
- **Scripts GNU Radio reutilizáveis** (config-driven).

🔗 **Decisões a alinhar nesta etapa**
- Onde versionar os artefatos (repositório Uirapuru? branch `dev`? caminho sob `/share`?).
- Convenção de nomes para scripts, configs e notebooks.

## Riscos e dependências

- Disponibilidade do USRP N200 (proprietário LABMET) e da SKARAB operacional.
- Níveis de potência/atenuação entre USRP e SKARAB.
- `freq_bin` exato depende do clock/DDC da SKARAB (Etapa 0).
- Ambientes distintos: ferramenta de campo Python 2.7 vs. aplicações Python 3.11+.

## Próximo ponto de decisão

Alinhar a **Etapa 1** (estrutura do bloco no TOML + parâmetros do shot noise +
referência de amplitude) e a **Etapa 2** (atenuação USRP → SKARAB). A Etapa 0
depende da confirmação do `.fpg` — agendar a leitura do mapa de registradores.
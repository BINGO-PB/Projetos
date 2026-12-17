---
title: BINGO Software Factory
short_title: Software Factory
---

# Software Factory

:::{admonition} **Proposta**
:class: important

A **Software Factory** é um projeto institucional que estrutura a produção de
software científico da colaboração **BINGO-PB** como frente de formação, pesquisa
e extensão em **Ciência da Computação**. A proposta é criar uma parceria
estável entre a equipe de radioastronomia e os docentes/estudantes do curso,
com processo de engenharia de software explícito, portfólio de projetos reais e
infraestrutura compartilhada.
:::

## Contexto

O radiotelescópio **BINGO** (Baryon Acoustic Oscillations from Integrated
Neutral Gas Observations) é um esforço científico Brasil–China com forte base
em Campina Grande. O grupo **BINGO-PB** mantém
um ecossistema de software que cobre a cadeia completa de operação e análise:
simulação do céu, aquisição de RF, espectrômetros, controle do telescópio,
formato de dados e instrumentação de calibração.

> Veja a apresentação do panorama geral (15/12/2026) [aqui](https://bingo-pb.github.io/Presentations/)



| Indicador | Valor |
|---|---|
| Projetos e subsistemas mapeados | 14 entradas (10 projetos de software + 4 subsistemas/relacionados) |
| Projetos de código ativos | 10 |
| Repositórios no GitHub (BINGO-PB) | 34 (23 públicos, 11 privados, 1 arquivado) — verificação 2026-12-17 |
| Projetos do portfólio com repositório público | 10 de 10 |

A organização `BINGO-PB` no GitHub reúne atualmente 34 repositórios
(bibliotecas, aplicações, documentação e infraestrutura), 23 públicos e 11
privados (além de 1 arquivado). Todos os 10 projetos do portfólio têm
repositório **público** na organização, com licença, `CITATION.cff`, badges e
CI/CD. A tabela atualizada está em
[Repositórios](02_software_projects/07_sincronizacao_repositorios.md) e a
revisão das fichas em
[Revisão das Fichas](02_software_projects/08_revisao_fichas.md).

### Projetos mapeados na apresentação

O conjunto de software é composto por **dez projetos de software** e quatro
entradas relacionadas (subsistemas, companion e simulação eletromagnética):

| # | Projeto | Papel na cadeia | Ficha detalhada |
|---|---|---|---|
| 1 | Callisto | aplicação para controle e aquisição de dados do expectrômetro callisto, escrita em python puro a partir do código tradicional distribuído em debian, com novas funcionalidades, segurança, logging, formatos de dados e preservação das funções legadas. | [CallistoSpectrometer](02_software_projects/index.md#callistospectrometer) |
| 2 | ADSB | recepção e decodificação ADS-B / monitoramento de tráfego com persistência de dados em banco de dados postgresql e ferramentas de visualização | [ADS-B Receiver](02_software_projects/index.md#ads-b-receiver) |
| 3 | ArduinoSensorsStream | controle, aquisição e streaming de sensores analógicos e digitais conectados em uma placa arduino controlada por um raspberry na caixa de recepção. | [ArduinoSensorsRemote](02_software_projects/index.md#arduinosensorsremote) |
| 4 | RadioHorn | controlador para radiotelescópios amadores com interface natual para backends que produzem stremas de dados em formato `xarray` , com ferramentas de planejamento, visualização, acesso a bases de dados científicas e manipulação de dados científicos, voltado para aplicação em projetos educacionais | [RadioHorn](02_software_projects/index.md#radiohorn) |
| 5 | RFSTREAM | controle e aquisição RF baseada em dispositivos backend do tipo software defined radio | [rfstream](02_software_projects/index.md#rfstream-minicorneta) |
| 6 | RadioSkySimSuite | aplicação científica em adioastronomia para simulação realistas do céu de rádio e geração de TOD, manipulação de mapas e ferramentas de processamento digital. | [RadioSkySimSuite](02_software_projects/index.md#radioskysimsuite) |
| 7 | BINGO_SDHDF | formato e persistência HDF5/SDHDF modelada a partir do formato SDHDF da CSIRO | [BINGO_SDHDF](02_software_projects/index.md#bingo-sdhdf) |
| 8 | Uirapuru | controle, aquisição e operação do telescópio | [UirapuruTelescope](02_software_projects/index.md#uirapurutelescope) |
| 9 | bingoPCAPS | modelos e resultados de simulação eletromagnética em Ansys AEDT/HFSS (`cornetauirapuru`); não é projeto de software | ver nota em [Software Projects](02_software_projects/index.md#subsistemas-e-projetos-relacionados) |
| 10 | CalibrationUnit4Callisto | unidade de calibração (subsistema do Callisto) | [CallistoSpectrometer](02_software_projects/index.md#callistospectrometer) |
| 11 | Skarab_Dev | controle e aquisição via SKARAB com injeção de sinais modelados via matlab/simulink e gnuradio e controle de loop conpleto de aquisição para testes de desenvolvimento de pipeline | [UirapuruTelescope](02_software_projects/index.md#uirapurutelescope) |
| 12 | GNSSTools4Astro | processamento de dados orbitais e sinais de satélites GNSS, companion do RadioSkySimSuite: download RINEX, tracks por efemérides, PSD/EIRP e link budget. | [GNSStools4Astro](02_software_projects/index.md#gnsstools4astro) |
| 13 | BINGO_SKARAB_AI | assistente de IA para o backend SKARAB desenvolvido em colaboração com Jiajun Zhang | [BINGO_SKARAB_AI](02_software_projects/index.md#bingo-skarab-ai) |
| 14 | pyFieldFox | automação de testes de receptor RF com FieldFox N9912A via SCPI (VSWR, S21, espectro, campanhas JSON, simulador, relatórios); licença MIT | [pyFieldFox](02_software_projects/index.md#pyfieldfox) |



:::{admonition} **Desafio atual**
:class: note

O software é hoje escrito majoritariamente por pesquisadores e estudantes de
Física/Engenharia, com dedicação intermitente e alta rotatividade. Os projetos
possuem boa qualidade técnica e documentação rica, mas convivem com:

- dívida técnica acumulada e migrações incompletas (ex.: Python 2.7 → 3.11+);
- cobertura de testes desigual e padrões de qualidade heterogêneos;
- documentação e contratos de interface ainda em consolidação;
- dificuldade de onboarding de novos colaboradores;
:::

## Conceito: o que é a BINGO Software Factory

A Software Factory é ao mesmo tempo **uma metodologia** e **um espaço
institucional**. Ela não propõe criar um novo conjunto de produtos, e sim
organizar a colaboração em torno dos projetos que já existem, com:

1. **um processo de fábrica** — porteira única de entrada, ciclo de vida
   definido, padrões de qualidade verificáveis e rituais de acompanhamento
   ([The Factory](01_the_factory.md));
2. **um portfólio vivo** — fichas de projeto com objetivo, arquitetura, *tech
   stack*, *hardware*, *entrypoints*, dívida técnica e competências necessárias
   ([Software Projects](02_software_projects/index.md));
3. **infraestrutura compartilhada** — DevOps, banco de dados e automação de
   controle/operação do telescópio
   ([Infrastructure](03_infrastructure/00_index.md)).

```mermaid
flowchart LR
    SF["Software Factory"]
    TF["The Factory<br/>processo, qualidade e governança"]
    SP["Software Projects<br/>portfólio científico"]
    IN["Infrastructure<br/>devops, banco, automação"]
    CC["Curso de Ciência da Computação<br/>docentes + estudantes"]
    AST["Equipe BINGO-PB<br/>demanda científica e hardware"]

    CC -->|"formação, problemas e orientação"| SF
    AST -->|"requisitos, dados e operação"| SF
    SF --> TF --> SP
    SF --> IN
    SP -.->|"software científico em produção"| AST
    IN -.->|"operação e dados"| AST
```

## Projeto institucional

### Objetivo geral

Consolidar uma fábrica de software científico de longo prazo que transforme o
ecossistema de software do BINGO-PB em um ambiente de **formação prática
regulada, produção de conhecimento e cooperação universidade–colaboração
científica**.

### Objetivos específicos

- Estruturar o **processo de desenvolvimento** (fluxo de trabalho, revisão de
  código, CI/CD, documentação e arquitetura) e aplicá-lo aos projetos.
- Mantenha um **portfólio** de projetos com escopo, entregáveis, métricas e
  responsáveis, alinhado às necessidades científicas do BINGO-PB.
- Criar **infraestrutura compartilhada** de CI/CD, ambientes reprodutíveis,
  banco de dados e automação da operação do Uirapuru.
- Oferecer **trilhas de formação** e problemas de projeto compatíveis com
  disciplinas, iniciação científica, trabalhos de conclusão de curso e bolsas
  de pesquisa/extensão.
- Estabelecer uma **parceria formal** com o curso de Ciência da Computação
  (UFCG, UEPB, IFPB), com governança, cronograma e indicadores.

### Justificativa

O estudo de um radiotelescópio de nova geração exige software de grande
complexidade: aquisição em tempo real, processamento de sinais, bancos de dados
científicos, catálogos, orquestração de hardware heterogêneo e visualização
interativa. São problemas reais de engenharia de software, sistemas
distribuídos, arquitetura de computadores, redes, bancos de dados e computação
científica — exatamente o núcleo do curso de Ciência da Computação.

Para o curso, a parceria oferece:

- **problemas reais, com usuários e dados reais**, o que aumenta a motivação e
  a profundidade dos trabalhos;
- **um laboratório vivo** de práticas modernas de engenharia de software;
- **infraestrutura e dados** já operacionais (servidores, SKARAB, repositórios,
  conjuntos de dados HDF5/FITS);
- **visibilidade científica** e possibilidade de cooperação em publicações e
  projetos de financiamento.

Para o BINGO-PB, a parceria oferece:

- **continuidade e capacidade de desenvolvimento** além da disponibilidade
  típica do corpo científico;
- **disciplina de engenharia** (testes, revisão, CI, documentação);
- **formação de mão de obra** qualificada para operar e evoluir o software.

### Escopo

**Inclui:**

- projetos de software do portfólio BINGO-PB (aquisição, formato de dados,
  simulação, operação, instrumentação, ferramentas);
- desenvolvimento, evolução, testes, documentação e manutenção;
- infraestrutura de DevOps, banco de dados e automação de operação;
- atividades formativas e de divulgação (palestras, workshops, encontros).


### Modalidades de participação

| Modalidade | Como se encaixa | Exemplos de trabalho |
|---|---|---|
| Iniciação científica (PIBIC/PIBITI) | 1 ou 2 bolsistas tutorados por docente + liderança técnica | refatoração, testes, CLI, documentação |
| Trabalho de Conclusão de Curso (TCC) | tema de médio prazo, com entrega pública | arquitetura, banco de dados, automação |
| Projeto de disciplina | problema delimitado em um semestre | módulos de software, integração, testes |
| Extensão/P&D | projeto institucional com plano de entregas | infraestrutura, operação, portfólio |
| Estágio / voluntariado | acompanhamento contínuo | sprint backlog, code review, suporte |
| Desenvolvedores | equipe com maior grau de maturidade e competências acumuladas | coordenação dentro do time |
| Engenheiro de Software | professores e membros com maior senioridade | líderes de times |
| Arquiteto de Software | professores e membros com maior senioridade | discutem e definem diretrizes, alinhamento de requisitos interoperacionais |

### Público-alvo

Estudantes e docentes de **Ciência da Computação** (e cursos correlatos:
Sistemas de Informação, Engenharia da Computação, Ciência de Dados) com
interesse em software científico, sistemas distribuídos, computação de alto
desempenho, dados e infraestrutura.

## Governança e organização

| Papel | Responsabilidade |
|---|---|
| **Coordenação docente** | orientação acadêmica, vínculo curricular/bolsas, qualidade formativa |
| **Liderança técnica BINGO-PB** | priorização, arquitetura, revisão técnica e aceite |
| **Orientadores/professores** | supervisão de TCC/IC/projetos e mentorias temáticas |
| **Squad de estudantes** | desenvolvimento, testes, documentação, revisão por pares |
| **Contraparte científica** | requisitos, dados, validação de domínio e uso do software |
| **Mentor de infraestrutura/DevOps** | ambientes, CI/CD, redes, bancos, observabilidade |

> Institucionalização como parceria interinstitucional e coordenação colegiada realizada por comitê com um membro de cada unidade acadêmica/curso, representante da colaboração BINGO e representante do squad.

**Decisões:** registradas em ADR (Architecture Decision Records) nos
repositórios; decisões de escopo e prioridade no conselho da fábrica, com
representação docente e da colaboração.

**Canais e rituais:**

- reunião semanal de sincronização (status, impedimentos, próximos passos);
- demonstração quinzenal (incremento utilizável);
- revisão de código obrigatória antes de qualquer integração;
- quadros de projeto e issues no GitHub como fonte única de verdade.

## Formação de parceria

### O que a Software Factory oferece

- **Portfólio de projetos reais**, com fichas técnicas e problemas bem
  delimitados ([Software Projects](02_software_projects/index.md)).
- **Ambiente de desenvolvimento padronizado** (Python 3.10+, `uv`,
  `pyproject.toml`, `ruff`, `mypy`, `pytest`, CI no GitHub Actions, documentação
  em `mkdocs`/MyST, cabeçalhos de licença e ADRs).
- **Base de infraestrutura**: servidores `bingo-01` e `bingo-02`, redes locais,
  SKARAB, bancos PostgreSQL e conjuntos de dados científicos.
- **Mentoria técnica** da equipe BINGO-PB e dos docentes envolvidos.
- **Espaço para resultados acadêmicos**: relatórios, artigos, apresentações e
  materiais didáticos.
- **Reconhecimento e rastreabilidade**: participação registrada em ADRs,
  releases e publicações (quando aplicável).

### O que se propõe ao curso/instituição

- **Reconhecimento institucional** da Software Factory como projeto de
  cooperação (ensino, pesquisa e extensão).
- **Docentes orientadores** para projetos de IC, TCC e disciplinas.
- **Espaço curricular** para projetos integradores e atividades práticas.
- **Acesso a problemas reais** e possibilidade de bolsas via editais
  institucionais e agências de fomento.
- **Formalização de cooperação** (convênio/termo de parceria) para uso de
  infraestrutura, propriedade intelectual e publicação.

### Modelo de cooperação

```mermaid
flowchart TB
    E["Etapa 1 — Articulação<br/>apresentação aos docentes e alinhamento"]
    P["Etapa 2 — Projeto piloto<br/>1-2 projetos, 1 docente, 2-4 estudantes"]
    C["Etapa 3 — Consolidação<br/>portfólio estável, disciplinas e bolsas"]
    E --> P --> C
    P -.->|"feedback e ajuste de escopo"| E
```

**Indicadores de sucesso (proposta inicial):**

| Indicador | Meta inicial |
|---|---|
| Projetos com repositório público na org BINGO-PB | 13 |
| Repositórios com CI verde (lint + tipos + testes) | 100% dos projetos em desenvolvimento |
| Cobertura de testes dos módulos novos | ≥ 60% (crescente) |
| Estudantes ativos por semestre | ≥ 8 |
| Projetos/tarefas concluídos por semestre | ≥ 6 |
| Documentação obrigatória (mkdocs/MyST) atualizada | 80% dos projetos ativos |

## Próximos passos

1. Apresentação da proposta
2. Definir projetos iniciais e um docentes coordenadores.
3. Formalizar a parceria e a governança (termo, calendário, infraestrutura).
4. Publicar/revisar as fichas de [Software Projects](02_software_projects/index.md)
   e abrir as primeiras *issues*.
5. Iniciar a operação de [The Factory](01_the_factory.md) e da
   [Infrastructure](03_infrastructure/00_index.md).

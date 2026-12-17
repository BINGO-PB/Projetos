---
title: Revisão das Fichas
short_title: Revisão das Fichas
---

# Revisão das fichas de projeto

As dez fichas de projeto em [Software Projects](index.md) seguem a mesma
estrutura mínima, acrescida dos campos necessários para planejamento,
governança e onboarding:

- nome, objetivo, métricas de qualidade de software, arquitetura, tech stack,
  hardware, principais características, features planejadas, entrypoints,
  dívida técnica, repositório e competências necessárias;
- licença, público-alvo, interfaces e contratos, riscos e restrições;
- diagrama UML de alto nível e discussão de casos de uso.

## Situação atual

| Aspecto | Situação |
|---|---|
| Repositórios dos 10 projetos | públicos na organização `BINGO-PB` |
| Licenças | GPL-3.0-only (`CallistoSpectrometer`), BSD-3-Clause (`BINGO_SDHDF`) e MIT para os demais |
| `CITATION.cff` | presente nos 10 repositórios de projeto |
| Badges | CI, licença e versão de Python nos READMEs |
| CI/CD | workflow em cada repositório de projeto |
| Diagramas e casos de uso | presentes em todas as fichas e capítulos resumidos |
| Submódulos do RadioSkySimSuite | públicos, com `LICENSE` MIT e URLs para `BINGO-PB` |

O detalhamento dos repositórios está em [Repositórios](07_sincronizacao_repositorios.md).

## Recomendações de manutenção

- Atualizar as métricas das fichas ao fim de cada entrega relevante,
  registrando a data da medição.
- Manter `CITATION.cff`, versão e licença alinhados ao `pyproject.toml` e ao
  `LICENSE` em cada release.
- Manter os workflows de CI verdes e ampliar a cobertura de testes onde ainda
  é incipiente (`BINGO_SKARAB_AI` e projetos em estágio inicial).
- Revisar as fichas semestralmente, incluindo repositórios, arquitetura,
  dívida técnica, riscos e competências necessárias.

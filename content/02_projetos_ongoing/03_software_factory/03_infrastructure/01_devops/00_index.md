---
title: DevOps
short_title: DevOps
---

# DevOps

Frente de infraestrutura das máquinas e serviços de apoio do BINGO-PB. O
levantamento atual da máquina `bingo-01` está em
[bingo-01](01_bingo_01.md).

## Objetivos

- Consolidar `bingo-01` e `bingo-02` como infraestrutura estável do grupo.
- Retirar serviços desnecessários e resolver conflitos de portas.
- Centralizar autenticação/autorização e distribuição de arquivos.
- Garantir backup, entrada HTTP única e observabilidade.

## Tarefas

:::{admonition} **1. Reestruturar `bingo-01` e `bingo-02`**
:class: important dropdown

- [ ] Desligar/retirar `jupyterhub` e serviços desnecessários.
- [ ] Resolver conflitos de portas (atualmente afetam `jupyterhub`,
  `bingodocs_ai` e `docker_skarab_bingo_ai` — provavelmente Nginx Proxy
  Manager).
- [ ] Revisar lista de serviços: `containerd`, `cron`, `docker`, `duplicati`,
  `jupyterhub`, `nfs-uirapuru`, `usermin`, `webmin`, `nfs-client.target`.
- [ ] Documentar hardware, kernel, distro, pacotes `apt`/`snap`, interfaces,
  `iptables` e DHCP.
- [ ] Verificar partições montadas e organização de `/src/bingo-01`.
:::

:::{admonition} **2. Home de usuário com automount/NFS**
:class: important dropdown

- [ ] Criar montagem de home de usuário via automount/NFS para padronizar o
  ambiente entre máquinas.
- [ ] Documentar procedimento de criação e remoção de usuários.
- [ ] Validar resiliência a falhas do servidor NFS.
:::

:::{admonition} **3. Senhas e autorização sincronizadas**
:class: important dropdown

- [ ] Gerenciamento de senhas e autorização sincronizado com banco de dados.
- [ ] Integração com `PAM`/`SSSD` e `OAuth` (GitHub).
- [ ] Login resiliente a falhas de conexão com o banco.
- [ ] Revisar grupos e permissões (`bingopb`).
:::

:::{admonition} **4. Pontos de montagem e distribuição de arquivos**
:class: important dropdown

- [ ] Estabelecer pontos de montagem e distribuição de arquivos na rede local
  (ex.: `/share`, compartilhamentos de dados e repositórios).
- [ ] Verificar aderência dos clones de trabalho aos repositórios públicos da
  organização `BINGO-PB` (ver
  [Repositórios](../../02_software_projects/07_sincronizacao_repositorios.md)).
- [ ] Definir política de acesso e quotas.
:::

:::{admonition} **5. Política de backups**
:class: important dropdown

- [ ] Aplicar política de backups (o que, onde, frequência, retenção).
- [ ] Integrar com `duplicati` ou solução equivalente.
- [ ] Testar restauração periodicamente e registrar o resultado.
:::

:::{admonition} **6. Porta de entrada HTTP com Nginx modular**
:class: important dropdown

- [ ] Unificar porta de entrada HTTP com **Nginx em container**.
- [ ] Configuração modular por serviço (reverse proxy + TLS).
- [ ] Aposentar configurações ad hoc do Nginx Proxy Manager.
:::

:::{admonition} **7. Telemetria e logs com Prometheus**
:class: important dropdown

- [ ] Implementar serviço de telemetria e logs com **Prometheus**.
- [ ] Coletar métricas das máquinas, containers e serviços.
- [ ] Definir alertas e dashboards mínimos; integrar com a frente de
  [Controle e automação](../03_control_automation.md).
:::

## Referências

- [Inventário e tarefas atuais da bingo-01](01_bingo_01.md)
- Repositório da organização:
  [BINGO-PB/DevOps](https://github.com/BINGO-PB/DevOps) (privado)

# Projeto Final — Fundamentos de Redes de Computadores (BSI 2026.02)

## 1. Identificação

- **Disciplina:** Fundamentos de Redes de Computadores — BSI 4º Período
- **Professor:** Alaelson Jatobá
- **Instituição:** Instituto Federal de Alagoas (IFAL) — Campus Maceió · Bacharelado em Sistemas de Informação
- **Grupo:** 1
- **Integrantes:** Bárbara Millena Moura Acioli, Kalline dos Santos Freitas, Vivian Costa Pontes, Vivian Natanaeli Lopes dos Santos

**Grupo 1** · Rede `192.168.26.16/28` (máscara `255.255.255.240`, broadcast `192.168.26.31`) · Domínio `grupo1.bsi-26-2.maceio.lab`

Rede virtualizada com 8 VMs Ubuntu Server 22.04 LTS distribuídas em 4 PCs do laboratório, em modo Placa em Ponte (Bridge), com IP estático, hostname e FQDN padronizados, `/etc/hosts` e os usuários das integrantes em todas as máquinas. A rede do grupo não tem gateway: as VMs se comunicam apenas entre si, dentro da sub-rede /28.

## 2. Integrantes e divisão do trabalho

| Integrante | Usuário Linux | PC | VMs | IPs | GitHub |
| --- | --- | --- | --- | --- | --- |
| Bárbara Acioli | `barbara.acioli` | PC1 | `g1-pc1-vm1`, `g1-pc1-vm2` | .17, .18 | `@barbaramacioli` |
| Vivian Santos | `vivian.santos` | PC2 | `g1-pc2-vm1`, `g1-pc2-vm2` | .19, .20 | `@vivski` |
| Kalline Freitas | `kalline.freitas` | PC3 | `g1-pc3-vm1`, `g1-pc3-vm2` | .21, .22 | `@Kally082` |
| Vivian Pontes | `vivian.pontes` | PC4 | `g1-pc4-vm1`, `g1-pc4-vm2` | .23, .24 | `@<usuario>` |

Cada integrante configura as 2 VMs do próprio PC, documenta essas VMs e envia as evidências ao repositório com a própria conta.

## 3. Sub-rede do Grupo 1

| Item | Valor |
| --- | --- |
| Endereço de rede | 192.168.26.16 |
| Máscara | 255.255.255.240 (/28) |
| Endereços úteis | 192.168.26.17 a 192.168.26.30 (14) |
| VMs do grupo | 192.168.26.17 a 192.168.26.24 |
| Endereços livres | 192.168.26.25 a 192.168.26.30 |
| Broadcast | 192.168.26.31 |
| Gateway / DNS | não há (resolução de nomes pelo `/etc/hosts`) |

## 4. Andamento

| Etapa | Descrição | Situação |
| --- | --- | --- |
| 1 | Planejamento de endereços, nomes e usuários | concluída |
| 2 | Instalação das VMs com OpenSSH Server | PC2 concluído |
| 3 | Atualização, `net-tools`, `traceroute` e script de validação (em NAT) | PC2 concluído |
| 4 | Usuários das integrantes nas 8 VMs | PC2 concluído |
| 5 | Placa em Ponte e IP estático (Netplan) | PC2 concluído |
| 6 | Hostname (FQDN) e `/etc/hosts` | PC2 concluído |
| 7 | Testes de ping, ssh e script de validação | em andamento (PC2 testado no PC do laboratório) |
| 8 | Documentação e evidências | em andamento |

## 5. Resumo do resultado

| Item | Situação |
| --- | --- |
| 8 VMs em Placa em Ponte com IP estático | pendente |
| FQDN e `/etc/hosts` nas 8 VMs | pendente |
| Usuários das integrantes nas 8 VMs | pendente |
| Ping entre todas as VMs (IP, apelido e FQDN) | pendente |
| SSH entre VMs de PCs diferentes | pendente |
| Script de validação sem `FALHOU` nas 8 VMs | pendente |

## 6. Documentação

**Comece por aqui:**

- [Passo a passo de configuração de um PC (PC2)](passo-a-passo-pc2.md): todos os comandos, respostas esperadas e capturas para configurar as 2 VMs de um computador, com links para a configuração das VMs dos outros 3 PCs
- [Roteiro de testes](roteiro-de-testes.md): comunicação entre a `g1-pc1-vm1` e a `g1-pc3-vm1` por ping, por nome e por SSH

**Relatórios por etapa:**

1. [Planejamento](01-planejamento.md) — endereçamento, nomes, usuários e topologia
2. [Criação das VMs](02-criacao-das-vms.md) — hardware e instalação do Ubuntu Server
3. [Usuários](03-usuarios.md) — criação dos usuários das integrantes
4. [Rede e Netplan](04-rede-netplan.md) — Placa em Ponte e IP estático
5. [Hostname e /etc/hosts](05-hostname-e-hosts.md) — nomes e resolução local
6. [Testes](06-testes.md) — ping, ssh, resolução de nomes e script de validação

## 7. Arquivos de configuração e evidências

- [`configs/hosts`](configs/hosts) — bloco do `/etc/hosts` usado nas 8 VMs
- [`configs/netplan/`](configs/netplan/) — arquivo Netplan de cada VM
- [`validacao/`](validacao/) — saída do `validacao-pf.sh` em cada VM
- [`imagens/`](imagens/) — capturas de tela

## 8. Topologia

![Topologia do Grupo 1](imagens/topologia-grupo1.png)
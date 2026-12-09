# 01 — Planejamento da rede do Grupo 1

Grupo 1 · Turma bsi-26-2 · Domínio `grupo1.bsi-26-2.maceio.lab`

## 1. Cálculo da sub-rede

A turma usa a rede `192.168.26.0/24`, dividida em sub-redes /28. O Grupo X usa a sub-rede `192.168.26.(16 × X)/28`. Para o Grupo 1: 16 × 1 = **16**.

| Item | Valor | Como foi obtido |
| --- | --- | --- |
| Prefixo | /28 | 28 bits de rede, 4 bits de host |
| Máscara | 255.255.255.240 | último octeto `11110000` = 240 |
| Endereços por sub-rede | 16 | 2^4 |
| Endereços úteis | 14 | 16 − rede − broadcast |
| Endereço de rede | 192.168.26.16 | 16 × 1 (último octeto `0001 0000`) |
| Primeiro útil | 192.168.26.17 | rede + 1 |
| Último útil | 192.168.26.30 | broadcast − 1 |
| Broadcast | 192.168.26.31 | rede + 15 (último octeto `0001 1111`) |
| Endereços usados (VM1–VM8) | .17 a .24 | 8 primeiros úteis |
| Endereços livres | .25 a .30 | 6 restantes |
| Gateway / DNS | não há | rede isolada do grupo |

A rede do grupo não tem roteador. Por isso as VMs não têm rota padrão (gateway) nem servidor DNS: elas se comunicam apenas entre si, dentro da /28, e não acessam a internet. A tradução de nomes é feita localmente pelo arquivo `/etc/hosts`.

## 2. Endereçamento e nomes

| VM | PC | Responsável | Hostname | Interface / modo | IP / máscara | FQDN |
| --- | --- | --- | --- | --- | --- | --- |
| VM1 | PC1 | Bárbara Acioli | g1-pc1-vm1 | enp0s3 · Bridge | 192.168.26.17/28 | g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab |
| VM2 | PC1 | Bárbara Acioli | g1-pc1-vm2 | enp0s3 · Bridge | 192.168.26.18/28 | g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab |
| VM3 | PC2 | Vivian Santos | g1-pc2-vm1 | enp0s3 · Bridge | 192.168.26.19/28 | g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab |
| VM4 | PC2 | Vivian Santos | g1-pc2-vm2 | enp0s3 · Bridge | 192.168.26.20/28 | g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab |
| VM5 | PC3 | Kalline Freitas | g1-pc3-vm1 | enp0s3 · Bridge | 192.168.26.21/28 | g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab |
| VM6 | PC3 | Kalline Freitas | g1-pc3-vm2 | enp0s3 · Bridge | 192.168.26.22/28 | g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab |
| VM7 | PC4 | Vivian Pontes | g1-pc4-vm1 | enp0s3 · Bridge | 192.168.26.23/28 | g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab |
| VM8 | PC4 | Vivian Pontes | g1-pc4-vm2 | enp0s3 · Bridge | 192.168.26.24/28 | g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab |

## 3. PCs físicos

| PC | Integrante | Computador | IP do Windows | Placa física usada na ponte |
| --- | --- | --- | --- | --- |
<<<<<<< HEAD
| PC1 | Bárbara Acioli | PC do laboratório  | <172.20.21.47> | Realtek PCIe GbE Family Controller |
| PC2 | Vivian Santos | PC do laboratório  | <172.20.21.42> | Realtek PCIe GbE Family Controller |
| PC3 | Kalline Freitas | PC do laboratório | <172.20.21.233> | Realtek PCIe GbE Family Controller |
| PC4 | Vivian Pontes | PC do laboratório  | <172.20.21.48> | Realtek PCIe GbE Family Controller  |       
=======

## 4. Bloco do `/etc/hosts` (igual nas 8 VMs)

Também disponível em [`configs/hosts`](configs/hosts).

```text
# Grupo 1 - bsi-26-2 - grupo1.bsi-26-2.maceio.lab
192.168.26.17    g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab    g1-pc1-vm1
192.168.26.18    g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab    g1-pc1-vm2
192.168.26.19    g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab    g1-pc2-vm1
192.168.26.20    g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab    g1-pc2-vm2
192.168.26.21    g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab    g1-pc3-vm1
192.168.26.22    g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab    g1-pc3-vm2
192.168.26.23    g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab    g1-pc4-vm1
192.168.26.24    g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab    g1-pc4-vm2
```

## 5. Usuários (iguais nas 8 VMs)

Formato `nome.sobrenome`, em minúsculas, sem acentos e sem espaços. A senha dos usuários foi combinada entre as integrantes e não é publicada neste repositório.

| Usuário | Integrante | Home | Shell |
| --- | --- | --- | --- |
| `administrador` | conta administrativa padrão do laboratório | /home/administrador | /bin/bash |
| `barbara.acioli` | Bárbara Acioli (PC1) | /home/barbara.acioli | /bin/bash |
| `vivian.santos` | Vivian Santos (PC2) | /home/vivian.santos | /bin/bash |
| `kalline.freitas` | Kalline Freitas (PC3) | /home/kalline.freitas | /bin/bash |
| `vivian.pontes` | Vivian Pontes (PC4) | /home/vivian.pontes | /bin/bash |

## 6. Estratégia de criação das VMs

Em cada PC, a primeira VM foi instalada a partir do ISO do Ubuntu Server 22.04.5 [(Roteiro 01)](https://github.com/alaelson/fnrc_bsi_2026.2/blob/main/material-consulta/01-instalacao-ubuntu-server.md) e preparada ainda em NAT, com pacotes, script de validação e usuários. A segunda VM do PC foi criada como **clone** da primeira [(Roteiro 07, seção 7.3)](https://github.com/alaelson/fnrc_bsi_2026.2/blob/main/material-consulta/07-reduzir-e-clonar-vms.md), com novos endereços MAC, e recebeu identidade própria: hostname, `machine-id` e chaves SSH [(Roteiro 07, seção 7.4)](https://github.com/alaelson/fnrc_bsi_2026.2/blob/main/material-consulta/07-reduzir-e-clonar-vms.md). Assim o Ubuntu foi instalado uma vez por PC, e não duas.


## 7. Topologia

### 7.1 Topologia física

![Topologia física do Grupo 1](imagens/topologia-grupo1.png)


### 7.2 Topologia lógica

```mermaid
flowchart LR
  SW(("Switch do laboratório<br/>segmento 192.168.26.16/28"))
  subgraph PC1 [PC1 · Bárbara]
    V1["g1-pc1-vm1<br/>.17"]
    V2["g1-pc1-vm2<br/>.18"]
  end
  subgraph PC2 [PC2 · Vivian Santos]
    V3["g1-pc2-vm1<br/>.19"]
    V4["g1-pc2-vm2<br/>.20"]
  end
  subgraph PC3 [PC3 · Kalline]
    V5["g1-pc3-vm1<br/>.21"]
    V6["g1-pc3-vm2<br/>.22"]
  end
  subgraph PC4 [PC4 · Vivian Pontes]
    V7["g1-pc4-vm1<br/>.23"]
    V8["g1-pc4-vm2<br/>.24"]
  end
  V1 & V2 & V3 & V4 & V5 & V6 & V7 & V8 --- SW
```

A rede do grupo (`192.168.26.16/28`) é um segmento lógico que trafega pelo mesmo switch físico da rede do laboratório (`172.20.20.0/22`). No modo Placa em Ponte, cada VM aparece no switch como um computador independente, com o próprio endereço MAC.

# 01 - Planejamento (Grupo 1)

## 1. Identificação

- Grupo: 1
- Integrantes: Bárbara Millena Moura Acioli, Kalline dos Santos Freitas, Vivian Costa Pontes, Vivian Natanaeli Lopes dos Santos
- Domínio: grupo1.bsi-26-2.maceio.lab

## 2. Endereçamento da sub-rede

| Item | Valor |
|:--|:--|
| Rede | 192.168.16.26/28 |
| Máscara | 255.255.255.240 |
| Endereços úteis | 192.168.26.17 – 192.168.26.30 |
| VMs | 192.168.26.17 – 192.168.26.24 |
| Livres | 192.168.26.25 – 192.168.26.30 |
| Broadcast | 192.168.26.31 |

## 3. Tabela de VMs

| VM | PC | Hostname | Interface / modo | IP / máscara | FQDN |
|:--:|:--:|:--|:--|:--|:--|
| VM1 | PC1 | g1-pc1-vm1 | enp0s3 · Bridge | 192.168.26.17/28 | g1-pc1-vm1.grupo0.bsi-26-2.maceio.lab |
| VM2 | PC1 | g1-pc1-vm2 | enp0s3 · Bridge | 192.168.26.18/28 | g1-pc1-vm2.grupo0.bsi-26-2.maceio.lab |
| VM3 | PC2 | g1-pc2-vm1 | enp0s3 · Bridge | 192.168.26.19/28 | g1-pc2-vm1.grupo0.bsi-26-2.maceio.lab |
| VM4 | PC2 | g1-pc2-vm2 | enp0s3 · Bridge | 192.168.26.20/28 | g1-pc2-vm2.grupo0.bsi-26-2.maceio.lab |
| VM5 | PC3 | g1-pc3-vm1 | enp0s3 · Bridge | 192.168.26.21/28 | g1-pc3-vm1.grupo0.bsi-26-2.maceio.lab |
| VM6 | PC3 | g1-pc3-vm2 | enp0s3 · Bridge | 192.168.26.22/28 | g1-pc3-vm2.grupo0.bsi-26-2.maceio.lab |
| VM7 | PC4 | g1-pc4-vm1 | enp0s3 · Bridge | 192.168.26.23/28 | g1-pc4-vm1.grupo0.bsi-26-2.maceio.lab |
| VM8 | PC4 | g1-pc4-vm2 | enp0s3 · Bridge | 192.168.26.24/28 | g1-pc4-vm2.grupo0.bsi-26-2.maceio.lab |


## 4. Bloco do /etc/hosts

# Grupo 1 - bsi-26-2 - grupo1.bsi-26-2.maceio.lab
| 192.168.26.17 | g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc1-vm1
| 192.168.26.18 | g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab | g1-pc1-vm2
| 192.168.26.19 | g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc2-vm1
| 192.168.26.20 | g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab | g1-pc2-vm2
| 192.168.26.21 | g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc3-vm1
| 192.168.26.22 | g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab | g1-pc3-vm2
| 192.168.26.23 | g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc4-vm1
| 192.168.26.24 | g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab | g1-pc4-vm2

## 5. Usuários

| Integrante | Usuário | Home | Shell |
|:--|:--|:--|:--|
| instalação | administrador | /home/administrador | /bin/bash |
| Bárbara | barbara.acioli | /home/barbara.acioli | /bin/bash |
| Kalline | kalline.freitas | /home/kalline.freitas | /bin/bash |
| Vivian Lopes | vivan.lopes | /home/vivan.lopes | /bin/bash |
| Vivian Pontes | vivian.pontes | /home/vivian.pontes | /bin/bash |


## 6. Topologia
### 6.1 Topologia física

### 6.2 Topologia lógica

## 7. Divisão de VMs

| Integrante | PC | VMs |
|:--|:--:|:--|
| Bárbara | PC1 | g1-pc1-vm1, g1-pc1-vm2 |
| Vivian Natanaeli | PC2 | g1-pc2-vm1, g1-pc2-vm2 |
| Kalline | PC3 | g1-pc3-vm1, g1-pc3-vm2 |
| Vívian Costa | PC4 | g1-pc4-vm1, g1-pc4-vm2 |
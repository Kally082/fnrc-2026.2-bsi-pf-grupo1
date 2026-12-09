# Roteiro de testes — Grupo 1

## Objetivo

Validar a comunicação por ping e SSH entre combinações das oito VMs dos quatro computadores físicos e executar o script de validação em cada VM. Não é necessário testar todas contra todas.

Rede: `192.168.26.16/28`; máscara: `255.255.255.240`; broadcast: `192.168.26.31`. Sem gateway e sem DNS; resolução local por `/etc/hosts`.

## 1. Identificação das máquinas

| PC | VM | Usuário | IP | FQDN |
|---|---|---|---|---|
| PC1 | `g1-pc1-vm1` | `barbara.acioli` | `192.168.26.17/28` | `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab` |
| PC1 | `g1-pc1-vm2` | `barbara.acioli` | `192.168.26.18/28` | `g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab` |
| PC2 | `g1-pc2-vm1` | `vivian.santos` | `192.168.26.19/28` | `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab` |
| PC2 | `g1-pc2-vm2` | `vivian.santos` | `192.168.26.20/28` | `g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab` |
| PC3 | `g1-pc3-vm1` | `kalline.freitas` | `192.168.26.21/28` | `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab` |
| PC3 | `g1-pc3-vm2` | `kalline.freitas` | `192.168.26.22/28` | `g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab` |
| PC4 | `g1-pc4-vm1` | `vivian.pontes` | `192.168.26.23/28` | `g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab` |
| PC4 | `g1-pc4-vm2` | `vivian.pontes` | `192.168.26.24/28` | `g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab` |

**Atenção:** confirme a distribuição dos IPs com o Netplan antes de executar. Os IPs .17 e .21 constam explicitamente do roteiro original; os demais seguem a sequência proposta na revisão anterior.

## 2. Preparação do ambiente (todos os PCs)

Em cada PC físico (PC1, PC2, PC3 e PC4):

1. Conecte o cabo de rede do laboratório e certifique-se de que os PCs participam da mesma rede local.
2. No VirtualBox, com cada VM desligada, acesse Configurações → Rede → Adaptador 1. Habilite a placa, escolha Placa em Ponte (Bridge), selecione a interface Ethernet do PC atual e confira se a opção Cabo conectado está marcada.
3. Ligue as duas VMs e entre no console de cada uma como `administrador`. Mantenha as oito VMs ligadas durante os testes.
4. Não execute os comandos abaixo no PowerShell/Windows; execute no terminal do Ubuntu de cada VM.

### 2.1. Conferir a configuração local das oito VMs

Em PC1/VM1, PC1/VM2, PC2/VM1, PC2/VM2, PC3/VM1, PC3/VM2, PC4/VM1 e PC4/VM2, separadamente, execute:

```bash
hostname
hostname -f
ip -c -4 addr show enp0s3
ip route
grep g1- /etc/hosts
systemctl is-active ssh
ss -ltn
```

| Comando | O que verifica | Resultado esperado |
|---|---|---|
| `hostname` | Nome configurado | Nome curto ou completo da própria VM |
| `hostname -f` | Nome completo resolvido | FQDN da própria VM conforme tabela |
| `ip -c -4 addr show enp0s3` | IPv4 da interface | IP próprio com `/28` e broadcast `.31` |
| `ip route` | Rota da rede | Rota direta para `192.168.26.16/28` pela interface; sem gateway padrão no ambiente final |
| `grep g1- /etc/hosts` | Mapeamentos locais | As oito associações IP/FQDN/nome curto; pode haver uma entrada local adicional |
| `systemctl is-active ssh` | Serviço SSH | `active` |
| `ss -ltn` | Portas TCP em escuta | Porta 22 disponível em endereço acessível pela rede |

Se `enp0s3` não existir, use `ip -br link` para identificar a interface correta e adapte os comandos. Se for preciso corrigir o Netplan, confira o nome do arquivo com `ls /etc/netplan/` antes de editar e aplicar.

![Conferencia local IP .23/28](/imagens/g1-pc4-vm1_netplan_ip.png)

### 2.2. Conferir os nomes

Em todas as VMs, confira se `/etc/hosts` contém as oito associações abaixo (preserve as entradas locais existentes):

```text
192.168.26.17 g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab g1-pc1-vm1
192.168.26.18 g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab g1-pc1-vm2
192.168.26.19 g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab g1-pc2-vm1
192.168.26.20 g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab g1-pc2-vm2
192.168.26.21 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab g1-pc3-vm1
192.168.26.22 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2
192.168.26.23 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab g1-pc4-vm1
192.168.26.24 g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2
```
![Conferir os nomes](/imagens/g1-pc4-vm1_hosts.png)
![/etc/hosts g1-pc1-vm1](/imagens/g1-pc1-vm1_etc_hosts.png)
![/etc/hosts g1-pc1-vm2](/imagens/g1-pc1-vm2_etc_hosts.png)
![/etc/hosts g1-pc2-vm2](/imagens/g1-pc2-vm2_etc_hosts.png)
![/etc/hosts g1-pc4-vm2](imagens/g1-pc4-vm2_hosts.png)
## 3. Combinações de comunicação

| Combinação | Máquina A | Máquina B |
|---|---|---|
| 1 | g1-pc1-vm1 | g1-pc3-vm2 |
| 2 | g1-pc1-vm2 | g1-pc2-vm1 |
| 3 | g1-pc2-vm2 | g1-pc4-vm1 |
| 4 | g1-pc3-vm1 | g1-pc4-vm2 |

Cada combinação é testada nos dois sentidos. Execute primeiro os pings e depois o SSH. Todos os comandos são executados no Ubuntu, não no Windows. Salve as evidências em `imagens/`.

## 4. Teste 1 — Comunicação via ping

### 4.1. Objetivo e preparação

O ping utiliza ICMP para verificar se a máquina de destino responde pela rede. O teste por IP verifica conectividade; o teste por nome curto e FQDN verifica também a resolução de nomes. O `getent hosts` consulta a resolução configurada no sistema; neste laboratório, ela utiliza `/etc/hosts`.

Todas as oito VMs devem estar ligadas em Bridge, com os IPs conferidos na seção 2. Execute os comandos no console local do Ubuntu como `administrador`, não no Windows nem dentro de uma sessão SSH. No destino, basta manter a VM ligada; não é necessário digitar um comando para responder ao ping.

Exemplo de resposta esperada de um ping:

```text
3 packets transmitted, 3 received, 0% packet loss
```

`-c 3` limita o envio a três solicitações. O tempo de resposta e o TTL podem variar. Caso haja perda, registre e investigue antes de marcar o teste como aprovado. Cada comando deve ser executado separadamente, aguardando seu término.

### 4.2. Ping 01 — g1-pc1-vm1 → g1-pc3-vm2

**Origem:** PC1, VM1 (`g1-pc1-vm1`). Responsável: `barbara.acioli`.

**Destino:** PC3, VM2 (`g1-pc3-vm2`), IP `192.168.26.22`. Responsável: `kalline.freitas`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC1, VM1 (`g1-pc1-vm1`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC1, VM1 (`g1-pc1-vm1`), no console local.

```bash
ping -c 3 192.168.26.22
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC1, VM1 (`g1-pc1-vm1`), no console local.

```bash
getent hosts g1-pc3-vm2
getent hosts g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.22` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC1, VM1 (`g1-pc1-vm1`), no console local.

```bash
ping -c 3 g1-pc3-vm2
```

**Resultado esperado:** O nome deve resolver para `192.168.26.22` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC1, VM1 (`g1-pc1-vm1`), no console local.

```bash
ping -c 3 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.22` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC1, VM1 (`g1-pc1-vm1`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc1-vm1_ping_g1-pc3-vm2.png`; se necessário, acrescente `_01`, `_02` ao nome.

### 4.3. Ping 02 — g1-pc1-vm2 → g1-pc2-vm1

**Origem:** PC1, VM2 (`g1-pc1-vm2`). Responsável: `barbara.acioli`.

**Destino:** PC2, VM1 (`g1-pc2-vm1`), IP `192.168.26.19`. Responsável: `vivian.santos`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC1, VM2 (`g1-pc1-vm2`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC1, VM2 (`g1-pc1-vm2`), no console local.

```bash
ping -c 3 192.168.26.19
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC1, VM2 (`g1-pc1-vm2`), no console local.

```bash
getent hosts g1-pc2-vm1
getent hosts g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.19` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC1, VM2 (`g1-pc1-vm2`), no console local.

```bash
ping -c 3 g1-pc2-vm1
```

**Resultado esperado:** O nome deve resolver para `192.168.26.19` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC1, VM2 (`g1-pc1-vm2`), no console local.

```bash
ping -c 3 g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.19` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC1, VM2 (`g1-pc1-vm2`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc1-vm2_ping_g1-pc2-vm1.png`; se necessário, acrescente `_01`, `_02` ao nome.

![Ping 02: g1-pc1-vm2 para g1-pc2-vm1 por IP, apelido e FQDN](imagens/g1-pc1-vm2_ping_g1-pc2-vm1.png)

### 4.4. Ping 03 — g1-pc2-vm1 → g1-pc1-vm2

**Origem:** PC2, VM1 (`g1-pc2-vm1`). Responsável: `vivian.santos`.

**Destino:** PC1, VM2 (`g1-pc1-vm2`), IP `192.168.26.18`. Responsável: `barbara.acioli`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC2, VM1 (`g1-pc2-vm1`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC2, VM1 (`g1-pc2-vm1`), no console local.

```bash
ping -c 3 192.168.26.18
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC2, VM1 (`g1-pc2-vm1`), no console local.

```bash
getent hosts g1-pc1-vm2
getent hosts g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.18` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC2, VM1 (`g1-pc2-vm1`), no console local.

```bash
ping -c 3 g1-pc1-vm2
```

**Resultado esperado:** O nome deve resolver para `192.168.26.18` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC2, VM1 (`g1-pc2-vm1`), no console local.

```bash
ping -c 3 g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.18` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC2, VM1 (`g1-pc2-vm1`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc2-vm1_ping_g1-pc1-vm2.png`; se necessário, acrescente `_01`, `_02` ao nome.

![Ping 03: g1-pc2-vm1 para g1-pc1-vm2 por IP, apelido e FQDN](imagens/g1-pc2-vm1_ping_g1-pc1-vm2.png)

### 4.5. Ping 04 — g1-pc2-vm2 → g1-pc4-vm1

**Origem:** PC2, VM2 (`g1-pc2-vm2`). Responsável: `vivian.santos`.

**Destino:** PC4, VM1 (`g1-pc4-vm1`), IP `192.168.26.23`. Responsável: `vivian.pontes`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC2, VM2 (`g1-pc2-vm2`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC2, VM2 (`g1-pc2-vm2`), no console local.

```bash
ping -c 3 192.168.26.23
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC2, VM2 (`g1-pc2-vm2`), no console local.

```bash
getent hosts g1-pc4-vm1
getent hosts g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.23` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC2, VM2 (`g1-pc2-vm2`), no console local.

```bash
ping -c 3 g1-pc4-vm1
```

**Resultado esperado:** O nome deve resolver para `192.168.26.23` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC2, VM2 (`g1-pc2-vm2`), no console local.

```bash
ping -c 3 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.23` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC2, VM2 (`g1-pc2-vm2`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc2-vm2_ping_g1-pc4-vm1.png`; se necessário, acrescente `_01`, `_02` ao nome.

### 4.6. Ping 05 — g1-pc3-vm1 → g1-pc4-vm2

**Origem:** PC3, VM1 (`g1-pc3-vm1`). Responsável: `kalline.freitas`.

**Destino:** PC4, VM2 (`g1-pc4-vm2`), IP `192.168.26.24`. Responsável: `vivian.pontes`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC3, VM1 (`g1-pc3-vm1`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC3, VM1 (`g1-pc3-vm1`), no console local.

```bash
ping -c 3 192.168.26.24
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC3, VM1 (`g1-pc3-vm1`), no console local.

```bash
getent hosts g1-pc4-vm2
getent hosts g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.24` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC3, VM1 (`g1-pc3-vm1`), no console local.

```bash
ping -c 3 g1-pc4-vm2
```

**Resultado esperado:** O nome deve resolver para `192.168.26.24` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC3, VM1 (`g1-pc3-vm1`), no console local.

```bash
ping -c 3 g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.24` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC3, VM1 (`g1-pc3-vm1`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc3-vm1_ping_g1-pc4-vm2.png`; se necessário, acrescente `_01`, `_02` ao nome.

### 4.7. Ping 06 — g1-pc3-vm2 → g1-pc1-vm1

**Origem:** PC3, VM2 (`g1-pc3-vm2`). Responsável: `kalline.freitas`.

**Destino:** PC1, VM1 (`g1-pc1-vm1`), IP `192.168.26.17`. Responsável: `barbara.acioli`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC3, VM2 (`g1-pc3-vm2`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC3, VM2 (`g1-pc3-vm2`), no console local.

```bash
ping -c 3 192.168.26.17
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC3, VM2 (`g1-pc3-vm2`), no console local.

```bash
getent hosts g1-pc1-vm1
getent hosts g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.17` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC3, VM2 (`g1-pc3-vm2`), no console local.

```bash
ping -c 3 g1-pc1-vm1
```

**Resultado esperado:** O nome deve resolver para `192.168.26.17` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC3, VM2 (`g1-pc3-vm2`), no console local.

```bash
ping -c 3 g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.17` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC3, VM2 (`g1-pc3-vm2`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc3-vm2_ping_g1-pc1-vm1.png`; se necessário, acrescente `_01`, `_02` ao nome.

### 4.8. Ping 07 — g1-pc4-vm1 → g1-pc2-vm2

**Origem:** PC4, VM1 (`g1-pc4-vm1`). Responsável: `vivian.pontes`.

**Destino:** PC2, VM2 (`g1-pc2-vm2`), IP `192.168.26.20`. Responsável: `vivian.santos`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC4, VM1 (`g1-pc4-vm1`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC4, VM1 (`g1-pc4-vm1`), no console local.

```bash
ping -c 3 192.168.26.20
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC4, VM1 (`g1-pc4-vm1`), no console local.

```bash
getent hosts g1-pc2-vm2
getent hosts g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.20` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC4, VM1 (`g1-pc4-vm1`), no console local.

```bash
ping -c 3 g1-pc2-vm2
```

**Resultado esperado:** O nome deve resolver para `192.168.26.20` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC4, VM1 (`g1-pc4-vm1`), no console local.

```bash
ping -c 3 g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.20` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC4, VM1 (`g1-pc4-vm1`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc4-vm1_ping_g1-pc2-vm2.png`; se necessário, acrescente `_01`, `_02` ao nome.

![Ping 07: g1-pc4-vm1 para g1-pc2-vm2 por IP, FQDN e apelido](imagens/g1-pc4-vm1_ping_g1-pc2-vm2.jpg)

### 4.9. Ping 08 — g1-pc4-vm2 → g1-pc3-vm1

**Origem:** PC4, VM2 (`g1-pc4-vm2`). Responsável: `vivian.pontes`.

**Destino:** PC3, VM1 (`g1-pc3-vm1`), IP `192.168.26.21`. Responsável: `kalline.freitas`.

**Passo 1 — Conferir a máquina de origem**

Onde executar: PC4, VM2 (`g1-pc4-vm2`), no console local.

```bash
hostname -f
```

**Resultado esperado:** g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab

**Passo 2 — Testar a comunicação pelo IP**

Onde executar: PC4, VM2 (`g1-pc4-vm2`), no console local.

```bash
ping -c 3 192.168.26.21
```

**Resultado esperado:** 3 pacotes recebidos, 0% de perda.

**Passo 3 — Verificar a resolução do nome curto e completo**

Onde executar: PC4, VM2 (`g1-pc4-vm2`), no console local.

```bash
getent hosts g1-pc3-vm1
getent hosts g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** Ambos devem apresentar o IP `192.168.26.21` associado ao destino.

**Passo 4 — Testar pelo nome curto**

Onde executar: PC4, VM2 (`g1-pc4-vm2`), no console local.

```bash
ping -c 3 g1-pc3-vm1
```

**Resultado esperado:** O nome deve resolver para `192.168.26.21` e apresentar 0% de perda.

**Passo 5 — Testar pelo FQDN**

Onde executar: PC4, VM2 (`g1-pc4-vm2`), no console local.

```bash
ping -c 3 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resultado esperado:** O nome completo deve resolver para `192.168.26.21` e apresentar 0% de perda.

**Passo 6 — Registrar a evidência:** tire prints no PC4, VM2 (`g1-pc4-vm2`) mostrando o hostname e os resultados. Salve como `imagens/g1-pc4-vm2_ping_g1-pc3-vm1.png`; se necessário, acrescente `_01`, `_02` ao nome.

![Ping 08: g1-pc4-vm2 para g1-pc3-vm1 por apelido, FQDN e IP](imagens/g1-pc4-vm2_ping_g1-pc3-vm1.jpg)

### 4.10. Diagnóstico complementar (não substitui o ping)

**Onde executar:** PC1, VM1, após testar PC3, VM2.

```bash
ip neigh show 192.168.26.22
```

O comando mostra a entrada de vizinhança IPv4, incluindo o MAC associado ao IP. Espera-se uma entrada válida com `lladdr`; `FAILED` ou `INCOMPLETE` persistente indica dificuldade de resolução ARP.

```bash
traceroute -n 192.168.26.22
```

Mostra os saltos até o destino sem resolver nomes. Espera-se um salto direto se houver resposta; a ausência de resposta ao traceroute, isoladamente, não significa que a comunicação falhou. Se a ferramenta não estiver instalada, registre a limitação.

## 5. Teste 2 — Comunicação via SSH

### 5.1. Preparação e funcionamento

SSH permite acessar o terminal de outra VM por conexão criptografada. Cada integrante usa seu próprio usuário, que deve existir na máquina de destino. Mantenha o console local de ambas as VMs aberto como `administrador`.

**Em todas as oito VMs**, execute:

```bash
systemctl status ssh --no-pager
ss -ltn
```

Espera-se serviço `active (running)` e porta TCP 22 em escuta em um endereço acessível pela rede. Se o serviço estiver instalado, mas inativo, execute `sudo systemctl start ssh` no destino e confira novamente. Se não estiver instalado, siga o roteiro oficial de instalação.

A sintaxe é `ssh usuario@destino`. O usuário é o da conta remota; o destino pode ser IP, nome curto ou FQDN. Basta uma conexão por direção. Os blocos abaixo usam o nome curto, como no passo a passo detalhado solicitado.

Na primeira conexão, o cliente pode perguntar se você confia na chave do servidor. Compare a impressão digital exibida com a chave consultada diretamente no destino (para ED25519, use o comando indicado). Se forem iguais, digite `yes` e pressione Enter. Se forem diferentes, interrompa e confira a identidade. Quando for solicitada a senha, digite a senha da conta no destino e pressione Enter; nenhum caractere aparecerá. Não registre senhas nos prints.

**Atenção:** após autenticar, você continua fisicamente no PC de origem, mas seus comandos passam a rodar na VM de destino. Não feche a sessão até que a outra integrante confirme o acesso no console local do destino. Execute uma direção de cada vez dentro de cada combinação.

![SSH ativo g1-pc1-vm1](/imagens/g1-pc1-vm1_ssh_status.png)
![SSH ativo g1-pc1-vm2](/imagens/g1-pc1-vm2_ssh_status.png)
![SSH ativo g1-pc2-vm2](/imagens/g1-pc2-vm2_ssh_status.png)
![SSH ativo g1-pc4-vm1](/imagens/g1-pc4-vm1_ssh_status.png)
![SSH ativo g1-pc4-vm2](/imagens/g1-pc4-vm2_ssh_status.png)
![SSH ativo g1-pc2-vm1](imagens/g1-pc2-vm1_ssh_status.png)

### 5.2. SSH 01 — g1-pc1-vm1 → g1-pc3-vm2

**Origem:** PC1, VM1 (`g1-pc1-vm1`), responsável `barbara.acioli`, IP `192.168.26.17`.

**Destino:** PC3, VM2 (`g1-pc3-vm2`), responsável `kalline.freitas`, IP `192.168.26.22`.

**Passo 1 — Conferir a origem.** Em PC1, VM1 (`g1-pc1-vm1`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC1, VM1 (`g1-pc1-vm1`):

```bash
ping -c 3 g1-pc3-vm2
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `kalline.freitas` executa em PC3, VM2 (`g1-pc3-vm2`), no console local:

```bash
id barbara.acioli
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `barbara.acioli` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `barbara.acioli` executa em PC1, VM1 (`g1-pc1-vm1`):

```bash
ssh barbara.acioli@g1-pc3-vm2
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `barbara.acioli` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc1-vm1:~$` para algo semelhante a `barbara.acioli@g1-pc3-vm2:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC1, VM1 (`g1-pc1-vm1`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab`, usuário `barbara.acioli` e sessão remota proveniente de `192.168.26.17` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_01_pc1_vm1_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `kalline.freitas` executa no console local de PC3, VM2 (`g1-pc3-vm2`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `barbara.acioli` em um terminal `pts/N`, vindo de `192.168.26.17` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.22:22  192.168.26.17:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_01_pc3_vm2_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC1, VM1 (`g1-pc1-vm1`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

### 5.3. SSH 02 — g1-pc1-vm2 → g1-pc2-vm1

**Origem:** PC1, VM2 (`g1-pc1-vm2`), responsável `barbara.acioli`, IP `192.168.26.18`.

**Destino:** PC2, VM1 (`g1-pc2-vm1`), responsável `vivian.santos`, IP `192.168.26.19`.

**Passo 1 — Conferir a origem.** Em PC1, VM2 (`g1-pc1-vm2`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC1, VM2 (`g1-pc1-vm2`):

```bash
ping -c 3 g1-pc2-vm1
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `vivian.santos` executa em PC2, VM1 (`g1-pc2-vm1`), no console local:

```bash
id barbara.acioli
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `barbara.acioli` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `barbara.acioli` executa em PC1, VM2 (`g1-pc1-vm2`):

```bash
ssh barbara.acioli@g1-pc2-vm1
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `barbara.acioli` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc1-vm2:~$` para algo semelhante a `barbara.acioli@g1-pc2-vm1:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC1, VM2 (`g1-pc1-vm2`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab`, usuário `barbara.acioli` e sessão remota proveniente de `192.168.26.18` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_02_pc1_vm2_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `vivian.santos` executa no console local de PC2, VM1 (`g1-pc2-vm1`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `barbara.acioli` em um terminal `pts/N`, vindo de `192.168.26.18` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.19:22  192.168.26.18:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_02_pc2_vm1_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC1, VM2 (`g1-pc1-vm2`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

![SSH 02 origem: barbara.acioli na g1-pc2-vm1](imagens/ssh_02_pc1_vm2_origem.png)

![SSH 02 destino: sessão vinda de 192.168.26.18 na g1-pc2-vm1](imagens/ssh_02_pc2_vm1_destino.png)

### 5.4. SSH 03 — g1-pc2-vm1 → g1-pc1-vm2

**Origem:** PC2, VM1 (`g1-pc2-vm1`), responsável `vivian.santos`, IP `192.168.26.19`.

**Destino:** PC1, VM2 (`g1-pc1-vm2`), responsável `barbara.acioli`, IP `192.168.26.18`.

**Passo 1 — Conferir a origem.** Em PC2, VM1 (`g1-pc2-vm1`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC2, VM1 (`g1-pc2-vm1`):

```bash
ping -c 3 g1-pc1-vm2
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `barbara.acioli` executa em PC1, VM2 (`g1-pc1-vm2`), no console local:

```bash
id vivian.santos
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `vivian.santos` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `vivian.santos` executa em PC2, VM1 (`g1-pc2-vm1`):

```bash
ssh vivian.santos@g1-pc1-vm2
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `vivian.santos` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc2-vm1:~$` para algo semelhante a `vivian.santos@g1-pc1-vm2:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC2, VM1 (`g1-pc2-vm1`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab`, usuário `vivian.santos` e sessão remota proveniente de `192.168.26.19` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_03_pc2_vm1_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `barbara.acioli` executa no console local de PC1, VM2 (`g1-pc1-vm2`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `vivian.santos` em um terminal `pts/N`, vindo de `192.168.26.19` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.18:22  192.168.26.19:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_03_pc1_vm2_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC2, VM1 (`g1-pc2-vm1`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

![SSH 03 origem: vivian.santos na g1-pc1-vm2](imagens/ssh_03_pc2_vm1_origem.png)
![SSH 03 destino: sessão vinda de 192.168.26.19 na g1-pc1-vm2](imagens/ssh_03_pc1_vm2_destino.png)

### 5.5. SSH 04 — g1-pc2-vm2 → g1-pc4-vm1

**Origem:** PC2, VM2 (`g1-pc2-vm2`), responsável `vivian.santos`, IP `192.168.26.20`.

**Destino:** PC4, VM1 (`g1-pc4-vm1`), responsável `vivian.pontes`, IP `192.168.26.23`.

**Passo 1 — Conferir a origem.** Em PC2, VM2 (`g1-pc2-vm2`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC2, VM2 (`g1-pc2-vm2`):

```bash
ping -c 3 g1-pc4-vm1
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `vivian.pontes` executa em PC4, VM1 (`g1-pc4-vm1`), no console local:

```bash
id vivian.santos
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `vivian.santos` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `vivian.santos` executa em PC2, VM2 (`g1-pc2-vm2`):

```bash
ssh vivian.santos@g1-pc4-vm1
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `vivian.santos` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc2-vm2:~$` para algo semelhante a `vivian.santos@g1-pc4-vm1:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC2, VM2 (`g1-pc2-vm2`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab`, usuário `vivian.santos` e sessão remota proveniente de `192.168.26.20` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_04_pc2_vm2_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `vivian.pontes` executa no console local de PC4, VM1 (`g1-pc4-vm1`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `vivian.santos` em um terminal `pts/N`, vindo de `192.168.26.20` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.23:22  192.168.26.20:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_04_pc4_vm1_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC2, VM2 (`g1-pc2-vm2`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

### 5.6. SSH 05 — g1-pc3-vm1 → g1-pc4-vm2

**Origem:** PC3, VM1 (`g1-pc3-vm1`), responsável `kalline.freitas`, IP `192.168.26.21`.

**Destino:** PC4, VM2 (`g1-pc4-vm2`), responsável `vivian.pontes`, IP `192.168.26.24`.

**Passo 1 — Conferir a origem.** Em PC3, VM1 (`g1-pc3-vm1`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC3, VM1 (`g1-pc3-vm1`):

```bash
ping -c 3 g1-pc4-vm2
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `vivian.pontes` executa em PC4, VM2 (`g1-pc4-vm2`), no console local:

```bash
id kalline.freitas
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `kalline.freitas` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `kalline.freitas` executa em PC3, VM1 (`g1-pc3-vm1`):

```bash
ssh kalline.freitas@g1-pc4-vm2
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `kalline.freitas` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc3-vm1:~$` para algo semelhante a `kalline.freitas@g1-pc4-vm2:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC3, VM1 (`g1-pc3-vm1`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab`, usuário `kalline.freitas` e sessão remota proveniente de `192.168.26.21` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_05_pc3_vm1_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `vivian.pontes` executa no console local de PC4, VM2 (`g1-pc4-vm2`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `kalline.freitas` em um terminal `pts/N`, vindo de `192.168.26.21` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.24:22  192.168.26.21:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_05_pc4_vm2_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC3, VM1 (`g1-pc3-vm1`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

### 5.7. SSH 06 — g1-pc3-vm2 → g1-pc1-vm1

**Origem:** PC3, VM2 (`g1-pc3-vm2`), responsável `kalline.freitas`, IP `192.168.26.22`.

**Destino:** PC1, VM1 (`g1-pc1-vm1`), responsável `barbara.acioli`, IP `192.168.26.17`.

**Passo 1 — Conferir a origem.** Em PC3, VM2 (`g1-pc3-vm2`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC3, VM2 (`g1-pc3-vm2`):

```bash
ping -c 3 g1-pc1-vm1
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `barbara.acioli` executa em PC1, VM1 (`g1-pc1-vm1`), no console local:

```bash
id kalline.freitas
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `kalline.freitas` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `kalline.freitas` executa em PC3, VM2 (`g1-pc3-vm2`):

```bash
ssh kalline.freitas@g1-pc1-vm1
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `kalline.freitas` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc3-vm2:~$` para algo semelhante a `kalline.freitas@g1-pc1-vm1:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC3, VM2 (`g1-pc3-vm2`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab`, usuário `kalline.freitas` e sessão remota proveniente de `192.168.26.22` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_06_pc3_vm2_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `barbara.acioli` executa no console local de PC1, VM1 (`g1-pc1-vm1`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `kalline.freitas` em um terminal `pts/N`, vindo de `192.168.26.22` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.17:22  192.168.26.22:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_06_pc1_vm1_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC3, VM2 (`g1-pc3-vm2`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

### 5.8. SSH 07 — g1-pc4-vm1 → g1-pc2-vm2

**Origem:** PC4, VM1 (`g1-pc4-vm1`), responsável `vivian.pontes`, IP `192.168.26.23`.

**Destino:** PC2, VM2 (`g1-pc2-vm2`), responsável `vivian.santos`, IP `192.168.26.20`.

**Passo 1 — Conferir a origem.** Em PC4, VM1 (`g1-pc4-vm1`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC4, VM1 (`g1-pc4-vm1`):

```bash
ping -c 3 g1-pc2-vm2
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `vivian.santos` executa em PC2, VM2 (`g1-pc2-vm2`), no console local:

```bash
id vivian.pontes
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `vivian.pontes` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `vivian.pontes` executa em PC4, VM1 (`g1-pc4-vm1`):

```bash
ssh vivian.pontes@g1-pc2-vm2
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `vivian.pontes` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc4-vm1:~$` para algo semelhante a `vivian.pontes@g1-pc2-vm2:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC4, VM1 (`g1-pc4-vm1`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab`, usuário `vivian.pontes` e sessão remota proveniente de `192.168.26.23` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_07_pc4_vm1_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `vivian.santos` executa no console local de PC2, VM2 (`g1-pc2-vm2`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `vivian.pontes` em um terminal `pts/N`, vindo de `192.168.26.23` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.20:22  192.168.26.23:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_07_pc2_vm2_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC4, VM1 (`g1-pc4-vm1`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

![SSH 07 origem: vivian.pontes na g1-pc2-vm2](imagens/ssh_07_pc4_vm1_origem.jpg)

### 5.9. SSH 08 — g1-pc4-vm2 → g1-pc3-vm1

**Origem:** PC4, VM2 (`g1-pc4-vm2`), responsável `vivian.pontes`, IP `192.168.26.24`.

**Destino:** PC3, VM1 (`g1-pc3-vm1`), responsável `kalline.freitas`, IP `192.168.26.21`.

**Passo 1 — Conferir a origem.** Em PC4, VM2 (`g1-pc4-vm2`), no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`.

**Passo 2 — Conferir conectividade.** Ainda em PC4, VM2 (`g1-pc4-vm2`):

```bash
ping -c 3 g1-pc3-vm1
```

Esperado: 0% de perda.

**Passo 3 — Conferir a conta e a identidade do destino.** A integrante `kalline.freitas` executa em PC3, VM1 (`g1-pc3-vm1`), no console local:

```bash
id vivian.pontes
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Esperado: UID/GID da conta `vivian.pontes` e fingerprint da chave ED25519 do destino. Compartilhe apenas a fingerprint pública para comparação. Se a conta não existir, corrija conforme o roteiro de usuários antes de continuar.

**Passo 4 — Iniciar a conexão.** A integrante `vivian.pontes` executa em PC4, VM2 (`g1-pc4-vm2`):

```bash
ssh vivian.pontes@g1-pc3-vm1
```

Se aparecer a confirmação da chave, compare com o passo 3 (mesmo tipo de chave) e digite `yes` apenas se corresponder. Informe a senha de `vivian.pontes` no destino, se solicitada. O prompt deve passar de `administrador@g1-pc4-vm2:~$` para algo semelhante a `vivian.pontes@g1-pc3-vm1:~$`.

**Passo 5 — Comprovar o acesso remoto.** Na mesma janela de PC4, VM2 (`g1-pc4-vm2`), agora dentro da sessão SSH, execute:

```bash
hostname -f
whoami
w
```

Esperado: FQDN `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab`, usuário `vivian.pontes` e sessão remota proveniente de `192.168.26.24` (a origem pode aparecer como nome resolvido). Tire o print `imagens/ssh_08_pc4_vm2_origem.png`. **Não digite exit ainda.**

**Passo 6 — Confirmar no destino.** Enquanto a sessão anterior estiver aberta, a integrante `kalline.freitas` executa no console local de PC3, VM1 (`g1-pc3-vm1`), como `administrador`:

```bash
w
ss -tn
```

Esperado: `w` mostra `vivian.pontes` em um terminal `pts/N`, vindo de `192.168.26.24` ou do nome correspondente. O `ss -tn` mostra uma conexão semelhante a:

```text
ESTAB  0  0  192.168.26.21:22  192.168.26.24:54321
```

A porta 54321 é ilustrativa; o valor real varia. Tire o print `imagens/ssh_08_pc3_vm1_destino.png` e avise a origem que a confirmação terminou.

**Passo 7 — Encerrar e confirmar retorno.** Em PC4, VM2 (`g1-pc4-vm2`), na janela da sessão SSH:

```bash
exit
```

Após o encerramento, execute no console local:

```bash
hostname -f
whoami
```

Esperado: `g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab` e `administrador`. Marque o resultado na seção 7.

## 6. Teste 3 — Script de validação

### 6.1. Objetivo e preparação

Executar o script oficial `validacao-pf.sh` individualmente nas oito VMs, para conferir os requisitos que ele efetivamente verifica. Não execute dentro de uma sessão SSH. Encerre as conexões do teste anterior e entre localmente como `administrador`.

**Limitação:** o script e suas instruções oficiais não foram fornecidos junto ao roteiro. O nome do arquivo vem da versão anterior. Os comandos de execução abaixo pressupõem um script Bash sem argumentos; se o professor indicar `sudo`, parâmetros ou outra forma de execução, use a instrução oficial. Não presuma quais verificações ou mensagens o script apresenta.

O arquivo deve estar disponível antes de ir ao laboratório, pois a rede final não possui acesso à internet. Se ainda não estiver disponível, obtenha a versão oficial pelo material da disciplina e transfira para cada VM de acordo com as orientações do professor.

![Preparação da validação (GRUPO=1 e usuários)](/imagens/g1-pc4-vm1_script_configurado.png)

### 6.2. Validação 01 — g1-pc1-vm1

**Onde executar todos os passos:** PC1, VM1 (`g1-pc1-vm1`), no console local, como `administrador`. Responsável: `barbara.acioli`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.17/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

![Validação 01: g1-pc1-vm1, 60 aprovados e 4 falhas (PC3 desligado)](imagens/g1-pc1-vm1_validacao.png)

### 6.3. Validação 02 — g1-pc1-vm2

**Onde executar todos os passos:** PC1, VM2 (`g1-pc1-vm2`), no console local, como `administrador`. Responsável: `barbara.acioli`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.18/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

![Validação 02: g1-pc1-vm2, 60 aprovados e 4 falhas (PC3 desligado)](imagens/g1-pc1-vm2_validacao.png)

### 6.4. Validação 03 — g1-pc2-vm1

**Onde executar todos os passos:** PC2, VM1 (`g1-pc2-vm1`), no console local, como `administrador`. Responsável: `vivian.santos`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.19/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

![Validação 03: g1-pc2-vm1, 62 aprovados e 2 falhas (g1-pc3-vm2 desligada)](imagens/g1-pc2-vm1_validacao.png)

### 6.5. Validação 04 — g1-pc2-vm2

**Onde executar todos os passos:** PC2, VM2 (`g1-pc2-vm2`), no console local, como `administrador`. Responsável: `vivian.santos`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.20/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

![Validação 04: g1-pc2-vm2, 64 aprovados e nenhuma falha](imagens/g1-pc2-vm2_validacao.png)

### 6.6. Validação 05 — g1-pc3-vm1

**Onde executar todos os passos:** PC3, VM1 (`g1-pc3-vm1`), no console local, como `administrador`. Responsável: `kalline.freitas`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.21/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

### 6.7. Validação 06 — g1-pc3-vm2

**Onde executar todos os passos:** PC3, VM2 (`g1-pc3-vm2`), no console local, como `administrador`. Responsável: `kalline.freitas`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.22/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

### 6.8. Validação 07 — g1-pc4-vm1

**Onde executar todos os passos:** PC4, VM1 (`g1-pc4-vm1`), no console local, como `administrador`. Responsável: `vivian.pontes`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.23/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.

![Validação 07](/imagens/g1-pc4-vm1_validacao_preliminar.png)

### 6.9. Validação 08 — g1-pc4-vm2

**Onde executar todos os passos:** PC4, VM2 (`g1-pc4-vm2`), no console local, como `administrador`. Responsável: `vivian.pontes`.

**Passo 1 — Identificar a VM.**

```bash
hostname -f
whoami
ip -4 addr show enp0s3
```

Esperado: `g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab`, `administrador` e IP `192.168.26.24/28`. Caso a interface tenha outro nome, use o identificado na preparação.

**Passo 2 — Localizar o script.**

```bash
find "$HOME" -type f -name validacao-pf.sh
```

O comando procura o arquivo na pasta pessoal. Exemplo de resultado: `/home/administrador/validacao-pf.sh`. Se não encontrar, confira o local oficial de armazenamento; não execute um arquivo desconhecido.

**Passo 3 — Entrar na pasta e conferir o arquivo.** Se o caminho encontrado for o do exemplo, execute:

```bash
cd "$HOME"
ls -l validacao-pf.sh
```

Se estiver em outra pasta, substitua o caminho do `cd` pelo diretório real. O `ls` deve mostrar o arquivo.

**Passo 4 — Executar o script.** Se compatível com a invocação oficial, execute:

```bash
bash validacao-pf.sh
echo "Código de saída: $?"
```

O Bash executa o script; o `echo` mostra o código retornado pela execução anterior. Execute ambos consecutivamente. Aguarde o script terminar. Caso a instrução oficial use outro comando, substitua a primeira linha por ele.

**Passo 5 — Conferir o resultado.** Leia todas as verificações exibidas. Espera-se que os requisitos exigidos pelo professor sejam aprovados. Código de saída zero, sozinho, não prova que todos os itens passaram. Se houver falhas, registre-as e corrija conforme o roteiro oficial antes de repetir.


## 7. Registro dos resultados

Preencha com OK, Falhou ou Pendente após executar os testes.

| Origem → destino | Ping IP | Resolução | Ping nome | Ping FQDN | SSH | Confirmação destino |
|---|---|---|---|---|---|---|
| g1-pc1-vm1 → g1-pc3-vm2 | | | | | | |
| g1-pc3-vm2 → g1-pc1-vm1 | | | | | | |
| g1-pc1-vm2 → g1-pc2-vm1 | | | | | | |
| g1-pc2-vm1 → g1-pc1-vm2 | | | | | | |
| g1-pc2-vm2 → g1-pc4-vm1 | | | | | | |
| g1-pc4-vm1 → g1-pc2-vm2 | | | | | | |
| g1-pc3-vm1 → g1-pc4-vm2 | | | | | | |
| g1-pc4-vm2 → g1-pc3-vm1 | | | | | | |

## 8. Se algo falhar

| Sintoma | Ação |
|---|---|
| Ping sem resposta | Confira cabo, Bridge, IP, máscara e se o destino está ligado. |
| Nome não resolve | Confira `/etc/hosts` na origem. |
| SSH: Connection refused | No destino, confira `systemctl status ssh` e porta 22. |
| SSH: Permission denied | Confira usuário existente no destino, senha e configuração de autenticação. |
| SSH: identificação alterada | Confirme a chave diretamente no destino antes de remover a entrada antiga com `ssh-keygen -R` para o nome ou IP utilizado. |
| Script apresenta falhas | Registre a saída, corrija os itens indicados conforme o roteiro oficial e execute novamente. |

Nunca ligue duas cópias da mesma VM na mesma rede com o mesmo IP.

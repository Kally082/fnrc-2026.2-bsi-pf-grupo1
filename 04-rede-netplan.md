# 04 — Placa em Ponte e IP estático (Netplan)

## 1. NAT × Placa em Ponte

| | NAT (instalação) | Placa em Ponte (projeto) |
| --- | --- | --- |
| IP da VM | 10.0.2.15/24, via DHCP do VirtualBox | IP estático da /28 do grupo |
| Internet | sim, pelo computador hospedeiro | não (rede do grupo sem gateway) |
| VMs de outros PCs | não alcança | alcança, pelo switch do laboratório |
| Uso no projeto | instalar pacotes e baixar o script | rede final e testes |

No modo Placa em Ponte, a placa virtual `enp0s3` da VM é ligada diretamente à placa de rede física do computador. A VM passa a aparecer no switch como mais um computador, com o próprio endereço MAC. É isso que permite que VMs de PCs diferentes conversem.

## 2. Arquivo Netplan

O modelo é o mesmo nas 8 VMs. Muda só o endereço em `addresses`.

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.XX/28
```

| Linha | Significado |
| --- | --- |
| `renderer: networkd` | o `systemd-networkd` aplica a configuração |
| `enp0s3` | nome da placa de rede da VM |
| `dhcp4: false` | desliga o DHCP; o IP passa a ser fixo |
| `addresses: - 192.168.26.XX/28` | IP e máscara (/28 = 255.255.255.240) |
| sem `routes` e `nameservers` | a rede do grupo não tem gateway nem DNS |

### 2.1 cloud-init

Nas VMs do PC2 o arquivo do Netplan se chama `/etc/netplan/50-cloud-init.yaml` e é gerado pelo **cloud-init**. O comentário no topo do arquivo avisa que alterações nele não persistem depois de reiniciar. Para o IP fixo não ser substituído por DHCP, a configuração de rede do cloud-init foi desativada antes da edição:

```bash
$ cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
network:
  config: disabled
```

(Forma equivalente em uma linha: `network: {config: disabled}`.)

---

## 3. PC1 

### 3.1 VirtualBox

Nas duas VMs do PC1: Configurações → Rede → Adaptador 1 → Ligado a **Placa em modo Bridge** → Nome **Realtek PCIe GbE Family Controller**, a placa Ethernet do PC. A placa *VirtualBox Host-Only Ethernet Adapter* (192.168.56.1) não foi usada, porque é uma rede interna do VirtualBox e não sai para o switch.

```text
PS C:\Users\barba> ipconfig /all
Adaptador Ethernet Ethernet:
   Estado da mídia . . . . . : mídia desconectada
   Descrição . . . . . . . . : Realtek PCIe GbE Family Controller
   Endereço Físico . . . . . : 04-7C-16-4A-64-4F
```

O MAC físico do PC (`04-7C-16-4A-64-4F`) é diferente dos MACs das VMs (`08:00:27:...`): no switch, cada VM aparece como uma máquina independente. No momento dos prints o PC estava fora do laboratório, sem cabo (*mídia desconectada*). Mesmo assim, as duas VMs se comunicam, porque o VirtualBox as liga pela mesma ponte dentro do PC.

![ipconfig do PC1](imagens/pc1_ipconfig.png)
![Placa em modo Bridge no PC1](imagens/pc1_virtualbox_bridge.png)

---

### 3.2 g1-pc1-vm1 (192.168.26.17/28)

O Netplan foi preparado ainda em NAT, com acesso por SSH, e só passou a valer no boot seguinte, já em Placa em modo Bridge. O arquivo original `50-cloud-init.yaml` foi substituído por `00-installer-config.yaml`, e o cloud-init foi impedido de recriar a rede.

```bash
$ ls /etc/netplan/
00-installer-config.yaml
$ sudo cat /etc/netplan/00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.17/28
$ cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
network: {config: disabled}
$ ip -c -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.17/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
$ ip route
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.17
```

O endereço de broadcast (`192.168.26.31`) confere com o planejamento, e não existe rota `default`, como esperado numa rede sem gateway.

Arquivo no repositório: `configs/netplan/g1-pc1-vm1.yaml`

![Netplan da g1-pc1-vm1](imagens/g1-pc1-vm1_netplan.png)
![IP da g1-pc1-vm1](imagens/g1-pc1-vm1_ip_addr.png)

### 3.3 g1-pc1-vm2 (192.168.26.18/28)

```bash
$ ls /etc/netplan/
00-installer-config.yaml
$ sudo cat /etc/netplan/00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.18/28
$ cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
network: {config: disabled}
$ ip -c -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.18/28 brd 192.168.26.31 scope global enp0s3
$ ip route
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.18
```

Arquivo no repositório: `configs/netplan/g1-pc1-vm2.yaml`

![Netplan da g1-pc1-vm2](imagens/g1-pc1-vm2_netplan.png)
![IP da g1-pc1-vm2](imagens/g1-pc1-vm2_ip_addr.png)

### 3.4 Primeiro teste entre as VMs do PC1

```bash
administrador@g1-pc1-vm2:~$ ping -c 3 192.168.26.17
PING 192.168.26.17 (192.168.26.17) 56(84) bytes of data.
64 bytes from 192.168.26.17: icmp_seq=1 ttl=64 time=1.55 ms
64 bytes from 192.168.26.17: icmp_seq=2 ttl=64 time=0.922 ms
64 bytes from 192.168.26.17: icmp_seq=3 ttl=64 time=0.813 ms

--- 192.168.26.17 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
```

O `ttl=64` chega sem ser decrementado, porque o pacote não passa por nenhum roteador: as duas VMs estão no mesmo segmento /28.

![Ping da vm2 para a vm1](imagens/g1-pc1-vm2_ping_vm1.png)


### 3.5 Dificuldades e soluções (PC1)

| Problema | Causa | Solução |
| --- | --- | --- |
| Arquivo Netplan com outro nome (`50-cloud-init.yaml`) | O arquivo é gerado pelo cloud-init, que pode recriá-lo no boot | Substituído por `00-installer-config.yaml` (com backup) e cloud-init desativado para rede com `network: {config: disabled}` antes do primeiro reboot |
| `Permission denied` ao ler o Netplan | Arquivo com `chmod 600`, do root | Leitura com `sudo cat` |
| Console do VirtualBox não aceita colar o YAML e o bloco do `/etc/hosts` | Console de texto sem área de transferência | Arquivos escritos por SSH (redirecionamento de porta no NAT) e validados com `sudo netplan generate` antes da troca para bridge |
| SSH pelo `127.0.0.1` parou após a troca para bridge | O redirecionamento de porta só existe no NAT | Netplan, hostname e `/etc/hosts` preparados antes da troca; o IP fixo passou a valer no boot seguinte |
| Placa Realtek com *mídia desconectada* fora do laboratório | PC sem cabo de rede | As VMs do mesmo PC se comunicam pela ponte interna; com o cabo no laboratório, alcançam os outros PCs |

## 4. PC2 

### 4.1 VirtualBox

Nas duas VMs do PC2: Configurações → Rede → Adaptador 1 → Conectado a **Placa em Ponte** → Nome **Realtek PCIe GbE Family Controller**, a placa Ethernet do notebook ligada ao switch do laboratório. A placa *VirtualBox Host-Only Ethernet Adapter* (192.168.56.1) não foi usada, porque é uma rede interna do VirtualBox e não sai para o switch.

```text
C:\Users\Vivian> ipconfig /all
Adaptador Ethernet Ethernet:
   Descrição . . . . . . . . : Realtek PCIe GbE Family Controller
   Endereço Físico . . . . . : 04-58-5D-21-3C-9A
   Endereço IPv4 . . . . . . : 172.20.21.230(Preferencial)
   Máscara de Sub-rede . . . : 255.255.252.0
   Gateway Padrão. . . . . . : 172.20.20.1
```

O MAC físico do notebook (`04-58-5D-21-3C-9A`) é diferente dos MACs das VMs (`08:00:27:...`): no switch, cada VM aparece como uma máquina independente.

![ipconfig do PC2](imagens/pc2_ipconfig.png)
![Placa em Ponte no PC2](imagens/pc2_virtualbox_bridge.png)

Logo depois da troca para Placa em Ponte, ainda com o arquivo original em DHCP, a `g1-pc2-vm1` recebeu o IP `172.20.21.246` do DHCP do laboratório. Isso confirmou que ela estava ligada ao switch físico.

### 4.2 g1-pc2-vm1 (192.168.26.19/28)

```bash
$ ls /etc/netplan/
50-cloud-init.yaml
$ sudo cat /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.19/28
$ sudo chmod 600 /etc/netplan/50-cloud-init.yaml
$ sudo netplan apply
WARNING:root:Cannot call Open vSwitch: ovsdb-server.service is not running.
$ ip -c -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.19/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
$ ip route
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.19
```

O aviso do Open vSwitch é normal: o pacote não está instalado e não é usado. O endereço de broadcast (`192.168.26.31`) confere com o planejamento, e não existe rota `default`, como esperado numa rede sem gateway.

Arquivo no repositório: [`configs/netplan/g1-pc2-vm1.yaml`](configs/netplan/g1-pc2-vm1.yaml)

![Netplan da g1-pc2-vm1](imagens/g1-pc2-vm1_netplan.png)
![IP da g1-pc2-vm1](imagens/g1-pc2-vm1_ip_addr.png)

### 4.3 g1-pc2-vm2 (192.168.26.20/28)

```bash
$ sudo cat /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.20/28
$ sudo netplan apply
$ ip -c -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.20/28 brd 192.168.26.31 scope global enp0s3
$ ip route
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.20
```

Arquivo no repositório: [`configs/netplan/g1-pc2-vm2.yaml`](configs/netplan/g1-pc2-vm2.yaml)

![IP da g1-pc2-vm2](imagens/g1-pc2-vm2_ip_addr.png)

### 4.4 Primeiro teste entre as VMs do PC2

```bash
administrador@g1-pc2-vm2:~$ ping -c 3 192.168.26.19
PING 192.168.26.19 (192.168.26.19) 56(84) bytes of data.
64 bytes from 192.168.26.19: icmp_seq=1 ttl=64 time=5.16 ms
64 bytes from 192.168.26.19: icmp_seq=2 ttl=64 time=2.88 ms
64 bytes from 192.168.26.19: icmp_seq=3 ttl=64 time=2.01 ms

--- 192.168.26.19 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2005ms
```

O `ttl=64` chega sem ser decrementado, porque o pacote não passa por nenhum roteador: as duas VMs estão no mesmo segmento /28.

![Ping da VM4 para a VM3](imagens/g1-pc2-vm2_ping_vm3.png)

### 4.5 Dificuldades e soluções (PC2)

| Problema | Causa | Solução |
| --- | --- | --- |
| Arquivo Netplan com outro nome (`50-cloud-init.yaml`) e `Permission denied` ao ler | O arquivo é gerado pelo cloud-init e só pode ser lido com `sudo` | Uso de `sudo cat` e edição desse arquivo |
| Erros de digitação no YAML (`version:2` sem espaço, `enps3` sem o zero) | Digitação | Corrigido para `version: 2` e `enp0s3` antes do `netplan apply` |
| Ping da VM4 para a VM3 com *Destination Host Unreachable* | O Adaptador 1 da VM4 ainda estava em NAT | Adaptador trocado para Placa em Ponte (Realtek); ping com 0% de perda |
| Na VM4, depois de reiniciar, o Netplan voltou para `dhcp4: true` e a VM ficou sem o IP .20 | O arquivo `99-disable-network-config.cfg` tinha um erro de digitação (`disabled:` no lugar de `disabled}`), então o cloud-init o ignorou e regenerou o Netplan | Arquivo reescrito no formato `network:` / `config: disabled`, Netplan refeito e conferido depois de um novo reboot |
| Boot demorando cerca de 2 minutos em *Wait for Network to be Configured* | Fora do laboratório, a placa Realtek fica sem cabo | Comportamento esperado; com o cabo no laboratório o boot é normal |

Netplan da VM4 conferido depois de um novo reboot, já com o cloud-init desativado:

![Netplan da VM4 mantido após o reboot](imagens/g1-pc2-vm2_netplan_apos_reboot.png)

---

## 5. PC3

### 5.1 VirtualBox

Nas duas VMs do PC3: Configurações → Rede → Adaptador 1 → Conectado a **Placa em modo Bridge** → Nome **Realtek PCIe GbE Family Controller**, a placa Ethernet do computador ligada ao switch do laboratório. A placa *VirtualBox Host-Only Ethernet Adapter* não foi usada, porque é uma rede interna do VirtualBox e não sai para o switch.

```text
PS C:\Windows\system32> ipconfig /all
Adaptador Ethernet Ethernet:
   Descrição . . . . . . . . : Realtek PCIe GbE Family Controller
   Endereço Físico . . . . . : 04-58-5D-21-3C-9A
   Endereço IPv4 . . . . . . : 172.20.21.230(Preferencial)
   Máscara de Sub-rede . . . : 255.255.252.0
   Gateway Padrão. . . . . . : 172.20.20.1
```

O MAC físico do computador é diferente dos MACs das VMs (`08:00:27:...`, por exemplo `08:00:27:39:A8:E6` na `g1-pc3-vm1`): no switch, cada VM aparece como uma máquina independente.

### 5.2 g1-pc3-vm1 (192.168.26.21/28)
 
O roteiro usa o arquivo `00-installer-config.yaml`, mas esta instalação criou apenas o `50-cloud-init.yaml`. Esse arquivo foi movido para `/root` e a configuração de rede do cloud-init foi desativada, para que ele não recrie o Netplan com DHCP. Depois o `00-installer-config.yaml` foi criado com o IP fixo.
 
```bash
$ ls /etc/netplan/
50-cloud-init.yaml
$ sudo mv /etc/netplan/50-cloud-init.yaml /root/50-cloud-init.yaml.bak
$ echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
network: {config: disabled}
$ sudo chmod 600 /etc/netplan/00-installer-config.yaml
$ ls /etc/netplan/
00-installer-config.yaml
$ sudo cat /etc/netplan/00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.21/28
```
 
O arquivo foi gravado enquanto a VM ainda estava em NAT e não foi aplicado com `netplan apply`, para não derrubar a conexão. Ele passou a valer quando a VM foi ligada já em Placa em modo Bridge.
 
```bash
$ ip -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.21/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
$ ip route
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.21
```
 
O endereço de broadcast (`192.168.26.31`) confere com o planejamento, e não existe rota `default`, como esperado numa rede sem gateway.
 
 
### 5.3 g1-pc3-vm2 (192.168.26.22/28)
 
A `g1-pc3-vm2` é clone da `g1-pc3-vm1`, então já herdou o `00-installer-config.yaml` e a desativação do cloud-init. Só o IP foi trocado.
 
```bash
$ sudo sed -i 's/192.168.26.21/192.168.26.22/' /etc/netplan/00-installer-config.yaml
$ sudo cat /etc/netplan/00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.22/28
$ ip -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.22/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
$ ip route
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.22
```
 
Como na vm1, o endereço de broadcast (`192.168.26.31`) confere com o planejamento e não existe rota `default`.
 
![Netplan da g1-pc3-vm2](imagens/g1-pc3-vm2_netplan.png)
![IP e rota da g1-pc3-vm2](imagens/g1-pc3-vm2_ip_addr.png)
 
### 5.4 Primeiro teste entre as VMs do PC3
 
```bash
administrador@g1-pc3-vm2:~$ ping -c 3 192.168.26.21
PING 192.168.26.21 (192.168.26.21) 56(84) bytes of data.
64 bytes from 192.168.26.21: icmp_seq=1 ttl=64 time=12.0 ms
64 bytes from 192.168.26.21: icmp_seq=2 ttl=64 time=2.75 ms
64 bytes from 192.168.26.21: icmp_seq=3 ttl=64 time=0.767 ms
 
--- 192.168.26.21 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 0.767/5.186/12.046/4.917 ms
```
 
O `ttl=64` chega sem ser decrementado, porque o pacote não passa por nenhum roteador: as duas VMs estão no mesmo segmento /28.
 
![Ping da VM6 para a VM5](imagens/g1-pc3-vm2_ping_vm5.png)
 
---

## 6. PC4 

### 6.1 VirtualBox

As duas máquinas virtuais do PC4 foram inicialmente configuradas com o Adaptador 1 em modo NAT, permitindo o acesso à Internet para a instalação dos pacotes necessários e o download do script de validação.

Durante essa etapa, as máquinas virtuais receberam o endereço IPv4 `10.0.2.15/24` por meio do DHCP do VirtualBox.

![Configuração NAT da g1-pc4-vm1](imagens/g1-pc4-vm1_rede_nat.png)

![Configuração NAT da g1-pc4-vm2](imagens/g1-pc4-vm2_rede_nat.png)

Posteriormente, durante a preparação da rede do projeto, foi identificada uma dificuldade relacionada à interface física selecionada no VirtualBox. A interface `Realtek PCIe GbE Family Controller` não estava disponível no computador em que a máquina virtual foi aberta.

![Erro relacionado à interface física de rede](imagens/g1-pc4-vm1_erro_interface.png)

Antes da configuração definitiva dos endereços IP estáticos, as máquinas virtuais apresentavam os seguintes endereços recebidos dinamicamente:

| VM | Endereço IPv4 | Broadcast | Atribuição |
| --- | --- | --- | --- |
| g1-pc4-vm1 | 172.20.21.161/22 | 172.20.23.255 | DHCP |
| g1-pc4-vm2 | 172.20.21.162/22 | 172.20.23.255 | DHCP |

Esses endereços não correspondiam à rede definida para o Grupo 1 (`192.168.26.16/28`), sendo necessária a correção dos arquivos Netplan.

![Endereço dinâmico da g1-pc4-vm1](imagens/g1-pc4-vm1_dhcp_antes.png)

![Endereço dinâmico da g1-pc4-vm2](imagens/g1-pc4-vm2_dhcp_antes.png)

### 6.2 g1-pc4-vm1 (192.168.26.23/28)

O arquivo Netplan disponível na máquina virtual era o `50-cloud-init.yaml`, gerado pelo cloud-init.

```bash
$ ls /etc/netplan/
50-cloud-init.yaml
50-cloud-init.yaml.bak
```

Ao consultar o conteúdo do arquivo, verificou-se que o DHCP estava habilitado:

```yaml
network:
  ethernets:
    enp0s3:
      dhcp4: true
  version: 2
```

Para configurar o endereço IP estático, foi realizada a edição do arquivo:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

A configuração final ficou definida da seguinte forma:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.23/28
```

Após a edição, foram executados os comandos de validação e aplicação da configuração:

```bash
sudo netplan generate
sudo netplan apply
```

A configuração de rede pelo cloud-init também foi desativada para evitar que o endereço IP estático fosse substituído novamente por uma configuração DHCP.

```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Conteúdo do arquivo:

```yaml
network: {config: disabled}
```

A configuração foi conferida por meio dos seguintes comandos:

```bash
$ hostname
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab

$ sudo cat /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.23/28

$ ip -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.23/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
```

O resultado confirmou que o endereço IP estático foi aplicado corretamente, com o prefixo `/28` e o endereço de broadcast `192.168.26.31`, conforme o planejamento da rede do grupo.

Arquivo no repositório: [`configs/netplan/g1-pc4-vm1.yaml`](configs/netplan/g1-pc4-vm1.yaml)

![Netplan e endereço IP da g1-pc4-vm1](imagens/g1-pc4-vm1_netplan_ip.png)

### 6.3 g1-pc4-vm2 (192.168.26.24/28)

Assim como na VM1, a `g1-pc4-vm2` apresentava o arquivo `50-cloud-init.yaml` com o DHCP habilitado.

```bash
$ ls /etc/netplan/
50-cloud-init.yaml
```

Inicialmente, foi desativado o gerenciamento da configuração de rede pelo cloud-init:

```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Conteúdo do arquivo:

```yaml
network: {config: disabled}
```

Em seguida, foi realizada uma cópia de segurança do arquivo Netplan original:

```bash
sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
```

O arquivo foi editado para configurar o endereço IP estático correspondente à segunda máquina virtual do PC4:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Configuração final:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.24/28
```

Após a edição, foram executados os comandos:

```bash
$ sudo netplan generate

$ sudo netplan apply
WARNING:root:Cannot call Open vSwitch: ovsdb-server.service is not running.
```

O aviso relacionado ao Open vSwitch não impediu a aplicação da configuração, uma vez que o gerenciamento de rede está sendo realizado pelo `systemd-networkd`.

![Aviso do Open vSwitch durante a aplicação do Netplan](imagens/g1-pc4-vm2_aviso_openvswitch.png)

A configuração foi conferida:

```bash
$ hostname
g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab

$ sudo cat /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.24/28

$ ip -4 addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 192.168.26.24/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
```

O endereço IP estático da VM2 foi aplicado corretamente, assim como o prefixo e o endereço de broadcast.

Arquivo no repositório: [`configs/netplan/g1-pc4-vm2.yaml`](configs/netplan/g1-pc4-vm2.yaml)

![Netplan e endereço IP da g1-pc4-vm2](imagens/g1-pc4-vm2_netplan_ip.png)

### 6.4 Primeiro teste entre as VMs do PC4

Após a configuração dos endereços IP estáticos, foram realizados testes de conectividade entre as duas máquinas virtuais do PC4, utilizando o comando `ping`.

**Teste da g1-pc4-vm1 para a g1-pc4-vm2:**

```bash
administrador@g1-pc4-vm1:~$ ping -c 4 192.168.26.24
PING 192.168.26.24 (192.168.26.24) 56(84) bytes of data.
64 bytes from 192.168.26.24: icmp_seq=1 ttl=64 time=3.88 ms
64 bytes from 192.168.26.24: icmp_seq=2 ttl=64 time=1.71 ms
64 bytes from 192.168.26.24: icmp_seq=3 ttl=64 time=1.14 ms
64 bytes from 192.168.26.24: icmp_seq=4 ttl=64 time=1.09 ms

--- 192.168.26.24 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 1.087/1.951/3.875/1.136 ms
```

![Ping da VM1 para a VM2](imagens/g1-pc4-vm1_ping.png)

**Teste da g1-pc4-vm2 para a g1-pc4-vm1:**

```bash
administrador@g1-pc4-vm2:~$ ping -c 4 192.168.26.23
PING 192.168.26.23 (192.168.26.23) 56(84) bytes of data.
64 bytes from 192.168.26.23: icmp_seq=1 ttl=64 time=1.63 ms
64 bytes from 192.168.26.23: icmp_seq=2 ttl=64 time=1.82 ms
64 bytes from 192.168.26.23: icmp_seq=3 ttl=64 time=1.75 ms
64 bytes from 192.168.26.23: icmp_seq=4 ttl=64 time=2.38 ms

--- 192.168.26.23 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 1.628/1.893/2.376/0.286 ms
```

![Ping da VM2 para a VM1](imagens/g1-pc4-vm2_ping.png)

Também foram realizados testes utilizando os nomes das máquinas:

```bash
# Na g1-pc4-vm1
ping -c 4 g1-pc4-vm2

# Na g1-pc4-vm2
ping -c 4 g1-pc4-vm1
```

Resultado dos testes:

| Origem | Destino | Tipo de teste | Pacotes enviados | Pacotes recebidos | Perda |
| --- | --- | --- | --- | --- | --- |
| g1-pc4-vm1 | g1-pc4-vm2 | IP | 4 | 4 | 0% |
| g1-pc4-vm2 | g1-pc4-vm1 | IP | 4 | 4 | 0% |
| g1-pc4-vm1 | g1-pc4-vm2 | Nome | 4 | 4 | 0% |
| g1-pc4-vm2 | g1-pc4-vm1 | Nome | 4 | 4 | 0% |

O `ttl=64` é compatível com a comunicação direta entre as máquinas virtuais no mesmo segmento de rede, sem a passagem por roteadores.

Todos os testes foram concluídos com sucesso, confirmando a conectividade entre as duas máquinas virtuais do PC4 e a resolução dos seus nomes.

### 6.5 Dificuldades e soluções (PC4)

| Problema | Causa | Solução |
| --- | --- | --- |
| VirtualBox não encontrou a interface `Realtek PCIe GbE Family Controller` | A interface física anteriormente selecionada não estava disponível no computador utilizado | Revisão das configurações do adaptador de rede do VirtualBox |
| Arquivo Netplan com nome diferente do apresentado no roteiro (`50-cloud-init.yaml`) | Arquivo gerado automaticamente pelo cloud-init | Edição do arquivo existente, mantendo o nome original |
| Máquinas virtuais receberam os endereços `172.20.21.161/22` e `172.20.21.162/22` | DHCP habilitado nos arquivos Netplan | Configuração de `dhcp4: false` e dos endereços IP estáticos definidos para o PC4 |
| Possibilidade de o Netplan voltar à configuração DHCP após reinicialização | Gerenciamento automático da rede pelo cloud-init | Criação do arquivo `99-disable-network-config.cfg` com `network: {config: disabled}` nas duas VMs |
| Endereço IP da VM1 digitado como `192.186.26.23/28` | Erro de digitação | Correção para `192.168.26.23/28` antes da aplicação definitiva |
| Erro `No such file or directory` ao consultar o Netplan | Nome do arquivo digitado com ponto no lugar do hífen (`50-cloud.init.yaml`) | Utilização do nome correto ou do comando `sudo cat /etc/netplan/*.yaml` |
| Aviso `Cannot call Open vSwitch: ovsdb-server.service is not running` | Serviço Open vSwitch não estava em execução e não era utilizado na configuração adotada | Conferência do endereço IP após o `netplan apply`, confirmando a aplicação correta da configuração |

---


## 7. Resumo das 8 VMs

| VM | IP configurado | Broadcast exibido | Sem rota default? | Evidência |
| --- | --- | --- | --- | --- |
| g1-pc1-vm1 | 192.168.26.17/28 | 192.168.26.31 | Sim | [imagem](imagens/g1-pc1-vm1_ip_addr.png) |
| g1-pc1-vm2 | 192.168.26.18/28 | 192.168.26.31 | Sim | [imagem](imagens/g1-pc1-vm2_ip_addr.png) |
| g1-pc2-vm1 | 192.168.26.19/28 | 192.168.26.31 | Sim | [imagem](imagens/g1-pc2-vm1_ip_addr.png) |
| g1-pc2-vm2 | 192.168.26.20/28 | 192.168.26.31 | Sim | [imagem](imagens/g1-pc2-vm2_ip_addr.png) |
| g1-pc3-vm1 | 192.168.26.21/28 | 192.168.26.31	| Sim | X
| g1-pc3-vm2 | 192.168.26.22/28 | 192.168.26.31	| Sim | X
| g1-pc4-vm1 | 192.168.26.23/28 | 192.168.26.31 | A confirmar | [imagem](imagens/g1-pc4-vm1_netplan_ip.png) |
| g1-pc4-vm2 | 192.168.26.24/28 | 192.168.26.31 | A confirmar | [imagem](imagens/g1-pc4-vm2_netplan_ip.png) |

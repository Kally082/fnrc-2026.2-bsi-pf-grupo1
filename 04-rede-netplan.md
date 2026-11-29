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

## 3. PC1 (Bárbara Acioli)

<!-- Bárbara: placa usada na ponte, cat do netplan, ip addr e ip route das suas duas VMs. -->

---

## 4. PC2 (Vivian Santos)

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

## 5. PC3 (Kalline Freitas)

<!-- Kalline: placa usada na ponte, cat do netplan, ip addr e ip route das suas duas VMs. -->

---

## 6. PC4 (Vivian Pontes)

<!-- Vivian Pontes: placa usada na ponte, cat do netplan, ip addr e ip route das suas duas VMs. -->

---

## 7. Resumo das 8 VMs

| VM | IP configurado | Broadcast exibido | Sem rota default? | Evidência |
| --- | --- | --- | --- | --- |
| g1-pc1-vm1 | | | | |
| g1-pc1-vm2 | | | | |
| g1-pc2-vm1 | 192.168.26.19/28 | 192.168.26.31 | sim | [imagem](imagens/g1-pc2-vm1_ip_addr.png) |
| g1-pc2-vm2 | 192.168.26.20/28 | 192.168.26.31 | sim | [imagem](imagens/g1-pc2-vm2_ip_addr.png) |
| g1-pc3-vm1 | | | | |
| g1-pc3-vm2 | | | | |
| g1-pc4-vm1 | | | | |
| g1-pc4-vm2 | | | | |
# Passo a passo de configuração — PC2 (g1-pc2-vm1 e g1-pc2-vm2)

Este documento mostra, na ordem, como foi configurado **um** dos quatro computadores do Grupo 1: o PC2, com as VMs `g1-pc2-vm1` e `g1-pc2-vm2`. Os outros três PCs seguem os mesmos passos, mudando apenas os nomes e os IPs da [tabela de planejamento](01-planejamento.md#2-endereçamento-e-nomes). Os arquivos de configuração das VMs dos outros PCs estão no [final deste documento](#15-configuração-das-vms-dos-outros-computadores).

Cada passo traz o comando, a resposta esperada e a captura de tela.

## Dados do PC2

| Item | g1-pc2-vm1 | g1-pc2-vm2 |
| --- | --- | --- |
| IP / máscara | 192.168.26.19/28 | 192.168.26.20/28 |
| FQDN | g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab |
| Como foi criada | Instalada do ISO | Clone vinculado da g1-pc2-vm1 |
| Memória / CPU / disco | 768 MB / 1 / 32 GB | 768 MB / 1 / 32 GB |
| Interface / modo | enp0s3 · Placa em Ponte | enp0s3 · Placa em Ponte |

| Computador | Uso | Placa da ponte | IP do Windows |
| --- | --- | --- | --- |
| Notebook da Vivian Santos | Instalação e preparação (em casa e no lab) | Realtek PCIe GbE Family Controller | 172.20.21.230 (no lab) |
| PC do laboratório `L103M21W` | Testes e apresentação (VMs importadas por `.ova`) | Realtek PCIe GbE Family Controller | 172.20.21.42 |

Gateway e DNS: **não há**. A rede do grupo é isolada, e os nomes são resolvidos pelo `/etc/hosts`.

---

## 1. Preparar as pastas no Windows

```text
mkdir C:\2026.2\BSI\VM\original
mkdir C:\2026.2\BSI\VM\VivianSantos
```

O que faz: cria a pasta do ISO e a pasta das VMs.

Depois, copie o `ubuntu-22.04.5-live-server-amd64.iso` (cerca de 2 GB) para `C:\2026.2\BSI\VM\original`.

**Resposta esperada:** as duas pastas existem, e o ISO está em `original`.

## 2. Criar a VM no VirtualBox

Em **Novo**, preencha:

| Campo | Valor |
| --- | --- |
| Nome | `g1-pc2-vm1` |
| Pasta | `C:\2026.2\BSI\VM\VivianSantos` |
| ISO | `C:\2026.2\BSI\VM\original\ubuntu-22.04.5-live-server-amd64.iso` |
| Tipo / Versão | Linux / Ubuntu (64-bit) |
| Instalação desassistida | desmarcada |
| Memória / CPU | 1536 MB / 1 CPU (só para instalar) |
| Disco | 32 GB, VDI, dinamicamente alocado |
| Rede | Adaptador 1 em **NAT** (para ter internet na preparação) |

**Resposta esperada:** a VM aparece na lista como *Desligada*, com essa configuração.

![Configuração da g1-pc2-vm1](imagens/pc2_vm3_config_hardware.png)

O Extension Pack 7.2.6 também foi instalado no VirtualBox (Arquivo → Ferramentas → Gerenciador de Extensões).

![Extension Pack](imagens/pc2_extension_pack.png)

## 3. Instalar o Ubuntu Server

Ligue a VM e escolha, nas telas do instalador:

| Tela | Opção |
| --- | --- |
| Language / Keyboard | English / Portuguese (Brazil) |
| Network | enp0s3 em DHCPv4 (NAT): `10.0.2.15/24` |
| Storage | **Custom storage layout**: `/boot` 1 GB (ext4); VG `ubuntu-vg` com LV `ubuntu-lv` de 29 GB em `/` (ext4) e LV `swap-lv` de ~2 GB (swap) |
| Profile | Your name `Administrador` · server name `g1-pc2-vm1` · user `administrador` |
| Ubuntu Pro | Skip for now |
| SSH | **[X] Install OpenSSH server** |
| Snaps | nenhum |

![Particionamento LVM](imagens/g1-pc2-vm1_particionamento.png)
![Profile](imagens/g1-pc2-vm1_profile.png)
![OpenSSH Server marcado](imagens/g1-pc2-vm1_ssh_install.png)

Ao final, clique em **Reboot Now**. Se a VM parar na tela do iPXE, desligue-a, remova o ISO do drive e coloque o Disco Rígido como primeiro na ordem de boot.

**Resposta esperada** no primeiro login como `administrador`:

```text
Usage of /:   11.3% of 28.38GB
Swap usage:   0%
IPv4 address for enp0s3: 10.0.2.15
```

![Primeiro login](imagens/g1-pc2-vm1_primeiro_login.png)

## 4. Atualizar e instalar os utilitários (ainda em NAT)

```bash
sudo apt update
sudo apt install -y net-tools traceroute
```

O que faz: atualiza a lista de pacotes e instala `ifconfig`, `route` e `traceroute`.

**Resposta esperada:** termina sem erro. O `apt update` mostra algo como `66 packages can be upgraded`.

![apt install](imagens/g1-pc2-vm1_apt_install.png)

## 5. Baixar e configurar o script de validação

```bash
wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
nano validacao-pf.sh
```

O que faz: baixa o script do professor e abre o arquivo para editar a seção *CONFIGURAÇÃO DO GRUPO*. Deixe assim:

```bash
GRUPO=1
USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )
```

Para conferir:

```bash
grep -n -E "GRUPO=|USUARIOS=" validacao-pf.sh
```

**Resposta esperada:**

```text
18:GRUPO=1                       # número do grupo (0 = grupo modelo)
20:USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )
```

![Script configurado](imagens/g1-pc2-vm1_script_configurado.png)

## 6. Criar os usuários das integrantes

```bash
for u in barbara.acioli vivian.santos kalline.freitas vivian.pontes; do
  sudo useradd -m -s /bin/bash "$u"
  sudo passwd "$u"
done
```

O que faz: cria as 4 contas com pasta em `/home` (`-m`) e shell bash (`-s /bin/bash`), e pede a senha de cada uma. A senha é a mesma nas 8 VMs, combinada entre as integrantes, e não é publicada neste repositório.

**Resposta esperada:** `passwd: password updated successfully` para cada usuário.

Para conferir:

```bash
getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
ls -l /home
```

**Resposta esperada:**

```text
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
```

O `ls -l /home` mostra as pastas `administrador`, `barbara.acioli`, `kalline.freitas`, `vivian.pontes` e `vivian.santos`, cada uma com permissão `drwxr-x---` e pertencendo ao próprio usuário.

![Usuários na g1-pc2-vm1](imagens/g1-pc2-vm1_usuarios.png)

## 7. Reduzir a memória

```bash
sudo poweroff
```

Com a VM desligada, abra Configurações → Sistema → Memória Base e ajuste para **768 MB**. Com 512 MB, a VM não iniciou: o boot parava em *Kernel panic — System is deadlocked on memory*.

![Kernel panic com 512 MB](imagens/g1-pc2-vm2_kernel_panic_512mb.png)

Ligue a VM e confira:

```bash
free -h
```

**Resposta esperada:** `Mem` com cerca de **705 Mi** no total e `Swap` com **2,0 Gi**.

## 8. Criar a segunda VM (clone vinculado)

1. Na `g1-pc2-vm1` desligada, tire um snapshot (`base-preparada`).
2. Clique com o botão direito → **Clonar**:
   - Nome: `g1-pc2-vm2`
   - Política de MAC: **Gerar novos endereços MAC para todas as placas de rede**
   - Tipo: **Clone linkado**

**Resposta esperada:** a `g1-pc2-vm2` aparece na lista, e a `g1-pc2-vm1` ganha o snapshot *"Base Linkada para g1-pc2-vm1 e g1-pc2-vm2"*. Esse snapshot **não pode ser apagado**, porque o clone depende dele. As duas VMs ficam com MACs diferentes.

![Clone vinculado](imagens/pc2_clone_vinculado.png)
![MAC das duas VMs](imagens/pc2_mac_vm3_vm4.png)

## 9. Dar identidade própria à g1-pc2-vm2

O clone herda o `machine-id` e as chaves SSH da VM original. Na **g1-pc2-vm2**:

```bash
sudo hostnamectl set-hostname g1-pc2-vm2
sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo reboot
```

| Comando | O que faz |
| --- | --- |
| `hostnamectl set-hostname` | Troca o nome da máquina |
| `rm` + `systemd-machine-id-setup` | Apaga o `machine-id` herdado e gera um novo |
| `ln -sf` | Faz a cópia do D-Bus apontar para o `machine-id` novo |
| `rm /etc/ssh/ssh_host_*` + `ssh-keygen -A` | Apaga as chaves SSH herdadas e gera chaves novas |

Depois do boot, confira:

```bash
cat /etc/machine-id
systemctl status ssh --no-pager
```

**Resposta esperada:** um `machine-id` diferente do da vm1 (`5f261fcf…` na vm1 e `3a015b4a…` na vm2) e o SSH `active (running)`, com `Server listening on 0.0.0.0 port 22`.

![machine-id](imagens/g1-pc2-vm2_machine-id.png)
![SSH ativo](imagens/g1-pc2-vm2_ssh_status.png)

## 10. Ligar as VMs na Placa em Ponte

**No Windows**, descubra a placa ligada ao switch:

```text
ipconfig /all
```

**Resposta esperada:** um *Adaptador Ethernet* com IP da rede do laboratório (`172.20.x.x`, máscara `255.255.252.0`, gateway `172.20.20.1`). A **Descrição** é o nome da placa. No PC2: `Realtek PCIe GbE Family Controller`.

![ipconfig do PC do laboratório](imagens/pc2_lab_ipconfig.jpg)

**No VirtualBox**, em cada VM desligada: Configurações → Rede → Adaptador 1 → Conectado a **Placa em Ponte** → Nome **Realtek PCIe GbE Family Controller**.

Não use a *VirtualBox Host-Only* nem a *vEthernet (Hyper-V)*: são redes internas do PC e não saem para o switch.

**Resposta esperada:** em Detalhes → Rede aparece *Placa em modo Bridge, Realtek PCIe GbE Family Controller*.

![Placa em Ponte](imagens/pc2_virtualbox_bridge.png)

## 11. Configurar o IP fixo (Netplan)

### 11.1 Impedir o cloud-init de refazer a rede

No PC2, o arquivo do Netplan é gerado pelo cloud-init. Sem este passo, o IP volta para DHCP depois de reiniciar.

```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Conteúdo do arquivo (duas linhas):

```yaml
network:
  config: disabled
```

Para conferir:

```bash
cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

**Resposta esperada:** as duas linhas acima, sem erro de digitação.

### 11.2 Escrever o IP no Netplan

```bash
ls /etc/netplan/
sudo nano /etc/netplan/50-cloud-init.yaml
```

**Resposta esperada do `ls`:** `50-cloud-init.yaml`.

Substitua todo o conteúdo por (na vm2, `192.168.26.20/28`):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.19/28
```

| Linha | Significado |
| --- | --- |
| `dhcp4: false` | Desliga o DHCP: o IP passa a ser fixo |
| `addresses` | IP e máscara (/28 = 255.255.255.240) |
| sem `routes` e `nameservers` | A rede do grupo não tem gateway nem DNS |

Use espaços, nunca Tab.

### 11.3 Aplicar e conferir

```bash
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan apply
ip -c -4 addr show enp0s3
ip route
```

**Resposta esperada:**

```text
inet 192.168.26.19/28 brd 192.168.26.31 scope global enp0s3
192.168.26.16/28 dev enp0s3 proto kernel scope link src 192.168.26.19
```

- O aviso `Cannot call Open vSwitch` no `netplan apply` é normal.
- O broadcast `.31` confere com o planejamento.
- Não existe rota `default`, porque a rede não tem gateway.

![Netplan da g1-pc2-vm1](imagens/g1-pc2-vm1_netplan.png)
![IP da g1-pc2-vm1](imagens/g1-pc2-vm1_ip_addr.png)
![IP da g1-pc2-vm2](imagens/g1-pc2-vm2_ip_addr.png)

Reinicie (`sudo reboot`) e rode `ip -c -4 addr show enp0s3` de novo. O IP tem que continuar o mesmo.

![Netplan mantido depois do reboot](imagens/g1-pc2-vm2_netplan_apos_reboot.png)

Arquivos: [`configs/netplan/g1-pc2-vm1.yaml`](configs/netplan/g1-pc2-vm1.yaml) · [`configs/netplan/g1-pc2-vm2.yaml`](configs/netplan/g1-pc2-vm2.yaml)

## 12. Configurar o hostname (FQDN) e o /etc/hosts

```bash
sudo hostnamectl set-hostname g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
sudo nano /etc/hosts
```

No `/etc/hosts`, ajuste a linha `127.0.1.1` para o nome da própria VM e acrescente no final o bloco das 8 máquinas (igual em todas, disponível em [`configs/hosts`](configs/hosts)):

```text
127.0.1.1    g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab    g1-pc2-vm1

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

Na g1-pc2-vm2, o hostname e a linha `127.0.1.1` usam `g1-pc2-vm2`.

Para conferir:

```bash
hostname
grep g1- /etc/hosts
getent hosts g1-pc2-vm2
```

**Resposta esperada:**

- o `hostname` mostra `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab`;
- o `grep` mostra 9 linhas (a `127.0.1.1` e as 8 do grupo);
- o `getent` mostra `192.168.26.20   g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab g1-pc2-vm2`.

![/etc/hosts da g1-pc2-vm1](imagens/g1-pc2-vm1_etc_hosts.png)
![hostname e getent](imagens/g1-pc2-vm1_hostname_getent.png)
![/etc/hosts da g1-pc2-vm2](imagens/g1-pc2-vm2_etc_hosts.png)

## 13. Testar a comunicação entre as duas VMs do PC2

Na **g1-pc2-vm1**:

```bash
ping -c 3 g1-pc2-vm2
ip neigh
route -n
```

| Comando | O que faz | Resposta esperada |
| --- | --- | --- |
| `ping -c 3 g1-pc2-vm2` | Manda 3 pacotes ICMP para a vm2, usando o nome | `3 received, 0% packet loss`, `ttl=64`, nome traduzido para `192.168.26.20` |
| `ip neigh` | Mostra o MAC descoberto pelo ARP | `192.168.26.20 dev enp0s3 lladdr 08:00:27:… REACHABLE` (ou `STALE`) |
| `route -n` | Mostra a tabela de rotas | Só `192.168.26.16  0.0.0.0  255.255.255.240  U  enp0s3`, sem linha de destino `0.0.0.0` |

O `ttl=64` chega sem ser diminuído porque não há roteador entre as VMs: as duas estão na mesma /28.

![Testes da g1-pc2-vm1 no PC do laboratório](imagens/g1-pc2-vm1_lab_rede.jpg)

Na **g1-pc2-vm2**, pelo apelido e pelo FQDN:

```bash
ping -c 3 g1-pc2-vm1
ping -c 3 g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resposta esperada:** `0% packet loss` nos dois. O nome curto aparece traduzido para o FQDN e para o IP `192.168.26.19`.

![Ping por apelido e FQDN](imagens/g1-pc2-vm2_ping_nomes.png)
![Testes da g1-pc2-vm2 no PC do laboratório](imagens/g1-pc2-vm2_lab_rede.jpg)
![Usuários na g1-pc2-vm2](imagens/g1-pc2-vm2_lab_getent.jpg)

Os testes entre VMs de PCs diferentes (ping e SSH) estão no [roteiro de testes](roteiro-de-testes.md).

## 14. Rodar o script de validação

Com as 8 VMs ligadas, em cada VM:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

O que faz: confere IP, máscara, Netplan, hostname, `/etc/hosts`, resolução de nomes, usuários, SSH e conectividade com as outras 7 VMs. O `tee` mostra o resultado na tela e salva no arquivo.

**Resposta esperada:** nenhum item com **FALHOU**. Os arquivos `validacao-g1-pc2-vm1.txt` e `validacao-g1-pc2-vm2.txt` vão para a pasta [`validacao/`](validacao/).

Com as outras VMs desligadas, só a seção de conectividade falha. Isso foi conferido como prévia:

![Prévia do script](imagens/g1-pc2-vm1_validacao_previa.png)

## Problemas encontrados no PC2

| Problema | Causa | Solução |
| --- | --- | --- |
| VM parou no iPXE depois de instalar | ISO ainda no drive e ordem de boot | ISO removido e Disco Rígido primeiro no boot |
| *Kernel panic* com 512 MB | Memória insuficiente no boot | Memória em 768 MB |
| Ping da vm2 com *Destination Host Unreachable* | Adaptador da vm2 ainda em NAT | Trocado para Placa em Ponte |
| IP da vm2 voltou para DHCP depois do reboot | Erro de digitação no arquivo do cloud-init | Arquivo reescrito (passo 11.1) e conferido com novo reboot |
| *Temporary failure in name resolution* | Bloco das 8 máquinas só no `/etc/hosts` de uma VM | Bloco colocado também na outra VM |

## 15. Configuração das VMs dos outros computadores

Os outros PCs seguiram os mesmos passos. Os arquivos individuais de configuração de cada VM:

| PC | Integrante | VM | IP | Netplan |
| --- | --- | --- | --- | --- |
| PC1 | Bárbara Acioli | g1-pc1-vm1 | 192.168.26.17/28 | [`configs/netplan/g1-pc1-vm1.yaml`](configs/netplan/g1-pc1-vm1.yaml) |
| PC1 | Bárbara Acioli | g1-pc1-vm2 | 192.168.26.18/28 | [`configs/netplan/g1-pc1-vm2.yaml`](configs/netplan/g1-pc1-vm2.yaml) |
| PC3 | Kalline Freitas | g1-pc3-vm1 | 192.168.26.21/28 | [`configs/netplan/g1-pc3-vm1.yaml`](configs/netplan/g1-pc3-vm1.yaml) |
| PC3 | Kalline Freitas | g1-pc3-vm2 | 192.168.26.22/28 | [`configs/netplan/g1-pc3-vm2.yaml`](configs/netplan/g1-pc3-vm2.yaml) |
| PC4 | Vivian Pontes | g1-pc4-vm1 | 192.168.26.23/28 | [`configs/netplan/g1-pc4-vm1.yaml`](configs/netplan/g1-pc4-vm1.yaml) |
| PC4 | Vivian Pontes | g1-pc4-vm2 | 192.168.26.24/28 | [`configs/netplan/g1-pc4-vm2.yaml`](configs/netplan/g1-pc4-vm2.yaml) |

Comum às 8 VMs: [`configs/hosts`](configs/hosts) (bloco do `/etc/hosts`).

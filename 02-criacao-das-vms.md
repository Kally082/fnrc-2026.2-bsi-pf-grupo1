# 02 — Criação das VMs

## 1. Ambiente

| Item | Valor |
| --- | --- |
| Hipervisor | Oracle VirtualBox 7.2.6 r172322 + Extension Pack 7.2.6 |
| Sistema convidado | Ubuntu Server 22.04.5 LTS (64-bit) — `ubuntu-22.04.5-live-server-amd64.iso` |
| Pasta do ISO | `C:\2026.2\BSI\VM\original` |
| Pasta das VMs | `C:\2026.2\BSI\VM\<NomeDaAluna>` |


## 2. Hardware das 8 VMs

| VM | CPU | RAM na instalação | RAM final | Disco | Partições | Como foi criada |
| --- | --- | --- | --- | --- | --- | --- |
| g1-pc1-vm1 | 1 | 1536 MB | 512MB | 32 GB VDI dinâmico | /boot 1 GB, / 29 GB (LVM), swap ~2 GB | Instalada do ISO |
| g1-pc1-vm2 | 1 | — | 512MB | 32 GB VDI dinâmico | idem | Clone da g1-pc1-vm1 |
| g1-pc2-vm1 | 1 | 1536 MB | 768 MB | 32 GB VDI dinâmico | /boot 1 GB, / 29 GB (LVM), swap 1,996 GB | Instalada do ISO |
| g1-pc2-vm2 | 1 | — | 768 MB | 32 GB (clone vinculado) | idem | Clone da g1-pc2-vm1 |
| g1-pc3-vm1 | 1 | 1536 MB | 512 MB | 32 GB VDI dinâmico | idem | Instalada do ISO |
| g1-pc3-vm2 | 1 | — | 512 MB | 32 GB VDI dinâmico | idem | Clone da g1-pc3-vm1 |
| g1-pc4-vm1 | 1 | 1536 MB | 768 MB | 32 GB VDI dinâmico | idem | Instalada do ISO |
| g1-pc4-vm2 | 1 | — | 768 MB | 32 GB VDI dinâmico | idem | Clone da g1-pc4-vm1 |

---

## 3. PC1 — g1-pc1-vm1 e g1-pc1-vm2 (responsável: Bárbara Acioli)

O PC1 é o computador da Bárbara Acioli, ligado por cabo ao switch do laboratório. As VMs foram instaladas e preparadas em casa, ainda em NAT, e levadas ao laboratório através do arquivo .ova.

### 3.1 Preparação do Windows

Host: Windows com VirtualBox 7.2.22(r175245).
Pastas criadas pelo PowerShell, seguindo o padrão estabelecido pelo roteiro.

```text
C:\Users\Barbara> mkdir C:\2026.2\BSI\VM\original
C:\Users\Barbara> mkdir C:\2026.2\BSI\VM\Barbara
```

O ISO `ubuntu-22.04.5-live-server-amd64.iso` (cerca de 2 GB) foi baixado pelo site oficial do Ubunto e salvo no diretório `C:\2026.2\BSI\VM\original`.

### 3.2 Criação da VM no VirtualBox

| Campo | Valor |
| --- | --- |
| Nome | `g1-pc1-vm1` |
| Pasta | `C:\2026.2\BSI\VM\Barbara` |
| ISO | `C:\2026.2\BSI\VM\original\ubuntu-22.04.5-live-server-amd64.iso` |
| Tipo / Versão | Linux / Ubuntu (64-bit) |
| Instalação desassistida | desativada (instalação manual) |
| Memória / CPU | 1536 MB / 1 CPU |
| Disco | 32 GB, VDI, dinamicamente alocado |
| Rede | Adaptador 1 em NAT |

### 3.3 Instalação do Ubuntu Server

| Tela do instalador | Opção escolhida |
| --- | --- |
| Language / Keyboard | English / English |
| Type of install | Ubuntu Server |
| Network | enp0s3 em DHCPv4 (NAT) — 10.0.2.15/24 |
| Proxy / Mirror | em branco / padrão |
| Storage | Custom storage layout com LVM |
| Profile | Your name `Administrador` · server `g1-pc1-vm1` · user `administrador` |
| Ubuntu Pro | Skip for now |
| SSH | **[X] Install OpenSSH server** e [X] Allow password authentication over SSH |
| Featured snaps | nenhum |

Particionamento criado (tela *Storage configuration*):

| Ponto de montagem | Tamanho | Tipo | Dispositivo |
| --- | --- | --- | --- |
| (BIOS grub spacer) | 1 MB | — | partition 1 |
| `/boot` | 1,000 GB | ext4 | partition 2 |
| `/` | 29,000 GB | ext4 | LV `ubuntu-lv` no VG `ubuntu-vg` |
| `SWAP` | 1,996 GB | swap | LV `swap-lv` no VG `ubuntu-vg` |

Conferencia depois do reboot:
```text
hostname  # g1-pc1-vm1
lsblk     # sda2 !g /boot * ubuntu_vg-swap 2G [SWAP]  * ubuntu_vg-root 29G /
```

![Particionamento LVM](imagens/g1-pc1-vm1_particionamento_lvm.png)
![Profile](imagens/g1-pc1-vm1_autoinstall_user_data.png)
![OpenSSH Server status](imagens/g1-pc1-vm1_ssh_status.png)

Primeiro login como `administrador`, com o resumo do sistema:

```text
Usage of /:   11.4% of 28.37GB
Swap usage:   0%
IPv4 address for enp0s3: 192.168.26.17/28
```

![Primeiro login](imagens/g1-pc1-vm1_primeiro_login_lsblk.png)

### 3.4 Preparação em NAT (pacotes e script)

Como o console do VirtualBox não permite colar texto, configurei um redirecionamento de porta no NAT (Configurações → Rede → Avançado → Redirecionamento de Portas: TCP, `127.0.0.1:2222` → porta `22` da VM) e acessei pelo PowerShell:

```powershell
ssh -p 2222 administrador@127.0.0.1
```

Ainda em NAT, com internet:

```bash
sudo apt update && sudo apt install -y net-tools traceroute
wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
ls -l validacao-pf.sh && which ifconfig traceroute
```

![preparação](imagens/g1-pc1-vm1_rede_nat.png)
![apt install](imagens/g1-pc1-vm1_apt_history.png)
![script](imagens/g1-pc1-vm1_script_pacotes.png)
![Netplan original](imagens/g1-pc1-vm1_netplan_nat_original.png)

### 3.5 Memória final

VM desligada com `sudo shutdown now` e memória reduzida para **512 MB** em Configurações → Sistema → Placa-mãe.

Com 512 MB a VM entrou em *kernel panic* no boot (`System is deadlocked on memory`), porque não havia memória para descompactar o initrd padrão. Solução: ligar temporariamente com 1024 MB, gerar um initrd só com os módulos que a VM usa e voltar para 512 MB:

```bash
sudo sed -i 's/^MODULES=most/MODULES=dep/' /etc/initramfs-tools/initramfs.conf
sudo update-initramfs -u
ls -lh /boot/initrd.img-*
```

Conferência com 512 MB:

```bash
free -h   # Mem: total 454Mi · Swap: 2.0Gi
```

![memoria reduzida virtual box](imagens/g1-pc1-vm1_memoria_512mb.png)
![memoria reduzida linux](imagens/g1-pc1-vm1_free.png)

### 3.6 Criação da g1-pc1-vm2 (clone completo)

- Botão direito em `g1-pc1-vm1` (desligada) → **Clonar**.
- Nome `g1-pc1-vm2`, pasta `C:\2026.2\BSI\VM\Barbara`, política de MAC **Gerar novos endereços MAC para todas as placas de rede**, tipo **Clone completo**.
- A vm2 herdou o particionamento, os pacotes, o script e os 512 MB.
- O redirecionamento SSH da vm2 foi alterado para a porta **2223**, para as duas VMs poderem ficar ligadas ao mesmo tempo.

### 3.7 Identidade própria da g1-pc1-vm2

```bash
ssh -p 2223 administrador@127.0.0.1
sudo hostnamectl set-hostname g1-pc1-vm2
sudo sed -i 's/g1-pc1-vm1/g1-pc1-vm2/g' /etc/hosts
hostname          # g1-pc1-vm2
cat /etc/hosts    # 127.0.1.1 g1-pc1-vm2
exec bash         # atualiza o prompt
```

O MAC novo veio do próprio clone. Mas o clone também copia o **machine-id** e as **chaves de host SSH** da vm1, então os dois foram gerados de novo na vm2:

```bash
# antes: igual ao da vm1
cat /etc/machine-id            # 0e57f439d5f4424fb84ce1bf9415b232

sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
sudo rm /etc/ssh/ssh_host_*
sudo dpkg-reconfigure openssh-server
sudo reboot

# depois: machine-id próprio e SSH ativo
cat /etc/machine-id            # 0eb83b328d6940b389475669d65ce5ca
systemctl status ssh --no-pager | head -5   # active (running)
```

| Identidade | g1-pc1-vm1 | g1-pc1-vm2 |
| --- | --- | --- |
| Hostname | g1-pc1-vm1 | g1-pc1-vm2 |
| MAC | 08:00:27:3F:14:38 | 08:00:27:02:27:C6 |
| machine-id | 0e57f439d5f4424fb84ce1bf9415b232 | 0eb83b328d6940b389475669d65ce5ca |
| Chaves SSH | originais | geradas de novo |

![machine-id antes](imagens/g1-pc1-vm2_machine_id_antes.png)
![machine-id depois](imagens/g1-pc1-vm2_machine_id_depois.png)
![SSH ativo na VM clonada](imagens/g1-pc1-vm2_ssh_status.png)

### 3.8 Extension Pack

O Oracle VirtualBox Extension Pack já estava instalado no PC1. Conferência pelo PowerShell:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list extpacks
```

Saída: `Extension Packs: 1`, `Oracle VirtualBox Extension Pack`, versão **7.2.8** (r173730), `Usable: true`. As VMs do projeto usam só recursos do pacote base (NAT, Placa em modo Bridge e disco VDI), então o Extension Pack não interfere na configuração delas.

![Extension Pack](imagens/pc1_virtualbox_extpack.png)

### 3.9 Dificuldades e soluções (PC1)

| Problema | Causa | Solução |
|---|---|---|
| PC sem as pastas do roteiro e sem a ISO | Primeira preparação do ambiente neste PC | Pastas criadas com `mkdir` e ISO baixada do site oficial |
| LVM guiado não cria `/boot` de 1 GB nem swap de 2 GB | O modo guiado usa tamanhos próprios e swap em arquivo | Particionamento manual em *Custom storage layout* |
| Não era possível colar comandos na VM | Console de texto do VirtualBox sem área de transferência | SSH pelo PowerShell com redirecionamento de porta no NAT (2222 e 2223) |
| Prompt continuava `g1-pc1-vm1` após o `hostnamectl` | O prompt só é montado no início da sessão | `exec bash` |
| Kernel panic `System is deadlocked on memory` com 512 MB | RAM insuficiente para descompactar o initrd padrão (`MODULES=most`) | Boot com 1024 MB, `MODULES=dep` e `update-initramfs -u`; depois volta a 512 MB |
| vm2 com o mesmo machine-id e chaves SSH da vm1 | O clone copia o disco inteiro | `systemd-machine-id-setup` e `dpkg-reconfigure openssh-server` |

## 4. PC2 — g1-pc2-vm1 e g1-pc2-vm2 (responsável: Vivian Santos)

O PC2 é o notebook da Vivian Santos, ligado por cabo ao switch do laboratório. As VMs foram instaladas e preparadas em casa, ainda em NAT, e levadas ao laboratório no próprio notebook.

### 4.1 Preparação do Windows

```text
C:\Users\Vivian> mkdir C:\2026.2\BSI\VM\original
C:\Users\Vivian> mkdir C:\2026.2\BSI\VM\VivianSantos
```

O ISO `ubuntu-22.04.5-live-server-amd64.iso` (cerca de 2 GB) foi colocado em `C:\2026.2\BSI\VM\original`.

### 4.2 Criação da VM no VirtualBox

| Campo | Valor |
| --- | --- |
| Nome | `g1-pc2-vm1` |
| Pasta | `C:\2026.2\BSI\VM\VivianSantos` |
| ISO | `C:\2026.2\BSI\VM\original\ubuntu-22.04.5-live-server-amd64.iso` |
| Tipo / Versão | Linux / Ubuntu (64-bit) |
| Instalação desassistida | desmarcada (instalação manual) |
| Memória / CPU | 1536 MB / 1 CPU |
| Disco | 32 GB, VDI, dinamicamente alocado |
| Rede | Adaptador 1 em NAT |

![Configuração da g1-pc2-vm1 no VirtualBox](imagens/pc2_vm3_config_hardware.png)

### 4.3 Instalação do Ubuntu Server

| Tela do instalador | Opção escolhida |
| --- | --- |
| Language / Keyboard | English / Portuguese (Brazil) |
| Type of install | Ubuntu Server |
| Network | enp0s3 em DHCPv4 (NAT) — 10.0.2.15/24 |
| Proxy / Mirror | em branco / padrão |
| Storage | Custom storage layout com LVM |
| Profile | Your name `Administrador` · server `g1-pc2-vm1` · user `administrador` |
| Ubuntu Pro | Skip for now |
| SSH | **[X] Install OpenSSH server** e [X] Allow password authentication over SSH |
| Featured snaps | nenhum |

Particionamento criado (tela *Storage configuration*):

| Ponto de montagem | Tamanho | Tipo | Dispositivo |
| --- | --- | --- | --- |
| (BIOS grub spacer) | 1 MB | — | partition 1 |
| `/boot` | 1,000 GB | ext4 | partition 2 |
| `/` | 29,000 GB | ext4 | LV `ubuntu-lv` no VG `ubuntu-vg` |
| `SWAP` | 1,996 GB | swap | LV `swap-lv` no VG `ubuntu-vg` |

![Particionamento LVM](imagens/g1-pc2-vm1_particionamento.png)
![Profile setup](imagens/g1-pc2-vm1_profile.png)
![OpenSSH Server marcado](imagens/g1-pc2-vm1_ssh_install.png)

Primeiro login como `administrador`, com o resumo do sistema:

```text
Usage of /:   11.3% of 28.38GB
Swap usage:   0%
IPv4 address for enp0s3: 10.0.2.15
```

![Primeiro login](imagens/g1-pc2-vm1_primeiro_login.png)

### 4.4 Preparação em NAT (pacotes e script)

```bash
$ sudo apt update
...
66 packages can be upgraded. Run 'apt list --upgradable' to see them.
$ sudo apt install -y net-tools traceroute
...
$ wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
...
2026-11-27 02:35:06 (59.8 MB/s) - 'validacao-pf.sh' saved [9719/9719]
$ ls -l
-rw-rw-r-- 1 administrador administrador 9719 Nov 27 02:35 validacao-pf.sh
```

Configuração do script (seção *CONFIGURAÇÃO DO GRUPO*):

```bash
$ grep -n -E "GRUPO=|USUARIOS=" validacao-pf.sh
18:GRUPO=1                       # número do grupo (0 = grupo modelo)
20:USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )
```

![apt install](imagens/g1-pc2-vm1_apt_install.png)
![Script configurado](imagens/g1-pc2-vm1_script_configurado.png)

### 4.5 Memória final

A memória foi reduzida de 1536 MB depois da instalação. Com 512 MB, a VM não iniciava: o boot parava com *Kernel panic — System is deadlocked on memory* (ver Dificuldades). As duas VMs do PC2 ficaram com **768 MB**, valor confirmado na tela de Detalhes do VirtualBox.

![Kernel panic com 512 MB](imagens/g1-pc2-vm2_kernel_panic_512mb.png)

### 4.6 Criação da g1-pc2-vm2 (clone vinculado)

1. Snapshot `base-preparada` da `g1-pc2-vm1`, com o Ubuntu instalado, os pacotes, o script do Grupo 1 e os 4 usuários.
2. Clonar → nome `g1-pc2-vm2`, pasta `C:\2026.2\BSI\VM\VivianSantos`, **Clone Linkado**, política de MAC **Gerar novos endereços MAC para todas as placas de rede**.
3. O VirtualBox criou na `g1-pc2-vm1` o snapshot *"Base Linkada para g1-pc2-vm1 e g1-pc2-vm2"*, do qual o clone depende. Ele não deve ser apagado.

| VM | Endereço MAC |
| --- | --- |
| g1-pc2-vm1 | 08:00:27:7C:92:5F |
| g1-pc2-vm2 | 08:00:27:6C:4D:9C |

![Tela de clonagem](imagens/pc2_clone_vinculado.png)
![MAC das VMs do PC2](imagens/pc2_mac_vm3_vm4.png)

### 4.7 Identidade própria da g1-pc2-vm2

O clone herda o `machine-id` e as chaves SSH da VM original. O `machine-id` é o identificador interno da instalação (usado, por exemplo, como identificador de cliente DHCP), e as chaves de host identificam o servidor SSH. Por isso os dois foram gerados de novo na VM clonada.

```bash
$ cat /etc/machine-id
5f261fcf4a894412bdb52ed08d79bb59
$ sudo hostnamectl set-hostname g1-pc2-vm2
$ sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
$ sudo systemd-machine-id-setup
Initializing machine ID from random generator.
$ sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
$ cat /etc/machine-id
3a015b4a1be54e5c8ef06986bed4e0c8
$ sudo rm -f /etc/ssh/ssh_host_*
$ sudo ssh-keygen -A
$ sudo reboot
```

Depois do reboot:

```bash
$ hostname
g1-pc2-vm2
$ systemctl status ssh --no-pager
● ssh.service - OpenBSD Secure Shell server
     Active: active (running)
...
sshd[693]: Server listening on 0.0.0.0 port 22.
$ grep 127.0.1.1 /etc/hosts
127.0.1.1 g1-pc2-vm2
```

| Identidade | g1-pc2-vm1 | g1-pc2-vm2 |
| --- | --- | --- |
| Hostname | g1-pc2-vm1 | g1-pc2-vm2 |
| MAC | 08:00:27:7C:92:5F | 08:00:27:6C:4D:9C |
| machine-id | 5f261fcf4a894412bdb52ed08d79bb59 | 3a015b4a1be54e5c8ef06986bed4e0c8 |
| Chaves SSH | originais | geradas de novo |

![machine-id antes e depois](imagens/g1-pc2-vm2_machine-id.png)
![SSH ativo na VM clonada](imagens/g1-pc2-vm2_ssh_status.png)

### 4.8 Extension Pack

Oracle VirtualBox Extension Pack 7.2.6 instalado e ativo no PC2 (Roteiro 01, seção 5.2).

![Extension Pack](imagens/pc2_extension_pack.png)

### 4.9 Dificuldades e soluções (PC2)

| Problema | Causa | Solução |
| --- | --- | --- |
| Disco criado com 25 GB | O assistente do VirtualBox usou o tamanho padrão | Disco aumentado para 32 GB no Gerenciador de Mídias, antes de instalar |
| VM parou na tela da BIOS (iPXE) depois do *Reboot Now* | O reboot logo após a instalação travou | VM desligada, ISO removido do drive e ordem de boot ajustada (Disco Rígido primeiro, Disquete desmarcado) |
| Snapshot criado sem querer durante a instalação | Confusão entre "snapshot" e "captura de tela" | Snapshot excluído pela aba Snapshots, sem restaurar |
| *Kernel panic — System is deadlocked on memory* ao ligar com 512 MB | O initramfs, maior depois das atualizações, não cabia na memória durante o boot | Memória das duas VMs ajustada para 768 MB |

---

## 5. PC3 — g1-pc3-vm1 e g1-pc3-vm2 (responsável: Kalline Freitas)

O PC3 é o computador da Kalline Freitas, ligado por cabo ao switch do laboratório. As VMs foram instaladas e preparadas em casa, ainda em NAT, e levadas ao laboratório no próprio notebook.

### 5.1 Preparação do Windows

```text
PS C:\Windows\system32> mkdir C:\2026.2\BSI\VM\original
PS C:\Windows\system32> mkdir C:\2026.2\BSI\VM\KallineFreitas
```

O ISO `ubuntu-22.04.5-live-server-amd64.iso` foi colocado em `C:\2026.2\BSI\VM\original`.

### 5.2 Criação da VM no VirtualBox

| Campo | Valor |
| --- | --- |
| Nome | `g1-pc3-vm1` |
| Pasta | `C:\2026.2\BSI\VM\KallineFreitas` |
| ISO | `C:\2026.2\BSI\VM\original\ubuntu-22.04.5-live-server-amd64.iso` |
| Tipo / Versão | Linux / Ubuntu 22.04 LTS (Jammy Jellyfish) (64-bit) |
| Instalação desassistida | desmarcada (instalação manual) |
| Memória / CPU | 1536 MB / 1 CPU |
| Disco | 32 GB, VDI, dinamicamente alocado |
| Rede | Adaptador 1 em NAT, com redirecionamento de porta SSH (`127.0.0.1:5231` → `10.0.2.15:22`) |

![Configuração da g1-pc3-vm1 no VirtualBox](imagens/pc3_vm5_config_hardware.png)

### 5.3 Instalação do Ubuntu Server

| Tela do instalador | Opção escolhida |
| --- | --- |
| Language / Keyboard | English / Portuguese (Brazil) |
| Type of install | Ubuntu Server |
| Network | enp0s3 em DHCPv4 (NAT) — 10.0.2.15/24 |
| Proxy / Mirror | em branco / padrão |
| Storage | Custom storage layout com LVM |
| Profile | Your name `Administrador` · server `g1-pc3-vm1` · user `administrador` |
| Ubuntu Pro | Skip for now |
| SSH | **[X] Install OpenSSH server** e [X] Allow password authentication over SSH |
| Featured snaps | nenhum |

Particionamento criado (tela *Storage configuration*):

| Ponto de montagem | Tamanho | Tipo | Dispositivo |
| --- | --- | --- | --- |
| (BIOS grub spacer) | 1 MB | — | partition 1 |
| `/boot` | 1,000 GB | ext4 | partition 2 |
| `/` | 29,000 GB | ext4 | LV `ubuntu-lv` no VG `ubuntu-vg` |
| `SWAP` | 1,996 GB | swap | LV `swap-lv` no VG `ubuntu-vg` |

![Particionamento LVM](imagens/g1-pc3-vm1_particionamento.png)

Primeiro login como `administrador`, com o resumo do sistema:

```text
IPv4 address for enp0s3: 10.0.2.15
73 updates can be applied immediately.
```

![Primeiro login](imagens/g1-pc3-vm1_primeiro_login.png)

### 5.4 Preparação em NAT (pacotes e script)

```bash
$ sudo apt update
Hit:1 http://security.ubuntu.com/ubuntu jammy-security InRelease
Hit:2 http://archive.ubuntu.com/ubuntu jammy InRelease
Hit:3 http://archive.ubuntu.com/ubuntu jammy-updates InRelease
Hit:4 http://archive.ubuntu.com/ubuntu jammy-backports InRelease
...
66 packages can be upgraded. Run 'apt list --upgradable' to see them.
$ sudo apt install -y net-tools traceroute
...
$ wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
...
$ ls -l validacao-pf.sh
-rw-rw-r-- 1 administrador administrador 9718 Nov 26 19:35 validacao-pf.sh
```

Configuração do script (seção *CONFIGURAÇÃO DO GRUPO*):

```bash
$ sed -i 's/^GRUPO=[0-9]*/GRUPO=1/' validacao-pf.sh
$ sed -i 's/^USUARIOS=.*/USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )/' validacao-pf.sh
$ grep -E '^(GRUPO|USUARIOS)=' validacao-pf.sh
GRUPO=1                     
USUARIOS=("barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes")
```

![Script configurado](imagens/g1-pc3-vm1_script_configurado.png)

### 5.5 Memória final

A memória foi reduzida de 1536 MB para **512 MB** depois da instalação. No primeiro boot com 512 MB, a VM não iniciava: parava com *Kernel panic — System is deadlocked on memory* (ver seção 5.9). A solução foi ligar a VM com 1024 MB e gerar um initramfs menor, só com os módulos que a VM usa (`MODULES=dep`). Depois disso, a VM voltou a iniciar com 512 MB.

```bash
$ sudo sed -i 's/^MODULES=.*/MODULES=dep/' /etc/initramfs-tools/initramfs.conf
$ grep ^MODULES /etc/initramfs-tools/initramfs.conf
MODULES=dep
$ sudo update-initramfs -u
update-initramfs: Generating /boot/initrd.img-5.15.0-204-generic
I: The initramfs will attempt to resume from /dev/dm-1
I: (/dev/mapper/ubuntu--vg-swap--lv)
I: Set the RESUME variable to override this.
```

Memória medida com `free -h` depois de voltar para 512 MB:

```text
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           454Mi       156Mi        72Mi       1.0Mi       225Mi       276Mi
Swap:          2.0Gi          0B       2.0Gi
```

![Kernel panic com 512 MB](imagens/g1-pc3-vm1_kernel_panic_512mb.png)
![update-initramfs](imagens/g1-pc3-vm1_initramfs.png)
![free -h com 512 MB](imagens/g1-pc3-vm1_free_512mb.png)

### 5.6 Criação da g1-pc3-vm2 (clone)

A `g1-pc3-vm1` foi configurada até o fim da fase em NAT (FQDN, `/etc/hosts`, Netplan e cópias dos arquivos) e desligada. Só então foi clonada.

1. Clonar a `g1-pc3-vm1` → nome `g1-pc3-vm2`, pasta `C:\2026.2\BSI\VM\KallineFreitas`.
2. Política de MAC: **Gerar novos endereços MAC para todas as placas de rede**.
3. Tipo de clone: clone completo.
4. Na `g1-pc3-vm2`, a porta do hospedeiro do redirecionamento SSH foi trocada de `5231` para `5232`, para as duas VMs poderem ficar ligadas ao mesmo tempo.

| VM | Endereço MAC |
| --- | --- |
| g1-pc3-vm1 | 08:00:27:39:A8:E6 |
| g1-pc3-vm2 | 08:00:27:A2:20:3C |


![MAC das VMs do PC3](imagens/pc3_mac_vm5.png)
![MAC das VMs do PC3](imagens/pc3_mac_vm6.png)

### 5.7 Identidade própria da g1-pc3-vm2

O clone herda o hostname, o `machine-id` e as chaves SSH da VM original. O `machine-id` é o identificador interno da instalação, e as chaves de host identificam o servidor SSH. Por isso, na VM clonada, o nome foi trocado e o `machine-id` e as chaves foram gerados de novo.

```bash
$ cat /etc/machine-id            # na g1-pc3-vm1
8e04cd96d6ce450cbc8e31ccb34eaf5d
$ sudo hostnamectl set-hostname g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab
$ sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2/' /etc/hosts
$ sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
$ sudo systemd-machine-id-setup
$ sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
$ sudo rm -f /etc/ssh/ssh_host_*
$ sudo ssh-keygen -A
$ cat /etc/machine-id            # na g1-pc3-vm2
3e143084f238487f8b3be605716a5ea6
$ ls -l --time-style=long-iso /etc/machine-id /etc/ssh/ssh_host_ed25519_key
-r--r--r-- 1 root root  33 2026-12-01 01:23 /etc/machine-id
-rw------- 1 root root 444 2026-12-01 01:23 /etc/ssh/ssh_host_ed25519_key
$ hostname
g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab
$ grep 127.0.1.1 /etc/hosts
127.0.1.1 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2
```

| Identidade | g1-pc3-vm1 | g1-pc3-vm2 |
| --- | --- | --- |
| Hostname | g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab |
| MAC | 08:00:27:39:A8:E6 | 08:00:27:A2:20:3C |
| machine-id | 8e04cd96d6ce450cbc8e31ccb34eaf5d | 3e143084f238487f8b3be605716a5ea6 |
| Chaves SSH | originais | geradas de novo |

![machine-id novo na g1-pc3-vm2](imagens/g1-pc3-vm2_machine-id.png)
![machine-id e chaves SSH criados na mesma hora](imagens/g1-pc3-vm2_machine-id_data.png)


### 5.8 Extension Pack

Oracle VirtualBox Extension Pack 7.2.22r175245 instalado e ativo no PC3 (Roteiro 01, seção 5.2).

![Extension Pack](imagens/pc3_extension_pack.png)

### 5.9 Dificuldades e soluções (PC3)

| Problema | Causa | Solução |
| --- | --- | --- |
| Disco proposto com 25 GB no assistente do VirtualBox | O assistente usa um tamanho padrão menor que o do roteiro | Tamanho ajustado para 32 GB antes de finalizar a VM |
| *Kernel panic — System is deadlocked on memory* ao ligar com 512 MB | O initramfs era grande demais para ser descompactado na memória durante o boot | VM ligada com 1024 MB, `MODULES=dep` no `initramfs.conf` e `update-initramfs -u`; depois a VM subiu com 512 MB |
| SSH pelo PowerShell na g1-pc3-vm2 deu `Connection reset` | O clone já tinha o Netplan com IP fixo e perdeu o `10.0.2.15` do NAT, que é o destino do redirecionamento de porta | Na janela da VM, `sudo ip addr add 10.0.2.15/24 dev enp0s3` (temporário, só em memória); o SSH voltou a funcionar |

![Disco com 25 GB no assistente](imagens/g1-pc3-vm1_disco_25gb.png)
![SSH com Connection reset na vm2](imagens/g1-pc3-vm2_ssh_connection_reset.png)
![vm2 sem o IP do NAT](imagens/g1-pc3-vm2_ip_clone_21.png)
![vm2 com o IP temporário do NAT](imagens/g1-pc3-vm2_ip_nat_temporario.png)

---

## 6. PC4 — g1-pc4-vm1 e g1-pc4-vm2 (responsável: Vivian Pontes)

O PC4 é o computador da Vivian Pontes. A máquina virtual original foi instalada e preparada inicialmente em NAT, permitindo a instalação dos pacotes necessários e o download do script de validação. Posteriormente, foi realizada a clonagem da máquina virtual e a configuração das identidades individuais das duas VMs.

### 6.1 Preparação do Windows

Host: Windows com Oracle VirtualBox 7.2.8 r173730.

Foi realizado o download da imagem ISO `ubuntu-22.04.5-live-server-amd64.iso`, disponibilizada no site oficial do Ubuntu.

A organização dos arquivos seguiu a estrutura de diretórios proposta pelo roteiro da disciplina:

```text
C:\2026.2\BSI\VM\
├── original\
│   └── ubuntu-22.04.5-live-server-amd64.iso
└── <NomeDaAluna>\
    └── ubuntu_server\
```

### 6.2 Criação da VM no VirtualBox

A máquina virtual foi criada inicialmente com o nome `ubuntu_server` e posteriormente identificada como `g1-pc4-vm1`, seguindo o padrão de nomenclatura estabelecido para o Grupo 1.

| Campo | Valor |
| --- | --- |
| Nome | `g1-pc4-vm1` |
| ISO | `ubuntu-22.04.5-live-server-amd64.iso` |
| Tipo / Versão | Linux / Ubuntu (64-bit) |
| Instalação desassistida | Desativada (instalação manual) |
| Memória / CPU | 1536 MB / 1 CPU |
| Disco | 32 GB, VDI, dinamicamente alocado |
| Rede | Adaptador 1 em NAT |

A imagem ISO foi associada à controladora IDE, enquanto o disco rígido virtual permaneceu associado à controladora SATA.

As duas máquinas virtuais possuem um processador virtual, com limite de processamento de 100%, conforme verificado em Configurações → Sistema → Processador.

![Configuração do processador da g1-pc4-vm1](imagens/g1-pc4-vm1_cpu.png)

![Configuração do processador da g1-pc4-vm2](imagens/g1-pc4-vm2_cpu.png)

### 6.3 Instalação do Ubuntu Server

| Tela do instalador | Opção escolhida |
| --- | --- |
| Language / Keyboard | English / Portuguese (Brazil), conforme o roteiro |
| Installer update | Continue without updating |
| Type of install | Ubuntu Server |
| Network | enp0s3 em DHCPv4 (NAT) — 10.0.2.15/24 |
| Proxy / Mirror | Em branco / padrão, conforme o roteiro |
| Storage | Custom storage layout com LVM |
| Profile | Your name `Administrador` · server `ubuntuserver` · user `administrador` |
| Ubuntu Pro | Skip for now, conforme o roteiro |
| SSH | Install OpenSSH server |
| Featured snaps | Nenhum, conforme o roteiro |

Durante a instalação, foi apresentada uma opção de atualização do instalador. Optou-se por continuar sem atualizar, mantendo a versão disponibilizada na imagem ISO.

O particionamento foi realizado manualmente por meio da opção *Custom storage layout*, utilizando LVM.

Particionamento criado:

| Ponto de montagem | Tamanho | Tipo | Dispositivo |
| --- | --- | --- | --- |
| (BIOS GRUB spacer) | 1 MB | — | partition 1 |
| `/boot` | 1,000 GB | ext4 | partition 2 |
| `/` | 29,000 GB | ext4 | LV `ubuntu-lv` no VG `ubuntu-vg` |
| `SWAP` | 1,996 GB | swap | LV `swap-lv` no VG `ubuntu-vg` |

Após a instalação e a clonagem, o particionamento foi verificado nas duas máquinas virtuais por meio dos seguintes comandos:

```bash
hostname
lsblk
free -h
```

As duas VMs apresentaram a seguinte estrutura de armazenamento:

```text
sda                         32G   disk
├─sda1                       1M   part
├─sda2                       1G   part  /boot
└─sda3                      31G   part
  ├─ubuntu--vg-ubuntu--lv   29G   lvm   /
  └─ubuntu--vg-swap--lv      2G   lvm   [SWAP]
```

![Particionamento e memória da g1-pc4-vm1](imagens/g1-pc4-vm1_lsblk_free.png)

![Particionamento e memória da g1-pc4-vm2](imagens/g1-pc4-vm2_lsblk_free.png)

O serviço OpenSSH Server também foi instalado e posteriormente verificado:

```bash
systemctl status ssh --no-pager
```

O resultado apresentou o serviço como `active (running)` e `enabled`, com a porta TCP 22 em escuta.

![OpenSSH Server ativo na g1-pc4-vm1](imagens/g1-pc4-vm1_ssh_status.png)

### 6.4 Preparação em NAT (pacotes e script)

Com a máquina virtual ainda utilizando o adaptador de rede em modo NAT, foram realizadas a atualização do catálogo de pacotes e a instalação dos utilitários de rede.

```bash
sudo apt update
sudo apt install -y net-tools traceroute
```

Em seguida, foi realizado o download do script de validação disponibilizado pelo professor no repositório oficial da disciplina:

```bash
wget https://raw.githubusercontent.com/alaelson/fnrc_bsi_2026.2/main/projeto-final/validacao-pf.sh
```

O download foi concluído com sucesso:

```text
2026-11-27 20:12:05 (88.9 MB/s) - 'validacao-pf.sh' saved [9719/9719]
```

Para verificar a disponibilidade dos utilitários instalados, foram executados os seguintes comandos:

```bash
which ifconfig
which netstat
which route
which traceroute
ls -lh validacao-pf.sh
```

Resultados obtidos:

```text
/usr/sbin/ifconfig
/usr/bin/netstat
/usr/sbin/route
/usr/sbin/traceroute

-rw-rw-r-- 1 administrador administrador 9.5K Nov 27 20:12 validacao-pf.sh
```

![Download do script e verificação dos utilitários de rede](imagens/g1-pc4-vm1_script_pacotes.png)

Inicialmente, o script apresentava as configurações padrão do grupo modelo (`GRUPO=0`) e usuários fictícios.

![Configuração original do script de validação](imagens/g1-pc4-vm1_script_antes.png)

Para configurar o script de acordo com o Grupo 1, foi utilizado o editor Nano:

```bash
nano validacao-pf.sh
```

Na seção *CONFIGURAÇÃO DO GRUPO*, foram definidas as seguintes variáveis:

```bash
GRUPO=1
TURMA="bsi-26-2"
USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )
ADMIN="administrador"
IFACE="enp0s3"
```

As demais configurações do script foram mantidas, pois os endereços IP e os nomes das máquinas são calculados automaticamente a partir do número do grupo.

Para conferir as variáveis configuradas, utilizou-se o comando:

```bash
grep -n -E '^(GRUPO|USUARIOS)=' validacao-pf.sh
```

Configuração final:

```text
18:GRUPO=1
20:USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )
```

A configuração do script foi realizada nas duas máquinas virtuais do PC4.

![Configuração do script na g1-pc4-vm1](imagens/g1-pc4-vm1_script_configurado.png)

![Configuração do script na g1-pc4-vm2](imagens/g1-pc4-vm2_script_configurado.png)

### 6.5 Memória final

Após a instalação do Ubuntu Server, a máquina virtual foi desligada por meio do comando:

```bash
sudo poweroff
```

A memória RAM foi inicialmente reduzida de 1536 MB para 512 MB, conforme estabelecido no roteiro.

Entretanto, durante a inicialização com 512 MB, foi apresentado o seguinte erro:

```text
Kernel panic - not syncing:
System is deadlocked on memory
```

Para solucionar o problema, a máquina virtual foi desligada e a quantidade de memória RAM foi aumentada nas configurações do VirtualBox.

Após essa alteração, o Ubuntu Server voltou a inicializar normalmente, sem necessidade de reinstalação do sistema operacional ou alteração do particionamento.

As duas VMs do PC4 ficaram com **768 MB de memória RAM**, valor confirmado em Configurações → Sistema → Placa-Mãe.

![Memória RAM da g1-pc4-vm1](imagens/g1-pc4-vm1_memoria.png)

![Memória RAM da g1-pc4-vm2](imagens/g1-pc4-vm2_memoria.png)

A memória reconhecida pelo sistema operacional foi verificada por meio do comando:

```bash
free -h
```

Resultado da g1-pc4-vm1:

```text
              total    used    free    shared    buff/cache    available
Mem:          705Mi   181Mi   113Mi     1.0Mi         409Mi        415Mi
Swap:         2.0Gi   0.0Ki   2.0Gi
```

Resultado da g1-pc4-vm2:

```text
              total    used    free    shared    buff/cache    available
Mem:          705Mi   173Mi   111Mi     1.0Mi         419Mi        423Mi
Swap:         2.0Gi   0.0Ki   2.0Gi
```

| Configuração | g1-pc4-vm1 | g1-pc4-vm2 |
| --- | --- | --- |
| RAM configurada no VirtualBox | 768 MB | 768 MB |
| RAM reconhecida pelo Ubuntu | 705 MiB | 705 MiB |
| Memória Swap | 2 GiB | 2 GiB |
| Swap utilizada | 0 KiB | 0 KiB |

A diferença entre a memória configurada no VirtualBox e a memória reconhecida pelo Ubuntu está relacionada à memória reservada pelo sistema.

### 6.6 Criação da g1-pc4-vm2 (clone)

A máquina virtual `g1-pc4-vm2` foi criada a partir da clonagem da `g1-pc4-vm1`.

A máquina clonada manteve o sistema operacional, o particionamento LVM, os pacotes instalados, os usuários cadastrados e as configurações de hardware da máquina original.

Após a clonagem, foram verificadas as configurações das duas máquinas virtuais:

| Configuração | g1-pc4-vm1 | g1-pc4-vm2 |
| --- | --- | --- |
| CPU | 1 | 1 |
| RAM | 768 MB | 768 MB |
| Disco virtual | 32 GB | 32 GB |
| `/boot` | 1 GB | 1 GB |
| `/` | 29 GB | 29 GB |
| Swap | Aproximadamente 2 GB | Aproximadamente 2 GB |

Para garantir que as máquinas possuíssem endereços MAC distintos, foram executados os seguintes comandos nas duas VMs:

```bash
hostname
ip link show enp0s3
cat /sys/class/net/enp0s3/address
```

| VM | Endereço MAC |
| --- | --- |
| g1-pc4-vm1 | 08:00:27:E6:96:F1 |
| g1-pc4-vm2 | 08:00:27:E7:30:7E |

Os endereços MAC foram comparados com os das demais máquinas virtuais do grupo, não sendo identificados endereços duplicados.

![Endereço MAC da g1-pc4-vm1](imagens/g1-pc4-vm1_mac.png)

![Endereço MAC da g1-pc4-vm2](imagens/g1-pc4-vm2_mac.png)

### 6.7 Identidade própria da g1-pc4-vm2

A clonagem de uma máquina virtual pode copiar o hostname, o `machine-id` e as chaves de identificação SSH da máquina original.

O `machine-id` é o identificador interno da instalação do sistema operacional, enquanto as chaves de host SSH são utilizadas para identificar o servidor durante uma conexão remota.

Para garantir que as duas máquinas virtuais do PC4 possuíssem identidades próprias, foram realizadas verificações individuais.

Na g1-pc4-vm1:

```bash
hostname
```

```text
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
```

```bash
cat /etc/machine-id
```

```text
8234afe4378242679cf6eacec5ddef96
```

Na g1-pc4-vm2:

```bash
hostname
```

```text
g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
```

```bash
cat /etc/machine-id
```

```text
c6a4ed89884e44d292e8d994846eef3d
```

![Identidade da g1-pc4-vm1](imagens/g1-pc4-vm1_identidade.png)

![Identidade da g1-pc4-vm2](imagens/g1-pc4-vm2_identidade.png)

Para verificar as chaves de identificação SSH, foi executado o seguinte comando nas duas máquinas:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

A comparação das impressões digitais (fingerprints) confirmou que as duas máquinas virtuais possuem chaves de identificação ED25519 distintas.

![Fingerprint da chave SSH da g1-pc4-vm1](imagens/g1-pc4-vm1_fingerprint.png)

![Fingerprint da chave SSH da g1-pc4-vm2](imagens/g1-pc4-vm2_fingerprint.png)

Também foi verificado o funcionamento do serviço SSH nas duas máquinas:

```bash
systemctl status ssh --no-pager
```

O serviço apresentou o estado `active (running)` nas duas VMs, estando habilitado para iniciar automaticamente com o sistema operacional e escutando conexões na porta TCP 22.

![Serviço SSH ativo na g1-pc4-vm1](imagens/g1-pc4-vm1_ssh_status.png)

![Serviço SSH ativo na g1-pc4-vm2](imagens/g1-pc4-vm2_ssh_status.png)

Resumo das identidades das duas máquinas:

| Identidade | g1-pc4-vm1 | g1-pc4-vm2 |
| --- | --- | --- |
| Hostname | g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab | g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab |
| MAC | 08:00:27:E6:96:F1 | 08:00:27:E7:30:7E |
| machine-id | 8234afe4378242679cf6eacec5ddef96 | c6a4ed89884e44d292e8d994846eef3d |
| Chaves SSH ED25519 | Próprias | Próprias |
| Serviço SSH | active (running) | active (running) |

As verificações confirmaram que as duas máquinas virtuais possuem identidades distintas, não sendo necessário realizar novas alterações nesses identificadores.

### 6.8 Extension Pack

Foi realizada a instalação do Oracle VirtualBox Extension Pack, versão **7.2.8 r173730**, correspondente à versão do VirtualBox utilizada no computador.

A instalação foi verificada por meio do Gerenciador de Extensões do VirtualBox.

| Informação | Resultado |
| --- | --- |
| Nome | Oracle VirtualBox Extension Pack |
| Versão | 7.2.8 r173730 |
| Estado | Ativo |

![Extension Pack instalado e ativo no PC4](imagens/pc4_extension_pack.png)

### 6.9 Dificuldades e soluções (PC4)

| Problema | Causa | Solução |
| --- | --- | --- |
| Necessidade de associar manualmente a imagem ISO ao dispositivo óptico virtual | A imagem ISO precisava ser disponibilizada à VM para iniciar a instalação | Associação da ISO à controladora IDE em Configurações → Armazenamento |
| Disponibilidade de uma versão mais recente do instalador durante a instalação | O instalador identificou uma atualização disponível | Selecionada a opção *Continue without updating*, mantendo a versão presente na ISO |
| Particionamento precisava seguir os tamanhos estabelecidos no roteiro | Necessidade de definir manualmente as partições e os volumes lógicos | Utilização de *Custom storage layout* com LVM, criando `/boot`, volume raiz e Swap |
| *Kernel panic — System is deadlocked on memory* ao iniciar com 512 MB | Memória RAM insuficiente durante a inicialização do sistema | Memória RAM ajustada para 768 MB nas duas máquinas virtuais |
| VirtualBox não encontrou a interface física `Realtek PCIe GbE Family Controller` | A VM estava configurada para utilizar uma interface física indisponível no computador em que foi aberta | Ajuste da interface física selecionada nas configurações de rede do VirtualBox |
| Script de validação apresentava `GRUPO=0` e usuários fictícios | O script foi baixado com as configurações padrão do grupo modelo | Edição do arquivo `validacao-pf.sh` pelo Nano, definindo `GRUPO=1` e os quatro usuários do grupo |

![Erro de interface física de rede no VirtualBox](imagens/g1-pc4-vm1_erro_interface.png)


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
| g1-pc1-vm1 | 1 | 1536 MB | <...> | 32 GB VDI dinâmico | /boot 1 GB, / 29 GB (LVM), swap ~2 GB | <...> |
| g1-pc1-vm2 | 1 | — | <...> | 32 GB VDI dinâmico | idem | <...> |
| g1-pc2-vm1 | 1 | 1536 MB | 768 MB | 32 GB VDI dinâmico | /boot 1 GB, / 29 GB (LVM), swap 1,996 GB | Instalada do ISO |
| g1-pc2-vm2 | 1 | — | 768 MB | 32 GB (clone vinculado) | idem | Clone da g1-pc2-vm1 |
| g1-pc3-vm1 | 1 | 1536 MB | 512 MB | 32 GB VDI dinâmico | idem | Instalada do ISO |
| g1-pc3-vm2 | 1 | — | 512 MB | 32 GB VDI dinâmico | idem | Clone da g1-pc3-vm1 |
| g1-pc4-vm1 | 1 | 1536 MB | <...> | 32 GB VDI dinâmico | idem | <...> |
| g1-pc4-vm2 | 1 | — | <...> | 32 GB VDI dinâmico | idem | <...> |

---

## 3. PC1 — g1-pc1-vm1 e g1-pc1-vm2 (responsável: Bárbara Acioli)

<!-- Bárbara: siga a mesma estrutura da seção 4 (PC2). -->

---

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
![Profile setup](imagens/g1-pc3-vm1_profile.png)
![OpenSSH Server instalado](imagens/g1-pc3-vm1_ssh_install.png)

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
PREENCHER: colar a saída do ls -l
```

Configuração do script (seção *CONFIGURAÇÃO DO GRUPO*):

```bash
$ sed -i 's/^GRUPO=[0-9]*/GRUPO=1/' validacao-pf.sh
$ sed -i 's/^USUARIOS=.*/USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )/' validacao-pf.sh
$ grep -E '^(GRUPO|USUARIOS)=' validacao-pf.sh
GRUPO=1                     
USUARIOS=("barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes")
```

![Pacotes instalados](imagens/g1-pc3-vm1_apt_install.png)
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
| MAC | 08:00:27:39:A8:E6 | PREENCHER |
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

<!-- Vivian Pontes: siga a mesma estrutura da seção 4 (PC2). -->

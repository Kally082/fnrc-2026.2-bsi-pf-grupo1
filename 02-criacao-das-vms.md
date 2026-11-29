# 02 — Criação das VMs

## 1. Ambiente

| Item | Valor |
| --- | --- |
| Hipervisor | Oracle VirtualBox 7.2.6 r172322 + Extension Pack 7.2.6 |
| Sistema convidado | Ubuntu Server 22.04.5 LTS (64-bit) — `ubuntu-22.04.5-live-server-amd64.iso` |
| Pasta do ISO | `C:\2026.2\BSI\VM\original` |
| Pasta das VMs | `C:\2026.2\BSI\VM\<NomeDaAluna>` |

<!-- Cada integrante confere a versão do VirtualBox do próprio PC em Ajuda → Sobre. -->

## 2. Hardware das 8 VMs

| VM | CPU | RAM na instalação | RAM final | Disco | Partições | Como foi criada |
| --- | --- | --- | --- | --- | --- | --- |
| g1-pc1-vm1 | 1 | 1536 MB | <...> | 32 GB VDI dinâmico | /boot 1 GB, / 29 GB (LVM), swap ~2 GB | <...> |
| g1-pc1-vm2 | 1 | — | <...> | 32 GB VDI dinâmico | idem | <...> |
| g1-pc2-vm1 | 1 | 1536 MB | 768 MB | 32 GB VDI dinâmico | /boot 1 GB, / 29 GB (LVM), swap 1,996 GB | Instalada do ISO |
| g1-pc2-vm2 | 1 | — | 768 MB | 32 GB (clone vinculado) | idem | Clone vinculado da g1-pc2-vm1 |
| g1-pc3-vm1 | 1 | 1536 MB | <...> | 32 GB VDI dinâmico | idem | <...> |
| g1-pc3-vm2 | 1 | — | <...> | 32 GB VDI dinâmico | idem | <...> |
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

<!-- Kalline: siga a mesma estrutura da seção 4 (PC2). -->

---

## 6. PC4 — g1-pc4-vm1 e g1-pc4-vm2 (responsável: Vivian Pontes)

<!-- Vivian Pontes: siga a mesma estrutura da seção 4 (PC2). -->

# 06 — Testes e validação
Data dos testes coletivos: **02/12/2026**, no laboratório, com os PCs 1, 2 e 3.

Em **07/12/2026**, foram realizados os testes individuais de conectividade, SSH e validação preliminar das duas máquinas virtuais do PC4. Os testes de comunicação entre o PC4 e os demais computadores do grupo permanecem pendentes.


O passo a passo dos testes, com a explicação de cada comando, está no [roteiro de testes](roteiro-de-testes.md).

## 1. Resumo

| Teste | Origem | Destino | Usuário | Resultado | Evidência |
| --- | --- | --- | --- | --- | --- |
| Ping pelo IP | g1-pc4-vm1 | g1-pc4-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm1_ping.png) |
| Ping pelo IP | g1-pc4-vm2 | g1-pc4-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm2_ping.png) |
| Ping pelo apelido | g1-pc4-vm1 | g1-pc4-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm1_ping.png) |
| Ping pelo apelido | g1-pc4-vm2 | g1-pc4-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm2_ping.png) |
| Ping pelo FQDN | g1-pc4-vm1 | g1-pc4-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm1_ping_fqdn.png) |
| Ping pelo FQDN | g1-pc4-vm2 | g1-pc4-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm2_ping_fqdn.png) |
| SSH pelo nome | g1-pc4-vm1 | g1-pc4-vm2 | `vivian.pontes` | ✅ | [imagem](imagens/g1-pc4-vm1_ssh_vm2.png) |
| SSH pelo nome | g1-pc4-vm2 | g1-pc4-vm1 | `vivian.pontes` | ✅ | [imagem](imagens/g1-pc4-vm2_ssh_encerramento.png) |
| SSH pelo nome | g1-pc1-vm1 | g1-pc2-vm1 | `barbara.acioli` | ✅ | [imagem](imagens/g1-pc1-vm1_ssh_pc2-vm1_w.jpg) |
| SSH pelo nome | g1-pc2-vm1 | g1-pc1-vm1 | `vivian.santos` | ✅ | [imagem](imagens/g1-pc2-vm1_ssh_pc1-vm1.jpg) |
| SSH pelo nome | g1-pc3-vm1 | g1-pc1-vm1 | `kalline.freitas` | ✅ | [imagem](imagens/g1-pc3-vm1_ssh_pc1-vm1.jpg) |
| Ping (IP, apelido e FQDN) | g1-pc1-vm2 | g1-pc2-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc1-vm2_ping_g1-pc2-vm1.png) |
| Ping (IP, apelido e FQDN) | g1-pc2-vm1 | g1-pc1-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc2-vm1_ping_g1-pc1-vm2.png) |
| Ping (IP, apelido e FQDN) | g1-pc4-vm1 | g1-pc2-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm1_ping_g1-pc2-vm2.jpg) |
| Ping (IP, apelido e FQDN) | g1-pc4-vm2 | g1-pc3-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc4-vm2_ping_g1-pc3-vm1.jpg) |
| SSH pelo nome | g1-pc2-vm1 | g1-pc1-vm2 | `vivian.santos` | ✅ | [imagem](imagens/ssh_03_pc2_vm1_origem.png) |
| SSH pelo nome | g1-pc1-vm2 | g1-pc2-vm1 | `barbara.acioli` | ✅ | [imagem](imagens/ssh_02_pc1_vm2_origem.png) |
| SSH pelo nome | g1-pc4-vm1 | g1-pc2-vm2 | `vivian.pontes` | ✅ | [imagem](imagens/ssh_07_pc4_vm1_origem.jpg) |


Todos os acessos por SSH usaram o **nome** da máquina de destino. Por isso eles comprovam, ao mesmo
tempo, a resolução de nomes pelo `/etc/hosts`, a comunicação IP entre PCs diferentes e o serviço SSH
com o usuário de cada integrante. Os testes que ainda faltam serão feitos com as 8 VMs ligadas.

## 2. Matriz de comunicação

Linha = origem, coluna = destino. **P** = ping com 0% de perda · **S** = acesso SSH com o próprio usuário · em branco = ainda não registrado.

| Origem \ Destino | pc1-vm1 | pc1-vm2 | pc2-vm1 | pc2-vm2 | pc3-vm1 | pc3-vm2 | pc4-vm1 | pc4-vm2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| g1-pc1-vm1 | — | | S | | | | | |
| g1-pc1-vm2 | P | — | P/S | | | | | |
| g1-pc2-vm1 | S | P/S | — | P | | | | |
| g1-pc2-vm2 | | | P | — | | | | |
| g1-pc3-vm1 | S | | | | — | P | | |
| g1-pc3-vm2 | | | | | P | — | | |
| g1-pc4-vm1 | | | | P/S | | | — | P/S |
| g1-pc4-vm2 | | | | | P | S | P/S | — |

---

## 3. Testes dentro de cada PC

### 3.1 PC2 (Vivian Santos)

VMs importadas no PC do laboratório `L103M21W` (IP do Windows `172.20.21.42`, placa Realtek PCIe GbE Family Controller), a partir de um `.ova` exportado do notebook.

**g1-pc2-vm1:**

```bash
$ ip -c -4 addr show enp0s3
    inet 192.168.26.19/28 brd 192.168.26.31 scope global enp0s3
$ ping -c 3 g1-pc2-vm2
PING g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.20) 56(84) bytes of data.
64 bytes from g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.20): icmp_seq=1 ttl=64 time=1.65 ms
64 bytes from g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.20): icmp_seq=2 ttl=64 time=0.749 ms
64 bytes from g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.20): icmp_seq=3 ttl=64 time=1.05 ms
3 packets transmitted, 3 received, 0% packet loss, time 2001ms
$ ip neigh
192.168.26.20 dev enp0s3 lladdr 08:00:27:79:48:92 STALE
$ route -n
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.26.16   0.0.0.0         255.255.255.240 U     0      0        0 enp0s3
```

![Testes na g1-pc2-vm1](imagens/g1-pc2-vm1_lab_rede.jpg)

**g1-pc2-vm2:**

```bash
$ ip -c -4 addr show enp0s3
    inet 192.168.26.20/28 brd 192.168.26.31 scope global enp0s3
$ ping -c 3 g1-pc2-vm1
PING g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19) 56(84) bytes of data.
...
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
$ ip neigh
192.168.26.19 dev enp0s3 lladdr 08:00:27:82:98:74 REACHABLE
```

![Testes na g1-pc2-vm2](imagens/g1-pc2-vm2_lab_rede.jpg)
![Usuários na g1-pc2-vm2](imagens/g1-pc2-vm2_lab_getent.jpg)

### 3.2 PC3 (Kalline Freitas)

**g1-pc3-vm1:**

```bash
$ ip -c -4 addr show enp0s3
    inet 192.168.26.21/28 brd 192.168.26.31 scope global enp0s3
$ ping -c 3 g1-pc3-vm2
PING g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.22) 56(84) bytes of data.
64 bytes from g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.22): icmp_seq=1 ttl=64 time=1.38 ms
64 bytes from g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.22): icmp_seq=2 ttl=64 time=0.616 ms
64 bytes from g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.22): icmp_seq=3 ttl=64 time=0.656 ms
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
$ ip neigh
192.168.26.22 dev enp0s3 lladdr 08:00:27:12:6d:2a REACHABLE
$ route -n
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
192.168.26.16   0.0.0.0         255.255.255.240 U     0      0        0 enp0s3
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           454Mi       154Mi        64Mi       1.0Mi       234Mi       277Mi
Swap:          2.0Gi          0B       2.0Gi
```

![Testes na g1-pc3-vm1](imagens/g1-pc3-vm1_lab_rede.jpg)

**g1-pc3-vm2:**

```bash
$ ip -c -4 addr show enp0s3
    inet 192.168.26.22/28 brd 192.168.26.31 scope global enp0s3
$ ping -c 3 g1-pc3-vm1
PING g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.21) 56(84) bytes of data.
...
3 packets transmitted, 3 received, 0% packet loss, time 2057ms
$ ip neigh
192.168.26.17 dev enp0s3 lladdr 08:00:27:c9:8c:c3 STALE
192.168.26.21 dev enp0s3 lladdr 08:00:27:83:ad:77 REACHABLE
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
```

A tabela ARP da g1-pc3-vm2 tem também o `192.168.26.17` (g1-pc1-vm1), com o MAC dela. Isso mostra que a VM do PC3 já tinha trocado pacotes com a VM do PC1 pelo switch do laboratório.

![Testes na g1-pc3-vm2](imagens/g1-pc3-vm2_lab_rede.jpg)

**O que esses testes mostram:**

- `ttl=64` sem ser diminuído: não há roteador entre as VMs, porque todas estão na mesma /28.
- `ip neigh`: o ARP descobriu o MAC da outra VM a partir do IP.
- `route -n`: só a rede `192.168.26.16/28`, sem rota padrão, porque a rede do grupo não tem gateway.

---

## 4. SSH entre VMs de PCs diferentes

Cada integrante entrou na VM de outro PC com o **próprio usuário**. O SSH abre o terminal da outra máquina pela rede, criptografado, na porta 22.

### 4.1 Bárbara: da g1-pc1-vm1 para a g1-pc2-vm1

```bash
administrador@g1-pc1-vm1:~$ ssh barbara.acioli@g1-pc2-vm1
barbara.acioli@g1-pc2-vm1:~$ hostname -f
g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
barbara.acioli@g1-pc2-vm1:~$ exit
logout
Connection to g1-pc2-vm1 closed.
```

O `hostname -f` mostra o nome da máquina do PC2: os comandos estavam rodando lá, mesmo digitados no PC1.

### 4.2 Vivian Santos: da g1-pc2-vm1 para a g1-pc1-vm1

```bash
vivian.santos@g1-pc1-vm1:~$ hostname
g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
vivian.santos@g1-pc1-vm1:~$ whoami
vivian.santos
vivian.santos@g1-pc1-vm1:~$ w
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
administ tty1     -                22:10   16.00s  0.07s  0.01s ssh barbara.acioli@g1-pc2-vm1
vivian.s pts/0    192.168.26.19    22:14    0.00s  0.01s  0.00s w
```

![Sessão da vivian.santos na g1-pc1-vm1](imagens/g1-pc2-vm1_ssh_pc1-vm1.jpg)

O `w` mostra as duas direções ao mesmo tempo: no console (`tty1`) da g1-pc1-vm1, a Bárbara estava conectada à g1-pc2-vm1, e a sessão `pts/0` da `vivian.santos` chegava do IP `192.168.26.19`, a g1-pc2-vm1.

No console da g1-pc1-vm1, depois que a Bárbara saiu da g1-pc2-vm1, o `w` continuou mostrando a sessão remota da `vivian.santos`:

```bash
administrador@g1-pc1-vm1:~$ w
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
administ tty1     -                22:10    1.00s  0.06s  0.00s w
vivian.s pts/0    192.168.26.19    22:14   54.00s  0.01s  0.01s -bash
```

![SSH da Bárbara e w na g1-pc1-vm1](imagens/g1-pc1-vm1_ssh_pc2-vm1_w.jpg)

### 4.3 Kalline: da g1-pc3-vm1 para a g1-pc1-vm1

```bash
kalline.freitas@g1-pc1-vm1:~$ hostname
g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
kalline.freitas@g1-pc1-vm1:~$ whoami
kalline.freitas
kalline.freitas@g1-pc1-vm1:~$ w
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
administ tty1     -                22:10    1:07   0.06s  0.03s -bash
vivian.s pts/0    192.168.26.19    22:14   52:04   0.01s  0.01s -bash
kalline. pts/1    192.168.26.21    23:05    1.00s  0.00s  0.00s w
```

![Sessão da kalline.freitas na g1-pc1-vm1](imagens/g1-pc3-vm1_ssh_pc1-vm1.jpg)

Neste momento, a g1-pc1-vm1 tinha **duas sessões remotas de PCs diferentes**: a `vivian.santos` vinda do PC2 (`192.168.26.19`, `pts/0`) e a `kalline.freitas` vinda do PC3 (`192.168.26.21`, `pts/1`).

---

## 5. Script de validação nas 8 VMs

O script precisa das 8 VMs ligadas ao mesmo tempo. Comando, em cada VM:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

Antes do laboratório, ele foi rodado como prévia na g1-pc2-vm1: **50 itens aprovados e 14 falhas**, todas na seção de conectividade (7 VMs × ping e porta 22), porque as outras VMs estavam desligadas. Todos os itens locais passaram: IP, Netplan, hostname, `/etc/hosts`, usuários e SSH.

![Prévia do script na g1-pc2-vm1](imagens/g1-pc2-vm1_validacao_previa.png)


Em 07/12/2026, foi realizada a execução preliminar do script de validação nas duas máquinas virtuais do PC4.

Ambas apresentaram 52 verificações aprovadas, 12 falhas e nenhum aviso, com aproveitamento de 81%. As falhas estavam relacionadas exclusivamente aos testes de conectividade com as seis máquinas virtuais dos demais computadores do grupo.

![Prévia do script na g1-pc4-vm1](imagens/g1-pc4-vm1_validacao_preliminar.png)

![Prévia do script na g1-pc4-vm2](imagens/g1-pc4-vm2_validacao_preliminar.png)

Em 09/12/2026, no laboratório, o script foi rodado de novo nas VMs do PC1 e do PC2. As falhas que restaram são só de conectividade com as VMs do PC3 que estavam desligadas no momento.

![Validação na g1-pc1-vm1](imagens/g1-pc1-vm1_validacao.png)

![Validação na g1-pc1-vm2](imagens/g1-pc1-vm2_validacao.png)

![Validação na g1-pc2-vm1](imagens/g1-pc2-vm1_validacao.png)

![Validação na g1-pc2-vm2](imagens/g1-pc2-vm2_validacao.png)


| VM | Arquivo | Itens com FALHOU |
| --- | --- | --- |
| g1-pc1-vm1 | [validacao-g1-pc1-vm1.txt](validacao/validacao-g1-pc1-vm1.txt) | pendente |
| g1-pc1-vm2 | [validacao-g1-pc1-vm2.txt](validacao/validacao-g1-pc1-vm2.txt) | pendente |
| g1-pc2-vm1 | [validacao-g1-pc2-vm1.txt](validacao/validacao-g1-pc2-vm1.txt) | pendente |
| g1-pc2-vm2 | [validacao-g1-pc2-vm2.txt](validacao/validacao-g1-pc2-vm2.txt) | pendente |
| g1-pc3-vm1 | [validacao-g1-pc3-vm1.txt](validacao/validacao-g1-pc3-vm1.txt) | pendente |
| g1-pc3-vm2 | [validacao-g1-pc3-vm2.txt](validacao/validacao-g1-pc3-vm2.txt) | pendente |
| g1-pc4-vm1 | `validacao-g1-pc4-vm1.txt` | 12 na execução preliminar; validação final pendente |
| g1-pc4-vm2 | `validacao-g1-pc4-vm2.txt` | 12 na execução preliminar; validação final pendente |


---


## 6. PC4 (Vivian Pontes)

No dia 02/12/2026, as VMs do PC4 apresentaram dificuldades de comunicação com as demais máquinas virtuais do grupo, relacionadas à conexão física de rede e a erros de configuração no `/etc/hosts`.

Em 07/12/2026, após a revisão das configurações de rede, dos endereços IP estáticos e dos arquivos `/etc/hosts`, foram realizados novos testes entre as duas máquinas virtuais do PC4.

Os testes contemplaram:

- Comunicação por endereço IP.
- Comunicação pelo nome curto.
- Comunicação pelo FQDN.
- Autenticação por SSH com o usuário pessoal.
- Verificação das sessões SSH no destino.
- Execução preliminar do script de validação.

### 6.1 g1-pc4-vm1

A configuração do endereço IP da interface `enp0s3` foi conferida:

```bash
$ ip -4 addr show enp0s3
    inet 192.168.26.23/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
```

![Configuração de rede da g1-pc4-vm1](imagens/g1-pc4-vm1_netplan_ip.png)

**Teste de ping pelo endereço IP:**

```bash
$ ping -c 4 192.168.26.24
PING 192.168.26.24 (192.168.26.24) 56(84) bytes of data.
64 bytes from 192.168.26.24: icmp_seq=1 ttl=64 time=3.88 ms
64 bytes from 192.168.26.24: icmp_seq=2 ttl=64 time=1.71 ms
64 bytes from 192.168.26.24: icmp_seq=3 ttl=64 time=1.14 ms
64 bytes from 192.168.26.24: icmp_seq=4 ttl=64 time=1.09 ms

--- 192.168.26.24 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 1.087/1.951/3.875/1.136 ms
```

**Teste de ping pelo nome curto:**

```bash
$ ping -c 4 g1-pc4-vm2
PING g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24) 56(84) bytes of data.
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=1 ttl=64 time=0.948 ms
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=2 ttl=64 time=0.971 ms
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=3 ttl=64 time=0.967 ms
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=4 ttl=64 time=2.14 ms

--- g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 0.948/1.256/2.141/0.510 ms
```

![Testes de ping por IP e nome curto na g1-pc4-vm1](imagens/g1-pc4-vm1_ping.png)

**Teste de resolução de nomes e ping pelo FQDN:**

```bash
$ getent hosts g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
192.168.26.24   g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2

$ ping -c 4 g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
PING g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24) 56(84) bytes of data.
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=1 ttl=64 time=1.44 ms
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=2 ttl=64 time=2.40 ms
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=3 ttl=64 time=3.07 ms
64 bytes from g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24): icmp_seq=4 ttl=64 time=2.20 ms

--- g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3007ms
rtt min/avg/max/mdev = 1.441/2.276/3.070/0.580 ms
```

![Teste de ping pelo FQDN na g1-pc4-vm1](imagens/g1-pc4-vm1_ping_fqdn.png)

Todos os testes de ping da g1-pc4-vm1 para a g1-pc4-vm2 foram concluídos com 0% de perda de pacotes.

### 6.2 g1-pc4-vm2

A configuração do endereço IP da interface `enp0s3` foi conferida:

```bash
$ ip -4 addr show enp0s3
    inet 192.168.26.24/28 brd 192.168.26.31 scope global enp0s3
       valid_lft forever preferred_lft forever
```

![Configuração de rede da g1-pc4-vm2](imagens/g1-pc4-vm2_netplan_ip.png)

**Teste de ping pelo endereço IP:**

```bash
$ ping -c 4 192.168.26.23
PING 192.168.26.23 (192.168.26.23) 56(84) bytes of data.
64 bytes from 192.168.26.23: icmp_seq=1 ttl=64 time=1.63 ms
64 bytes from 192.168.26.23: icmp_seq=2 ttl=64 time=1.82 ms
64 bytes from 192.168.26.23: icmp_seq=3 ttl=64 time=1.75 ms
64 bytes from 192.168.26.23: icmp_seq=4 ttl=64 time=2.38 ms

--- 192.168.26.23 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 1.628/1.893/2.376/0.286 ms
```

**Teste de ping pelo nome curto:**

```bash
$ ping -c 4 g1-pc4-vm1
PING g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23) 56(84) bytes of data.
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=1 ttl=64 time=0.889 ms
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=2 ttl=64 time=1.49 ms
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=3 ttl=64 time=2.03 ms
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=4 ttl=64 time=1.92 ms

--- g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 0.889/1.582/2.031/0.448 ms
```

![Testes de ping por IP e nome curto na g1-pc4-vm2](imagens/g1-pc4-vm2_ping.png)

**Teste de resolução de nomes e ping pelo FQDN:**

```bash
$ getent hosts g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
192.168.26.23   g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab g1-pc4-vm1

$ ping -c 4 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
PING g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23) 56(84) bytes of data.
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=1 ttl=64 time=1.33 ms
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=2 ttl=64 time=2.00 ms
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=3 ttl=64 time=2.56 ms
64 bytes from g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23): icmp_seq=4 ttl=64 time=3.40 ms

--- g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 1.334/2.323/3.398/0.757 ms
```

![Teste de ping pelo FQDN na g1-pc4-vm2](imagens/g1-pc4-vm2_ping_fqdn.png)

Também foi realizada a conferência das contas das integrantes:

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
```

![Conferência dos usuários na g1-pc4-vm2](imagens/g1-pc4-vm2_usuarios.png)

**Resultado consolidado dos testes de ping:**

| Origem | Destino | Tipo | Enviados | Recebidos | Perda | RTT médio |
| --- | --- | --- | --- | --- | --- | --- |
| g1-pc4-vm1 | g1-pc4-vm2 | IP | 4 | 4 | 0% | 1.951 ms |
| g1-pc4-vm1 | g1-pc4-vm2 | Nome curto | 4 | 4 | 0% | 1.256 ms |
| g1-pc4-vm1 | g1-pc4-vm2 | FQDN | 4 | 4 | 0% | 2.276 ms |
| g1-pc4-vm2 | g1-pc4-vm1 | IP | 4 | 4 | 0% | 1.893 ms |
| g1-pc4-vm2 | g1-pc4-vm1 | Nome curto | 4 | 4 | 0% | 1.582 ms |
| g1-pc4-vm2 | g1-pc4-vm1 | FQDN | 4 | 4 | 0% | 2.323 ms |
| **Total** | | | **24** | **24** | **0%** | |

Os seis testes foram concluídos com sucesso, confirmando a comunicação bidirecional entre as máquinas virtuais do PC4 e o funcionamento da resolução de nomes.

O `ttl=64` apresentado nas respostas é compatível com a comunicação direta entre as duas máquinas virtuais, pertencentes ao mesmo segmento de rede `/28`.

### 6.3 SSH entre as VMs do PC4

Antes dos testes de acesso remoto, foi verificado o funcionamento do serviço OpenSSH Server nas duas máquinas virtuais:

```bash
$ systemctl status ssh --no-pager
```

O serviço apresentou o estado `active (running)` nas duas máquinas, estando habilitado para iniciar automaticamente com o sistema operacional e escutando conexões na porta TCP 22.

![Serviço SSH ativo na g1-pc4-vm1](imagens/g1-pc4-vm1_ssh_status.png)

![Serviço SSH ativo na g1-pc4-vm2](imagens/g1-pc4-vm2_ssh_status.png)

Também foram consultadas as impressões digitais das chaves SSH ED25519:

```bash
$ ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

A comparação confirmou que as duas VMs possuem chaves de identificação distintas.

![Fingerprint da g1-pc4-vm1](imagens/g1-pc4-vm1_fingerprint.png)

![Fingerprint da g1-pc4-vm2](imagens/g1-pc4-vm2_fingerprint.png)

#### 6.3.1 Vivian Pontes: da g1-pc4-vm1 para a g1-pc4-vm2

A partir do terminal da g1-pc4-vm1, foi iniciada uma conexão SSH utilizando o usuário pessoal da integrante:

```bash
administrador@g1-pc4-vm1:~$ ssh vivian.pontes@g1-pc4-vm2
```

Após a autenticação, foram executados os comandos:

```bash
vivian.pontes@g1-pc4-vm2:~$ hostname -f
g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab

vivian.pontes@g1-pc4-vm2:~$ whoami
vivian.pontes
```

O comando `hostname -f` confirmou a identidade da máquina de destino, enquanto o comando `whoami` confirmou o usuário autenticado.

![Acesso SSH da g1-pc4-vm1 para a g1-pc4-vm2](imagens/g1-pc4-vm1_ssh_vm2.png)

Com a sessão SSH ainda aberta, foram executados os comandos `w` e `ss -tn` no console local da g1-pc4-vm2:

```bash
administrador@g1-pc4-vm2:~$ w
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
administ tty1     -                19:49    4.00s  0.05s  0.00s w
vivian.p pts/0    192.168.26.23    20:08    1:13   0.03s  0.03s -bash
```

O comando `w` apresentou duas sessões: uma local, do usuário administrador, e outra remota, do usuário `vivian.pontes`, proveniente do endereço IP da g1-pc4-vm1.

```bash
administrador@g1-pc4-vm2:~$ ss -tn
State  Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
ESTAB  0       0       192.168.26.24:22   192.168.26.23:52378
```

A conexão TCP apresentou o estado `ESTAB`, indicando que estava estabelecida entre a porta temporária `52378` da g1-pc4-vm1 e a porta `22` da g1-pc4-vm2.

![Confirmação da sessão SSH recebida na g1-pc4-vm2](imagens/g1-pc4-vm2_sessao_ssh_recebida.png)

Após a validação, a conexão foi encerrada no terminal de origem:

```bash
vivian.pontes@g1-pc4-vm2:~$ exit
logout
Connection to g1-pc4-vm2 closed.

administrador@g1-pc4-vm1:~$ hostname
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab

administrador@g1-pc4-vm1:~$ whoami
administrador
```

O encerramento da conexão confirmou o retorno ao terminal local da g1-pc4-vm1.

#### 6.3.2 Vivian Pontes: da g1-pc4-vm2 para a g1-pc4-vm1

Também foi realizado o teste no sentido inverso, utilizando a g1-pc4-vm2 como origem e a g1-pc4-vm1 como destino.

```bash
administrador@g1-pc4-vm2:~$ ssh vivian.pontes@g1-pc4-vm1
```

Após a autenticação:

```bash
vivian.pontes@g1-pc4-vm1:~$ hostname -f
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab

vivian.pontes@g1-pc4-vm1:~$ whoami
vivian.pontes
```

![Acesso SSH da g1-pc4-vm2 para a g1-pc4-vm1](imagens/g1-pc4-vm2_ssh_vm1.png)

No console local da g1-pc4-vm1, foram executados os comandos:

```bash
administrador@g1-pc4-vm1:~$ w
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
administ tty1     -                19:36    0.00s  0.08s  0.00s w
vivian.p pts/0    192.168.26.24    20:13    41.00s 0.04s  0.04s -bash
```

```bash
administrador@g1-pc4-vm1:~$ ss -tn
State  Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
ESTAB  0       0       192.168.26.23:22   192.168.26.24:55974
```

O resultado confirmou a existência de uma conexão SSH proveniente do endereço `192.168.26.24`, utilizando a porta temporária `55974` e a porta TCP 22 da máquina de destino.

![Confirmação da sessão SSH recebida na g1-pc4-vm1](imagens/g1-pc4-vm1_sessao_ssh_recebida.png)

Após a validação, a conexão foi encerrada:

```bash
vivian.pontes@g1-pc4-vm1:~$ exit
logout
Connection to g1-pc4-vm1 closed.

administrador@g1-pc4-vm2:~$ hostname
g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab

administrador@g1-pc4-vm2:~$ whoami
administrador
```

![Encerramento da conexão SSH e retorno à g1-pc4-vm2](imagens/g1-pc4-vm2_ssh_encerramento.png)

#### 6.3.3 Resultado dos testes SSH

| Origem | Destino | Usuário | Autenticação | Sessão confirmada | Encerramento |
| --- | --- | --- | --- | --- | --- |
| g1-pc4-vm1 | g1-pc4-vm2 | vivian.pontes | ✅ | ✅ | ✅ |
| g1-pc4-vm2 | g1-pc4-vm1 | vivian.pontes | ✅ | ✅ | ✅ |

Os testes confirmaram o funcionamento do serviço SSH, da autenticação do usuário pessoal, da resolução de nomes e do estabelecimento de conexões TCP entre as duas máquinas virtuais.

### 6.4 Execução preliminar do script de validação

O script `validacao-pf.sh`, disponibilizado pelo professor, foi configurado nas duas máquinas virtuais de acordo com as informações do Grupo 1.

```bash
GRUPO=1
TURMA="bsi-26-2"
USUARIOS=( "barbara.acioli" "vivian.santos" "kalline.freitas" "vivian.pontes" )
ADMIN="administrador"
IFACE="enp0s3"
```

A configuração foi conferida por meio do comando:

```bash
$ grep -n -E '^(GRUPO|USUARIOS)=' validacao-pf.sh
```

![Configuração do script na g1-pc4-vm1](imagens/g1-pc4-vm1_script_configurado.png)

![Configuração do script na g1-pc4-vm2](imagens/g1-pc4-vm2_script_configurado.png)

Em seguida, o script foi executado nas duas máquinas virtuais:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

O comando `tee` permite apresentar o resultado da execução no terminal e, simultaneamente, armazená-lo em um arquivo de texto.

#### 6.4.1 Resultado da g1-pc4-vm1

Na seção de conectividade com as VMs do grupo, a comunicação com a g1-pc4-vm2 foi aprovada:

```text
[PASSOU] ping g1-pc4-vm2 (192.168.26.24) respondeu
[PASSOU] SSH (porta 22) acessível em g1-pc4-vm2
```

Resumo apresentado pelo script:

```text
============================================================
RESUMO - g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.23)
   Passou: 52   Falhou: 12   Avisos: 0
   Aproveitamento: 81%
   Resultado: revisar os itens que falharam
============================================================
```

![Validação preliminar da g1-pc4-vm1](imagens/g1-pc4-vm1_validacao_preliminar.png)

#### 6.4.2 Resultado da g1-pc4-vm2

Na seção de conectividade com as VMs do grupo, a comunicação com a g1-pc4-vm1 também foi aprovada:

```text
[PASSOU] ping g1-pc4-vm1 (192.168.26.23) respondeu
[PASSOU] SSH (porta 22) acessível em g1-pc4-vm1
```

Resumo apresentado pelo script:

```text
============================================================
RESUMO - g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab (192.168.26.24)
   Passou: 52   Falhou: 12   Avisos: 0
   Aproveitamento: 81%
   Resultado: revisar os itens que falharam
============================================================
```

![Validação preliminar da g1-pc4-vm2](imagens/g1-pc4-vm2_validacao_preliminar.png)

#### 6.4.3 Análise dos resultados

| Verificação | g1-pc4-vm1 | g1-pc4-vm2 |
| --- | --- | --- |
| Endereço IP e Netplan | ✅ | ✅ |
| Hostname e FQDN | ✅ | ✅ |
| Arquivo `/etc/hosts` | ✅ | ✅ |
| Resolução de nomes | ✅ | ✅ |
| Contas dos usuários | ✅ | ✅ |
| Diretórios pessoais | ✅ | ✅ |
| Shell dos usuários | ✅ | ✅ |
| Serviço SSH ativo | ✅ | ✅ |
| Porta TCP 22 em escuta | ✅ | ✅ |
| Ping para a outra VM do PC4 | ✅ | ✅ |
| Porta SSH da outra VM do PC4 acessível | ✅ | ✅ |
| Conectividade com as VMs do PC1 | ❌ | ❌ |
| Conectividade com as VMs do PC2 | ❌ | ❌ |
| Conectividade com as VMs do PC3 | ❌ | ❌ |

As duas máquinas virtuais apresentaram os mesmos resultados:

| Indicador | g1-pc4-vm1 | g1-pc4-vm2 |
| --- | --- | --- |
| Total de verificações | 64 | 64 |
| Aprovadas | 52 | 52 |
| Falhas | 12 | 12 |
| Avisos | 0 | 0 |
| Aproveitamento | 81% | 81% |

As 12 falhas registradas em cada máquina estavam relacionadas exclusivamente à seção de conectividade com as VMs dos demais computadores do grupo.

| Máquina de destino | Endereço IP | Ping | SSH |
| --- | --- | --- | --- |
| g1-pc1-vm1 | 192.168.26.17 | ❌ | ❌ |
| g1-pc1-vm2 | 192.168.26.18 | ❌ | ❌ |
| g1-pc2-vm1 | 192.168.26.19 | ❌ | ❌ |
| g1-pc2-vm2 | 192.168.26.20 | ❌ | ❌ |
| g1-pc3-vm1 | 192.168.26.21 | ❌ | ❌ |
| g1-pc3-vm2 | 192.168.26.22 | ❌ | ❌ |

Cada máquina de destino corresponde a duas verificações: resposta ao ping e disponibilidade da porta TCP 22.

Não foram identificadas falhas nas configurações locais verificadas pelo script. A comunicação entre as duas VMs do PC4 também foi aprovada.

A execução foi considerada preliminar, sendo necessária uma nova execução com as oito máquinas virtuais ligadas e conectadas à mesma rede do grupo.

### 6.5 SSH e conectividade entre o PC4 e os demais PCs

Os testes realizados em 07/12/2026 contemplaram a comunicação entre as duas máquinas virtuais do próprio PC4.

Permanecem pendentes os testes de conectividade com os demais computadores do grupo.

| Teste | Situação |
| --- | --- |
| Ping entre o PC4 e outros PCs do grupo | Pendente |
| SSH do PC4 para uma VM de outro PC utilizando `vivian.pontes` | Pendente |
| Verificação da sessão SSH no PC de destino | Pendente |
| Execução final do script de validação na g1-pc4-vm1 | Pendente |
| Execução final do script de validação na g1-pc4-vm2 | Pendente |

### 6.6 Resultado geral dos testes do PC4

| Teste | Resultado |
| --- | --- |
| Ping por endereço IP nos dois sentidos | ✅ |
| Ping por nome curto nos dois sentidos | ✅ |
| Ping pelo FQDN nos dois sentidos | ✅ |
| Resolução de nomes pelo `/etc/hosts` | ✅ |
| Autenticação SSH com o usuário pessoal | ✅ |
| SSH da g1-pc4-vm1 para a g1-pc4-vm2 | ✅ |
| SSH da g1-pc4-vm2 para a g1-pc4-vm1 | ✅ |
| Confirmação das sessões TCP estabelecidas | ✅ |
| Encerramento das sessões SSH | ✅ |
| Execução preliminar do script de validação | ✅ Executado (81%) |
| Comunicação com as VMs dos demais PCs | Pendente |
| Validação final das duas VMs | Pendente |

Os resultados obtidos confirmam o funcionamento da comunicação interna do PC4, da resolução de nomes, do serviço SSH e das configurações locais verificadas pelo script.

A validação definitiva do ambiente depende da realização dos testes coletivos no laboratório.

---


## 7. Dificuldades e soluções

| PC | Problema | Causa | Solução |
| --- | --- | --- | --- |
| PC1 | Nenhum | - | - |
| PC2 | MACs das VMs diferentes dos registrados no relatório 02 | O `.ova` foi importado no PC do laboratório com MACs novos | Nenhuma: o Netplan usa o nome `enp0s3`, e não o MAC. Cada VM continua com MAC único (vm1 `08:00:27:82:98:74`, vm2 `08:00:27:79:48:92`) |
| PC3 | Ping da g1-pc3-vm1 para a g1-pc3-vm2 com *Destination Host Unreachable* e `ip neigh` com `FAILED` | A vm2 não respondia ao ARP: o pedido "quem tem o 192.168.26.22?" ficava sem resposta | Configuração de rede da vm2 conferida e corrigida <!-- Kalline: detalhar o que estava errado --> ; depois o ping deu 0% de perda nos dois sentidos |
| PC4 | `Temporary failure in name resolution` ao fazer ping na g1-pc4-vm2 | No `/etc/hosts` da vm1 faltava a linha do `.24` | Linha do `192.168.26.24` acrescentada |
| PC4 | Ping pelo apelido funcionava, mas pelo FQDN não | Erros de pontuação no `/etc/hosts` das duas VMs: domínio digitado como `bsi-2026-2` (e `grupo1-bsi` em algumas linhas) e, na vm1, o nome da vm2 como `g1-pc4.vm2`, com ponto no lugar do hífen | Correção com `sudo sed -i 's/bsi-2026-2/bsi-26-2/g; s/grupo1-bsi/grupo1.bsi/g; s/g1-pc4\.vm2/g1-pc4-vm2/g' /etc/hosts` |
| PC4 | Depois de corrigir o `/etc/hosts`, as VMs do PC4 continuavam sem alcançar as VMs dos outros PCs (ping com *Destination Host Unreachable*), mesmo em Placa em Ponte | O PC estava **sem o cabo de rede** ligado ao switch. Sem a placa Ethernet conectada, a ponte das VMs ficou no **Wi-Fi**, que é outra rede e não passa pelo switch do laboratório | Cabo ligado ao switch, placa Ethernet escolhida em Configurações → Rede → Placa em Ponte nas duas VMs e conferida com `ipconfig /all` no Windows |
| PC4 | Endereços IP das VMs diferentes dos definidos no planejamento | Arquivo `50-cloud-init.yaml` com DHCP habilitado | Configuração dos endereços estáticos `192.168.26.23/28` e `192.168.26.24/28`, com `dhcp4: false` |
| PC4 | Possibilidade de perda das configurações de rede após reinicialização | Gerenciamento automático da rede pelo cloud-init | Criação do arquivo `99-disable-network-config.cfg` com `network: {config: disabled}` nas duas VMs |
| PC4 | Aviso `Cannot call Open vSwitch: ovsdb-server.service is not running` | Serviço Open vSwitch não estava em execução | Conferência dos endereços IP após o `netplan apply`, confirmando que as configurações foram aplicadas corretamente |
| PC4 | Script de validação configurado com `GRUPO=0` e usuários fictícios | Configuração padrão do script disponibilizado pelo professor | Alteração para `GRUPO=1` e cadastro dos quatro usuários do grupo |
| PC4 | Erro `No such file or directory` ao consultar a chave SSH | Nome do arquivo digitado como `shh_host_ed25519_key.pub` | Correção para `ssh_host_ed25519_key.pub` e conferência da impressão digital |
| PC4 | Script de validação apresentou 12 falhas em cada VM | Ausência de resposta ao ping e indisponibilidade da porta 22 nas seis VMs dos demais PCs durante a execução preliminar | Nova execução com todas as VMs conectadas à mesma rede do grupo (pendente) |


### 7.1 Evidências dos erros no `/etc/hosts` do PC4

Na g1-pc4-vm1, o ping pelo apelido `g1-pc4-vm2` funcionava, mas o próprio ping mostrava o nome traduzido como `g1-pc4.vm2.grupo1...`. Por isso, o ping pelo FQDN correto (`g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab`) dava *Temporary failure in name resolution*: esse nome não existia no arquivo.

![Ping pelo apelido funciona e pelo FQDN falha na g1-pc4-vm1](imagens/g1-pc4-vm1_erro_fqdn.jpg)

Comparando os dois arquivos, a última linha da vm1 (à direita) tinha `g1-pc4.vm2`, com ponto, enquanto a vm2 (à esquerda) já estava correta. Um único caractere diferente impede a resolução do nome, porque o `/etc/hosts` só encontra o nome escrito exatamente igual.

![/etc/hosts da g1-pc4-vm2 (esquerda) e da g1-pc4-vm1 (direita)](imagens/g1-pc4_etc_hosts_vm1_vm2.jpg)

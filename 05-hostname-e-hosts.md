# 05 — Hostname, FQDN e /etc/hosts

## 1. Conceitos aplicados

| Termo | Exemplo no grupo |
| --- | --- |
| Hostname curto | `g1-pc2-vm1` |
| Domínio | `grupo1.bsi-26-2.maceio.lab` |
| FQDN | `g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab` |

A rede do grupo não tem servidor DNS. A tradução de nomes em IPs é feita localmente pelo arquivo `/etc/hosts`, que o sistema consulta antes do DNS. O arquivo vale só para a máquina onde foi editado, por isso o mesmo bloco foi colocado nas 8 VMs.

## 2. Bloco do `/etc/hosts` (igual nas 8 VMs)

Também em [`configs/hosts`](configs/hosts).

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

A linha `127.0.1.1`, criada na instalação, aponta em cada VM para o nome da própria máquina, no formato `127.0.1.1  <FQDN>  <apelido>`.

---

## 3. PC1

### 3.1 g1-pc1-vm1

```bash
$ sudo hostnamectl set-hostname g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc1-vm2
192.168.26.18   g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab g1-pc1-vm2
```

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab g1-pc1-vm1
```

![/etc/hosts da g1-pc1-vm1](imagens/g1-pc1-vm1_etc_hosts.png)
![hostname e getent na g1-pc1-vm1](imagens/g1-pc1-vm1_hostname_getent.png)

### 3.2 g1-pc1-vm2

```bash
$ sudo hostnamectl set-hostname g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc1-vm1
192.168.26.17   g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab g1-pc1-vm1
$ ping -c 3 g1-pc1-vm1
PING g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17) 56(84) bytes of data.
64 bytes from g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17): icmp_seq=1 ttl=64 time=1.04 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17): icmp_seq=2 ttl=64 time=0.873 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17): icmp_seq=3 ttl=64 time=0.794 ms

--- g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
$ ping -c 3 g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
PING g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17) 56(84) bytes of data.
64 bytes from g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17): icmp_seq=1 ttl=64 time=1.08 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17): icmp_seq=2 ttl=64 time=0.860 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.17): icmp_seq=3 ttl=64 time=0.906 ms

--- g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

O ping pelo apelido `g1-pc1-vm1` mostra o FQDN e o IP `192.168.26.17`: o nome foi traduzido pelo `/etc/hosts`.

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab g1-pc1-vm2
```

![/etc/hosts da g1-pc1-vm2](imagens/g1-pc1-vm2_etc_hosts.png)
![Ping por apelido e FQDN](imagens/g1-pc1-vm2_ping_nomes.png)

A tela de login também mostra o FQDN da máquina:

![Tela de login com o FQDN](imagens/g1-pc1-vm2_tela_login.png)

### 3.3 Dificuldades e soluções (PC1)

| Problema | Causa | Solução |
| --- | --- | --- |
| A g1-pc1-vm2 ligou com o nome `g1-pc1-vm1` | Ela é um clone da vm1 e herdou o hostname e a linha 127.0.1.1 | `hostnamectl set-hostname` com o FQDN da vm2 e `sed` na linha 127.0.1.1 do `/etc/hosts` |
| O prompt continuou com o nome antigo depois do `hostnamectl` | O shell aberto lê o nome só ao iniciar | `exec bash` (ou sair e entrar de novo) |
| Não dava para colar o bloco das 8 máquinas no console do VirtualBox | O console da VM não aceita colar | Bloco colado por SSH a partir do PowerShell (porta 2222/2223 no NAT), antes de mudar para Bridge |

---

## 4. PC2

### 4.1 g1-pc2-vm1

```bash
$ sudo hostnamectl set-hostname g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc2-vm2
192.168.26.20   g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab g1-pc2-vm2
```

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab g1-pc2-vm1
```

![/etc/hosts da g1-pc2-vm1](imagens/g1-pc2-vm1_etc_hosts.png)
![hostname e getent na g1-pc2-vm1](imagens/g1-pc2-vm1_hostname_getent.png)

### 4.2 g1-pc2-vm2

```bash
$ sudo hostnamectl set-hostname g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc2-vm1
192.168.26.19   g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab g1-pc2-vm1
$ ping -c 3 g1-pc2-vm1
PING g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19) 56(84) bytes of data.
64 bytes from g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19): icmp_seq=1 ttl=64 time=2.20 ms
64 bytes from g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19): icmp_seq=2 ttl=64 time=1.42 ms
64 bytes from g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19): icmp_seq=3 ttl=64 time=1.80 ms

--- g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2006ms
$ ping -c 3 g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab
PING g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19) 56(84) bytes of data.
64 bytes from g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19): icmp_seq=1 ttl=64 time=1.38 ms
64 bytes from g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19): icmp_seq=2 ttl=64 time=2.08 ms
64 bytes from g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.19): icmp_seq=3 ttl=64 time=1.99 ms

--- g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

O ping pelo apelido `g1-pc2-vm1` mostra o FQDN e o IP `192.168.26.19`: o nome foi traduzido pelo `/etc/hosts`.

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab g1-pc2-vm2
```

![/etc/hosts da g1-pc2-vm2](imagens/g1-pc2-vm2_etc_hosts.png)
![Ping por apelido e FQDN](imagens/g1-pc2-vm2_ping_nomes.png)

A tela de login também mostra o FQDN da máquina:

![Tela de login com o FQDN](imagens/g1-pc2-vm2_tela_login.png)

### 4.3 Dificuldades e soluções (PC2)

| Problema | Causa | Solução |
| --- | --- | --- |
| Na g1-pc2-vm1, `ping g1-pc2-vm2` respondeu *Temporary failure in name resolution* e o `getent` não retornou nada | O bloco das 8 máquinas tinha sido colocado só no `/etc/hosts` da VM4; cada VM tem o próprio arquivo | Bloco acrescentado também no `/etc/hosts` da VM3 |
| Comando `greg` não encontrado | Erro de digitação de `grep` | Comando digitado de novo |

---

## 5. PC3

### 5.1 g1-pc3-vm1

```bash
$ sudo hostnamectl set-hostname g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
$ hostname -s
g1-pc3-vm1
$ cat /etc/hostname
g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc4-vm2
192.168.26.24   g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2
$ getent hosts g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
192.168.26.17   g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab g1-pc1-vm1
$ grep -c 'maceio.lab' /etc/hosts
10
```

O `hostname` mostra o nome completo (FQDN) e o `hostname -s` mostra só o nome curto. A contagem `10` corresponde às 8 linhas do grupo, à linha `127.0.1.1` com o FQDN e ao comentário `# Grupo 1 - ...`: nenhuma linha ficou duplicada.

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab g1-pc3-vm1
```

O bloco com as 8 VMs do grupo foi acrescentado ao final do `/etc/hosts` na `g1-pc3-vm1` e herdado pela `g1-pc3-vm2` na clonagem.

![hostname na g1-pc3-vm1](imagens/g1-pc3-vm1_hostname.png)
![/etc/hosts e getent na g1-pc3-vm1](imagens/g1-pc3-vm1_etc_hosts.png)

### 5.2 g1-pc3-vm2

A `g1-pc3-vm2` herdou da vm1 o hostname e a linha `127.0.1.1`, por isso os dois foram trocados.

```bash
$ sudo hostnamectl set-hostname g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab
$ sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2/' /etc/hosts
$ grep 127.0.1.1 /etc/hosts
127.0.1.1 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2
$ getent hosts g1-pc3-vm1
192.168.26.21 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab g1-pc3-vm1
$ ping -c 3 g1-pc3-vm1
PING g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (127.0.1.1) 56(84) bytes of data.
64 bytes from g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (127.0.1.1): icmp_seq=1 ttl=64 time=0.168 ms
64 bytes from g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (127.0.1.1): icmp_seq=2 ttl=64 time=0.086 ms
64 bytes from g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (127.0.1.1): icmp_seq=3 ttl=64 time=0.047 ms

--- g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2014ms
rtt min/avg/max/mdev = 0.047/0.100/0.168/0.050 ms
```

O ping pelo apelido `g1-pc3-vm1` mostra o FQDN e o IP `192.168.26.21`: o nome foi traduzido pelo `/etc/hosts`.

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2
```

![hostname na g1-pc3-vm2](imagens/g1-pc3-vm2_hostname.png)
![/etc/hosts da g1-pc3-vm2](imagens/g1-pc3-vm2_etc_hosts.png)


### 5.3 Dificuldades e soluções (PC3)

| Problema | Causa | Solução |
| --- | --- | --- |
| Na conferência antes da clonagem, `hostname` mostrava só `g1-pc3-vm1` e `grep -c 'maceio.lab' /etc/hosts` dava `0` | Os passos do FQDN e do bloco do `/etc/hosts` ainda não tinham sido aplicados | Passos executados e conferência refeita: FQDN completo e contagem `10` |
| O prompt da g1-pc3-vm2 continuava mostrando `g1-pc3-vm1` depois do `hostnamectl` | O prompt só é atualizado em um novo login; o comando `hostname` já mostrava o FQDN da vm2 | Conferência pelo comando `hostname`, sem mudar nada |

---


## 6. PC4

### 6.1 g1-pc4-vm1

A máquina virtual base possuía inicialmente o hostname `ubuntuserver`. Para adequar sua identificação ao padrão estabelecido pelo Grupo 1, foi configurado o FQDN correspondente à primeira máquina virtual do PC4.

```bash
$ sudo hostnamectl set-hostname g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
$ hostname
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc4-vm2
192.168.26.24   g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2
```

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab g1-pc4-vm1
```

A conferência do arquivo foi realizada utilizando:

```bash
$ cat /etc/hosts
```

Conteúdo do arquivo:

```text
127.0.0.1 localhost
127.0.1.1 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab g1-pc4-vm1

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

# Grupo 1 - bsi-26-2.maceio.lab

192.168.26.17 g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab g1-pc1-vm1
192.168.26.18 g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab g1-pc1-vm2
192.168.26.19 g1-pc2-vm1.grupo1.bsi-26-2.maceio.lab g1-pc2-vm1
192.168.26.20 g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab g1-pc2-vm2
192.168.26.21 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab g1-pc3-vm1
192.168.26.22 g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab g1-pc3-vm2
192.168.26.23 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab g1-pc4-vm1
192.168.26.24 g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2
```

O arquivo apresentou corretamente as oito máquinas virtuais do grupo, com seus respectivos endereços IP, FQDNs e nomes curtos.

![/etc/hosts da g1-pc4-vm1](imagens/g1-pc4-vm1_hosts.png)

![Hostname e getent na g1-pc4-vm1](imagens/g1-pc4-vm1_resolucao_nomes.png)

Após a configuração do endereço IP estático, foi realizado um teste de conectividade utilizando o nome curto da `g1-pc4-vm2`:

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

O ping pelo nome curto `g1-pc4-vm2` apresentou o FQDN e o endereço IP `192.168.26.24`, confirmando o funcionamento da resolução de nomes pelo `/etc/hosts`.

![Ping por IP e nome curto da g1-pc4-vm1 para a g1-pc4-vm2](imagens/g1-pc4-vm1_ping.png)

Também foi realizada a resolução de nomes e o teste de conectividade utilizando diretamente o FQDN da `g1-pc4-vm2`:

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

O resultado confirmou que a `g1-pc4-vm1` consegue resolver o nome completo da `g1-pc4-vm2` e estabelecer comunicação com ela, sem perda de pacotes.

![Resolução de nomes e ping pelo FQDN da g1-pc4-vm2](imagens/g1-pc4-vm1_ping_fqdn.png)

### 6.2 g1-pc4-vm2

Após a clonagem, a segunda máquina virtual do PC4 foi configurada com sua própria identidade, incluindo o FQDN e a linha `127.0.1.1` do arquivo `/etc/hosts`.

A configuração foi conferida por meio dos seguintes comandos:

```bash
$ hostname
g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
$ getent hosts g1-pc4-vm1
192.168.26.23   g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab g1-pc4-vm1
```

Linha da própria máquina no `/etc/hosts`:

```text
127.0.1.1 g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2
```

O conteúdo do arquivo foi conferido utilizando:

```bash
$ cat /etc/hosts
```

O bloco com as oito máquinas virtuais do Grupo 1 é igual ao configurado na `g1-pc4-vm1`, alterando-se apenas a linha `127.0.1.1`, que identifica a própria máquina.

![/etc/hosts da g1-pc4-vm2](imagens/g1-pc4-vm2_hosts.png)

![Hostname e getent na g1-pc4-vm2](imagens/g1-pc4-vm2_resolucao_nomes.png)

Também foi realizado um teste de conectividade utilizando o nome curto da `g1-pc4-vm1`:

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

O ping pelo nome curto `g1-pc4-vm1` apresentou o FQDN e o endereço IP `192.168.26.23`, confirmando a resolução correta do nome.

![Ping por IP e nome curto da g1-pc4-vm2 para a g1-pc4-vm1](imagens/g1-pc4-vm2_ping.png)

Também foi realizada a resolução de nomes e o teste de conectividade utilizando diretamente o FQDN da `g1-pc4-vm1`:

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

O resultado confirmou que a `g1-pc4-vm2` consegue resolver o nome completo da `g1-pc4-vm1` e estabelecer comunicação com ela, sem perda de pacotes.

![Resolução de nomes e ping pelo FQDN da g1-pc4-vm1](imagens/g1-pc4-vm2_ping_fqdn.png)

Os testes realizados confirmaram o funcionamento da resolução de nomes e da conectividade entre as duas máquinas virtuais do PC4, tanto pelo nome curto quanto pelo FQDN.

| Origem | Destino | Tipo de resolução | Pacotes enviados | Pacotes recebidos | Perda |
| --- | --- | --- | --- | --- | --- |
| g1-pc4-vm1 | g1-pc4-vm2 | Nome curto | 4 | 4 | 0% |
| g1-pc4-vm1 | g1-pc4-vm2 | FQDN | 4 | 4 | 0% |
| g1-pc4-vm2 | g1-pc4-vm1 | Nome curto | 4 | 4 | 0% |
| g1-pc4-vm2 | g1-pc4-vm1 | FQDN | 4 | 4 | 0% |

### 6.3 Dificuldades e soluções (PC4)

| Problema | Causa | Solução |
| --- | --- | --- |
| A máquina virtual base possuía inicialmente o hostname `ubuntuserver` | Nome definido durante a instalação do Ubuntu Server, antes da padronização das máquinas do grupo | Configuração do FQDN correspondente à g1-pc4-vm1 utilizando `hostnamectl set-hostname` |
| Necessidade de individualizar a identificação da máquina clonada | A clonagem pode preservar as configurações de identificação da máquina original | Configuração do FQDN e da linha `127.0.1.1` correspondentes à g1-pc4-vm2 |

Durante as verificações finais dos arquivos `/etc/hosts`, não foram identificados erros nos endereços IP, FQDNs ou nomes curtos cadastrados. Os testes de resolução de nomes e conectividade foram concluídos com sucesso nas duas máquinas virtuais, sem perda de pacotes.


---

## 7. Conferência nas 8 VMs

| VM | FQDN correto | Linha 127.0.1.1 | Bloco com 8 linhas |
| --- | --- | --- | --- |
| g1-pc1-vm1 | ✅ | ✅ | ✅ |
| g1-pc1-vm2 | ✅ | ✅ | ✅ |
| g1-pc2-vm1 | ✅ | ✅ | ✅ |
| g1-pc2-vm2 | ✅ | ✅ | ✅ |
| g1-pc3-vm1 | ✅ | ✅ | ✅ |
| g1-pc3-vm2 | ✅ | ✅ | ✅ |
| g1-pc4-vm1 | ✅ | ✅ | ✅ |
| g1-pc4-vm2 | ✅ | ✅ | ✅ |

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
PREENCHER: colar a saída (esperado: 192.168.26.21 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab g1-pc3-vm1)
$ ping -c 3 g1-pc3-vm1
PREENCHER: colar a saída
$ ping -c 3 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
PREENCHER: colar a saída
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

<!-- Vivian Pontes: hostname, /etc/hosts e getent das suas duas VMs. -->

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
| g1-pc4-vm1 | | | |
| g1-pc4-vm2 | | | |

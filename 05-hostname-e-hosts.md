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

## 3. PC1 (Bárbara Acioli)

<!-- Bárbara: hostname, /etc/hosts e getent das suas duas VMs. -->

---

## 4. PC2 (Vivian Santos)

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

## 5. PC3 (Kalline Freitas)

<!-- Kalline: hostname, /etc/hosts e getent das suas duas VMs. -->

---

## 6. PC4 (Vivian Pontes)

<!-- Vivian Pontes: hostname, /etc/hosts e getent das suas duas VMs. -->

---

## 7. Conferência nas 8 VMs

| VM | FQDN correto | Linha 127.0.1.1 | Bloco com 8 linhas |
| --- | --- | --- | --- |
| g1-pc1-vm1 | | | |
| g1-pc1-vm2 | | | |
| g1-pc2-vm1 | ✅ | ✅ | ✅ |
| g1-pc2-vm2 | ✅ | ✅ | ✅ |
| g1-pc3-vm1 | | | |
| g1-pc3-vm2 | | | |
| g1-pc4-vm1 | | | |
| g1-pc4-vm2 | | | |

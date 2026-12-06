# 06 — Testes e validação

Data dos testes: **02/12/2026**, no laboratório, entre cerca de 19h e 20h no horário de Maceió (as telas das VMs mostram o horário em UTC, 3 horas à frente). PCs testados: **PC1, PC2 e PC3**. O PC4 ainda está pendente (ver seção 6).

O passo a passo dos testes, com a explicação de cada comando, está no [roteiro de testes](roteiro-de-testes.md).

## 1. Resumo

| Teste | Origem | Destino | Usuário | Resultado | Evidência |
| --- | --- | --- | --- | --- | --- |
| Ping pelo apelido | g1-pc2-vm1 | g1-pc2-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc2-vm1_lab_rede.jpg) |
| Ping pelo apelido | g1-pc2-vm2 | g1-pc2-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc2-vm2_lab_rede.jpg) |
| Ping pelo apelido | g1-pc3-vm1 | g1-pc3-vm2 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc3-vm1_lab_rede.jpg) |
| Ping pelo apelido | g1-pc3-vm2 | g1-pc3-vm1 | `administrador` | ✅ 0% de perda | [imagem](imagens/g1-pc3-vm2_lab_rede.jpg) |
| SSH pelo nome | g1-pc1-vm1 | g1-pc2-vm1 | `barbara.acioli` | ✅ | [imagem](imagens/g1-pc1-vm1_ssh_pc2-vm1_w.jpg) |
| SSH pelo nome | g1-pc2-vm1 | g1-pc1-vm1 | `vivian.santos` | ✅ | [imagem](imagens/g1-pc2-vm1_ssh_pc1-vm1.jpg) |
| SSH pelo nome | g1-pc3-vm1 | g1-pc1-vm1 | `kalline.freitas` | ✅ | [imagem](imagens/g1-pc3-vm1_ssh_pc1-vm1.jpg) |

Os três acessos por SSH usaram o **nome** da máquina de destino. Por isso eles comprovam, ao mesmo tempo, a resolução de nomes pelo `/etc/hosts`, a comunicação IP entre PCs diferentes e o serviço SSH com o usuário de cada integrante.

## 2. Matriz de comunicação

Linha = origem, coluna = destino. **P** = ping com 0% de perda · **S** = acesso SSH com o próprio usuário · em branco = ainda não registrado.

| Origem \ Destino | pc1-vm1 | pc1-vm2 | pc2-vm1 | pc2-vm2 | pc3-vm1 | pc3-vm2 | pc4-vm1 | pc4-vm2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| g1-pc1-vm1 | — | | S | | | | | |
| g1-pc1-vm2 | | — | | | | | | |
| g1-pc2-vm1 | S | | — | P | | | | |
| g1-pc2-vm2 | | | P | — | | | | |
| g1-pc3-vm1 | S | | | | — | P | | |
| g1-pc3-vm2 | | | | | P | — | | |
| g1-pc4-vm1 | | | | | | | — | |
| g1-pc4-vm2 | | | | | | | | — |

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

| VM | Arquivo | Itens com FALHOU |
| --- | --- | --- |
| g1-pc1-vm1 | [validacao-g1-pc1-vm1.txt](validacao/validacao-g1-pc1-vm1.txt) | pendente |
| g1-pc1-vm2 | [validacao-g1-pc1-vm2.txt](validacao/validacao-g1-pc1-vm2.txt) | pendente |
| g1-pc2-vm1 | [validacao-g1-pc2-vm1.txt](validacao/validacao-g1-pc2-vm1.txt) | pendente |
| g1-pc2-vm2 | [validacao-g1-pc2-vm2.txt](validacao/validacao-g1-pc2-vm2.txt) | pendente |
| g1-pc3-vm1 | [validacao-g1-pc3-vm1.txt](validacao/validacao-g1-pc3-vm1.txt) | pendente |
| g1-pc3-vm2 | [validacao-g1-pc3-vm2.txt](validacao/validacao-g1-pc3-vm2.txt) | pendente |
| g1-pc4-vm1 | [validacao-g1-pc4-vm1.txt](validacao/validacao-g1-pc4-vm1.txt) | pendente |
| g1-pc4-vm2 | [validacao-g1-pc4-vm2.txt](validacao/validacao-g1-pc4-vm2.txt) | pendente |

---

## 6. PC4 (Vivian Pontes)

Os testes do PC4 ainda não foram registrados. No dia 02/12, as VMs do PC4 não alcançavam os outros PCs porque o computador estava sem o cabo de rede, e a comunicação pelo nome falhou por erros no `/etc/hosts` (ver seção 7). Depois da correção do `/etc/hosts`, o ping pelo apelido da g1-pc4-vm1 para a g1-pc4-vm2 voltou a funcionar.

### 6.1 g1-pc4-vm1

```bash
$ ip -c -4 addr show enp0s3
<colar a saída: inet 192.168.26.23/28 brd 192.168.26.31>
$ ping -c 3 g1-pc4-vm2
<colar a saída>
$ ping -c 3 g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
<colar a saída>
$ ip neigh
<colar a saída>
$ route -n
<colar a saída>
```

![Testes na g1-pc4-vm1](imagens/g1-pc4-vm1_lab_rede.jpg)

### 6.2 g1-pc4-vm2

```bash
$ ip -c -4 addr show enp0s3
<colar a saída: inet 192.168.26.24/28 brd 192.168.26.31>
$ ping -c 3 g1-pc4-vm1
<colar a saída>
$ ping -c 3 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
<colar a saída>
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
<colar a saída>
```

![Testes na g1-pc4-vm2](imagens/g1-pc4-vm2_lab_rede.jpg)

### 6.3 SSH entre o PC4 e outro PC

```bash
$ ssh vivian.pontes@<vm de outro PC>
$ hostname
<colar a saída>
$ whoami
<colar a saída>
$ w
<colar a saída: sessão pts/0 vinda de 192.168.26.23 ou .24>
$ exit
```

![SSH a partir do PC4](imagens/g1-pc4-vm1_ssh.jpg)

<!-- Vivian Pontes: troque os <colar a saída> pelas saídas reais e salve os prints em imagens/ com estes nomes (ou ajuste os nomes aqui). Depois, preencha as linhas do PC4 na tabela da seção 1 e na matriz da seção 2. -->

---

## 7. Dificuldades e soluções

| PC | Problema | Causa | Solução |
| --- | --- | --- | --- |
| PC2 | MACs das VMs diferentes dos registrados no relatório 02 | O `.ova` foi importado no PC do laboratório com MACs novos | Nenhuma: o Netplan usa o nome `enp0s3`, e não o MAC. Cada VM continua com MAC único (vm1 `08:00:27:82:98:74`, vm2 `08:00:27:79:48:92`) |
| PC3 | Ping da g1-pc3-vm1 para a g1-pc3-vm2 com *Destination Host Unreachable* e `ip neigh` com `FAILED` | A vm2 não respondia ao ARP: o pedido "quem tem o 192.168.26.22?" ficava sem resposta | Configuração de rede da vm2 conferida e corrigida <!-- Kalline: detalhar o que estava errado --> ; depois o ping deu 0% de perda nos dois sentidos |
| PC4 | `Temporary failure in name resolution` ao fazer ping na g1-pc4-vm2 | No `/etc/hosts` da vm1 faltava a linha do `.24` | Linha do `192.168.26.24` acrescentada |
| PC4 | Ping pelo apelido funcionava, mas pelo FQDN não | Erros de pontuação no `/etc/hosts` das duas VMs: domínio digitado como `bsi-2026-2` (e `grupo1-bsi` em algumas linhas) e, na vm1, o nome da vm2 como `g1-pc4.vm2`, com ponto no lugar do hífen | Correção com `sudo sed -i 's/bsi-2026-2/bsi-26-2/g; s/grupo1-bsi/grupo1.bsi/g; s/g1-pc4\.vm2/g1-pc4-vm2/g' /etc/hosts` |
| PC4 | Depois de corrigir o `/etc/hosts`, as VMs do PC4 continuavam sem alcançar as VMs dos outros PCs (ping com *Destination Host Unreachable*), mesmo em Placa em Ponte | O PC estava **sem o cabo de rede** ligado ao switch. Sem a placa Ethernet conectada, a ponte das VMs ficou no **Wi-Fi**, que é outra rede e não passa pelo switch do laboratório | Cabo ligado ao switch, placa Ethernet escolhida em Configurações → Rede → Placa em Ponte nas duas VMs e conferida com `ipconfig /all` no Windows |

### 7.1 Evidências dos erros no `/etc/hosts` do PC4

Na g1-pc4-vm1, o ping pelo apelido `g1-pc4-vm2` funcionava, mas o próprio ping mostrava o nome traduzido como `g1-pc4.vm2.grupo1...`. Por isso, o ping pelo FQDN correto (`g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab`) dava *Temporary failure in name resolution*: esse nome não existia no arquivo.

![Ping pelo apelido funciona e pelo FQDN falha na g1-pc4-vm1](imagens/g1-pc4-vm1_erro_fqdn.jpg)

Comparando os dois arquivos, a última linha da vm1 (à direita) tinha `g1-pc4.vm2`, com ponto, enquanto a vm2 (à esquerda) já estava correta. Um único caractere diferente impede a resolução do nome, porque o `/etc/hosts` só encontra o nome escrito exatamente igual.

![/etc/hosts da g1-pc4-vm2 (esquerda) e da g1-pc4-vm1 (direita)](imagens/g1-pc4_etc_hosts_vm1_vm2.jpg)

## 8. Conclusão

<!-- 4 a 6 linhas, depois dos testes com as 8 VMs: o que funcionou, o que o grupo aprendeu sobre sub-redes, broadcast, resolução de nomes e virtualização, e o que fariam diferente. -->
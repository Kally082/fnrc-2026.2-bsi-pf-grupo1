# Roteiro de testes — comunicação entre g1-pc1-vm1 e g1-pc3-vm1

Este roteiro mostra, passo a passo, como duas máquinas de **computadores diferentes** se comunicam na rede do Grupo 1: por **ping**, pelo **nome** e por **SSH**. Cada passo traz o comando, o que ele faz e a resposta esperada.

| Máquina | PC | Integrante | Usuário | IP | FQDN |
| --- | --- | --- | --- | --- | --- |
| **A** · g1-pc1-vm1 | PC1 | Bárbara Acioli | `barbara.acioli` | 192.168.26.17/28 | g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab |
| **B** · g1-pc3-vm1 | PC3 | Kalline Freitas | `kalline.freitas` | 192.168.26.21/28 | g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab |

Rede do grupo `192.168.26.16/28`, sem gateway e sem DNS: as máquinas falam direto entre si, e os nomes são traduzidos pelo `/etc/hosts`.

Para registrar as evidências, tire um print ao final de cada teste e salve em `imagens/` com o nome indicado.

---

## 0. Antes de começar

As duas VMs precisam estar **ligadas**, em **Placa em Ponte** na placa com cabo do PC do laboratório, e com login feito (como `administrador`). Rode nas **duas** máquinas:

```bash
hostname
ip -c -4 addr show enp0s3
grep g1- /etc/hosts
```

| Comando | O que faz | Resposta esperada |
| --- | --- | --- |
| `hostname` | Mostra o nome da máquina | `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab` (A) ou `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab` (B) |
| `ip -c -4 addr show enp0s3` | Mostra o IP da placa da VM | `inet 192.168.26.17/28 brd 192.168.26.31` (A) ou `inet 192.168.26.21/28 brd 192.168.26.31` (B) |
| `grep g1- /etc/hosts` | Lista os nomes do grupo no `/etc/hosts` | 9 linhas: a `127.0.1.1` com o nome da própria VM e as 8 máquinas de `.17` a `.24`, todas com `grupo1.bsi-26-2.maceio.lab` |

Se alguma resposta for diferente, corrija antes de seguir (veja [Se algo falhar](#5-se-algo-falhar)).

---

## 1. Teste 1 — Comunicação via ping (IP)

O **ping** usa o protocolo **ICMP**: manda um *echo request* e espera um *echo reply*. Se a resposta volta, o caminho entre as máquinas funciona (cabo, switch, Placa em Ponte, MAC e IP). Ele não precisa de usuário nem senha.

### 1.1 Da A para a B (na g1-pc1-vm1)

```bash
ping -c 3 192.168.26.21
```

O que faz: manda 3 pacotes para o IP da g1-pc3-vm1 e para.

**Resposta esperada:**

```text
64 bytes from 192.168.26.21: icmp_seq=1 ttl=64 time=… ms
64 bytes from 192.168.26.21: icmp_seq=2 ttl=64 time=… ms
64 bytes from 192.168.26.21: icmp_seq=3 ttl=64 time=… ms

--- 192.168.26.21 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

- `0% packet loss`: todas as respostas voltaram.
- `ttl=64`: o pacote não passou por roteador, porque as duas VMs estão na mesma /28.

### 1.2 Ver o MAC descoberto (ARP)

```bash
ip neigh
```

O que faz: mostra a tabela ARP. Antes de mandar o ping, a VM perguntou na rede "quem tem o 192.168.26.21?" e guardou o MAC da resposta.

**Resposta esperada:** `192.168.26.21 dev enp0s3 lladdr 08:00:27:xx:xx:xx REACHABLE` (ou `STALE`). Se aparecer `FAILED`, a máquina B não respondeu na rede.

### 1.3 Ver o caminho (traceroute)

```bash
traceroute -n 192.168.26.21
```

O que faz: mostra os roteadores entre as duas máquinas.

**Resposta esperada:** um único salto, `1  192.168.26.21  … ms`. Não há roteador no meio, a entrega é direta.

### 1.4 Da B para a A (na g1-pc3-vm1)

```bash
ping -c 3 192.168.26.17
```

**Resposta esperada:** `3 received, 0% packet loss`, `ttl=64`.

Evidências: `imagens/g1-pc1-vm1_teste_ping_ip.png` e `imagens/g1-pc3-vm1_teste_ping_ip.png`

---

## 2. Teste 2 — Comunicação via nome

Como a rede não tem DNS, cada VM traduz nomes em IPs pelo próprio `/etc/hosts`. Este teste confere a tradução e usa o nome para se comunicar.

### 2.1 Consultar a tradução (na g1-pc1-vm1)

```bash
getent hosts g1-pc3-vm1
```

O que faz: pergunta ao sistema qual é o IP do nome, sem mandar nenhum pacote pela rede.

**Resposta esperada:** `192.168.26.21   g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab g1-pc3-vm1`

### 2.2 Ping pelo apelido e pelo FQDN (na g1-pc1-vm1)

```bash
ping -c 3 g1-pc3-vm1
ping -c 3 g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab
```

O que faz: o mesmo ping do Teste 1, agora pelo nome curto e pelo nome completo.

**Resposta esperada:**

```text
PING g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.21) 56(84) bytes of data.
64 bytes from g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab (192.168.26.21): icmp_seq=1 ttl=64 time=… ms
...
3 packets transmitted, 3 received, 0% packet loss
```

O nome aparece traduzido para o FQDN e para o IP `192.168.26.21`.

### 2.3 O caminho inverso (na g1-pc3-vm1)

```bash
getent hosts g1-pc1-vm1
ping -c 3 g1-pc1-vm1
ping -c 3 g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab
```

**Resposta esperada:** o `getent` mostra `192.168.26.17   g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab g1-pc1-vm1`, e os dois pings dão `0% packet loss`.

Evidências: `imagens/g1-pc1-vm1_teste_nomes.png` e `imagens/g1-pc3-vm1_teste_nomes.png`

---

## 3. Teste 3 — Comunicação via SSH

O **SSH** (*Secure Shell*) abre o terminal de outra máquina pela rede, com tudo **criptografado**. A máquina de destino roda o servidor `sshd`, que escuta na **porta 22 (TCP)**. Para entrar, é preciso um usuário e uma senha que existam na máquina de destino. Cada integrante entra com o **próprio usuário**, e não com o `administrador`.

### 3.1 Conferir o servidor SSH (nas duas)

```bash
systemctl status ssh --no-pager
```

O que faz: mostra o estado do serviço SSH.

**Resposta esperada:** `Active: active (running)` e `Server listening on 0.0.0.0 port 22`.

### 3.2 Bárbara entra na B (na g1-pc1-vm1)

```bash
ssh barbara.acioli@g1-pc3-vm1
```

O que faz: abre uma sessão na g1-pc3-vm1 com o usuário `barbara.acioli`.

**Resposta esperada:**

- Na primeira vez: `Are you sure you want to continue connecting (yes/no/[fingerprint])?`. Digite `yes`. É a chave que identifica a g1-pc3-vm1, e ela fica salva.
- Depois: `barbara.acioli@g1-pc3-vm1's password:`. Digite a senha combinada do grupo (ela não aparece na tela).
- O prompt muda para `barbara.acioli@g1-pc3-vm1:~$`.

### 3.3 Provar onde a sessão está (ainda dentro da B)

```bash
hostname
whoami
w
```

| Comando | O que faz | Resposta esperada |
| --- | --- | --- |
| `hostname` | Mostra em qual máquina os comandos estão rodando | `g1-pc3-vm1.grupo1.bsi-26-2.maceio.lab` |
| `whoami` | Mostra o usuário da sessão | `barbara.acioli` |
| `w` | Lista quem está conectado e de onde | Uma linha `barbara.acioli  pts/0  192.168.26.17 …` |

O `pts/0` é um terminal remoto, e a coluna **FROM** mostra o IP de origem: a g1-pc1-vm1.

### 3.4 A dona da B confirma o acesso (no console da g1-pc3-vm1)

**Sem fechar a sessão do PC1**, o PC3 roda na tela da g1-pc3-vm1:

```bash
w
ss -tn
```

| Comando | O que faz | Resposta esperada |
| --- | --- | --- |
| `w` | Lista as sessões abertas | A sessão local (`tty1`) e `barbara.acioli  pts/0  192.168.26.17` |
| `ss -tn` | Lista as conexões TCP abertas | `ESTAB … 192.168.26.21:22  192.168.26.17:<porta>`: a conexão chega na porta 22 vinda da g1-pc1-vm1 |

### 3.5 Encerrar a sessão (na janela da Bárbara)

```bash
exit
```

**Resposta esperada:** `Connection to g1-pc3-vm1 closed.` e o prompt volta para `administrador@g1-pc1-vm1:~$`.

### 3.6 O caminho inverso: Kalline entra na A (na g1-pc3-vm1)

```bash
ssh kalline.freitas@g1-pc1-vm1
hostname
whoami
w
```

**Resposta esperada:** `hostname` mostra `g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab`, `whoami` mostra `kalline.freitas`, e `w` mostra a sessão vinda de `192.168.26.21`.

Enquanto ela estiver conectada, a Bárbara roda `w` no console da g1-pc1-vm1 e vê `kalline.freitas` vinda de `192.168.26.21`. Depois, Kalline digita `exit`.

### 3.7 SSH também pelo IP

```bash
ssh barbara.acioli@192.168.26.21
```

**Resposta esperada:** entra do mesmo jeito, sem pedir a fingerprint de novo, porque a chave já foi aceita no passo 3.2. Saia com `exit`.

Evidências: `imagens/g1-pc1-vm1_teste_ssh.png`, `imagens/g1-pc3-vm1_teste_ssh_w.png` e `imagens/g1-pc3-vm1_teste_ssh.png`

---

## 4. Resultado

| Teste | A → B (g1-pc1-vm1 → g1-pc3-vm1) | B → A (g1-pc3-vm1 → g1-pc1-vm1) |
| --- | --- | --- |
| 1. Ping por IP | | |
| 2. Tradução de nome (`getent`) | | |
| 2. Ping pelo apelido | | |
| 2. Ping pelo FQDN | | |
| 3. SSH com o próprio usuário | | |

<!-- Preencha com ✅ (funcionou) ou ❌ (falhou) depois dos testes. -->

**O que cada teste prova:**

- **Ping:** a rede funciona entre PCs diferentes (cabo, switch, Placa em Ponte, MAC e IP).
- **Nome:** o `/etc/hosts` das duas máquinas traduz o apelido e o FQDN.
- **SSH:** além da rede, o serviço SSH está rodando e os usuários das integrantes existem nas duas máquinas.

---

## 5. Se algo falhar

| Sintoma | Causa provável | Como resolver |
| --- | --- | --- |
| `Destination Host Unreachable` e `ip neigh` com `FAILED` | A outra VM está desligada, em NAT, na placa errada ou sem o IP certo | Conferir Configurações → Rede → Placa em Ponte (placa com cabo) e `ip -c -4 addr show enp0s3` na outra VM |
| `Temporary failure in name resolution` | O nome não está no `/etc/hosts` desta VM, ou está escrito errado | `grep g1- /etc/hosts` e corrigir com `sudo nano /etc/hosts` |
| Ping pelo apelido funciona, mas pelo FQDN não | Domínio digitado errado no `/etc/hosts` | Conferir se está `grupo1.bsi-26-2.maceio.lab`, com pontos e `26-2` |
| `Connection refused` no SSH | O servidor SSH não está rodando no destino | No destino: `sudo systemctl start ssh` |
| `Permission denied` no SSH | Usuário ou senha errados | Conferir o `nome.sobrenome` e a senha do grupo |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | A VM de destino mudou (ex.: foi importada em outro PC) | `ssh-keygen -R g1-pc3-vm1` e `ssh-keygen -R 192.168.26.21`, e conectar de novo |

**Nunca ligue a mesma VM em dois computadores ao mesmo tempo:** seriam duas máquinas com o mesmo IP na rede.

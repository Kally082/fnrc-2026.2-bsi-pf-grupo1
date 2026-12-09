# 03 — Usuários das integrantes

## 1. Padrão adotado

- Formato `nome.sobrenome`, em minúsculas, sem acentos e sem espaços.
- O mesmo conjunto nas 8 VMs, além do `administrador`.
- Cada usuário com diretório `/home/<usuário>` e shell `/bin/bash`.
- A senha dos usuários é a mesma nas 8 VMs, para o teste de SSH entre PCs funcionar. Ela foi combinada entre as integrantes e **não é publicada** neste repositório, que é público.

| Usuário | Integrante |
| --- | --- |
| `administrador` | conta administrativa padrão do laboratório |
| `barbara.acioli` | Bárbara Acioli (PC1) |
| `vivian.santos` | Vivian Santos (PC2) |
| `kalline.freitas` | Kalline Freitas (PC3) |
| `vivian.pontes` | Vivian Pontes (PC4) |

## 2. Comandos usados (Roteiros 02 e 03)

Criação das contas com um laço `for`:

```bash
for u in barbara.acioli vivian.santos kalline.freitas vivian.pontes; do
  sudo useradd -m -s /bin/bash "$u"
done
```

Definição das senhas em lote com o `chpasswd`, que lê pares `usuário:senha` (a senha real foi omitida):

```bash
for u in barbara.acioli vivian.santos kalline.freitas vivian.pontes; do
  echo "$u:<senha-combinada>" | sudo chpasswd
done
```

| Opção | Função |
| --- | --- |
| `useradd -m` | cria o diretório `/home/<usuário>` |
| `-s /bin/bash` | define o shell padrão |
| `chpasswd` | define senhas em lote a partir de pares `usuário:senha` |
| laço `for` | repete os comandos para cada nome da lista |

Os usuários foram criados ainda em NAT, antes da clonagem. Nas VMs clonadas, eles vieram junto com o disco.

---

## 3. Verificação — PC1

### 3.1 g1-pc1-vm1

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
$ ls -1 /home
administrador
barbara.acioli
kalline.freitas
vivian.pontes
vivian.santos
```

![Usuários na g1-pc1-vm1](imagens/g1-pc1-vm1_usuarios.png)

### 3.2 g1-pc1-vm2

A `g1-pc1-vm2` é um clone completo da `g1-pc1-vm1`, criado antes dos usuários. Por isso as contas foram criadas separadamente nela, com os mesmos nomes e UIDs.

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
$ ls -1 /home
administrador
barbara.acioli
kalline.freitas
vivian.pontes
vivian.santos
```

![Usuários na g1-pc1-vm2](imagens/g1-pc1-vm2_usuarios.png)

### 3.3 Teste de login com o usuário pessoal

Login direto na g1-pc1-vm2 com o usuário `barbara.acioli` e a senha combinada:

```text
g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab login: barbara.acioli
Password:
Welcome to Ubuntu 22.04.5 LTS
...
barbara.acioli@g1-pc1-vm2:~$ whoami; hostname; pwd
barbara.acioli
g1-pc1-vm2.grupo1.bsi-26-2.maceio.lab
/home/barbara.acioli
```

![Login como barbara.acioli na g1-pc1-vm2](imagens/g1-pc1-vm2_login_barbara.png)

### 3.4 Validação pelo script

Na seção 4 do `validacao-pf.sh`, os 12 itens de usuários (existe, diretório e shell, para cada uma das 4 contas) passaram nas duas VMs do PC1.

```bash
$ sudo bash validacao-pf.sh > validacao-$(hostname -s).txt 2>&1
$ grep -iE "barbara|vivian|kalline" validacao-$(hostname -s).txt
[PASSOU] Usuário 'barbara.acioli' existe
[PASSOU] Diretório /home/barbara.acioli existe
[PASSOU] Shell de 'barbara.acioli' é /bin/bash
...
[PASSOU] Shell de 'vivian.pontes' é /bin/bash
```

![Validação de usuários na g1-pc1-vm1](imagens/g1-pc1-vm1_validacao_usuarios.png)

![Validação de usuários na g1-pc1-vm2](imagens/g1-pc1-vm2_validacao_usuarios.png)

---

## 4. Verificação — PC2 

### 4.1 g1-pc2-vm1

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
$ ls -1 /home
administrador
barbara.acioli
kalline.freitas
vivian.pontes
vivian.santos
```

![Usuários na g1-pc2-vm1](imagens/g1-pc2-vm1_usuarios.png)

### 4.2 g1-pc2-vm2

A `g1-pc2-vm2` é um clone vinculado da `g1-pc2-vm1`, criado depois dos usuários. Por isso tem exatamente as mesmas contas e pastas pessoais.

```bash
$ ls -1 /home
administrador
barbara.acioli
kalline.freitas
vivian.pontes
vivian.santos
```

![Pastas pessoais na g1-pc2-vm2](imagens/g1-pc2-vm2_usuarios.png)

### 4.3 Teste de login com o usuário pessoal

Login direto na g1-pc2-vm2 com o usuário `vivian.santos` e a senha combinada:

```text
g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab login: vivian.santos
Password:
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-204-generic x86_64)
...
vivian.santos@g1-pc2-vm2:~$
```

![Login como vivian.santos na g1-pc2-vm2](imagens/g1-pc2-vm2_login_vivian.png)

### 4.4 Validação pelo script

Na seção 4 do `validacao-pf.sh`, os 12 itens de usuários (existe, diretório e shell, para cada uma das 4 contas) passaram nas duas VMs do PC2.

---

## 5. Verificação — PC3

### 5.1 g1-pc3-vm1

Os usuários foram criados na `g1-pc3-vm1` ainda em NAT, com o mesmo laço `for` da seção 2, e herdados pela `g1-pc3-vm2` na clonagem.

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
COLAR A SAÍDA
$ ls -1 /home
COLAR A SAÍDA
```

### 5.2 g1-pc3-vm2

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
COLAR A SAÍDA
$ ls -1 /home
COLAR A SAÍDA
```
### 5.3 Teste de login com o usuário pessoal

Login direto na g1-pc3-vm2 com o usuário `kalline.freitas` e a senha combinada:

```text
g1-pc3-vm2.grupo1.bsi-26-2.maceio.lab login: kalline.freitas
Password:
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-204-generic x86_64)
...
kalline.freitas@g1-pc3-vm2:~$
```

![Login como kalline.freitas na g1-pc3-vm2](/imagens/g1-pc3-vm2_login_vivian.png)

### 5.4 Validação pelo script

Na seção 4 do `validacao-pf.sh`, os 12 itens de usuários (existe, diretório e shell, para cada uma das 4 contas) passaram nas duas VMs do PC3.
---


## 6. Verificação — PC4 

### 6.1 g1-pc4-vm1

Os usuários foram criados na máquina virtual base, ainda em NAT, utilizando uma estrutura de repetição `for`. Após a criação das contas, as senhas foram configuradas em lote por meio do comando `chpasswd`.

A conferência das contas e dos diretórios pessoais apresentou os seguintes resultados:

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
$ ls -1 /home
administrador
barbara.acioli
kalline.freitas
vivian.pontes
vivian.santos
```

![Usuários na g1-pc4-vm1](imagens/g1-pc4-vm1_usuarios.png)

### 6.2 g1-pc4-vm2

A `g1-pc4-vm2` foi criada a partir da clonagem da `g1-pc4-vm1`, após a criação dos usuários.

A conferência confirmou que a máquina clonada possui as mesmas contas, identificadores, diretórios pessoais e shells da máquina original.

```bash
$ getent passwd barbara.acioli vivian.santos kalline.freitas vivian.pontes
barbara.acioli:x:1001:1001::/home/barbara.acioli:/bin/bash
vivian.santos:x:1002:1002::/home/vivian.santos:/bin/bash
kalline.freitas:x:1003:1003::/home/kalline.freitas:/bin/bash
vivian.pontes:x:1004:1004::/home/vivian.pontes:/bin/bash
$ ls -1 /home
administrador
barbara.acioli
kalline.freitas
vivian.pontes
vivian.santos
```

![Usuários na g1-pc4-vm2](imagens/g1-pc4-vm2_usuarios.png)

### 6.3 Teste de login com o usuário pessoal

A autenticação com o usuário `vivian.pontes` foi verificada por meio de conexões SSH entre as duas máquinas virtuais do PC4.

**Acesso da g1-pc4-vm1 à g1-pc4-vm2:**

```bash
$ ssh vivian.pontes@g1-pc4-vm2
Password:
Welcome to Ubuntu 22.04.5 LTS
...
vivian.pontes@g1-pc4-vm2:~$ hostname -f
g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab
vivian.pontes@g1-pc4-vm2:~$ whoami
vivian.pontes
```

![Login como vivian.pontes na g1-pc4-vm2](imagens/g1-pc4-vm1_ssh_vm2.png)

**Acesso da g1-pc4-vm2 à g1-pc4-vm1:**

```bash
$ ssh vivian.pontes@g1-pc4-vm1
Password:
Welcome to Ubuntu 22.04.5 LTS
...
vivian.pontes@g1-pc4-vm1:~$ hostname -f
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
vivian.pontes@g1-pc4-vm1:~$ whoami
vivian.pontes
```

![Login como vivian.pontes na g1-pc4-vm1](imagens/g1-pc4-vm2_ssh_encerramento.png)

Os testes confirmaram que o usuário `vivian.pontes` consegue se autenticar nas duas máquinas virtuais do PC4.

### 6.4 Validação pelo script

O script `validacao-pf.sh` foi executado nas duas máquinas virtuais do PC4:

```bash
sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
```

Na seção 4 do `validacao-pf.sh`, os 12 itens de usuários (existência da conta, diretório pessoal e shell, para cada uma das quatro contas) passaram nas duas VMs do PC4.

```text
[PASSOU] Usuário 'vivian.santos' existe
[PASSOU] Diretório /home/vivian.santos existe
[PASSOU] Shell de 'vivian.santos' é /bin/bash
[PASSOU] Usuário 'kalline.freitas' existe
[PASSOU] Diretório /home/kalline.freitas existe
[PASSOU] Shell de 'kalline.freitas' é /bin/bash
[PASSOU] Usuário 'vivian.pontes' existe
[PASSOU] Diretório /home/vivian.pontes existe
[PASSOU] Shell de 'vivian.pontes' é /bin/bash
```

As duas máquinas apresentaram 52 verificações aprovadas, 12 falhas e nenhum aviso, com aproveitamento geral de 81%.

As falhas estavam relacionadas exclusivamente à conectividade com as seis máquinas virtuais dos demais computadores do grupo. Não foram identificadas falhas relacionadas à configuração dos usuários.

![Validação de usuários na g1-pc4-vm1](imagens/g1-pc4-vm1_validacao_preliminar.png)

![Validação de usuários na g1-pc4-vm2](imagens/g1-pc4-vm2_validacao_preliminar.png)

---

---

## 7. Conferência nas 8 VMs

| VM | administrador | barbara.acioli | vivian.santos | kalline.freitas | vivian.pontes |
| --- | --- | --- | --- | --- | --- |
| g1-pc1-vm1 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc1-vm2 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc2-vm1 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc2-vm2 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc3-vm1 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc3-vm2 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc4-vm1 | ✅ | ✅ | ✅ | ✅ | ✅ |
| g1-pc4-vm2 | ✅ | ✅ | ✅ | ✅ | ✅ |

## 8. Dificuldades e soluções

| PC | Problema | Causa | Solução |
| --- | --- | --- | --- |
| PC1 | Nenhum | — | — |
| PC2 | Nenhum | — | — |
| PC3 | Nenhum | — | — |
| PC4 | Erro de sintaxe durante a criação automatizada dos usuários | Ausência da palavra reservada `in` na estrutura de repetição `for` | Correção da sintaxe do comando e execução novamente do laço, criando as quatro contas com sucesso |

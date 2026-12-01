# 06 — Testes e validação

Data dos testes: <dd/mm/aaaa> · Horário: <hh:mm> · VMs ligadas: <8/8>

<!-- Este arquivo é preenchido no laboratório, com as 8 VMs ligadas ao mesmo tempo. -->

## 1. Matriz de ping (IP, apelido e FQDN)

✅ = os 3 testes com 0% de perda. Linha = origem, coluna = destino.

| Origem \ Destino | pc1-vm1 | pc1-vm2 | pc2-vm1 | pc2-vm2 | pc3-vm1 | pc3-vm2 | pc4-vm1 | pc4-vm2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| g1-pc1-vm1 | — | | | | | | | |
| g1-pc1-vm2 | | — | | | | | | |
| g1-pc2-vm1 | | | — | | | | | |
| g1-pc2-vm2 | | | | — | | | | |
| g1-pc3-vm1 | | | | | — | | | |
| g1-pc3-vm2 | | | | | | — | | |
| g1-pc4-vm1 | | | | | | | — | |
| g1-pc4-vm2 | | | | | | | | — |

---

## 2. PC2 (Vivian Santos)

### 2.1 Ping — g1-pc2-vm1

Exemplo das três formas para uma VM de outro PC:

```bash
$ ping -c 3 192.168.26.23
<saída>
$ ping -c 3 g1-pc4-vm1
<saída>
$ ping -c 3 g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
<saída>
```

Ping para as outras 7 VMs nas três formas (21 testes), com o resultado salvo em arquivo:

```bash
$ grep -c " 0% packet loss" ping-g1-pc2-vm1.txt
<deve dar 21>
```

![Ping a partir da g1-pc2-vm1](imagens/g1-pc2-vm1_ping.png)

### 2.2 Ping — g1-pc2-vm2

```bash
$ grep -c " 0% packet loss" ping-g1-pc2-vm2.txt
<deve dar 21>
```

![Ping a partir da g1-pc2-vm2](imagens/g1-pc2-vm2_ping.png)

### 2.3 SSH entre VMs de PCs diferentes

| Origem | Destino | Usuário | `hostname` remoto | IP de origem no `w` | Resultado |
| --- | --- | --- | --- | --- | --- |
| g1-pc2-vm1 | g1-pc4-vm1 | `vivian.santos` | g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab | 192.168.26.19 | |
| g1-pc2-vm2 | g1-pc1-vm1 | `vivian.santos` | g1-pc1-vm1.grupo1.bsi-26-2.maceio.lab | 192.168.26.20 | |
| g1-pc4-vm2 | g1-pc2-vm2 | `vivian.pontes` | g1-pc2-vm2.grupo1.bsi-26-2.maceio.lab | 192.168.26.24 | |

```bash
$ ssh vivian.santos@g1-pc4-vm1
<yes na primeira vez e a senha>
vivian.santos@g1-pc4-vm1:~$ hostname
g1-pc4-vm1.grupo1.bsi-26-2.maceio.lab
vivian.santos@g1-pc4-vm1:~$ w
<saída mostrando pts/0 e FROM 192.168.26.19>
vivian.santos@g1-pc4-vm1:~$ exit
```

O `pts/0` é o pseudo-terminal da sessão remota, e o campo `FROM` mostra o IP da VM de origem. Isso prova que o acesso passou pela rede do grupo, e não pelo NAT (no Roteiro 04 aparecia `10.0.2.2`).

![SSH da g1-pc2-vm1 para a g1-pc4-vm1](imagens/g1-pc2-vm1_ssh_pc4.png)

### 2.4 Resolução de nomes

```bash
$ getent hosts g1-pc4-vm2
192.168.26.24   g1-pc4-vm2.grupo1.bsi-26-2.maceio.lab g1-pc4-vm2
```

### 2.5 Script de validação

```bash
$ sudo bash validacao-pf.sh | tee validacao-$(hostname -s).txt
$ grep -c FALHOU validacao-$(hostname -s).txt
<deve dar 0>
```

Antes do laboratório, o script foi rodado em casa como prévia. Na g1-pc2-vm1 ele marcou **50 itens aprovados e 14 falhas**, todas na seção 6 (conectividade): 7 VMs × 2 testes (ping e porta 22), porque as VMs das colegas não estavam ligadas. Todos os itens locais passaram: IP, Netplan, hostname, `/etc/hosts`, usuários e SSH.

![Resultado do script na g1-pc2-vm1](imagens/g1-pc2-vm1_validacao.png)
![Resultado do script na g1-pc2-vm2](imagens/g1-pc2-vm2_validacao.png)

---

## 3. PC1 (Bárbara Acioli)

<!-- Bárbara: pings, ssh e script das suas duas VMs. -->

## 4. PC3 (Kalline Freitas)

<!-- Kalline: pings, ssh e script das suas duas VMs. -->

## 5. PC4 (Vivian Pontes)

<!-- Vivian Pontes: pings, ssh e script das suas duas VMs. -->

---

## 6. Script de validação nas 8 VMs

| VM | Arquivo | Itens com FALHOU |
| --- | --- | --- |
| g1-pc1-vm1 | [validacao-g1-pc1-vm1.txt](validacao/validacao-g1-pc1-vm1.txt) | |
| g1-pc1-vm2 | [validacao-g1-pc1-vm2.txt](validacao/validacao-g1-pc1-vm2.txt) | |
| g1-pc2-vm1 | [validacao-g1-pc2-vm1.txt](validacao/validacao-g1-pc2-vm1.txt) | |
| g1-pc2-vm2 | [validacao-g1-pc2-vm2.txt](validacao/validacao-g1-pc2-vm2.txt) | |
| g1-pc3-vm1 | [validacao-g1-pc3-vm1.txt](validacao/validacao-g1-pc3-vm1.txt) | |
| g1-pc3-vm2 | [validacao-g1-pc3-vm2.txt](validacao/validacao-g1-pc3-vm2.txt) | |
| g1-pc4-vm1 | [validacao-g1-pc4-vm1.txt](validacao/validacao-g1-pc4-vm1.txt) | |
| g1-pc4-vm2 | [validacao-g1-pc4-vm2.txt](validacao/validacao-g1-pc4-vm2.txt) | |

## 7. Dificuldades e soluções

| PC | Problema | Causa | Solução |
| --- | --- | --- | --- |
| | | | |

## 8. Conclusão

<!-- 4 a 6 linhas: o que funcionou, o que o grupo aprendeu sobre sub-redes, broadcast, resolução de nomes e virtualização, e o que fariam diferente. -->

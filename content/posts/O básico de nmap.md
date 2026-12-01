---
title: "O básico do nmap"
date: 2026-11-30
---

O [nmap](https://nmap.org) é a ferramenta padrão pra descobrir o que está rodando numa rede: quais hosts estão de pé, quais portas estão abertas e quais serviços (e versões) estão escutando nelas. Esse post é um resumo das opções que eu mais uso, pra servir de consulta rápida.

> **Antes de tudo:** só escaneie máquinas e redes que são suas ou que você tem autorização explícita pra testar. Pra brincar, o próprio projeto disponibiliza o `scanme.nmap.org`, que pode ser escaneado à vontade (com moderação).

## O scan mais simples

```bash
nmap scanme.nmap.org
```

Sem nenhum argumento, o nmap primeiro checa se o host está vivo e depois escaneia as **1000 portas TCP mais comuns**. Dá pra passar um IP, um domínio ou uma faixa inteira (`192.168.0.0/24`).

## Descobrindo hosts: `-sn`

```bash
nmap -sn 192.168.0.0/24
```

O `-sn` não escaneia porta nenhuma: ele só descobre quais hosts estão de pé. Ótimo pra mapear o que existe na sua rede local antes de olhar algo mais a fundo.

O oposto disso é o `-Pn`, que **pula** essa descoberta e assume que o host está up. Útil quando o alvo bloqueia ping e o nmap acabaria desistindo dele achando que está offline.

## Tipos de scan

### `-sT`: TCP connect

Faz a conexão TCP completa, com o 3-way handshake inteiro (SYN → SYN/ACK → ACK). É o padrão quando você roda **sem root**, porque usa a chamada de sistema `connect()` normal, sem precisar montar pacotes na mão. O lado ruim é que ele é mais lento e a conexão completa costuma aparecer nos logs do serviço.

### `-sS`: SYN scan ("stealth")

Manda só o SYN e olha a resposta:

- Voltou **SYN/ACK**: a porta está aberta, e o nmap responde com um RST em vez de completar a conexão.
- Voltou **RST**: a porta está fechada.
- **Nada voltou**: provavelmente tem um firewall no meio.

Como a conexão nunca é estabelecida, muita aplicação nem chega a registrar. É o padrão quando você roda **como root**, porque montar pacotes crus exige privilégio.

### `-sU`: UDP

```bash
sudo nmap -sU --top-ports 20 alvo
```

Escaneia portas UDP (DNS, SNMP, DHCP...). É bem mais lento que TCP, porque UDP não tem handshake: muitas vezes a ausência de resposta é tudo que o nmap tem pra concluir alguma coisa. Por isso vale limitar as portas.

## Escolhendo as portas

| Flag            | O que faz                                                   |
| --------------- | ----------------------------------------------------------- |
| `-p 22,80,443`  | Escaneia só as portas listadas (aceita faixas: `-p 1-1024`) |
| `-p-`           | Escaneia **todas** as 65535 portas                          |
| `--top-ports X` | Escaneia as X portas mais comuns                            |
| `-F`            | Scan rápido: só as 100 mais comuns                          |
| _(nada)_        | As 1000 mais comuns                                         |

## Descobrindo o que está rodando

- **`-sV`**: tenta identificar o serviço e a versão em cada porta aberta (ex.: `OpenSSH 9.6p1`, `nginx 1.24.0`).
- **`-O`**: tenta adivinhar o sistema operacional pelo jeito que a pilha TCP/IP responde. Precisa de root.
- **`-sC`**: roda os scripts NSE padrão (Nmap Scripting Engine), que puxam informação extra como título de página HTTP, certificados SSL, chaves SSH etc.
- **`-A`**: o modo "agressivo", que liga `-O`, `-sV`, `-sC` e ainda um `--traceroute`, tudo de uma vez.

```bash
sudo nmap -A scanme.nmap.org
```

### Scripts de vulnerabilidade

```bash
nmap --script vuln alvo
```

Roda os scripts da categoria `vuln`, que procuram vulnerabilidades conhecidas nos serviços encontrados. Não substitui um pentest de verdade, mas é um bom ponto de partida. Alguns desses scripts são intrusivos, então tome mais cuidado ainda com a autorização aqui.

## Decoy: `-D`

```bash
sudo nmap -D 10.0.0.5,10.0.0.9,ME alvo
```

O `-D` manda pacotes forjados como se viessem de outros IPs (as "iscas"), misturados com os seus. Quem estiver olhando o tráfego vê vários hosts fazendo o mesmo scan e não sabe qual deles é o verdadeiro. O `ME` define em que posição o seu IP real aparece. As respostas continuam voltando pra você, então seu IP não some; ele só fica escondido no meio da multidão.

## Velocidade: `-T0` a `-T5`

| Template | Nome       | Uso                                                        |
| -------- | ---------- | ---------------------------------------------------------- |
| `-T0`    | paranoid   | Extremamente lento, pra tentar passar despercebido por IDS |
| `-T1`    | sneaky     | Muito lento                                                |
| `-T2`    | polite     | Reduz a carga na rede/alvo                                 |
| `-T3`    | normal     | **Padrão**                                                 |
| `-T4`    | aggressive | Mais rápido e paralelo; bom pra redes confiáveis           |
| `-T5`    | insane     | O mais rápido, pode perder resultados                      |

No dia a dia, `-T4` é o que costuma valer a pena.

## Lendo o resultado

Cada porta volta com um estado. Os três principais:

- **open**: tem um serviço escutando e aceitando conexões.
- **closed**: o host respondeu, mas não tem nada escutando ali.
- **filtered**: algum firewall engoliu o pacote, então o nmap não tem como saber se a porta está aberta ou fechada.

Também existem estados como `unfiltered`, `open|filtered` e `closed|filtered`, que aparecem quando o nmap não consegue diferenciar duas situações (bem comum em scan UDP).

## Juntando tudo

Um fluxo que eu costumo seguir:

```bash
# 1. quem está vivo na rede?
nmap -sn 192.168.0.0/24

# 2. todas as portas abertas de um host, rápido
sudo nmap -p- -T4 192.168.0.10

# 3. detalhes só das portas que interessam
sudo nmap -p 22,80,443 -sV -sC 192.168.0.10
```

Separar a varredura ampla (passo 2) da investigação detalhada (passo 3) economiza bastante tempo: o `-sV` e o `-sC` são caros, então é melhor rodá-los só onde já se sabe que tem algo aberto.

# Lab 01 – Captura comentada: do ping ao pacote

> **Status:** em andamento · **Data:** dez/2026 · **Tópicos CCNA:** 1.1 (componentes e cabeamento), 2.4 (protocolos de camada 2) · **Tempo gasto:** _X h_

## Objetivo

Capturar o tráfego de um `ping` para um nome de domínio e mostrar, camada por camada, o que acontece: resolução de nome (DNS), descoberta do endereço físico (ARP) e envio do pacote (ICMP), identificando o encapsulamento Ethernet → IP → ICMP/UDP.

## Topologia

![Topologia](topologia.png)

_Desenhe no draw.io e exporte como `topologia.png` nesta pasta._

| Dispositivo | Interface | Endereço IP | Máscara | Gateway | MAC (últimos 4 dígitos) |
| --- | --- | --- | --- | --- | --- |
| PC1 | eth0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | _xx:xx_ |
| Roteador | Gi0/0 | 192.168.10.1 | 255.255.255.0 | — | _xx:xx_ |
| Servidor DNS | eth0 | 192.168.10.53 | 255.255.255.0 | 192.168.10.1 | _xx:xx_ |

_Troque pelos endereços do seu lab. Use só faixas privadas._

## Ambiente

- Wireshark _versão_
- Sistema: _Windows / Linux, versão_
- Rede: _VM isolada, Packet Tracer (modo simulação) ou rede de lab_

## Passo a passo

1. Limpar os caches para forçar ARP e DNS a aparecerem na captura:

   ```bash
   # Windows
   arp -d *
   ipconfig /flushdns
   # Linux
   sudo ip neigh flush all
   resolvectl flush-caches
   ```

   _Por quê:_ sem limpar, o PC usa o que já sabe e a captura mostra só o ICMP.

2. Iniciar a captura na interface do lab com o filtro de exibição:

   ```
   arp || dns || icmp
   ```

3. Executar o teste:

   ```bash
   ping -c 4 servidor.lab.local   # Linux
   ping -n 4 servidor.lab.local   # Windows
   ```

4. Parar a captura e salvar em `capturas/lab01.pcapng`.

## Análise da captura

| Nº do quadro | Protocolo | Origem → Destino | O que aconteceu | Camada |
| --- | --- | --- | --- | --- |
| _1_ | ARP | PC1 → broadcast (ff:ff:ff:ff:ff:ff) | "Quem tem 192.168.10.53?" | 2 |
| _2_ | ARP | DNS → PC1 | Resposta com o MAC do servidor | 2 |
| _3_ | DNS | PC1 → DNS (UDP 53) | Consulta do registro A de servidor.lab.local | 7 sobre UDP |
| _4_ | DNS | DNS → PC1 | Resposta com o IP | 7 sobre UDP |
| _5_ | ICMP | PC1 → servidor | Echo request (tipo 8) | 3 |
| _6_ | ICMP | servidor → PC1 | Echo reply (tipo 0) | 3 |

### Encapsulamento de um quadro (exemplo: quadro _5_)

![Encapsulamento](capturas/encapsulamento.png)

| Camada | Cabeçalho | Campo que importa | Valor observado |
| --- | --- | --- | --- |
| 2 – Enlace | Ethernet II | MAC de origem e destino; EtherType | _0x0800 (IPv4)_ |
| 3 – Rede | IPv4 | IP de origem e destino; TTL; Protocol | _Protocol = 1 (ICMP)_ |
| ICMP | ICMP | Type, Code, Identifier, Sequence | _Type 8, Code 0_ |

_Anote os prints com setas e caixas (Flameshot ou o editor do celular) mostrando cada campo citado._

## Verificação

- [ ] O ARP aparece antes do primeiro pacote enviado ao servidor
- [ ] A consulta DNS usa UDP porta 53 e recebe resposta
- [ ] Os 4 echo requests têm os 4 replies correspondentes
- [ ] O TTL da resposta é coerente com o sistema do destino (ex.: 64 Linux, 128 Windows)

## Falhas e troubleshooting

| Sintoma | Causa | Como descobri | Correção |
| --- | --- | --- | --- |
| _ARP não apareceu na captura_ | _cache ARP ainda tinha a entrada_ | _`arp -a` mostrava o MAC_ | _limpar o cache antes de capturar_ |
| _..._ | | | |

_Esta é a seção que mais interessa a quem contrata. Registre tudo o que deu errado, mesmo que pareça bobo._

## O que aprendi

- _..._
- _..._
- _..._

## Visão de segurança

- O ARP não tem autenticação: qualquer máquina na rede pode responder. É a base do ataque de **ARP spoofing**, que o CCNA trata com Dynamic ARP Inspection (tópico 4.7).
- DNS sem criptografia mostra a quem estiver escutando todos os nomes consultados.

## Referências

- Jeremy's IT Lab – aulas de OSI/TCP-IP e Ethernet
- Cisco NetAcad – CCNA ITN, módulos de camada física, enlace e rede
- Blueprint CCNA v2.0 – tópicos 1.1 e 2.4

# Labs de Redes

Laboratórios práticos de redes feitos durante o técnico em Redes (Senac) e a preparação para o CCNA. Cada lab tem objetivo, topologia, passo a passo, verificação, falhas encontradas e o que aprendi.

**Autor:** Fabio · [LinkedIn](https://www.linkedin.com/in/manicobafabio) · [Acesso Raiz](https://www.instagram.com/acesso_raiz)

## Índice

| Lab | Tema | Tópico CCNA | Ferramentas | Status |
| --- | --- | --- | --- | --- |
| [01](lab01-captura-wireshark/) | Captura comentada: encapsulamento Ethernet, ARP, IP, ICMP e DNS | 1.1, 2.4 | Wireshark, Packet Tracer | Em andamento |
| 02 | Sub-redes IPv4 com falhas | 1.3, 1.4 | Packet Tracer | Planejado |
| 03 | Switching: VLAN, trunk, EtherChannel e STP com 3 falhas | 2.1, 2.3, 2.5 | Packet Tracer | Planejado |
| 04 | DHCP relay e diagnóstico de cliente | 1.6, 1.7 | Packet Tracer | Planejado |
| 05 | OSPF | 3.3 | Packet Tracer | Planejado |
| 06 | NAT e ACL | 4.3, 4.6 | Packet Tracer | Planejado |
| 07 | Segurança de camada 2 e acesso remoto | 4.1, 4.2, 4.7 | Packet Tracer | Planejado |

## Como os labs estão organizados

```
labXX-nome/
├── README.md     documentação do lab
├── topologia.png diagrama (draw.io)
├── configs/      configurações de cada equipamento
├── capturas/     arquivos .pcapng e prints anotados
└── labXX.pkt     arquivo do Packet Tracer, quando houver
```

Para um lab novo, copie a pasta `_modelo-lab/`.

## Aviso

Todos os labs foram feitos em ambiente próprio e isolado (Packet Tracer, GNS3 ou VMs). Endereços, nomes e senhas são fictícios.

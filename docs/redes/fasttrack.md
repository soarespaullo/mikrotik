---
layout: default
title: ⚡ PPPoE Lento vs DHCP (FastTrack e MTU)
parent: 📡 Redes & Links
nav_order: 9
last_modified_date: 2026-12-22 13:18
---

# ⚡ Guia: Resolvendo Lentidão no PPPoE em Failover (DHCP vs PPPoE)
{: .no_toc }

É muito comum em cenários de **Failover** ou múltiplos links o **DHCP Client** atingir a velocidade total contratada (ex.: 500 Mbps), enquanto o **PPPoE Client** fica limitado ou com desempenho inferior no mesmo **MikroTik**.

Este guia explica as causas técnicas desse gargalo e o passo a passo para extrair o máximo de banda no link PPPoE.

---

## 🧠 1. Por que o DHCP é mais rápido que o PPPoE?

- **Processamento de CPU:** O protocolo **PPPoE** adiciona cabeçalhos extras (encapsulamento) em cada pacote, exigindo mais trabalho do processador da RouterBoard.
- **FastTrack:** O **FastTrack** acelera o tráfego ignorando grande parte do processamento do Firewall e de Filas. Em diversas versões do RouterOS ou quando há regras de **Mangle**, o tráfego PPPoE pode não se beneficiar do FastTrack, jogando 100% da carga para a CPU.

---

## 🔍 2. Diagnóstico Rápido: Verificando a CPU

Antes de alterar configurações, confirme se o gargalo é processamento.

1. Acesse **System ➔ Resources**.
2. Inicie um teste de velocidade (Speedtest) forçando a saída pelo link **PPPoE**.
3. Observe o campo **CPU Load**.

{: .important }
> **Como interpretar o resultado:**
> Se o **CPU Load** atingir **100%** (ou um único núcleo ficar travado em 100% na aba **CPU**) enquanto a velocidade trava abaixo do contratado, o problema é falta de aceleração (**FastTrack**) ou excesso de regras no Firewall/Mangle.

---

## 🚀 3. Garantindo o FastTrack no Firewall

Se você utiliza **Failover com Netwatch** (rotas estáticas com `Distance 1` e `Distance 2` na tabela `main`, sem regras de Mangle), você pode manter o **FastTrack** ativo para liberar banda e aliviar a CPU.

1. Acesse **IP ➔ Firewall ➔ Filter Rules**.
2. Verifique se existe a regra de `fasttrack-connection` **acima** da regra `accept established,related`.
3. Caso não exista, adicione via **New Terminal**:

```bash
/ip firewall filter
add action=fasttrack-connection chain=forward comment="FastTrack" connection-state=established,related hw-offload=yes
add action=accept chain=forward comment="Accept Established, Related" connection-state=established,related
```

> Mova essas duas regras para o topo da chain forward.

{: .warning }
> Atenção ao uso de Mangle e Queues!
> O FastTrack é incompatível com Simple Queues e com marcação de rotas via Mangle (mark-routing). Se o seu failover usa apenas Netwatch + Distance, o FastTrack funcionará perfeitamente.

## ✂️ 4. Ajustando MTU, MRU e TCP MSS (Fim da Fragmentação)

O encapsulamento PPPoE consome **8 bytes** do pacote padrão Ethernet (1500 bytes), reduzindo o tamanho máximo para **1492** (ou **1480** em alguns provedores). Sem esse ajuste, o MikroTik precisa fragmentar pacotes em tempo real, derrubando a velocidade.

### Passo 1: Ajustar MTU/MRU na Interface PPPoE (Winbox)
1. No Winbox, acesse **PPP ➔ Interfaces**.
2. Dê dois cliques no seu cliente (`pppoe-cliente`).
3. Na aba **General** (ou **Dial Out**):
   - **Max MTU:** `1492` (ou `1480` se o provedor usar VLAN + PPPoE).
   - **Max MRU:** `1492` (mesmo valor do MTU).
4. Clique em **Apply** e **OK**.
   - *Verificação:* Abra a aba **Status** da interface PPPoE e confirme se **Actual MTU** e **Actual MRU** refletem o valor aplicado.

### Passo 2: Ativar Change TCP MSS (Winbox)
Escolha **apenas uma** das opções abaixo:

- **Opção A — Via Profile do PPPoE (Mais limpa):**
  1. No Winbox, acesse **PPP ➔ Profiles**.
  2. Dê dois cliques no profile usado pelo seu cliente PPPoE (geralmente `default`).
  3. Altere **Change TCP MSS** para `yes`.
  4. Clique em **Apply** e **OK**.
     - *Verificação:* Reconecte a sessão PPPoE (ou aguarde o próximo *dial*) e confirme que a navegação HTTPS/VPN carrega sem travamentos.

- **Opção B — Via Firewall Mangle (Global):**
  1. No Winbox, acesse **IP ➔ Firewall**, vá na aba **Mangle** e clique em **+**.
  2. Na aba **General**:
     - **Chain:** `forward`
     - **Protocol:** `6 (tcp)`
     - **TCP Flags:** marque `syn`
  3. Na aba **Action**:
     - **Action:** `change mss`
     - **New MSS:** `clamp to pmtu`
     - **Passthrough:** marcado (`yes`)
  4. Adicione o comentário `Clamp MSS PPPoE`, clique em **Apply** e **OK**.
     - *Verificação:* Inicie um teste de velocidade/upload e confira se o contador **Packets** da regra sobe.

---

## 🔌 5. Conferindo a Negociação da Porta Física (100 Mbps vs 1 Gbps)

Às vezes o problema não é software: um cabo mal crimpado ou com oxidação pode fazer a porta negociar em **100 Mbps** em vez de **1 Gbps**.

1. No Winbox, acesse **Interfaces**.
2. Dê dois cliques na porta física onde o modem/ONU do link PPPoE está ligado (ex.: `ether1`).
3. Abra a aba **Status** (ou **Ethernet**).
4. Confira o campo **Rate**:
   - **Esperado:** `1Gbps`.
   - **Se exibir `100Mbps`:** troque o cabo de rede ou refaça a crimpagem dos conectores RJ45.
   - *Verificação:* Após trocar o cabo, confirme que **Rate** mudou para `1Gbps` e que **Rx/Tx Drops** não aumentam durante o teste.

---

{: .tip }
> **Resumo rápido de validação:**
> Se a porta física estiver em **`1Gbps`**, o **MTU/MRU** ajustado para **`1492`** (com *Change TCP MSS* ativo) e o **FastTrack** habilitado sem regras de Mangle conflitando, seu link PPPoE já tem tudo para entregar a mesma performance do DHCP no failover.

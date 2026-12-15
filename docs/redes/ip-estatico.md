---
layout: default
title: "📌 IP Estático (Reserva por MAC e Configuração Fixa)"
parent: "📡 Redes & Links"
nav_order: 7
last_modified_date: 2026-12-15 16:45
---

# 📌 Guia: IP Estático (Reserva por MAC e Configuração Fixa)

Em redes empresariais, deixar o IP estático garante que **impressoras de rede**, **servidores locais**, **DVRs/NVRs**, **relógios de ponto** ou o **próprio MikroTik** mantenham sempre o mesmo endereço.

Existem duas formas de fazer isso:
1. **Reserva por MAC (Static Lease no MikroTik):** o equipamento continua em **DHCP** automático, mas o **MikroTik** entrega sempre o mesmo **IP** para aquele **MAC**. É a forma mais centralizada e fácil de gerenciar.
2. **IP Fixo direto no dispositivo:** você configura o IP, máscara, gateway e DNS manualmente na placa de rede do equipamento (fora da faixa dinâmica do DHCP para evitar conflito).

{: .tip }
> Se o seu servidor **DHCP** entrega **IPs** a partir de `10.220.0.100`, deixe os endereços iniciais (ex.: `10.220.0.10` a `10.220.0.99`) livres para equipamentos fixos.

---

## 🎯 Método 1: Fixar IP pelo MikroTik (Lease Estático via Winbox)

Ideal quando você quer centralizar o controle no roteador sem mexer na configuração de rede de cada aparelho.

### Converter um dispositivo já conectado em IP fixo
1. No Winbox, vá em **IP ➔ DHCP Server** e abra a aba **Leases**.
2. Localize o dispositivo pela coluna **Address**, **MAC Address** ou **Active Host Name**.
3. Clique com o botão direito sobre ele e selecione **Make Static**.
4. Dê um duplo clique no item (agora marcado como estático) para ajustar o **Address** desejado (`se quiser trocar o IP`) e preencha **Comment** (ex.: `Impressora-Financeiro` ou `DVR/NVR`).
5. Clique em **OK**.

{: .note }
> Na aba **Leases**, a flag `D (Dynamic)` desaparece do registro e ele mantém o **IP** definido mesmo após reiniciar o equipamento ou o **MikroTik**.

### Cadastrar reserva antes de o equipamento conectar
1. Em **IP ➔ DHCP Server ➔ Leases**, clique em **`+`**.
2. Preencha:
   * **MAC Address:** endereço físico da placa de rede do equipamento.
   * **Address:** IP fixo que ele deve receber (ex.: `10.220.0.20`).
   * **Server:** selecione o servidor DHCP da rede (ex.: `dhcp1` ou a bridge correspondente).
   * **Comment:** nome do equipamento para identificação.
3. Clique em **OK**.

{: .note }
> Ao ligar ou reconectar o cabo de rede do equipamento, ele recebe automaticamente o IP reservado.

---

## 💻 Método 2: Configurar IP Estático Direto no Equipamento

Quando o equipamento exige IP manual na própria interface de rede (ou quando você não quer depender do DHCP para aquele host):

1. Verifique a faixa do DHCP em **IP ➔ DHCP Server ➔ Networks** (ex.: rede `10.220.0.0/24`, gateway `10.220.0.1`).
2. Garanta que o IP escolhido esteja **fora** do intervalo **Addresses to Give Out** do DHCP Server (ou reservado como **Static Lease**).
3. No sistema/painel do equipamento (impressora, servidor, NVR, PC), configure:
   * **IP Address:** ex.: `10.220.0.30`
   * **Subnet Mask / Prefix:** `255.255.255.0` (ou `/24`)
   * **Gateway:** `10.220.0.1` (IP do MikroTik na rede local)
   * **DNS:** `10.220.0.1` (ou `8.8.8.8` / `1.1.1.1`)

{: .tip }
> Faça um teste de `ping` a partir do equipamento para o gateway (`10.220.0.1`) e para um endereço externo (`8.8.8.8`), confirmando resposta sem perda.

---

## ⚠️ Como Evitar Conflitos de IP

{: .warning }
> **Não use IP manual dentro da faixa dinâmica do DHCP:** se o pool entrega de `.100` a `.254` e você coloca `.120` manualmente num PC, o MikroTik pode entregar `.120` a outro aparelho e causar conflito.

{: .warning }
> **Atenção à troca de placa ou cabo/Wi-Fi:** a reserva por MAC vale para o adaptador de rede específico. Se trocar de placa de rede ou passar de cabo para Wi-Fi, o MAC muda e será preciso criar/ajustar a reserva.


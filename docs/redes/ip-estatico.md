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
4. Dê um duplo clique no item (agora marcado como estático) para ajustar o **Address** desejado (`se quiser trocar o IP`) e preencha **Comment** (ex.: `Impressora`,`Computador` ou `DVR/NVR`).
5. Clique em **OK**.

{: .note }
> Na aba **Leases**, a flag `D (Dynamic)` desaparece do registro e ele mantém o **IP** definido mesmo após reiniciar o equipamento ou o **MikroTik**.

{: .note }
> `Passo 4.` **Se optar por trocar o IP de um lease existente:** Ao alterar o **Address** (ex.: de `10.220.0.115` para `10.220.0.15`), o **Active Address** só muda ao vencer/renovar o **Lease Time**. Para aplicar na hora, reconecte a rede, reinicie o aparelho ou rode `ipconfig /renew` no Windows.

---

## 💻 Método 2: Configurar IP Estático Direto no Equipamento

Use este método quando você quer definir o **IP** manualmente na própria placa de rede ou no painel do dispositivo (ex.: **PC**, **Notebook**, **Impressora** ou **DVR/NVR**), sem depender de o servidor **DHCP** entregar o endereço.

### 1. Consultar a rede e escolher um IP livre no MikroTik
Aqui você não cria reserva no DHCP — apenas consulta os dados da rede para escolher um IP que não esteja sendo distribuído automaticamente:
1. Vá em **IP ➔ DHCP Server ➔ Networks** para ver a rede e o gateway (ex.: rede `10.220.0.0/24` e gateway `10.220.0.1`).
2. Vá em **IP ➔ Pool** e veja o intervalo de IPs automáticos (ex.: `10.220.0.100-10.220.0.254`).
3. Escolha um IP **fora** desse intervalo (ex.: `10.220.0.30`). Como o DHCP não entrega esse endereço, outro aparelho não deve pegá-lo por engano.

{: .note}
> Você tem anotados o **IP escolhido** (ex.: `10.220.0.30`), a **máscara** (`255.255.255.0`), o **gateway** (`10.220.0.1`) e o **DNS** (`10.220.0.1`, `8.8.8.8` ou `1.1.1.1`).

### 2. Aplicar o IP manual no equipamento
1. Abra a configuração de rede do dispositivo (no Windows: **Configurações ➔ Rede e Internet ➔ Propriedades do adaptador**; em impressoras ou NVR/DVRs: painel do aparelho ou interface web).
2. Mude o modo de **Automático (DHCP)** para **Manual / Estático**.
3. Preencha os campos com os dados da sua rede:
   * **Endereço IP:** `10.220.0.30`
   * **Máscara de sub-rede:** `255.255.255.0`
   * **Gateway padrão:** `10.220.0.1`
   * **Servidor DNS preferencial:** `10.220.0.1`, `1.1.1.1` (ou `8.8.8.8`)
4. Salve ou aplique as alterações.

{: .note }
> **IP manual não aparece em Leases:** Quando o dispositivo usa IP fixo configurado direto na própria placa de rede, ele não solicita endereço ao servidor DHCP do MikroTik e não gera lease ativo em **IP ➔ DHCP Server ➔ Leases** (mesmo que haja reserva cadastrada). Para centralizar o controle e acompanhar o endereço em **Leases**, deixe o dispositivo em **DHCP (automático)** e use a reserva estática no **MikroTik**.

---

## ⚠️ Como Evitar Conflitos de IP

{: .warning }
> **Não use IP manual dentro da faixa dinâmica do DHCP:** se o pool entrega de `.100` a `.254` e você coloca `.120` manualmente num PC, o MikroTik pode entregar `.120` a outro aparelho e causar conflito.

{: .warning }
> **Atenção à troca de placa ou cabo/Wi-Fi:** a reserva por MAC vale para o adaptador de rede específico. Se trocar de placa de rede ou passar de cabo para Wi-Fi, o MAC muda e será preciso criar/ajustar a reserva.


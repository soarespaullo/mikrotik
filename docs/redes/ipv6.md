---
layout: default
title: "🌐 IPv6 Básico (DHCPv6-PD & Firewall)"
parent: "📡 Redes & Links"
nav_order: 8
last_modified_date: 2026-12-15 19:21
---

# 🌐 Guia: IPv6 Básico (DHCPv6-PD & Firewall)

Em ambientes corporativos, muitos provedores já entregam conectividade **IPv6** junto ao link de internet. Diferente do **IPv4**, o **IPv6** não depende de **NAT** para que os dispositivos da rede local acessem a internet — o que torna o **firewall IPv6** indispensável para não expor **estações**, **impressoras** ou **servidores internos** diretamente.

{: .tip }
> **Dica de arquitetura:** Comece recebendo o prefixo da operadora via **DHCPv6 Client (Prefix Delegation)**, delegue um bloco `/64` para a rede interna e aplique regras básicas de bloqueio de entrada antes de liberar o tráfego.

## ⚙️ 1. Habilitar o IPv6 e Solicitar Prefixo na WAN (DHCPv6 Client)
1. No Winbox, vá em **IPv6 ➔ Settings**, certifique-se de que **Disable IPv6** esteja desmarcado e **Forward** esteja marcado, e clique em OK (se alterar essa chave e o **IPv6** não iniciar, reinicie a **RB**).
2. Vá em **IPv6 ➔ DHCP Client** e clique em **+**.
4. Em **Interface**, selecione a interface de saída da internet (ex.: `ether1-link-proxxima` ou a interface PPPoE).
5. Marque **Add Default Route** para o roteador aprender a rota padrão IPv6 da operadora.
6. Em **Request**, deixe **prefix** marcado (e **address** se o provedor também exigir endereço WAN).
7. Em **Pool Name**, informe um nome para o pool local, por exemplo: `pool-ipv6-lan`.
8. Clique em **OK**.

{: .note }
> Na janela **IPv6 ➔ DHCP Client**, o status deve mudar para `bound` e o prefixo delegado pela operadora passa a aparecer na lista.

## 🏠 2. Configurar Endereço IPv6 na Rede Interna (LAN / Bridge)

1. Vá em **IPv6 ➔ Addresses** e clique em **+**.
2. Em **From Pool**, selecione `pool-ipv6-lan`.
3. Em **Interface**, selecione a interface/bridge da rede interna (ex.: `REDE-SWITCH` ou `bridge-lan`).
4. Deixe **Advertise** marcado para que o MikroTik anuncie o prefixo e o gateway via **ND (Neighbor Discovery)** para os dispositivos da rede.
5. Clique em **OK**.

{: .note }
> **Confira o prefixo da Pool antes de criar o Address:** Antes de adicionar o endereço na interface interna, abra **IPv6 ➔ Pool** e veja o tamanho do prefixo recebido (ex.: `/68` em vez de `/64`). Use um **Prefix Length** compatível com a pool para evitar erro de tamanho e, se o prefixo for diferente de `/64`, desmarque **Advertise** no RouterOS (já que SLAAC/RA padrão exige `/64`).

## 🛡️ 3. Regras Mínimas de Firewall IPv6

Como o IPv6 não usa NAT como no IPv4, garanta que conexões não solicitadas vindas da internet para a rede interna sejam bloqueadas, mantendo o **ICMPv6** funcional.

1. Vá em **IPv6 ➔ Firewall**, aba **Filter Rules**, e crie as regras na ordem correta:
   * **Input (acesso ao próprio MikroTik):**
     * Aceitar `established,related` (`Connection State`).
     * Aceitar `icmpv6` (`Protocol: icmpv6`).
     * Bloquear (`action=drop`) o restante vindo da interface WAN (`In. Interface`).
   * **Forward (tráfego entre redes / internet):**
     * Aceitar `established,related` (`Connection State`).
     * Aceitar `icmpv6` (`Protocol: icmpv6`).
     * Aceitar saída da rede interna (`In. Interface: REDE-SWITCH`, `action=accept`).
     * Bloquear (`action=drop`) tráfego novo vindo da interface WAN em direção à rede interna.

{: .warning }
> **Ao bloqueio de ICMPv6:** Bloquear indiscriminadamente todo o **ICMPv6** quebra a descoberta de vizinhos (NDP) e a negociação de MTU, causando falhas intermitentes de navegação em sites e serviços IPv6.

## 🧪 4. Teste de Conectividade

1. Abra **Tools ➔ Ping** no Winbox (ou o terminal) e teste um endereço IPv6 público, como `2001:4860:4860::8888`.
2. Em um computador da rede interna, confira se ele recebeu um endereço IPv6 global e consegue acessar sites com suporte a IPv6.

{: .tip }
> **Dica de diagnóstico:** Se o link da operadora não entregar prefixo IPv6 ou se o ambiente corporativo usar apenas IPv4 internamente, desative o IPv6 nas interfaces/serviços em vez de deixá-lo pela metade.

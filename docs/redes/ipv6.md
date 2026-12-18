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
> Comece recebendo o **prefixo** da operadora via **DHCPv6 Client (Prefix Delegation)**, delegue um bloco `/64` para a rede interna e aplique regras básicas de bloqueio de entrada antes de liberar o tráfego.

## ⚙️ 1. Habilitar o IPv6 e Solicitar Prefixo na WAN (DHCPv6 Client)
1. No Winbox, vá em **IPv6 ➔ Settings**, certifique-se de que **Disable IPv6** esteja desmarcado e **IPv6 Forward** esteja marcado, e clique em **OK** (se alterar essa chave e o **IPv6** não iniciar, reinicie a **RB**).
2. Vá em **IPv6 ➔ DHCP Client** e clique em **+**.
4. Em **Interface**, selecione a interface de saída da internet (ex.: `ether1-link-proxxima` ou a interface `PPPoE`).
5. Marque **Add Default Route** para o roteador aprender a rota padrão **IPv6** da operadora.
6. Em **Request**, deixe **prefix** marcado (e **address** se o provedor também exigir endereço WAN).
7. Em **Pool Name**, informe um nome para o **pool local**, por exemplo: `ipv6-pool`.
8. Em **Pool Prefix Length**, informe **64** (recomendado para permitir anúncio **SLAAC/RA** padrão na **LAN** quando o **ISP** delegar um bloco maior, como `/60 ou /56`; se o provedor não atender **64**, volte a testar o valor padrão ou ajuste conforme a delegação).
9. Clique em **OK**.

{: .note }
> Na janela **IPv6 ➔ DHCP Client**, o status deve mudar para `bound` e o prefixo delegado pela operadora passa a aparecer na lista.

## 🏠 2. Configurar Endereço IPv6 na Rede Interna (LAN / Bridge)

1. Vá em **IPv6 ➔ Addresses** e clique em **+**.
2. Em **From Pool**, selecione `ipv6-pool`.
3. Em **Interface**, selecione a interface/bridge da rede interna (ex.: `REDE-SWITCH`).
4. Deixe **Advertise** marcado para que o **MikroTik** anuncie o **prefixo** e o **gateway** via **ND (Neighbor Discovery)** para os dispositivos da rede.
5. Clique em **OK**.

{: .note }
> Antes de adicionar o endereço na interface interna, abra **IPv6 ➔ Pool** e veja o tamanho do **Prefix Length** recebido (ex.: `/68` em vez de `/64`). Use um **Prefix Length** compatível com a pool para evitar erro de tamanho e, se o prefixo for diferente de `/64`, desmarque **Advertise** no RouterOS (já que SLAAC/RA padrão exige `/64`).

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

Após configurar o **DHCPv6 Client**, o endereço na **LAN** e as regras de **firewall**, valide o funcionamento de ponta a ponta (do roteador até os dispositivos finais):

1. **Testar saída IPv6 no próprio MikroTik:**

   - Abra **Tools ➔ Ping** no Winbox (ou o terminal) e envie pacotes para um **DNS público IPv6**, como o do **Google** (`2001:4860:4860::8888`) ou da **Cloudflare** (`2606:4700:4700::1111`):
  
     ```bash
     /ping 2001:4860:4860::8888 count=4
     ```
     
  {: .note }
  > O roteador recebe respostas (`echo reply`) com `0% packet loss`.

3. **Conferir o endereço IPv6 no computador da rede interna:**
   - Reconecte a interface de rede (cabo ou Wi-Fi) para renovar as configurações.
   - No **Linux**, rode `ip -6 addr show` e `ip -6 route show default`.
   - No **Windows**, abra o terminal e rode `ipconfig`.

  {: .note }
  > Além do endereço local (`fe80::...`), o dispositivo exibe um endereço IPv6 global (`scope global`, como `2804:...`) e a rota padrão (`default via ...`).

4. **Validar a navegação e o IPv6 público no navegador:**
   - Acesse um dos portais de diagnóstico abaixo a partir de um computador ou celular conectado à rede:
     - [**Test-IPv6**](https://test-ipv6.com): Exibe o endereço IPv6 público detectado, o provedor (ASN) e a nota de conectividade (0 a 10).
     - [**ifconfig.co**](https://ifconfig.co):** Mostra o endereço IP detectado na requisição (útil para conferir se a conexão saiu por IPv6 ou IPv4).
     - [**Google IPv6**](https://ipv6test.google.com): Teste direto — só carrega se o roteamento e a resolução DNS via IPv6 estiverem ativos.

{: .note }
> **Dica de diagnóstico:** Se o ping funcionar no MikroTik, mas os dispositivos da rede não receberem endereço IPv6 global, verifique em **IPv6 ➔ Pool** se a operadora delegou um prefixo menor que `/64` (como `/68`). Como o SLAAC/RA padrão exige `/64` para autoconfiguração na LAN, prefixos menores desabilitam o anúncio automático (`Advertise`) e exigem o uso de DHCPv6 ou a solicitação de um bloco `/64` ou `/56` junto ao provedor.

---
layout: default
title: "🚑 Netinstall (Recuperação de Sistema)"
parent: "🛠️ Manutenção"
nav_order: 10
last_modified_date: 2026-12-14 10:15
---

## 🚑 Netinstall (Recuperação de Sistema)

O **Netinstall** é a ferramenta oficial da MikroTik para reinstalar o RouterOS do zero via rede (PXE/Etherboot). Deve ser usado quando o roteador não inicia, está com o sistema corrompido, em loop de boot ou com senha de acesso perdida.

Perda Total de Configurações

O Netinstall formata a memória interna do roteador. Todas as configurações, scripts, certificados e arquivos salvos localmente serão apagados permanentemente (a menos que você marque a opção "Keep old configuration", que não funciona se a senha foi perdida ou o sistema estiver corrompido).

## 📋 Pré-requisitos

*  **PC com Windows** (ou Linux via `netinstall-cli`) com permissão de Administrador.

*  **Cabo de rede Ethernet** conectado diretamente entre o PC e a **porta Ether1** (ou porta marcada como *Boot* / *Internet*) do MikroTik.

*  **Pacote principal do RouterOS** (`.npk`) correspondente à arquitetura exata do equipamento (ex.: `arm`, `arm64`, `mmips`, `mipsbe`), baixado em **[mikrotik.com/download](https://www.google.com/search?q=https%3A%2F%2Fmikrotik.com%2Fdownload)**.

-   **Utilitário Netinstall** (mesma versão ou superior ao RouterOS que será instalado), também disponível na página de downloads da MikroTik.

**1.Preparar o Windows (Firewall e IP Fixo):**2 min.

Desative temporariamente o Firewall do Windows e qualquer antivírus de terceiros (eles bloqueiam o protocolo BOOTP/PXE). Em seguida, configure um IP estático na placa de rede Ethernet do PC:

*  **IP:** `192.168.88.2`

*  **Máscara:** `255.255.255.0`

*  **Gateway:** `192.168.88.1`

    *(Dica: desative interfaces Wi-Fi ou VPNs no PC durante o processo para evitar conflito de rota).*

    *Verification:* A placa Ethernet aparece como ativa (mesmo com cabo desconectado ou sem internet) e responde ao ping no próprio IP `192.168.88.2`.

**2.Configurar o Netinstall no PC:**2 min.

Extraia o arquivo do Netinstall, clique com o botão direito e selecione **Executar como Administrador**.

1.  Clique no botão **Net booting**.

2.  Marque a caixa **Boot Server enabled**.

3.  Em **Client IP address**, digite `192.168.88.3` e clique em **OK**.

4.  Em **Packages**, clique em **Browse** e selecione a pasta onde está o arquivo `.npk` baixado.

    *Verification:* O arquivo `routeros-X.XX.X-arch.npk` aparece listado na janela principal do Netinstall e pode ser marcado.

**3.Colocar o MikroTik em Modo Etherboot:**1 min.

Com o cabo de rede já conectado na **Ether1** do roteador e na placa Ethernet do PC:

1.  Desconecte o cabo de energia (fonte) do MikroTik.

2.  Pressione e **segure** o botão **RESET** (use um clipe de papel se for embutido).

3.  Conecte o cabo de energia mantendo o botão **RESET** pressionado.

4.  Continue segurando até o LED **ACT / USR** acender fixo, piscar e finalmente **apagar** (leva cerca de 15 a 25 segundos). Só então solte o botão.

    *Verification:* O roteador aparece listado na caixa **Routers/Drives** no canto superior esquerdo do Netinstall com o MAC Address e o modelo.

**4.Instalar o Sistema:**3 min.
1.  Clique sobre o roteador listado em **Routers/Drives** para selecioná-lo.

2.  Marque a caixa ao lado do pacote `routeros` (e pacotes extras, como `wifi-qcom`, se aplicável).

3.  *(Opcional)* Deixe **Keep old configuration** desmarcado para uma instalação limpa de fábrica.

4.  Clique no botão **Install**.

    *Verification:* A barra de progresso avança até `Installation finished successfully` e o botão **Reboot** aparece habilitado.

**5.Finalizar e Acessar o Roteador:**2 min.

Clique em **Reboot** no Netinstall (ou desconecte e reconecte a energia do roteador). Aguarde cerca de 1 minuto para o primeiro boot, abra o Winbox e acesse pela aba **Neighbors** usando o usuário `admin` e senha em branco (ou a senha padrão impressa na etiqueta do equipamento, nos modelos mais novos).

*Verification:* O Winbox conecta normalmente e exibe a tela inicial de configuração padrão (*RouterOS Default Configuration*).

---
layout: default
title: "🆙 Atualização do Sistema"
parent: "🛠️ Manutenção"
nav_order: 5
last_modified_date: 2026-12-15 09:40
---

# 🆙 Guia: Atualização do Sistema (RouterOS & Firmware)

Manter o MikroTik atualizado protege contra vulnerabilidades e melhora o desempenho. A atualização é dividida em duas etapas obrigatórias.

---

## 🏗️ 1. Entendendo os Canais (Channels)

{: .note }
> Antes de clicar em atualizar, você deve escolher a "`estrada`" que o seu roteador vai seguir:

*   **Long Term:** Foco total em estabilidade. Recomendado para empresas e roteadores de borda.

*   **Stable:** Versão oficial com novos recursos. Ótimo para uso doméstico avançado e provedores.

*   **Testing:** Versão de pré-lançamento para testes de bugs.

*   **Development:** Versão beta/experimental. **Não use em produção.**

---

## 📥 2. Atualizando o Software (RouterOS)

Este passo atualiza o sistema operacional do roteador.

1.  Vá em **System ➔ Packages**.

2.  Clique no botão **Check For Updates**.

3. Na janela que abrir, configure os parâmetros de busca:
   * **Channel:** Selecione o canal desejado *(Recomendado: `long-term` ou `stable`)*.

   * **Mode:** Mantenha em **HTTPS** para garantir uma conexão criptografada com os servidores da MikroTik.

   * **Check Certificate:** Mantenha em **Yes** para validar a autenticidade do servidor durante o download.

   * **IP Version:** Deixe em **Auto** (ou selecione IPv4/IPv6 conforme a rede do equipamento).

4. No menu lateral direito (em **Actions**), clique em **Check For Updates** para buscar a versão.

5. Assim que a nova versão for listada, clique em **Download & Install** (o roteador irá reiniciar automaticamente para concluir).

{: .warning }
> O roteador irá baixar os arquivos e reiniciar automaticamente. A rede ficará fora do ar por cerca de 1 a 2 minutos.

---

## ⚡ 3. Atualizando o Firmware (BIOS/RouterBOARD)

Muitos administradores esquecem este passo. Ele atualiza o chip da placa-mãe do MikroTik.

1.  Após o roteador reiniciar da atualização anterior, vá em **System ➔ RouterBOARD**.

2.  Compare o **Current Firmware** com o **Upgrade Firmware**.

3.  Se o *Upgrade* for mais recente, clique no botão **Upgrade**.

4.  O Winbox pedirá uma confirmação. Clique em **Yes**.

5.  **Importante:** O firmware só é aplicado após um novo reboot manual. Vá em **System ➔ Reboot** e confirme.


{: .important }
> Nunca desligue a energia do roteador durante o processo de atualização do firmware (**RouterBOARD**), pois isso pode corromper a **BIOS** do equipamento.

---

## 🛠️ 4. Atualização via Arquivo (Offline)

Se o roteador não tiver acesso à internet, você pode atualizar manualmente:

1. **Verifique a arquitetura do roteador:** no Winbox, vá em **System ➔ Resources** e confira o campo **Architecture Name** (ex.: `arm`, `arm64`, `mmips`, `mipsbe`, `x86`).

2. Baixe o arquivo `.npk` correspondente à arquitetura do seu roteador no site oficial [**mikrotik.com/download**](https://mikrotik.com/download){: target="_blank" }.

3. Abra o **Winbox** e vá em **Files**.

4. Arraste o arquivo `.npk` baixado do seu PC para dentro da janela **Files** do **Winbox** (e aguarde o upload terminar sem apagar ou alterar o nome do arquivo).

5. Vá em **System ➔ Reboot** e confirme. O roteador aplicará o pacote automaticamente durante a reinicialização.

{: .important }
> Certifique-se de que o arquivo `.npk` seja da mesma versão (ou versão compatível) dos demais pacotes instalados em **System ➔ Packages**, e evite reiniciar o equipamento durante o processo de gravação.

---

## ✅ 5. Verificação Final

Após os reboots, verifique:

*   Em **System ➔ Resources**: Se a versão do RouterOS está correta.

*   Em **System ➔ RouterBOARD**: Se o *Current Firmware* agora iguala o *Upgrade Firmware*.

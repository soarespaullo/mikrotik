---
layout: default
title: "🕵️ RoMON (Acesso Indireto)"
parent: "🛠️ Manutenção"
nav_order: 7
last_modified_date: 2026-12-31 10:25
---

# 🕵️ Guia: Gerenciamento via RoMON

O **RoMON** cria uma rede de gerenciamento independente do protocolo **IP**. Com ele ativado, você consegue "enxergar" e acessar via **Winbox** qualquer **MikroTik** da sua rede que também tenha o `RoMON ativo`, mesmo que ele não tenha **IP** configurado ou esteja em outra `sub-rede`.

---

## 🪜 1. Ativando o RoMON

Você deve ativar o **RoMON** em **TODOS** os roteadores da sua rede que deseja gerenciar.

1.  No Winbox, vá em **Tools ➔ RoMON**.

2.  Marque a caixa **Enabled**.

3. (Opcional) **Secrets:** Clique em **+** e defina uma senha global (*secret*) para a sua rede **RoMON**.

{: .warning }   
> Você deve configurar a **mesma senha** em todos os roteadores que fazem parte dessa malha.

5. Clique em **OK**.

{: .note }
> O *RoMON Secret* (em **Tools ➔ RoMON ➔ Secrets**) autentica e protege a descoberta e o tráfego entre os roteadores, evitando que equipamentos não autorizados enxerguem ou entrem na malha. Ele **não substitui** o usuário e senha de login do **Winbox/RouterOS**.

## 🔗 2. Acessando via RoMON

Para acessar um roteador remoto através de um roteador vizinho:

1.  Abra o **Winbox** (não precisa estar logado em nenhum roteador).

2.  Clique no botão **Connect To RoMON**.

3.  Na aba **Neighbors**, selecione o roteador que está fisicamente ligado ao seu PC e clique em **Connect**.

4.  Agora, o Winbox mudará para o modo RoMON. Clique na aba **RoMON Neighbors**.

5.  Você verá uma lista de todos os MikroTiks da rede. Selecione o que deseja e clique em **Connect**.

{: .note }
> O RoMON **NÃO** dispensa autenticação. Você ainda precisará informar o `usuário e a senha` do roteador de destino para abrir a sessão. Ele ajuda a recuperar o acesso de rede quando o caminho direto (**IP/rota**) falhou, desde que o tráfego **RoMON** não tenha sido `bloqueado no firewall`.

---

## 🛡️ 3. Configurações de Segurança

Para evitar exposição externa e restringir onde o **RoMON** atua:

### Ports (bloquear na WAN)
1. No Winbox, vá em **Tools ➔ RoMON ➔ aba Ports**.
2. Clique em **+**.
3. Selecione a interface física ligada ao **modem/ONU** da operadora (ex.: `ether1`).
5. Marque a caixa **Forbid** (`yes`).
6. Clique em **OK**.

### Firewall na WAN (camada extra)
1. Vá em **IP ➔ Firewall ➔ aba Filter Rules** e clique em **+**.
2. Em **General**, defina: `Chain: input`, `Protocol: 17 (udp)`, `Dst. Port: 2056` e `In. Interface List: WAN`.
3. Em **Action**, selecione `drop`.
4. Clique em **OK**.

{: .note }
> **ID do RoMON:** O campo **ID** fica em branco por padrão (serve apenas para sobrescrita manual), mas **Current ID** já exibe o **MAC** ativo usado na rede. Não é necessário alterar; use **`+`** apenas se quiser fixar um **ID manual**.

---

## ❓ Por que usar o RoMON?

*   **Descoberta:** Encontra equipamentos sem IP na rede.

*   **Salto:** Acessa um rádio no topo de uma torre passando por vários outros roteadores no caminho.

*   **Agilidade:** Não precisa criar rotas ou túneis apenas para acessar a gerência de um dispositivo.


{: .highlight }
> **❓ Por que usar o RoMON?**
> - **Descoberta:** Encontra equipamentos sem IP configurado na rede.
> - **Salto:** Acessa um rádio no topo de uma torre passando por vários outros roteadores no caminho.
> - **Agilidade:** Dispensa criar rotas ou túneis apenas para acessar a gerência de um dispositivo.

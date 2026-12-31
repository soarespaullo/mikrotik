---
layout: default
title: "👥 User Manager (RADIUS)"
parent: "🔒 Segurança & Acesso"
nav_order: 13
last_modified_date: 2026-12-31 14:07
---

# 👥 Guia: User Manager no RouterOS (Winbox)
{: .no_toc }

O **User Manager** é o módulo de autenticação/gerenciamento centralizado do **MikroTik** (atuando como servidor **RADIUS** local), útil para controlar acessos de **Hotspot** (incluindo vouchers), **PPPoE**, clientes de rede e usuários administrativos sem depender exclusivamente do terminal.

---

## ⚙️ 1. Ativação do Pacote

1. Vá em **System ➔ Packages** e verifique se `user-manager` está habilitado (sem marcação de *disabled* ou *scheduled for enable*).
2. Se estiver agendado para ativar, faça um **System ➔ Reboot**.

{: .note }
> Se o menu **User Manager** não aparecer mesmo após o reboot, feche e abra o **Winbox** novamente para recarregar a interface do roteador.

{: .tip }
> Após o reboot, o item **User Manager** aparece no menu lateral esquerdo do **Winbox**.

---

## 🛠️ 2. Configuração Inicial no User Manager

1. Abra **User Manager ➔ aba Settings** e marque **Enabled**.
2. Defina a porta RADIUS (ou mantenha o padrão `1812`/`1813` para autenticação local) e clique em **Apply / OK**.
3. Vá na aba **Routers**, clique em **`+`** e cadastre o roteador que consultará os usuários (ex.: `127.0.0.1` se for no próprio equipamento), definindo um **Shared Secret**.

{: .important }
> Use o mesmo **Shared Secret** tanto na aba **Routers** do User Manager quanto no cadastro do cliente **RADIUS**.

{: .tip }
> O serviço fica ativo em **Settings** e a entrada aparece na aba **Routers** com **IP** e **segredo** salvos.

---

## 👤 3. Perfis, Limitações e Usuários

Nas abas do **User Manager** no Winbox, configure na ordem:

1. **Limitations:** defina banda, tempo ou cota de dados.
2. **Profiles:** crie o plano (validade, preço opcional e vínculo com a limitação).
3. **Users:** cadastre login/senha (ou código de voucher) e associe ao **Profile** criado.

### Verificação
- Os usuários aparecem listados na aba **Users** com o perfil correspondente.

---

## 🔗 4. Integração com Hotspot / PPPoE (RADIUS)

1. Vá em **RADIUS ➔ `+`**, marque o serviço desejado (ex.: `hotspot` ou `ppp`), informe o IP do servidor User Manager (ex.: `127.0.0.1`) e o mesmo **Shared Secret**.
2. Ative o uso de RADIUS no serviço:
   - **Hotspot:** **IP ➔ Hotspot ➔ Server Profiles** (aba **RADIUS**), marque **Use RADIUS**.
   - **PPPoE:** **PPP ➔ Secrets ➔ PPP Authentication & Accounting**, marque **Use RADIUS**.

---

## 💡 5. Tipos de Autenticação e Casos de Uso

- **Vouchers (Hotspot):** acessos temporários ou pré-pagos com limite de tempo, banda ou cota.
- **Credenciais tradicionais:** login e senha para **Hotspot**, **PPPoE** ou túneis.
- **MAC / 802.1X:** controle de dispositivos e portas/SSIDs compatíveis via RADIUS.
- **Administração:** centralização de logins de gerência entre equipamentos.

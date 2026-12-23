---
layout: default
title: 📡 Hotspot
parent: 📡 Redes & Links
nav_order: 5
last_modified_date: 2026-06-11 23:35
---

# 📡 Guia: Configuração de Hotspot
{: .no_toc }

O **Hotspot** permite controlar o acesso à internet através de uma página de login. Ele gerencia autenticação, controle de banda e tempo de conexão em um só lugar.

---

## 🏗️ 1. Preparação

Antes de começar, você precisa de uma interface (`física ou Bridge`) dedicada para o **Hotspot**. Não utilize a mesma `bridge da sua rede administrativa`.

{: .warning }
> O roteador conectado ao **Hotspot** deve estar em **modo Bridge / Access Point** (`com o DHCP desativado`) para evitar duplo **NAT**, e com o **Wi-Fi** `sem senha (aberta)` para que o cliente conecte direto na tela de login do **MikroTik**. Manter senha **WPA2/WPA3** exige dupla autenticação (`senha do Wi-Fi + login do Hotspot`).

### Criando o IP da interface do Hotspot
1. No Winbox, acesse **IP ➔ Addresses** e clique em **+**.
2. **Address:** Informe o IP de gateway e máscara da rede do Hotspot (ex.: `10.10.10.1/24`).
3. **Interface:** Selecione a interface dedicada (ex.: `ether2-rede-hotspot`).
4. Clique em **Apply** e **OK**.

{: .note }
> Confirme que a entrada aparece ativa (sem `I` de inválida) em **IP ➔ Addresses** antes de abrir o **Hotspot Setup**.

{: .important }
> **Certifique-se** de que a interface escolhida (ex: `ether2-rede-hotspot`) já tenha um endereço IP definido em **IP** ➔ **Addresses** — o assistente do Hotspot usa esse endereço como base para o `Local Address of Network`.

---

## 🪜 2. Configuração via Hotspot Setup

O MikroTik possui um assistente que cria todas as regras de firewall e NAT automaticamente.

1. Vá em **IP** ➔ **Hotspot**.
2. Na aba **Servers**, clique no botão **Hotspot Setup**.
3. **Hotspot Interface:** Selecione a interface (ex: `ether2-rede-hotspot`). Clique em **Next**.
4. **Local Address of Network:** Deixe o IP que já aparece. Marque **Masquerade Network**. Clique em **Next**.
5. **Address Pool of Hotspot Network:** Range de IPs que os clientes vão receber. Clique em **Next**.
6. **Select Certificate:** Selecione `none` (a menos que tenha um certificado SSL). Clique em **Next**.
7. **IP Address of SMTP Server:** Deixe `0.0.0.0`. Clique em **Next**.
8. **DNS Servers:** Use `8.8.8.8` e `1.1.1.1`. Clique em **Next**.
9. **DNS Name:** Endereço que o usuário verá no navegador (ex: `login.wifi`). Clique em **Next**.
10. **Create Local Hotspot User:** Crie o primeiro usuário (ex: `admin`/`admin`). Clique em **Next**.

---

## 👤 3. Perfis de Usuários (User Profiles)

É aqui que você define a velocidade da internet para os clientes.

1. Vá na aba **User Profiles** e clique no **+**.
2. **Name:** `perfil-10mb`.
3. **Shared Users:** Quantos dispositivos podem usar o mesmo login simultaneamente (ex: `1`).
4. **Rate Limit (rx/tx):** Defina a velocidade (ex: `10M/10M`).

{: .tip }
> **O segredo do Rate Limit:** O primeiro valor é o `Upload` e o segundo é o `Download`. Use sempre o sufixo **M** para Megas.

---

## 📝 4. Criando Clientes (Users)

Para liberar o acesso de alguém manualmente:

1. Vá na aba **Users** e clique no **+**.
2. **Server:** Selecione `all` ou o seu servidor de hotspot.
3. **Name:** Nome de usuário (login).
4. **Password:** Senha do cliente.
5. **Profile:** Selecione o perfil de velocidade (ex: `perfil-10mb`).

---

## ⏱️ 4.1. Tempo de Conexão, Limites e Monitoramento

Para saber quanto tempo o cliente já está online, quanto falta para cair e onde fica o teto que encerra a sessão:

1. **Ver sessão em andamento:** No Winbox, acesse **IP ➔ Hotspot** e abra a aba **Active**.
   - **Uptime:** tempo que o cliente já está conectado.
   - **Session Time Left:** tempo restante até a desconexão (quando houver limite aplicado).
   - **Idle Time:** tempo sem atividade relevante.
2. **Definir limite no perfil:** Em **IP ➔ Hotspot ➔ User Profiles**, abra o perfil (ex.: `perfil-10mb`) e ajuste **Session Timeout** (tempo máximo da sessão) e **Keepalive Timeout** (tolerância sem resposta).
3. **Definir limite por cliente:** Em **IP ➔ Hotspot ➔ Users**, abra o usuário e confira **Limit Uptime** se quiser um teto individual diferente do perfil.
4. **Confirmar quedas no histórico:** Acesse **Log** e filtre eventos do **Hotspot** para verificar encerramentos por timeout ou logout.

{: .note }
> Se você autenticar o Hotspot via **RADIUS / User Manager**, o tempo máximo de sessão também pode vir do servidor externo, sobrescrevendo o valor local do perfil.

---

## 🛠️ 5. Ajustes Importantes de Segurança

### Desativar Cookies
Por padrão, o MikroTik "lembra" do usuário via cookies. Em redes públicas, isso pode causar problemas.
1. Vá em **Server Profiles**.
2. Dê um clique duplo no perfil criado (ex: `hsprof1`).
3. Na aba **Login**, desmarque a opção **HTTP Cookie**. Assim, o usuário sempre precisará logar.

### Walled Garden
Para liberar sites (como o site institucional) antes do usuário logar:
1. Vá na aba **Walled Garden**.
2. Clique em **+**, coloque o domínio em **Dst. Host** (ex: `*mikrotik.com*`) e **Action:** `allow`.

---

## 🗑️ 6. Removendo ou Desativando o Hotspot

Se precisar desfazer o **Hotspot** sem perder o restante da **RouterBoard**, remova os componentes na ordem abaixo para evitar sobras de **NAT**, **DHCP** ou bloqueios na interface.

1. **Remover o servidor e o perfil:**
*  No Winbox, acesse **IP ➔ Hotspot**, remova a entrada em **Servers** (botão `Remove`) e, em seguida, apague o perfil correspondente em **Server Profiles**.
  
2. **Limpar o DHCP e o Pool criados pelo assistente:**
*  Vá em **IP ➔ DHCP Server** e remova o servidor criado para a interface do Hotspot; depois vá em **IP ➔ Pool** e apague o pool exclusivo do Hotspot (caso não seja usado por outra rede).

3. **Revisar Firewall e NAT:**
*  Acesse **IP ➔ Firewall**, confira as abas **NAT** e **Filter Rules** e remova regras criadas especificamente para o Hotspot (especialmente `masquerade` duplicado ou regras marcadas com comentário/origem do Hotspot).

4. **Decidir sobre o IP da interface:**
*  Se não for reutilizar a interface (ex.: `ether2-rede-hotspot`) com outra faixa, remova o endereço em **IP ➔ Addresses**.

{: .note }
> Confirme que **IP ➔ Hotspot ➔ Servers** está vazio, que a interface não tem mais DHCP órfão em **IP ➔ DHCP Server** e que um dispositivo conectado à porta navega normalmente sem redirecionar para o portal captivo.

{: .warning }
> **Cuidado ao limpar Firewall e NAT:** Não apague regras genéricas do seu failover, VPN ou administração (como `fasttrack-connection` ou `established,related`). Se quiser apenas pausar sem apagar tudo, desative (`Disable`) o servidor em **IP ➔ Hotspot ➔ Servers**.

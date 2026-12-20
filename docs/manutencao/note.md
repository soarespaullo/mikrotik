---
title: "🗒️ Notas e Banner de Login (System Note)"
layout: default
parent: "🛠️ Manutenção"
nav_order: 12
last_modified_date: 2026-12-20 11:15
---

# 🗒️ Notas e Banner de Login (System Note)
{: .no_toc }

O **System > Note** permite salvar um texto informativo diretamente na RouterBOARD — ideal para avisos de manutenção, dados de identificação/contato da rede ou um banner de segurança exibido sempre que alguém faz login no equipamento.
{: .fs-6 .fw-300 }

## 📑 Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 👀 Como configurar no Winbox

1. Acesse **System ➔ Note**.
2. Na janela que abrir, marque as opções desejadas:
   - **Show At Login:** exibe a nota automaticamente como um banner ao fazer login (no Winbox e no Terminal/SSH).
   - **Show At CLI Login:** exibe a nota apenas em acessos via linha de comando (SSH, Telnet ou Terminal).
3. No campo **Note**, digite o texto desejado.
4. Clique em **OK** para salvar.

![Janela System Note no Winbox]({{ '/assets/images/winbox-system-note.png' | relative_url }})
*Configuração da mensagem e das opções de exibição em System ➔ Note no Winbox.*

---

## 📝 Exemplos práticos para copiar

### Banner de segurança / aviso legal
```text
====================================================
  ACESSO RESTRITO - EQUIPAMENTO MONITORADO
  Todas as alteracoes sao registradas em log.
  Suporte / NOC: (00) 00000-0000 | noc@empresa.com
====================================================
```

---
title: "🗒️ Notas e Banner de Login (System Note)"
layout: default
parent: "🛠️ Manutenção"
nav_order: 12
last_modified_date: 2026-12-20 11:15
---

# 🗒️ Notas e Banner de Login (System Note)
{: .no_toc }

O **System ➔ Note** permite salvar um `texto informativo` diretamente na **RouterBOARD** — ideal para avisos de manutenção, dados de identificação/contato da rede ou um banner de segurança exibido sempre que alguém faz login no equipamento.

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

## 💻 Configuração via Terminal (CLI)

Se preferir aplicar rapidamente via **New Terminal**:

```bash
/system/note/set show-at-login=yes show-at-cli-login=yes note="ACESSO RESTRITO - Suporte: noc@empresa.com"
```

## 🔍 Para consultar a nota atual:

```bash
/system/note/print
```

## 🧹 Para limpar a nota e desativar a exibição:

```bash
/system/note/set show-at-login=no show-at-cli-login=no note=""
```

## 📝 Modelos prontos para copiar

Baixe o arquivo com todos os modelos de banner, manutenção e failover ou visualize direto no GitHub para copiar apenas o que precisar:

[**📥 Baixar Modelos (.txt)**](https://raw.githubusercontent.com/soarespaullo/mikrotik/main/scripts/system-note-modelos.txt){: .btn .btn-blue target="_blank" }
[**👁️ Visualizar Modelos no GitHub**](https://github.com/soarespaullo/mikrotik/blob/main/scripts/system-note-modelos.txt){: .btn .btn-outline target="_blank" }


### Banner de segurança / aviso legal

```text
====================================================
  ACESSO RESTRITO - EQUIPAMENTO MONITORADO
  Todas as alteracoes sao registradas em log.
  Suporte / NOC: (00) 00000-0000 | noc@empresa.com
====================================================
```

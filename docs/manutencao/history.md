---
title: "📜 Histórico de Alterações (System History)"
layout: default
parent: "🛠️ Manutenção"
nav_order: 11
last_modified_date: 2026-12-20 11:15
---

# 📜 Guia: Histórico de Alterações (System History)
{: .no_toc }

O **System ➔ History** registra as alterações de configuração feitas no `RouterOS (CLI, Winbox, WebFig ou API)`, mantendo no máximo as **últimas 100 entradas**. Como o histórico fica em **memória** e é apagado no **reboot**, vale saber consultá-lo, usar `Undo/Redo` com segurança e automatizar o salvamento em um **pendrive** ou **cartão SD** direto pelo **Winbox**.

---

## 👀 Como visualizar no Winbox

Acesse **System ➔ History**. Principais colunas:
- **Flags (`U` / `R` / `F`):** `U` indica que pode ser desfeita (`Undo`), `R` que foi desfeita e pode ser refeita (`Redo`) e `F` indica alteração feita em **Safe Mode** (sujeita a reversão se a sessão cair sem liberar).
- **Time:** Data e hora da mudança.
- **Action:** Descrição da alteração (ex.: `filter rule added`, `changed scheduled script settings`).
- **By:** Usuário responsável.
- **Policy:** Permissões envolvidas.
- **Trace:** Sessão/origem da mudança (ex.: `tcp-msg(winbox)...` ou `ssh-cmd:...`).
- **Undo Cmds / Redo Cmds:** Comandos exatos que o RouterOS executa ao desfazer ou refazer aquela entrada.

---

## ↩️ Como usar Undo e Redo

![Botões Undo, Redo e Safe Mode no Winbox v4]({{ '/assets/images/winbox-undo-redo-safemode.png' | relative_url }})
*Barra superior do **Winbox** destacando as setas de `Undo/Redo` e a chave do **Safe Mode**.*

Na janela **System ➔ History**, a barra superior exibe apenas `Find` e `Filter`. Os controles de reversão ficam na **barra superior principal do Winbox**, logo ao lado da chave seletora **Safe Mode**:

- **Seta para a esquerda (Undo):** desfaz a última alteração reversível (flag `U`).
- **Seta para a direita (Redo):** reaplica a última alteração desfeita (flag `R`).
- **Chave seletora Safe Mode:** ao ativar, todas as alterações feitas durante a sessão recebem a flag `F` e são desfeitas automaticamente caso a conexão com a RB caia antes de você desativar a chave.
- **Via Terminal (opcional):** você também pode usar `/undo` e `/redo` diretamente no **New Terminal**.

{: .warning }
> O **Undo** reverte a **última alteração global** reversível (não apenas a do seu usuário), e o histórico mantém no máximo as **últimas 100 alterações**. Sempre confira a coluna **Undo Cmds** em **System ➔ History** antes de clicar na seta para a esquerda.

---

## 💾 Como salvar o History em Cartão SD ou Pendrive (Winbox)

Para não perder o **histórico** quando a **RB reiniciar** — e evitar desgaste da **memória flash** interna — exporte periodicamente para um armazenamento externo (ex.: `usb1`, `disk1` ou `sd1`).

### 1. 🔍 Identifique o nome do disco
1. No Winbox, acesse **System ➔ Disks** (ou **Files**).
2. Confirme o nome exato do pendrive ou cartão SD (no exemplo abaixo, `usb1`).

### 2. 📝 Crie o script de salvamento
1. Acesse **System ➔ Scripts** e clique em **+**.
2. Preencha os campos:
   - **Name:** `salvar-history`
   - **Policy:** `read`, `write`, `policy`, `test`.
   - **Source:** cole o código abaixo (ajuste `usb1` para o seu disco):
     ```bash
     :local data [/system/clock/get date]
     /system/history/print detail file=("usb1/history-" . $data)
     ```
3. Clique em **Apply** e depois em **Run Script** para testar.
4. Confira em **Files** se o arquivo foi criado dentro de `usb1/`.

{: .note }
> Para sobrescrever sempre o mesmo arquivo e economizar espaço no disco externo, use apenas:  
> `/system/history/print detail file=usb1/history-atual`

### 3. ⏰ Agende a execução automática
1. Acesse **System ➔ Scheduler** e clique em **+**.
2. Preencha os campos:
   - **Name:** `agendar-history`
   - **Start Time:** `startup` (ou horário desejado).
   - **Interval:** `01:00:00`.
   - **On Event:** `salvar-history`
3. Clique em **OK**.

---

## 📂 Como conferir e usar o arquivo salvo

1. Em **Files**, abra a pasta do disco externo (ex.: `usb1/`).
2. Faça o **Download** do arquivo `.txt` gerado e abra em um editor de texto para auditar alterações antes de um reboot.
3. Para backups completos e restauração (`.backup` ou `.rsc` com `show-sensitive` / `run-after-reset`), mantenha a rotina de backup separada — o `History` não substitui exportação de configuração, usuários, senhas ou certificados.

{: .note }
> **`Start Time: startup`:** Após reiniciar, o histórico em memória já foi limpo; o `Interval` é o que preserva o registro feito antes da queda. Limpe arquivos antigos com data periodicamente ou use `history-atual` para evitar lotar o disco.

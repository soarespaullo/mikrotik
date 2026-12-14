---
layout: default
title: "🚑 Netinstall (Recuperação de Sistema)"
parent: "🛠️ Manutenção"
has_children: true
nav_order: 10
last_modified_date: 2026-12-14 14:34
---

# 🚑 Netinstall (Recuperação de Sistema)

O **Netinstall** é a ferramenta oficial da **MikroTik** para reinstalar o **RouterOS** do zero via rede (**PXE/Etherboot**). Ele resolve cenários em que o roteador não inicia, está com o sistema corrompido, preso em loop de boot ou com senha de acesso perdida.

{: .inportant }
> O Netinstall formata a memória interna do roteador e apaga configurações, scripts, certificados e arquivos locais. Se você não tem acesso ao equipamento, a instalação será limpa — tenha um backup externo (`.backup` ou `.rsc`) salvo fora do roteador caso queira reaplicar depois.

## Quando usar e o que ter pronto

* **Cenários comuns:** Firmware/RouterOS corrompido, falha após atualização, boot travado ou perda de senha administrativa.
* **Arquivos necessários:** Utilitário Netinstall (mesma versão ou superior ao RouterOS alvo) e o pacote `routeros-X.XX.X-<arquitetura>.npk` baixados em [mikrotik.com/download](https://mikrotik.com/download).
* **Conexão física:** Cabo Ethernet direto entre o computador e a porta **Ether1** (ou porta de boot/internet do modelo), com o equipamento colocado em modo **Etherboot** via botão **RESET**.

## Escolha o sistema operacional

Selecione o ambiente do computador que fará o envio dos pacotes via rede:

* [🪟 **Netinstall no Windows**]({% link docs/manutencao/netinstall/windows.md %}) — Interface gráfica com configuração de IP fixo e ajuste temporário de firewall/antivírus.
* [🐧 **Netinstall no Linux CLI**]({% link docs/manutencao/netinstall/linux.md %}) — Execução no terminal com `netinstall-cli` e `sudo`, ideal para fluxo direto via linha de comando.

---
layout: default
title: "🐧 Netinstall no Linux (CLI)"
parent: "🚑 Netinstall (Recuperação de Sistema)"
grand_parent: "🛠️ Manutenção"
nav_order: 2
last_modified_date: 2026-12-14 14:34
---

# 🐧 Guia: Netinstall no Linux (netinstall-cli)

O **netinstall-cli** é a versão de linha de comando do **Netinstall** para Linux, com funções equivalentes ao utilitário gráfico do Windows. Ele exige privilégios de `root` (`sudo`) para manipular interfaces e responder a requisições **BOOTP/Etherboot**.

{: .important }
> O uso de `-e` aplica configuração vazia após formatar o dispositivo, apagando configurações, scripts, certificados e arquivos locais. Se você não tem acesso ao roteador, a instalação limpa é o caminho indicado — tenha um [**backup externo**](https://soarespaullo.github.io/mikrotik/docs/manutencao/backup/){: target="_blank" } (`.backup` ou `.rsc`) salvo fora do equipamento caso queira reaplicar depois.

## 📋 Pré-requisitos

*  **Sistema Linux** com permissão `sudo` ou `root`.
*  **Cabo de rede Ethernet** conectado diretamente entre a interface de rede do Linux e a **porta Ether1** (ou porta de boot/internet do modelo).
*  **Pacotes do RouterOS (`.npk`)** correspondentes à arquitetura exata do equipamento (`arm`, `arm64`, `mmips`, `mipsbe`, `x86_64`, etc.), baixados em [**mikrotik.com/download**](https://mikrotik.com/download){: target="_blank" }.
*  **Pacote do Netinstall para Linux** (`netinstall-[VERSION].tar.gz`) da mesma versão ou superior ao **RouterOS** que será instalado.

## 💻 1. Baixar e Extrair o Netinstall

Baixe o pacote do Netinstall para Linux e o arquivo `.npk` do **RouterOS** correspondente à arquitetura do roteador:

```bash
wget https://download.mikrotik.com/routeros/[VERSION]/netinstall-[VERSION].tar.gz
tar -xzf netinstall-[VERSION].tar.gz
```

{: .tip }
> O comando `ls` dentro da pasta extraída exibe o binário `netinstall-cli`.
> Não esqueça de dar permissão de execução: `chmod +x` netinstall-cli.

## 🌐 2. Configurar IP Fixo na Interface de Rede

Atribua um IP estático na interface conectada ao MikroTik (substitua `eth0` pelo nome real da sua interface, como `enp3s0`) e garanta que ela esteja ativa:

```bash
sudo ip addr add 192.168.88.2/24 dev eth0
sudo ip link set eth0 up
```

{: .tip }
> Evite conflitos de rota desconectando VPNs ativas ou desativando interfaces que disputem a mesma faixa).

*Verificação:* `ip addr show dev eth0` exibe `192.168.88.2/24` e o estado `UP`.

## 🚀 3. Iniciar o `netinstall-cli`

Execute o `netinstall-cli` informando a interface (`-i`), saída detalhada (`-v`) e os pacotes `.npk`. **O pacote `routeros` deve ser sempre o primeiro da lista:**

```bash
sudo ./netinstall-cli -i eth0 -v -e routeros-[VERSION]-[architecture].npk
```

* **`-e`:** Inicia o dispositivo com configuração vazia (`Will apply empty config`). Para manter a configuração existente (quando houver acesso), omita a flag `-e`.
* **Pacotes extras:** Caso inclua pacotes adicionais (como `container` ou drivers específicos), passe-os após o `routeros-*.npk`, respeitando a mesma versão e arquitetura.

*Verificação:* O terminal exibe `Waiting for Link-UP on eth0`, `Using client IP 192.168.88.3` e `Waiting for RouterBOARD...`.

## 🔌 4. Colocar o MikroTik em Modo Etherboot

Com o cabo já conectado na **Ether1** e na interface do Linux:

1. Desconecte o cabo de energia do MikroTik.
2. Pressione e **segure** o botão **RESET** (use um clipe de papel se for embutido).
3. Conecte a energia mantendo o botão **RESET** pressionado.
4. Continue segurando enquanto o LED **ACT / USR** acende e pisca. **Solte o botão assim que o LED apagar** (cerca de 15 a 25 segundos após ligar; se o modelo não tiver LED ACT/USR visível, conte ~20 segundos e solte).

*Verificação:* O terminal mostra `Received a BOOTP request from <MAC> (<arquitetura>)` e inicia o envio dos pacotes.

## ✅ 5. Acompanhar a Instalação e Finalizar

O `netinstall-cli` formata o equipamento, envia os pacotes, reinicia o roteador e encerra automaticamente:

```bash
Version: 7.25.2(2026-11-20 11:41:11)
Will apply empty config
Waiting for Link-UP on eth0
Using client IP 192.168.88.3
Waiting for RouterBOARD...
Received a BOOTP request from 02:00:00:00:00:01 (x86_64)
Assigned 192.168.88.3 to 02:00:00:00:00:01
Booting device 02:00:00:00:00:01 into setup mode
Formatting device 02:00:00:00:00:01
Sending packages to device 02:00:00:00:00:01
Packages sent to device 02:00:00:00:00:01
Rebooting device 02:00:00:00:00:01
Successfully finished installing device 02:00:00:00:00:01
```

Confira a arquitetura exibida na linha `Received a BOOTP request...` — ela confirma qual arquitetura o hardware exige. Após o reboot, acesse via Winbox (aba **Neighbors**) ou SSH/MAC-Telnet e, se quiser, remova o IP temporário da interface no Linux:

```bash
sudo ip addr del 192.168.88.2/24 dev eth0
```

{: .tip }
> O roteador conclui o boot e aparece disponível na rede com a versão instalada do **RouterOS**.

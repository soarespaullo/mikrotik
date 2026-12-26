<div align="left">
  <a href="https://soarespaullo.github.io/mikrotik" target="_blank"><img src="https://img.shields.io/badge/Docs-Live-green?style=for-the-badge&logo=githubpages&logoColor=white" alt="Docs Live"></a>
  <a href="https://mikrotik.com/" target="_blank"><img src="https://img.shields.io/badge/RouterOS-v7.x-293239?style=for-the-badge&logo=mikrotik&logoColor=white" alt="RouterOS"></a>
  <a href="https://github.com/soarespaullo/mikrotik/blob/main/LICENSE" target="_blank"><img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge" alt="Licença MIT"></a>
  <a href="https://liberapay.com/soarespaullo/" target="_blank"><img src="https://img.shields.io/badge/Liberapay-Apoiar-F6C915?style=for-the-badge&logo=liberapay&logoColor=black" alt="Liberapay"></a>
</div>

# 🛰️ Wiki Técnica MikroTik

Este repositório centraliza a documentação, rotinas de automação e scripts para dispositivos MikroTik (**RouterOS v7**). Todo o conteúdo deste repositório é compilado automaticamente em uma Wiki interativa utilizando **Jekyll** e o tema **Just the Docs**.

🌐 **Acesse a Wiki Oficial:** [https://soarespaullo.github.io/mikrotik](https://soarespaullo.github.io/mikrotik)

---

## 📂 Estrutura do Projeto

O repositório está estruturado como um projeto Jekyll pronto para deploy no GitHub Pages:

* `docs/` — Contém todas as páginas de documentação técnica organizadas por categorias (Conectividade, Segurança, Manutenção).
* `assets/` — Imagens, logotipos e arquivos estáticos da Wiki.
* `_config.yml` — Arquivo principal de configuração do layout, identidade e comportamento do tema.
* `.github/workflows/` — Automação de CI/CD (GitHub Actions) que compila e publica o site automaticamente a cada `git push`.

---

## 🛠️ Conteúdos em Destaque (Na Wiki)

Acesse os guias formatados com sumários táteis, blocos de notas e destaque de código diretamente na Wiki:

* 🔒 **Segurança & Acesso:** Configurações de Firewall Básico, proteção de gerenciamento com Port Knocking, VPN WireGuard e controle de Neighbor Discovery.
* 🛠️ **Manutenção do Sistema:** Scripts de Backup (`.rsc` e `.backup`), análise de logs, monitoramento com Netwatch/Watchdog e sincronização de hora (NTP).
* 🤖 **Automação & Alertas:** Integração com a API do Telegram para notificações de queda/restabelecimento de links PPPoE em tempo real.

---

## 💻 Como Rodar este Projeto Localmente

Se você quiser clonar este repositório para testar modificações no layout ou adicionar documentações no seu ambiente local (Arch Linux ou similar), siga o procedimento:

1. **Requisitos Prévios:** Certifique-se de ter o Ruby e o Bundler instalados no sistema.
2. **Instalar Dependências:**

```bash
bundle install
```

<div align="center">

# 🛒 Telegram Promo Bot

**Lê os grupos de promoção do Telegram por você e só avisa quando aparece o que você quer, abaixo do preço que você definiu.**

[![CI/CD](https://github.com/gabiliz/telegram-promo-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/gabiliz/telegram-promo-bot/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)
![Telethon](https://img.shields.io/badge/Telethon-MTProto-26A5E4?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-async-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/testes-40%20passando-brightgreen?logo=pytest&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/deploy-Oracle%20Cloud%20Free%20Tier-F80000?logo=oracle&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

🇧🇷 **Português** · 🇺🇸 [English](README.en.md)

<img src="docs/images/notification.png" alt="Exemplo: cadastrando uma keyword e recebendo a notificação de uma promoção" width="520">

</div>

---

## 💡 Por que esse projeto existe

Grupos de promoção no Telegram são ótimos, mas despejam **centenas de mensagens por dia**.
Silenciar o grupo faz você perder a oferta; deixar ativo vira ruído o dia inteiro.

Este bot fica de olho nos grupos por você, filtra cada mensagem pelas **palavras-chave**
e pelo **preço máximo** que você escolheu e manda só o que interessa direto no seu chat,
já com o **preço detectado** e o **cupom** destacados.

## ✨ Funcionalidades

- 🔎 **Filtro por keyword** com preço máximo individual (`/add monitor gamer 1000`)
- 💰 **Extração de preço em formato brasileiro** (`R$ 1.299,99`, `R$800`), escolhendo o menor valor como preço promocional
- 🎟️ **Detecção de cupons** (`` `CODIGO` ``, `cupom:`, `código:`)
- 🔁 **Sem duplicatas**: cada mensagem é notificada uma única vez
- 📡 **Grupos gerenciados em tempo real** por comando (`/addgroup`, `/removegroup`), sem reiniciar o bot
- 🌙 **Horário silencioso** (inclusive atravessando a meia-noite) sem perder as promoções do período
- 📊 **Histórico e estatísticas**: últimas promoções, top keywords e top grupos
- 🔒 **Uso pessoal**: só responde ao dono do bot (`OWNER_CHAT_ID`)

## 🧠 Destaques técnicos

| | |
|---|---|
| **Duas APIs do Telegram** | Bots só recebem mensagens de grupos em que foram adicionados, e você não controla os grupos de promoção. Por isso o bot usa **MTProto (Telethon)** para *ler* os grupos com a sua conta e a **Bot API** para *notificar* e *receber comandos*. |
| **100% assíncrono** | Listener MTProto, long polling da Bot API (`httpx`) e banco (`aiosqlite`) rodando no mesmo event loop `asyncio`. |
| **Pipeline desacoplado** | `Processor` → `FilterEngine` → `Notifier`, com responsabilidades isoladas e testáveis. |
| **Configuração tipada** | `pydantic-settings` valida as variáveis de ambiente na inicialização. |
| **Testes automatizados** | 40 testes com `pytest` + `pytest-asyncio` cobrindo extração de preço, filtros e repositório. |
| **CI/CD** | GitHub Actions roda os testes a cada push/PR e, se passarem, faz deploy via SSH na VM. |
| **Custo zero** | Roda 24/7 na **Oracle Cloud Always Free** como serviço `systemd` com restart automático. |

## 🏗️ Arquitetura

```mermaid
flowchart LR
    G[📢 Grupos de promoção] -->|MTProto| L[Telethon listener]
    L --> P[Processor<br/>preço + cupom]
    P --> F[FilterEngine<br/>keywords + preço + dedup]
    F --> N[Notifier]
    N -->|Bot API| U[📱 Você]
    U -->|/add /price /quiet ...| C[Commands<br/>long polling]
    C <--> DB[(SQLite)]
    F <--> DB
```

<details>
<summary><b>Estrutura de pastas</b></summary>

```
telegram-promo-bot/
├── src/
│   ├── client.py          # listener MTProto
│   ├── bot.py             # long polling Bot API
│   ├── processor.py       # normalização + extração de preço e cupom
│   ├── filter_engine.py   # keywords + preço + dedup
│   ├── repository.py      # SQLite async
│   ├── notifier.py        # envio formatado
│   ├── commands.py        # handlers dos comandos
│   └── models.py          # dataclasses tipadas
├── tests/
├── main.py
├── config.py
└── .env.example
```

</details>

---

## 🚀 Quick start

**Pré-requisitos:** Python 3.11+, uma conta no Telegram e um bot criado no [@BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/gabiliz/telegram-promo-bot.git
cd telegram-promo-bot
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # preencha com suas credenciais (veja abaixo)
python main.py
```

Na primeira execução o Telethon pede seu número de telefone e o código de verificação do
Telegram. Depois disso ele cria um arquivo `<SESSION_NAME>.session`, reutilizado nas próximas
execuções (**não commite esse arquivo**).

```
Banco de dados inicializado em promo_bot.db
Telethon conectado.
Monitorando grupo: promosdobrasil
Bot iniciado. Aguardando promoções...
```

> ⚠️ Sua conta do Telegram precisa já ser membro dos grupos monitorados.

<details>
<summary><b>⚙️ Variáveis de ambiente</b></summary>

| Nome | Obrigatório | Default | Como obter / descrição |
|---|:---:|---|---|
| `TELEGRAM_API_ID` | ✅ | — | [my.telegram.org](https://my.telegram.org) → API development tools |
| `TELEGRAM_API_HASH` | ✅ | — | Mesma página acima (32 caracteres hex) |
| `BOT_TOKEN` | ✅ | — | [@BotFather](https://t.me/BotFather) → `/newbot` |
| `OWNER_CHAT_ID` | ✅ | — | Seu chat_id pessoal: envie qualquer mensagem para [@userinfobot](https://t.me/userinfobot) |
| `MONITORED_GROUPS` | ❌ | `""` | IDs/usernames separados por vírgula. Migrados para a lista do bot só na primeira execução (quando a lista no banco está vazia); depois use `/addgroup` e `/removegroup` |
| `DEFAULT_MAX_PRICE` | ❌ | `0.0` | Preço máximo global (`0` desativa) |
| `DATABASE_PATH` | ❌ | `promo_bot.db` | Caminho do SQLite |
| `SESSION_NAME` | ❌ | `promo_bot_session` | Nome do arquivo `.session` do Telethon |

</details>

---

## 💬 Comandos

Envie os comandos diretamente para o **seu bot** (não nos grupos monitorados).
Só o `OWNER_CHAT_ID` é respondido; qualquer outro remetente é ignorado.

| Comando | O que faz | Exemplo |
|---|---|---|
| `/add <keyword> [preço]` | Adiciona keyword; o último token vira preço máximo se for numérico | `/add monitor gamer 2000` |
| `/remove <keyword>` | Remove uma keyword | `/remove monitor gamer` |
| `/list` | Lista keywords e seus filtros de preço | `/list` |
| `/price <keyword> <valor>` | Atualiza o preço máximo (`0` remove o filtro) | `/price monitor 1200` |
| `/addgroup <username\|id>` | Passa a monitorar um grupo (validado via Telethon) | `/addgroup -1001234567890` |
| `/removegroup <username\|id>` | Para de monitorar um grupo | `/removegroup cupomnarede` |
| `/listgroups` | Lista os grupos monitorados | `/listgroups` |
| `/quiet <HH:MM HH:MM \| off>` | Horário silencioso (fuso de Brasília); sem argumentos mostra a configuração | `/quiet 23:00 07:00` |
| `/history [n]` | Últimas `n` promoções notificadas (padrão 5, máx. 20) | `/history 10` |
| `/stats` | Totais processados/notificados, notificações de hoje, top keywords e top grupos | `/stats` |
| `/status` | Grupos monitorados, nº de keywords, preço padrão e uptime | `/status` |

<details>
<summary><b>🔍 Como funciona o filtro de preço</b></summary>

1. O processor tenta extrair um preço da mensagem (`R$ 1.299,99`, `R$800` etc.).
   Quando há vários preços, o **menor** vence (preço promocional).
2. Se a keyword tem `max_price`, a mensagem precisa ter preço extraído **e** `<= max_price`.
3. Se a keyword não tem `max_price` mas `DEFAULT_MAX_PRICE > 0`, o valor global é usado.
4. Caso contrário, a keyword passa sem filtro de preço.
5. Cada `(message_id, group_id)` é marcado como visto após o primeiro match, então não há duplicatas.
6. Durante o horário silencioso nada é enviado, e a mensagem **não** é marcada como vista.

Cupons entre crases (`` `CODIGO` ``) ou após palavras como `cupom:`/`código:` aparecem na
notificação como `🎟️ Cupom: CODIGO`.

</details>

---

## 🧪 Testes

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

---

## ☁️ Deploy

<details>
<summary><b>Rodando 24/7 de graça na Oracle Cloud (Always Free)</b></summary>

1. Crie uma conta em [oracle.com/cloud/free](https://www.oracle.com/cloud/free/).
2. Provisione uma instância **VM.Standard.A1.Flex** (ARM, Always Free): Ubuntu 22.04,
   1 OCPU, 6 GB RAM.
3. Abra a porta SSH (default) e gere/baixe o par de chaves.
4. Na VM:
   ```bash
   ssh ubuntu@<ip>
   sudo apt update && sudo apt install -y python3.11 python3.11-venv git
   git clone https://github.com/gabiliz/telegram-promo-bot.git
   cd telegram-promo-bot
   python3.11 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
5. Crie o `.env` com seus valores.
6. Faça a primeira execução **interativa** (`python main.py`) para gerar o `.session`.
7. Pare (`Ctrl+C`) e crie o serviço systemd `/etc/systemd/system/promo-bot.service`:
   ```ini
   [Unit]
   Description=Telegram Promo Bot
   After=network.target

   [Service]
   Type=simple
   User=ubuntu
   WorkingDirectory=/home/ubuntu/telegram-promo-bot
   ExecStart=/home/ubuntu/telegram-promo-bot/.venv/bin/python main.py
   Restart=always
   RestartSec=10

   [Install]
   WantedBy=multi-user.target
   ```
8. Ative:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now promo-bot
   sudo systemctl status promo-bot
   journalctl -u promo-bot -f
   ```

</details>

<details>
<summary><b>Deploy contínuo com GitHub Actions</b></summary>

O workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) roda os testes em todo
push e pull request. Em push na `main` (ignorando mudanças só de documentação), se os testes
passarem, ele conecta na VM via SSH, faz `git pull`, instala dependências, roda os testes de
novo no ambiente real e reinicia o serviço `promo-bot`.

Configure os **secrets** em `Settings → Secrets and variables → Actions`:

| Secret | Descrição |
|---|---|
| `SSH_HOST` | IP público da VM |
| `SSH_USER` | Usuário SSH (ex.: `ubuntu`) |
| `SSH_PRIVATE_KEY` | Chave privada correspondente à chave autorizada na VM |

Pré-requisitos na VM: repositório clonado em `~/telegram-promo-bot`, virtualenv em `.venv`,
`.env` e `.session` criados e serviço `promo-bot` ativo. O usuário SSH precisa de `sudo` sem
senha para `systemctl restart promo-bot`.

</details>

---

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).

<div align="center">
Feito por <a href="https://github.com/gabiliz">@gabiliz</a>
</div>

<p align="center">
  <img src="docs/assets/banner.png" alt="NOVA.AI: assistente pessoal desktop com IA híbrida (Gemini e Ollama local), agentes especialistas e produtividade em SQLite" width="100%" />
</p>

<p align="center">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10+-3767A8?style=flat-square&labelColor=1B2632&logo=python&logoColor=white">
  <img alt="pywebview" src="https://img.shields.io/badge/UI-pywebview-2F8A5B?style=flat-square&labelColor=1B2632">
  <img alt="IA Híbrida" src="https://img.shields.io/badge/IA-Gemini_%2B_Ollama-F38020?style=flat-square&labelColor=1B2632">
  <img alt="SQLite" src="https://img.shields.io/badge/DB-SQLite-5A4BD1?style=flat-square&labelColor=1B2632&logo=sqlite&logoColor=white">
  <img alt="Testes" src="https://img.shields.io/badge/tests-unittest-8A6A3F?style=flat-square&labelColor=1B2632">
</p>

**Assistente pessoal desktop com IA híbrida (nuvem + local)**: converse com streaming via **Gemini** ou **Ollama** rodando offline na sua máquina, consulte agentes especialistas por contexto e gerencie tarefas, hábitos, lembretes e sessões de foco em um banco **SQLite** local.

```mermaid
flowchart LR
    UI["Interface Web (HTML/CSS/JS)"] <-->|pywebview js_api| API["API Python (src/api.py)"]
    API --> Cloud["Gemini (Chat, Visão & Áudio)"]
    API --> Local["Ollama Local (127.0.0.1:11434)"]
    API --> Agents["Agentes Solares (solar_agents.py)"]
    API --> DB[("SQLite (nova.db)")]
    Rotinas["Rotinas Background (rotinas.py)"] --> DB
    Rotinas -->|Notificação nativa| OS["Sistema Operacional"]
```

<p align="center"><sub>Visão simplificada da arquitetura. Detalhes de cada módulo em <a href="#arquitetura-e-decisões">Arquitetura e Decisões</a>.</sub></p>

## Como rodar

Requer **Python 3.10+**.

**Windows (PowerShell):**

```powershell
git clone https://github.com/Domingsss/NOVA.AI && cd NOVA.AI
py -m venv nova_ia/.venv
nova_ia/.venv/Scripts/python.exe -m pip install -r nova_ia/requirements.txt
nova_ia/.venv/Scripts/python.exe nova_ia/src/main.py
```

**Linux / macOS:**

```sh
git clone https://github.com/Domingsss/NOVA.AI && cd NOVA.AI
python3 -m venv nova_ia/.venv && source nova_ia/.venv/bin/activate
pip install -r nova_ia/requirements.txt
python3 nova_ia/src/main.py
```

Para rodar os testes e validar a sintaxe da interface:

```sh
python -m unittest discover -s tests -v
node --check nova_ia/src/ui/integrations.js
```

## Como usar

### Modos de IA (Nuvem ou Local)

| Modo | Onde configurar | Como funciona |
|---|---|---|
| **Ollama local** | **Configurações → Chat no computador** | Conecta em `http://127.0.0.1:11434` sem chave de API, busca modelos instalados e faz streaming nativo |
| **Gemini (Nuvem)** | **Configurações → Respostas · Gemini em uso** | Suporta streaming, análise de imagens e transcrição de áudio |
| **APIs adicionais** | **Configurações → APIs adicionais** | Cadastro local de provedores para respostas, imagens ou vídeos em `nova_ia/data/integrations.json` |

### Sistema Solar (Agentes Especialistas)

Cada planeta atua como um subagente *read-only* com acesso restrito apenas ao seu domínio de dados ([`src/solar_agents.py`](nova_ia/src/solar_agents.py)):

| Agente | Domínio | Fonte de dados |
|---|---|---|
| **Terra** | Clima e planejamento diário | Previsão por cidade |
| **Titã** | Saúde e desempenho do PC | CPU, RAM, disco e uptime (`psutil` / `shutil`) |
| **Marte** | Organização e priorização | Tarefas e projetos do `nova.db` |
| **Lua** | Hábitos e consistência | Registros diários de hábitos |
| **Mercúrio** | Cotações e mercado | Dados financeiros |
| **Europa** | Foco e produtividade | Sessões Pomodoro e atalhos da NOVA |

## Arquitetura e Decisões

| Responsabilidade | Como funciona | Onde está |
|---|---|---|
| **Host desktop & UI** | `pywebview` serve `src/ui/index.html` via HTTP local (exigência do `getUserMedia` para microfone) com hash SHA-256 para invalidar cache visual sem perder preferências | [`nova_ia/src/main.py`](nova_ia/src/main.py) |
| **Ponte Python ↔ JS** | Classe `API` exposta via `js_api`, padronizando respostas em JSON (`{"ok": true, "data": ...}`) | [`nova_ia/src/api.py`](nova_ia/src/api.py) |
| **Chat local (Ollama)** | Cliente HTTP dedicado para `/api/tags` e `/api/chat` com validação explícita de fim de stream (`done: true`) | [`nova_ia/src/local_chat.py`](nova_ia/src/local_chat.py) |
| **Agentes isolados** | Subagentes recebem apenas um snapshot *read-only* do próprio domínio e são instruídos a declarar dados ausentes em vez de alucinar | [`nova_ia/src/solar_agents.py`](nova_ia/src/solar_agents.py) |
| **Persistência** | SQLite local com 8 tabelas (`sessoes`, `conversas`, `projetos`, `tarefas`, `lembretes`, `sessoes_foco`, `habitos`, `registros_habitos`) | [`nova_ia/src/database.py`](nova_ia/src/database.py) |
| **Rotinas em background** | `MonitorLembretes` e `TimerFoco` rodam em threads daemon disparando notificações nativas (`plyer`) | [`nova_ia/src/rotinas.py`](nova_ia/src/rotinas.py) |
| **Segredos e integrações** | Chaves salvas localmente em `nova_ia/data/integrations.json` (no `.gitignore`) e mascaradas ao retornar para a UI | [`nova_ia/src/integrations.py`](nova_ia/src/integrations.py) |
| **Testes** | Testes unitários isolados para contrato de integrações e streaming do Ollama sem depender de rede ou UI | [`tests/`](tests/) |

## Estrutura do repositório

```text
.
├── nova_ia/
│   ├── src/
│   │   ├── main.py           # Inicialização do pywebview, banco e rotinas
│   │   ├── api.py            # Ponte JS ↔ Python e endpoints internos
│   │   ├── database.py       # Schema e queries SQLite
│   │   ├── local_chat.py     # Integração nativa com Ollama
│   │   ├── solar_agents.py   # Subagentes especialistas do Sistema Solar
│   │   ├── rotinas.py        # Monitor de lembretes e timer Pomodoro
│   │   ├── integrations.py   # Persistência segura de APIs adicionais
│   │   └── ui/               # Interface HTML, CSS e JS
│   └── requirements.txt      # Dependências principais
├── tests/                    # Suíte de testes unitários (unittest)
├── scripts/                  # Scripts auxiliares de manutenção
└── legacy/                   # Experimentos e interfaces antigas (fora do runtime atual)
```

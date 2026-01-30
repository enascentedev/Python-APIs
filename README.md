# Python-APIs

Projeto de estudo com exemplos de consumo de APIs em Python (scripts da Asimov Academy).

## Requisitos

- Python 3.11+ instalado
- `uv` instalado (https://github.com/astral-sh/uv)

## Criar e ativar o ambiente virtual (venv) com UV

Criação do venv (na raiz do projeto):

```
uv venv .venv
```

Ativação do venv:

PowerShell (Windows):

```
.venv\Scripts\Activate.ps1
```

Prompt de Comando (cmd.exe):

```
.venv\Scripts\activate.bat
```

Git Bash / WSL / Linux / macOS:

```
source .venv/bin/activate
```

## Instalar dependencias

Com o venv ativo:

```
uv pip install -r requirements.txt
```

## Executar os scripts

Exemplo:

```
python scripts/aula_10_acessando_primeira_api.py
```

# Arquitetura do Projeto

## Visão geral

A DevOps Task API é uma API REST construída com FastAPI, que gerencia tarefas (CRUD completo) armazenadas em memória. O projeto foi estruturado para demonstrar a adoção da Cultura DevOps na CodeFactory Solutions, cobrindo versionamento, containerização e integração contínua.

## Estrutura de camadas

- **app/main.py** — define a aplicação FastAPI, os modelos (Pydantic) e as rotas (endpoints REST).
- **tests/test_api.py** — testes automatizados que validam cada endpoint usando o TestClient do FastAPI.
- **Dockerfile** — empacota a aplicação em uma imagem Docker baseada em `python:3.12-slim`.
- **.github/workflows/ci.yml** — pipeline de Integração Contínua.

## Fluxo de Integração Contínua

A cada `push` ou `pull request` nas branches `main`, `desenvolvimento` ou `features/*`, o GitHub Actions executa automaticamente:

1. **Checkout do código** — baixa a versão mais recente do repositório no runner.
2. **Configuração do Python** — prepara o ambiente com a versão 3.12.
3. **Instalação de dependências** — `pip install -r requirements.txt`.
4. **Execução dos testes** — roda `pytest -v`, garantindo que nenhuma mudança quebrou a API.
5. **Build da imagem Docker** — valida que a aplicação também containeriza sem erros.

Esse fluxo garante que nenhum código quebrado chegue à branch principal, resolvendo o problema de instabilidade citado no contexto do trabalho (aumento de erros após atualizações do sistema).

## Estratégia de branches

- `main` — versão estável, pronta para produção.
- `desenvolvimento` — integração das features antes de ir pra main.
- `features/*` — branches de trabalho individuais para cada nova funcionalidade.

Fluxo: `features/*` → Pull Request → `desenvolvimento` → Pull Request → `main`.
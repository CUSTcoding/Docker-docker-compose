# Docker e Docker Compose

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
</p>

Este repositório é um **guia completo para Docker e Docker Compose**, cobrindo:

- Instalação e configuração do Docker
- Uso de Docker Compose para gerenciar múltiplos containers
- Exemplos práticos de containers e serviços
- Boas práticas para produção e desenvolvimento

---

## Estrutura do repositório

- `docs/` → Tutoriais passo a passo
- `examples/` → Exemplos práticos de Dockerfile e Docker Compose
- `scripts/` → Scripts de automaçã

## Módulo 02 — 2-dockerfile (caminho: `2-dockerfile/`)

Breve descrição
- Caminho: `2-dockerfile/`
- O que contém: exemplos práticos de Dockerfile organizados por linguagem que uso no meu dia a dia/propósito. Cada subpasta possui um Dockerfile específico e um README.md com instruções passo a passo, parâmetros importantes e boas práticas aplicáveis àquela tecnologia.

O que fazer a seguir
- Abra a subpasta da linguagem de interesse e leia o README local para instruções passo a passo (build, run, flags recomendadas, .dockerignore e exemplos de docker run).
- Use as READMEs locais para adaptar variáveis (PORT, nome do binário, etc.) antes de executar o build.
- Boas práticas aplicadas nas pastas: multi-stage builds, definição de WORKDIR, uso de .dockerignore e fixar versões de imagens base.

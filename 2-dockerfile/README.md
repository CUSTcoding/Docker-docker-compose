# 02 - Dockerfile 🐳

Neste módulo você aprende a criar sua própria imagem Docker usando um `Dockerfile`.

---

## ✅ O que é um Dockerfile?

É um arquivo de texto que contém **instruções para construir uma imagem Docker**.

Ele funciona como uma “receita” dizendo ao Docker:

- Qual imagem base usar
- Que arquivos copiar
- Que pacotes instalar
- Qual comando executar ao iniciar o container

---

## 🧩 Estrutura das instruções principais

| Instrução | Função |
|----------|--------|
| `FROM` | Define a imagem base |
| `WORKDIR` | Define o diretório de trabalho no container |
| `COPY` | Copia arquivos para dentro da imagem |
| `RUN` | Executa comandos durante a construção |
| `CMD` | Comando executado quando o container inicia |
| `EXPOSE` | Informa a porta que o app utiliza (opcional) |

---

## 📌 Como construir a imagem

Na raiz da pasta, execute:

```bash
# a partir da pasta do Dockerfile
docker build -t meu-app:1.0 .
```

Subpastas e o que esperar (breve)
- `2-dockerfile/Dockerfile`  
  Modelo genérico comentado para aprender instruções básicas e estrutura de um Dockerfile.

- `2-dockerfile/java/`  
  Multi-stage para aplicações Java (ex.: Spring Boot + Maven).  
  O que faz: build com Maven em um stage e copia o JAR para uma imagem JRE enxuta no runtime.  
  Exemplo:
  ```bash
  docker build -t meu-java-app:1.0 2-dockerfile/java
  docker run -p 8080:8080 meu-java-app:1.0
  ```

- `2-dockerfile/node/`  
  Base Node (alpine) para apps JS/TS (Express, Nest, TypeScript).  
  O que faz: cache de dependências, build TS opcional, CMD para start. README local explica volumes para dev e otimização de camadas.  
  Exemplo:
  ```bash
  docker build -t meu-node-app:1.0 2-dockerfile/node
  docker run -p 3000:3000 meu-node-app:1.0
  ```

- `2-dockerfile/python/`  
  Imagem Python (slim) para Django/Flask.  
  O que faz: instala `requirements.txt`, define ENV, bind 0.0.0.0 e opções para gunicorn em produção.  
  Exemplo:
  ```bash
  docker build -t meu-python-app:1.0 2-dockerfile/python
  docker run -p 8000:8000 meu-python-app:1.0
  ```

- `2-dockerfile/rust/`  
  Multi-stage com Rust (builder) + imagem mínima para runtime (Debian/Alpine).  
  Observação: substitua `<nome-do-binario>` e `<porta>` no Dockerfile antes do build.  
  Exemplo:
  ```bash
  docker build -t meu-rust-app:1.0 2-dockerfile/rust
  docker run -p <porta>:<porta> meu-rust-app:1.0
  ```

- `2-dockerfile/ubunto/`  
  Imagem base Ubuntu para ambiente de desenvolvimento (utilitários, scripts de setup).  
  Exemplo:
  ```bash
  docker build -t dev-ubuntu:1.0 2-dockerfile/ubunto
  docker run -it dev-ubuntu:1.0 /bin/bash
  ```

Boas práticas rápidas (aplicadas nos exemplos)
- Use multi-stage builds para separar build/runtime e reduzir tamanho da imagem.
- Defina WORKDIR e use COPY/ADD com foco em camadas mínimas.
- Crie `.dockerignore` para não copiar arquivos desnecessários (node_modules, target, __pycache__, .git).
- Fixe versões nas imagens base (ex.: node:20-alpine, python:3.12-slim).
- Não rode processos como root quando possível — crie usuário non-root no Dockerfile.
- Exponha e documente portas e variáveis (PORT, ENV, nome do binário) nos READMEs locais.

Exemplo mínimo de .dockerignore
```text
node_modules
target
dist
__pycache__
*.log
.git
.env
```

O que fazer a seguir
1. Abra a subpasta da tecnologia desejada (`2-dockerfile/<linguagem>/`) e leia o `README.md` local.  
2. Ajuste variáveis (PORT, nome do binário, dependências) conforme seu projeto.  
3. Rode `docker build` na pasta correta e teste localmente com `docker run` (mapeando portas e volumes quando necessário).

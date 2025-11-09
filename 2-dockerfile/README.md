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
docker build -t meu-app:1.0 .

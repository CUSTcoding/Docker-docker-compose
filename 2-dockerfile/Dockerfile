# Escolha a imagem base adequada para a sua linguagem / framework
# Ex.: python, node, ubuntu, java, etc.
FROM <imagem-base>

# Define o diretório principal dentro do container para o seu projeto
# Ex.: /app ou /src ou /nome-do-projeto
WORKDIR <caminho-do-diretorio>

# Copia os arquivos do projeto do seu computador para dentro do container
# . (ponto) significa copiar tudo da pasta atual para o diretório de trabalho do container
COPY <arquivos-ou-diretorio> <destino-no-container>

# Instale dependências / bibliotecas do projeto
# Se houver um arquivo de dependências, instale a partir dele
# Ex.: npm install, pip install -r requirements.txt
# RUN <comando-para-instalar-dependencias>

# Porta utilizada pela aplicação (opcional)
# Substitua 8000 pela porta que seu app usa
EXPOSE <porta>

# Comando executado quando o container iniciar
# Ex.: ["npm", "start"] ou ["python", "app.py"] ou ["java", "-jar", "app.jar"]
CMD ["<executavel-ou-comando>", "<arquivo-ou-parametros>"]

# IV. RUST

# Stage 1: Build
FROM rust:1.81 AS builder

WORKDIR /app
COPY . .
RUN cargo build --release

# Stage 2: Runtime mínimo
FROM debian:bullseye-slim

WORKDIR /app
COPY --from=builder /app/target/release/<nome-do-binario> .

# Porta usada pela aplicação (se houver)
EXPOSE <porta>

# Comando para rodar o binário
CMD ["./<nome-do-binario>"]

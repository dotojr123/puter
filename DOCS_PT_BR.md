# Documentação do Puter (PT-BR)

Este guia fornece instruções passo a passo para instalação, execução e desenvolvimento do Puter em Português.

## 🚀 Sobre o Puter

Puter é um sistema operacional de internet avançado e open-source, projetado para ser rico em recursos, rápido e altamente extensível. Ele pode ser usado como:

*   Uma nuvem pessoal com foco em privacidade para manter todos os seus arquivos, aplicativos e jogos em um local seguro.
*   Uma plataforma para criar e publicar sites, aplicativos web e jogos.
*   Uma alternativa ao Dropbox, Google Drive, OneDrive, etc.
*   Um ambiente de desktop remoto para servidores e estações de trabalho.

## 📋 Pré-requisitos

Para rodar o Puter localmente, você precisará de:

*   **Sistema Operacional:** Linux, macOS ou Windows
*   **Memória RAM:** Mínimo de 2GB (4GB recomendado)
*   **Espaço em Disco:** 1GB livre
*   **Node.js:** Versão 20.19.5 ou superior (Recomendado versão 23+)
*   **npm:** Última versão estável

## 🛠️ Instalação e Execução

### 1. Clonar o Repositório

Primeiro, clone o repositório oficial do Puter para sua máquina local:

```bash
git clone https://github.com/HeyPuter/puter
cd puter
```

### 2. Instalar Dependências

Instale todas as dependências necessárias usando o npm:

```bash
npm install
```

### 3. Rodar o Puter

Inicie o servidor de desenvolvimento:

```bash
npm start
```

Isso deve iniciar o Puter em `http://puter.localhost:4100` (ou na próxima porta disponível).

### 🐳 Rodando com Docker

Se preferir usar Docker, execute o seguinte comando:

```bash
mkdir -p puter/config puter/data
sudo chown -R 1000:1000 puter
docker run --rm -p 4100:4100 -v `pwd`/puter/config:/etc/puter -v `pwd`/puter/data:/var/puter ghcr.io/heyputer/puter
```

## 🐛 Solução de Problemas

Se você encontrar erros na primeira execução, verifique:

1.  **Versão do Node.js:** Certifique-se de estar usando a versão 20.19.5 ou superior (`node -v`).
2.  **Portas em uso:** Verifique se a porta 4100 não está sendo usada por outra aplicação.
3.  **Permissões:** Se estiver no Linux/macOS, pode ser necessário usar `sudo` para alguns comandos ou ajustar permissões de pastas.

## 🇧🇷 Tradução e Contribuição

O Puter suporta vários idiomas, incluindo Português. Se você deseja contribuir com traduções ou código, consulte o arquivo `CONTRIBUTING.md`.

---
*Este documento foi criado para facilitar o uso do Puter pela comunidade de língua portuguesa.*

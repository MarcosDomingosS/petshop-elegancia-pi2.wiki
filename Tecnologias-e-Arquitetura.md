# Tecnologias e Arquitetura

## Front-End (protótipo atual)

* Vue 3
* Vite
* HTML e CSS (interfaces concebidas no Google Stitch)
* JavaScript

## Hospedagem e publicação

* GitHub Pages
* GitHub Actions (deploy automático a cada push na `main`)

## Back-End e Banco de Dados (próximas etapas)

Ainda não implementados nesta etapa. Previsão:

* Back-end: Java
* Banco de Dados: SQL Server (o modelo conceitual está na página [Banco de Dados](https://github.com/MarcosDomingosS/petshop-elegancia-pi2/wiki/Banco-de-Dados))

## Arquitetura

Nesta etapa, o projeto é um webapp estático, sem back-end, com dados fictícios nas telas. Nas próximas etapas, o back-end e o banco serão compartilhados entre Internet, Intranet e Extranet. Veja [Internet, Intranet e Extranet](https://github.com/MarcosDomingosS/petshop-elegancia-pi2/wiki/Internet-Intranet-Extranet).

## Como executar

Pré-requisito: Node.js instalado.

```bash
git clone https://github.com/MarcosDomingosS/petshop-elegancia-pi2.git
cd petshop-elegancia-pi2
npm install
npm run dev
```

Abra o endereço que aparecer no terminal.

Para gerar a versão final (pasta `dist`):

```bash
npm run build
```

## Publicação

O deploy é automático: a cada push na branch `main`, o GitHub Actions executa o build e publica o site no GitHub Pages.
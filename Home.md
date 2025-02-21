### 📖 ServRest API Wiki
## 📌 Visão Geral
A [ServRest API](https://serverest.dev/) é uma API REST gratuita que simula uma loja virtual. Criada para fins educacionais, ela permite a prática de testes de API, tanto manuais quanto automatizados. A API fornece endpoints para operações comuns como:

Cadastro e gerenciamento de usuários 👥
Autenticação via login 🔑
Listagem e manipulação de produtos 🛍️
Operações com carrinhos de compras 🛒
Essa API é ideal para desenvolvedores e testadores aprimorarem suas habilidades em automação de testes, integração e consumo de APIs RESTful.

## 🎯 Objetivo
O objetivo da ServRest API é proporcionar um ambiente de testes e aprendizado para profissionais de qualidade de software. Com ela, é possível:

✅ Simular transações em um e-commerce
✅ Testar endpoints REST com diferentes métodos (GET, POST, PUT, DELETE)
✅ Automatizar testes utilizando ferramentas como Postman e GitHub Actions

## 🏗️ Estrutura da API
A API é organizada em três módulos principais:

🔹 Usuários (/usuarios)
POST /usuarios → Criar um novo usuário
POST /login → Realizar login
GET /usuarios → Listar usuários cadastrados
GET /usuarios/{_id} → Buscar usuário por ID
DELETE /usuarios/{_id} → Excluir usuário
PUT /usuarios/{_id} → Editar usuário
🔹 Produtos (/produtos)
GET /produtos → Listar produtos cadastrados
POST /produtos → Cadastrar um novo produto
GET /produtos/{_id} → Buscar produto por ID
PUT /produtos/{_id} → Editar produto
DELETE /produtos/{_id} → Excluir produto
🔹 Carrinhos (/carrinhos)
GET /carrinhos → Listar carrinhos cadastrados
POST /carrinhos → Cadastrar carrinho
GET /carrinhos/{_id} → Buscar carrinho por ID
DELETE /carrinhos/concluir-compra → Excluir carrinho (compra finalizada)
DELETE /carrinhos/cancelar-compra → Excluir carrinho e devolver produtos ao estoque

## 🛠️ Ferramentas Utilizadas
## 📌 Por que utilizar Postman?
O Postman é uma das ferramentas mais populares para testes de API, pois oferece um ambiente intuitivo e poderoso para criar, gerenciar e automatizar requisições. No caso da ServRest API, ele foi utilizado para:

✅ Criar e organizar requisições de teste
✅ Simular diferentes cenários de uso da API
✅ Automatizar os testes com Newman, a CLI do Postman
✅ Gerar relatórios de execução de testes

Além disso, a coleção de testes do Postman pode ser facilmente compartilhada com outros desenvolvedores e testadores, tornando o processo mais colaborativo.

## 🚀 Automação de Testes com GitHub Actions
Para garantir a qualidade contínua, foi configurado um workflow no GitHub Actions para rodar testes automaticamente a cada push no repositório.

## 📜 Como funciona o workflow?
O GitHub Actions executa os testes da API utilizando o Newman. Toda vez que um novo código é enviado para o repositório, ele:

1️⃣ Configura o ambiente com Node.js e Newman
2️⃣ Baixa a coleção de testes do Postman
3️⃣ Executa os testes e gera relatórios
4️⃣ Exibe os resultados diretamente no GitHub

📄 Exemplo de Workflow (.github/workflows/api-tests.yml)


name: API Tests

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  test-api:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do Código
        uses: actions/checkout@v3

      - name: Instalar Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Instalar Newman
        run: npm install -g newman

      - name: Rodar Testes com Newman
        run: newman run ./collections/servrest.postman_collection.json \
          -e ./environments/servrest.postman_environment.json \
          --reporters cli,htmlextra

      - name: Upload dos Relatórios de Testes
        uses: actions/upload-artifact@v3
        with:
          name: relatorio-testes
          path: ./results/report.html

### 🎯 Benefícios da Automação com GitHub Actions
✅ Detecta problemas rapidamente ao validar os endpoints
✅ Garante que a API continue funcionando corretamente após alterações
✅ Mantém um histórico de testes e execuções no repositório

## ⚙️ Instalação e Configuração
## 📌 Requisitos do Sistema
Antes de começar, certifique-se de ter instalado:

Node.js → Necessário para executar a API localmente
Newman → Utilizado para rodar testes automatizados

## 📥 Clonar o Repositório

git clone https://github.com/salomaonogueira/ServRest-Api
cd ServRest-Api
npm install
🚀 Executar a API

npm start
A API estará rodando em http://localhost:3000.

### 🧪 Rodar Testes Automatizados Localmente

newman run ./collections/servrest.postman_collection.json \
  -e ./environments/servrest.postman_environment.json \
  --reporters cli,htmlextra
O relatório de testes será salvo em ./results/report.html.

📂 Estrutura do Projeto no Postman
pgsql
Copiar
Editar
📂 ServeRest (Coleção de Testes)
 ┣ 📂 01_usuários
 ┃ ┣ 📜 POST usuarios
 ┃ ┣ 📜 POST login
 ┃ ┣ 📜 GET lista de usuários
 ┃ ┣ 📜 GET usuarios_id
 ┃ ┗ 📜 DELETE usuarios
 ┣ 📂 02_produtos
 ┃ ┣ 📂 dependência
 ┃ ┣ 📂 caminho_feliz
 ┃ ┃ ┣ 📜 GET lista_produtos
 ┃ ┃ ┣ 📜 POST produto
 ┃ ┃ ┣ 📜 GET produto_id
 ┃ ┃ ┣ 📜 PUT atualizar_produto
 ┃ ┃ ┗ 📜 DELETE produto
 ┃ ┗ 📂 dependência_delete
 ┃ ┃ ┗ 📜 DELETE usuario
 ┣ 📂 03_carrinho
 ┃ ┣ 📂 dependência
 ┃ ┃ ┣ 📜 POST usuário
 ┃ ┃ ┣ 📜 POST login
 ┃ ┃ ┣ 📜 POST produto
 ┃ ┃ ┗ 📜 POST produto_2
 ┃ ┣ 📜 GET lista_carrinho
 ┃ ┣ 📜 POST carrinho
 ┃ ┣ 📜 GET carrinho_id
 ┃ ┣ 📜 DELETE excluir_carrinho
 ┃ ┣ 📜 DELETE excluir_carrinho_cancelar
 ┃ ┗ 📂 dependência_delete
 ┃ ┃ ┣ 📜 DELETE produto
 ┃ ┃ ┣ 📜 DELETE produto_2
 ┃ ┃ ┗ 📜 DELETE usuario

## 🔗 Recursos Úteis
[ServRest API](https://serverest.dev/)
[Repositório GitHub](https://github.com/salomaonogueira/ServRest-Api)
[Postman](https://www.postman.com/)
[Newman](https://www.npmjs.com/package/newman)
[GitHub Actions](https://docs.github.com/en/actions)

Caso tenha dúvidas ou sugestões, fique à vontade para contribuir com este projeto! 🚀

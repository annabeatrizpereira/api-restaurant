# Restaurant API 🍽️

Projeto desenvolvido durante os estudos de **Node.js** e **TypeScript**, com foco na criação de uma API REST para gerenciamento de produtos, mesas, sessões e pedidos de um restaurante.

## 📌 Descrição

A **Restaurant API** é uma aplicação que permite organizar o atendimento de mesas e acompanhar os pedidos realizados em cada sessão.

O sistema permite cadastrar produtos, consultar mesas, abrir e fechar sessões de atendimento e registrar pedidos. Cada pedido mantém o preço do produto no momento em que foi adicionado, e a API também calcula o total da sessão.

## 🚀 Tecnologias

<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Knex.js-D26B38?style=for-the-badge&logo=knexdotjs&logoColor=white" alt="Knex.js" />
</p>

## 💻 Projeto

Entre as principais funcionalidades do projeto estão:

- Cadastro, consulta, atualização e remoção de produtos.
- Busca de produtos pelo nome.
- Consulta das mesas cadastradas.
- Abertura e fechamento de sessões de atendimento.
- Validação para impedir mais de uma sessão aberta na mesma mesa.
- Registro de pedidos em sessões abertas.
- Consulta dos pedidos e cálculo do total da sessão.
- Validação dos dados recebidos com Zod.
- Persistência dos dados em banco SQLite usando Knex.

## ⚙️ Como executar

Instale as dependências:

```bash
npm install
```

Crie as tabelas e insira os dados iniciais:

```bash
npm run knex -- migrate:latest
npm run knex -- seed:run
```

Inicie o servidor em modo de desenvolvimento:

```bash
npm run dev
```

A API ficará disponível em `http://localhost:3333`.

## 🔗 Principais rotas

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/products` | Lista produtos; aceita o filtro opcional `?name=texto`. |
| `POST` | `/products` | Cadastra um produto. |
| `PUT` | `/products/:id` | Atualiza um produto. |
| `DELETE` | `/products/:id` | Remove um produto. |
| `GET` | `/tables` | Lista as mesas. |
| `GET` | `/tables-sessions` | Lista as sessões. |
| `POST` | `/tables-sessions` | Abre uma sessão para uma mesa. |
| `PATCH` | `/tables-sessions/:id` | Fecha uma sessão. |
| `POST` | `/orders` | Adiciona um pedido a uma sessão. |
| `GET` | `/orders/table-session/:table_session_id` | Lista os pedidos da sessão. |
| `GET` | `/orders/table-session/:table_session_id/total` | Consulta quantidades e valor total da sessão. |

## 🔖 Projeto

O projeto utiliza o banco SQLite localizado em `src/database/database.db`. As migrations e seeds ficam nos diretórios `src/database/migrations` e `src/database/seeds`.

---

<small>Thank you for reading! ❤️</small>

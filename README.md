# **📘 Documentação da API de Snippets de Código**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![NestJS](https://img.shields.io/badge/NestJS-^10.0.0-red)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-^5.0.0-blue)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-^16.0.0-blue)](https://www.postgresql.org/)
[![PostgreSQL](https://img.shields.io/badge/Prisma_ORM-2D3748?style=flat-square&logo=prisma&logoColor=white)](https://www.prisma.io/)

---

## **1. Visão Geral da API**

Esta API foi projetada para que desenvolvedores possam **buscar**, **compartilhar** e **gerenciar snippets de código**.
O objetivo é criar um **repositório centralizado e de fácil acesso** para soluções de programação, organizadas por linguagem, tags e tipo de problema.

A arquitetura segue o padrão **RESTful** e utiliza o formato **JSON** para troca de dados.
Operações que modificam dados (criação, atualização e exclusão) requerem autenticação via **JWT (JSON Web Token)**.

---

### **1.1. Equipe**

O responsável pelo desenvolvimento dessa **API** será eu, vulgo **Lucas da Silva de Menezes**.

---

### **1.2. Propósito**

A API gerencia uma coleção de _snippets_ de código, permitindo operações de **CRUD** (Create, Read, Update, Delete), além de **busca avançada** e **descoberta de snippets aleatórios**.

---

### **1.3. Base URL**

`http://localhost:3000/api`

---

### **1.4. Formato de Dados**

A API **aceita e retorna dados exclusivamente no formato JSON**.

---

### **1.5. Autenticação**

As operações que modificam dados são **protegidas** e exigem autenticação JWT.

| Propriedade     | Valor                                        |
| :-------------- | :------------------------------------------- |
| **Método**      | JWT (JSON Web Token)                         |
| **Localização** | Header `Authorization`                       |
| **Exemplo**     | `Authorization: Bearer <seu_token_jwt_aqui>` |

---

## **2. Recursos (Entidades)**

### **2.1. Recurso: Snippets**

O recurso principal da API, representando os trechos de código armazenados no sistema.

---

#### **2.1.1. Modelo de Dados — Snippet**

| Campo         | Tipo          | Descrição                                    |         Obrigatório          |
| :------------ | :------------ | :------------------------------------------- | :--------------------------: |
| `id`          | integer       | Identificador único do snippet               | Não (gerado automaticamente) |
| `title`       | string        | Título do snippet                            |              ✅              |
| `language`    | string        | Linguagem de programação do código           |              ✅              |
| `code`        | string        | O trecho de código em si                     |              ✅              |
| `description` | string        | Descrição sobre o snippet                    |              ✅              |
| `tags`        | array[string] | Lista de tags para categorização             |              ✅              |
| `author`      | string        | Nome do autor ou criador do snippet          |              ✅              |
| `created_at`  | datetime      | Data e hora de criação (ISO 8601)            | Não (gerado automaticamente) |
| `updated_at`  | datetime      | Data e hora da última atualização (ISO 8601) | Não (gerado automaticamente) |

---

## **3. Endpoints Detalhados**

### **3.1. `GET /snippets`**

Retorna uma lista paginada de todos os snippets, com possibilidade de filtros.

**Parâmetros de Query:**

| Parâmetro  | Tipo   | Descrição                                      |
| :--------- | :----- | :--------------------------------------------- |
| `language` | string | Filtra snippets pela linguagem de programação. |
| `tag`      | string | Filtra snippets por uma tag específica.        |
| `title`    | string | Busca snippets por título.                     |

**Exemplo de Resposta (Status `200 OK`):**

```json
[
  {
    "id": 1,
    "title": "Função de Ordenação Rápida",
    "language": "Python",
    "code": "def quicksort(arr): ...",
    "description": "Implementação do algoritmo Quicksort para ordenação de listas.",
    "tags": ["algoritmo", "ordenação", "python"],
    "author": "Alan Turing",
    "created_at": "2025-10-12T14:30:00Z",
    "updated_at": "2025-10-12T14:30:00Z"
  }
]
```

### **3.2. `POST /snippets`**

Adiciona um novo trecho de código ao banco de dados. (Requer Autenticação)

**Corpo da Requisição (JSON):**

```json
{
  "title": "Conexão com Banco de Dados",
  "language": "JavaScript",
  "code": "const connect = () => { ... }",
  "description": "Função para conectar a um banco de dados PostgreSQL.",
  "tags": ["database", "postgres", "node"],
  "author": "Ada Lovelace"
}
```

**Exemplo de Resposta (`Status 201 Created`):**

```json
{
  "id": 1,
  "title": "Função de Ordenação Rápida",
  "language": "Python",
  "code": "def quicksort(arr): ...",
  "description": "Implementação do algoritmo Quicksort para ordenação de listas.",
  "tags": ["algoritmo", "ordenação", "python"],
  "author": "Alan Turing",
  "created_at": "2025-10-12T14:30:00Z",
  "updated_at": "2025-10-12T14:30:00Z"
}
```

### **3.3. `GET /snippets/random`**

Retorna um único snippet escolhido aleatoriamente do banco de dados.

**Exemplo de Resposta (Status 200 OK):**

```json
{
  "id": 1,
  "title": "Função de Ordenação Rápida",
  "language": "Python",
  "code": "def quicksort(arr): ...",
  "description": "Implementação do algoritmo Quicksort para ordenação de listas.",
  "tags": ["algoritmo", "ordenação", "python"],
  "author": "Alan Turing",
  "created_at": "2025-10-12T14:30:00Z",
  "updated_at": "2025-10-12T14:30:00Z"
}
```

### **3.4. `GET /snippets/{id}`**

Busca e retorna um snippet específico pelo seu ID.

**Parâmetros de Rota:**

| Parâmetro | Tipo    | Descrição                      |
| :-------- | :------ | :----------------------------- |
| `id`      | integer | ID do snippet a ser retornado. |

**Exemplo de Resposta (`Status 200 OK`):**

```json
{
  "id": 1,
  "title": "Função de Ordenação Rápida",
  "language": "Python",
  "code": "def quicksort(arr): ...",
  "description": "Implementação do algoritmo Quicksort para ordenação de listas.",
  "tags": ["algoritmo", "ordenação", "python"],
  "author": "Alan Turing",
  "created_at": "2025-10-12T14:30:00Z",
  "updated_at": "2025-10-12T14:30:00Z"
}
```

### **3.5. `PUT /snippets/{id}`**

Atualiza os dados de um snippet existente pelo seu ID. (Requer Autenticação)

**Parâmetros de Rota:**

| Parâmetro | Tipo    | Descrição                       |
| :-------- | :------ | :------------------------------ |
| `id`      | integer | ID do snippet a ser atualizado. |

**Corpo da Requisição (JSON):**

```json
{
  "title": "Função de Ordenação Rápida (Otimizada)",
  "code": "def quicksort_optimized(arr): ...",
  "tags": ["algoritmo", "ordenação", "python", "performance"]
}
```

**Exemplo de Resposta (`Status 200 OK`):**

```json
{
  "id": 1,
  "title": "Função de Ordenação Rápida (Otimizada)",
  "language": "Python",
  "code": "def quicksort_optimized(arr): ...",
  "description": "Implementação do algoritmo Quicksort para ordenação de listas.",
  "tags": ["algoritmo", "ordenação", "python", "performance"],
  "author": "Alan Turing",
  "created_at": "2025-10-12T14:30:00Z",
  "updated_at": "2025-10-12T15:30:00Z"
}
```

### **3.6. `DELETE /snippets/{id}`**

Deleta um snippet do banco de dados pelo seu ID. (Requer Autenticação)

**Parâmetros de Rota:**

| Parâmetro | Tipo    | Descrição                     |
| :-------- | :------ | :---------------------------- |
| `id`      | integer | ID do snippet a ser deletado. |

**Resposta (`Status 204 No Content`):**

A requisição bem-sucedida não retorna corpo de resposta.

## **4. Códigos de Status HTTP**

| Código                    | Descrição                    |
| :------------------------ | :--------------------------- |
| 200 OK                    | Requisição bem-sucedida      |
| 201 Created               | Recurso criado com sucesso   |
| 204 No Content            | Recurso deletado com sucesso |
| 400 Bad Request           | Requisição inválida          |
| 401 Unauthorized          | Falha na autenticação        |
| 404 Not Found             | Recurso não encontrado       |
| 500 Internal Server Error | Erro interno do servidor     |

## **5. Tecnologias e Stack**

- Framework: NestJS
- Linguagem: TypeScript
- Banco de Dados: PostgreSQL
- ORM: Prisma
- Autenticação: JWT

## **6. Licença**

Distribuído sob a licença `MIT`.

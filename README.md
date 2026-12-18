<div align="center">

# 📖 Lemos Lab · API Swagger

**API REST em Express + TypeScript com documentação Swagger, testes em duas camadas e release automatizado.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?style=for-the-badge&logo=cypress&logoColor=black)

</div>

---

## ✨ Destaques

- 📖 **Swagger** em `/api-docs`, gerado a partir do código
- 🧪 **Testes em duas camadas**: unidade com Jest e ponta a ponta na API com Cypress
- 🚀 **CI que gera release**: push na `develop` roda os testes no Docker e abre a branch de release com PR
- 🐳 **Docker** para rodar e para testar
- 🧱 Camadas `routes → controllers → services → models`

## 🔌 Endpoints

| Método | Rota | Ação |
|---|---|---|
| `POST` | `/users` | Criar usuário |
| `GET` | `/users` | Listar |
| `GET` | `/users/:id` | Buscar um |
| `PUT` | `/users/:id` | Atualizar |
| `DELETE` | `/users/:id` | Remover |

## 🔄 Pipeline

```mermaid
graph LR
    A[Push / PR na develop] --> B[CI]
    B --> C[Docker Compose + testes]
    C -->|✅| D[Branch de release + PR]
    C -->|❌| E[Avisa o time]
    D --> F[Deploy]
```

## 🔄 Requisição

```mermaid
graph LR
    C[Cliente] --> R[Route] --> CT[Controller] --> S[Service] --> DB[(Dados)]
    S -->|erro| H[Tratamento de erros] --> L[Log]
```

## 🚀 Rodar

```bash
npm install
npm run dev                  # desenvolvimento, com reload
docker-compose up --build    # ou tudo no Docker → http://localhost:3000
```

```bash
npm test                     # Jest
npm run cypress:run          # Cypress (headless)
```

---

<div align="center"><sub>Feito por <a href="https://github.com/mayconlemosCloud">Maycon Lemos</a></sub></div>

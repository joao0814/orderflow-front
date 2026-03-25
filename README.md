# 🍔 OrderFlow - Frontend

Interface web para interação com a API do OrderFlow.

---

## 🚀 Tecnologias

- Next.js
- TypeScript
- Tailwind CSS
- React Query (ou TanStack Query)
- Axios

---

## 🎯 Objetivo

Fornecer uma interface moderna para:

- Autenticação de usuários
- Visualização de restaurantes
- Listagem de produtos
- Criação de pedidos

---

## 📦 Instalação

```bash
git clone <repo>
cd frontend
npm install
```

---

## ⚙️ Configuração

Crie um arquivo `.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:3333
```

---

## ▶️ Rodando o projeto

```bash
npm run dev
```

---

## 🧱 Estrutura

```
src/
  @shared/
    components/
    hooks/
    ui/
  core/
    api/
    config/
    utils/
  modules/
    auth/
      components/
      api/
      hooks/
      types/
    catalog/
    checkout/
  app/
    page.tsx
    layout.tsx
  styles/
```

---

## 🔐 Autenticação

- JWT armazenado no frontend
- Controle de rotas protegidas

---

## 📌 Funcionalidades

- Login e cadastro
- Listagem de restaurantes
- Visualização de produtos
- Carrinho de pedidos
- Finalização de pedido

---

## 🎨 UI

- Estilização com Tailwind CSS
- Componentização reutilizável
- Layout responsivo

---

## 🔄 Integração com API

- Consumo via Axios
- Gerenciamento de estado com React Query

---

## 🚀 Roadmap

- [ ] Melhorar UX/UI
- [ ] Adicionar loading states
- [ ] Adicionar tratamento de erros global
- [ ] Implementar SSR para SEO
- [ ] Testes (React Testing Library)

---

## 👨‍💻 Autor

Projeto desenvolvido para estudo de arquitetura moderna e integração frontend + backend.

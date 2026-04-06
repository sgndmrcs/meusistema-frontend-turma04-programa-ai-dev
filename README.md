# 🚀 MeuSistema — Frontend (React + Vite)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=000)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=fff)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=fff)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000?logo=vercel&logoColor=fff)
![Axios](https://img.shields.io/badge/HTTP-Axios-5A29E4?logo=axios&logoColor=fff)

Este é o resultado da minha aplicação prática de conceitos avançados de **Arquitetura Web Moderna**, **React** e **Cloud Computing**. Desenvolvi este frontend para ser robusto e escalável, integrando autenticação **JWT**, rotas protegidas, tratamento global de erros e uma comunicação fluida com um backend hospedado na AWS.

---

## 🧭 Minha Arquitetura da Solução

Para este projeto, estruturei a comunicação entre os serviços pensando em performance e segurança:

```mermaid
graph LR
  U["Usuário (Browser)"] --> F["Vercel (Frontend - React + Vite)"]
  F --> I["Internet"]
  I --> B["AWS App Runner (Backend - API)"]
  B --> D["AWS RDS (Banco de Dados)"]
```

**Como as peças se conectam:**

- **Frontend (Vercel)**: Escolhi a Vercel para hospedar a aplicação React devido à sua excelente **CDN** e facilidade de deploy contínuo.
- **Backend (AWS App Runner)**: A API, que lida com autenticação e regras de negócio, está rodando de forma escalável na AWS.
- **Banco de Dados (AWS RDS)**: Utilizei o RDS para garantir a persistência e segurança dos dados dos usuários e cadastros.

---

## 🗂️ Minha Organização de Projeto

Ao construir este sistema, priorizei uma estrutura de pastas que facilitasse a manutenção e a escalabilidade. Minha meta foi responder rapidamente a perguntas como: **“onde está a lógica de autenticação?”** ou **“onde centralizei as chamadas de API?”**.

### 🌳 Visão Geral da Estrutura

```txt
meusistema-frontend/
├─ src/
│  ├─ components/     # Meus componentes reutilizáveis (Menu, Footer, Guards)
│  ├─ contexts/       # Minha gestão de estado global (Autenticação)
│  ├─ pages/          # Minhas telas principais (Login, Clientes, etc.)
│  ├─ services/       # Minhas integrações com APIs (Configuração Axios)
│  ├─ assets/         # Meus assets (Imagens, Ícones)
│  ├─ App.jsx         # Minha configuração de rotas e providers
│  └─ main.jsx        # Meu ponto de entrada da aplicação
├─ .env               # Minhas configurações de ambiente
```

### 🧠 Por que tomei essas decisões de design?

- **`src/pages/`**: Separei aqui o que chamo de "screens". Cada arquivo representa uma rota específica, mantendo a lógica de visualização isolada.
- **`src/components/`**: Aqui coloquei tudo que é compartilhado. Por exemplo, o `ProtectedRoute` que criei para garantir a segurança das rotas.
- **`src/contexts/`**: Centralizei a autenticação no `AuthContext`. Isso me permitiu evitar o "prop drilling" e ter um fluxo de login/logout consistente em todo o app.
- **`src/services/`**: Centralizei todas as chamadas HTTP no `api.js` usando Axios. Isso facilitou a implementação de recursos avançados como interceptors.

---

## 🛠️ Implementações Técnicas de Destaque

### 1) 🔐 Interceptors do Axios e Segurança JWT
Um dos desafios que resolvi foi automatizar o envio do token JWT. Configurei interceptors no Axios para:
- **Request**: Injetar automaticamente o header `Authorization: Bearer <token>` antes de cada chamada.
- **Response**: Tratar erros 401 globalmente. Se o token expirar, meu sistema limpa o `localStorage` e redireciona o usuário para o login de forma transparente.

### 2) 🧩 Gestão de Estado Global com Context API
Criei o `AuthContext` para gerenciar todo o ciclo de vida do usuário:
- Implementei um fluxo de *bootstrap* que valida o token no carregamento inicial.
- Gerencio estados complexos como `loading`, `isAuthenticated` e dados do `user` em um único lugar.

### 3) 🚧 Proteção de Rotas (Guards)
Desenvolvi o componente `ProtectedRoute`. Ele funciona como uma casca protetora: se o usuário tenta acessar uma página restrita sem estar logado, eu intercepto a navegação e o envio para a tela de login.

### 4) 🔔 Feedback em Tempo Real (UX)
Para garantir uma boa experiência de usuário, integrei o **React Toastify** diretamente no meu interceptor de erros. Assim, qualquer falha na API (404, 500, etc.) gera uma notificação visual imediata para o usuário.

---

## ☁️ Infraestrutura e Deploy

Realizei o deploy na **Vercel**, configurando integrações de CI/CD.

### Gestão de Variáveis de Ambiente
Para conectar o frontend ao backend na AWS, utilizei variáveis de ambiente:
```env
VITE_API_URL=https://meu-backend-na-aws.com
```
No código, consumo essa variável através do `import.meta.env.VITE_API_URL`, garantindo que o app aponte para o servidor correto dependendo do ambiente.

---

## ✅ Competências Que Demonstrei Neste Projeto

- [x] Desenvolvimento de Single Page Applications (SPA) com React e Vite.
- [x] Consumo de APIs RESTful utilizando Axios.
- [x] Implementação de autenticação robusta com JWT.
- [x] Gerenciamento de estado global com React Context API e Hooks.
- [x] Criação de interfaces responsivas com Bootstrap.
- [x] Configuração de ambientes e Deploy em nuvem (Vercel).
- [x] Tratamento global de erros e foco em UX (Toastify).

---

## 🚀 Como Executar Localmente

Se você quiser testar o projeto no seu ambiente:

```bash
# 1) Clone o repositório e entre na pasta
cd meusistema-frontend

# 2) Instale as dependências
npm install

# 3) Configure o backend (crie um arquivo .env baseado no .env.example)
# VITE_API_URL=http://localhost:3000

# 4) Inicie o servidor de desenvolvimento
npm run dev
```

---

## ▶️ Scripts Principais

- `npm run dev`: Inicia o servidor de desenvolvimento.
- `npm run build`: Cria o bundle de produção otimizado.
- `npm run preview`: Visualiza o build de produção localmente.

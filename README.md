# ✈️ Altavia

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-13-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178C6?style=for-the-badge&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.3-38B2AC?style=for-the-badge&logo=tailwind-css)
![Prisma](https://img.shields.io/badge/Prisma-4.16-2D3748?style=for-the-badge&logo=prisma)

**Aplicação web moderna de reservas de viagens construída com as melhores tecnologias do ecossistema React**

[🚀 Começar](#-instalação-e-configuração) • [📖 Documentação](#-estrutura-do-projeto) • [🔧 Tecnologias](#-tecnologias) • [📝 Licença](#-licença)

</div>

---

## 📋 Sobre o Projeto

Altavia é uma plataforma completa de reservas de viagens desenvolvida com **Next.js 13** (App Router), oferecendo uma experiência moderna e fluida para usuários buscarem e reservarem suas viagens dos sonhos. A aplicação integra autenticação via Google OAuth, processamento de pagamentos com Stripe e uma interface responsiva construída com Tailwind CSS.

### ✨ Funcionalidades

- 🔍 **Busca Inteligente** - Sistema de busca avançado para encontrar viagens ideais
- 🔐 **Autenticação Social** - Login seguro via Google OAuth
- 💳 **Pagamentos Seguros** - Integração completa com Stripe
- 📱 **Design Responsivo** - Interface adaptável para todos os dispositivos
- ⭐ **Viagens Recomendadas** - Sistema de recomendações personalizadas
- 📅 **Sistema de Reservas** - Gestão completa de reservas de usuários

---

## 🛠 Tecnologias

### Frontend

- **Next.js 13** - Framework React com App Router
- **React 18** - Biblioteca JavaScript para interfaces
- **TypeScript** - Superset JavaScript com tipagem estática
- **Tailwind CSS** - Framework CSS utility-first
- **React Hook Form** - Gerenciamento de formulários performático
- **React Icons** - Biblioteca de ícones populares

### Backend

- **Next.js API Routes** - API endpoints integrados
- **Prisma** - ORM moderno para TypeScript
- **SQLite** - Banco de dados para desenvolvimento
- **NextAuth.js** - Autenticação completa para Next.js
- **Stripe** - Processamento de pagamentos online

### Ferramentas

- **date-fns** - Manipulação de datas
- **react-toastify** - Notificações elegantes
- **react-datepicker** - Seletor de datas intuitivo

---

## 📦 Instalação e Configuração

### Requisitos

- **Node.js** 18 ou superior
- **yarn**, **npm** ou **pnpm**
- Conta Google (para OAuth)
- Conta Stripe (para pagamentos)

### Passo 1: Clone e Instale

```bash
# Clone o repositório
git clone <seu-repositorio>
cd altavia

# Instale as dependências
yarn install
# ou
npm install
# ou
pnpm install
```

### Passo 2: Configure Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
# Database
DATABASE_URL="file:./dev.db"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="gerar-um-segredo-seguro-aqui"

# Google OAuth
GOOGLE_CLIENT_ID="sua-google-client-id"
GOOGLE_CLIENT_SECRET="seu-google-client-secret"

# Stripe
STRIPE_SECRET_KEY="sua-stripe-secret-key"
STRIPE_WEBHOOK_SECRET="seu-stripe-webhook-secret"
```

> 💡 **Dica**: Para gerar um `NEXTAUTH_SECRET` seguro, use:
>
> ```bash
> openssl rand -base64 32
> ```

### Passo 3: Configure o Banco de Dados

```bash
# Gere o cliente Prisma
yarn prisma generate

# Execute as migrações
yarn prisma migrate dev

# (Opcional) Popule o banco com dados de exemplo
yarn prisma db seed
```

### Passo 4: Inicie o Servidor

```bash
yarn dev
```

Acesse a aplicação em: **http://localhost:3000** 🎉

---

## 🚀 Scripts Disponíveis

| Script               | Descrição                            |
| -------------------- | ------------------------------------ |
| `yarn dev`           | Inicia o servidor de desenvolvimento |
| `yarn build`         | Cria build de produção otimizado     |
| `yarn start`         | Inicia servidor em modo produção     |
| `yarn lint`          | Executa o linter ESLint              |
| `yarn stripe:listen` | Escuta webhooks do Stripe localmente |

### Webhooks do Stripe

Para desenvolvimento local com webhooks do Stripe:

```bash
# Instale a CLI do Stripe (se ainda não tiver)
npm install -g stripe-cli

# Faça login
stripe login

# Em outro terminal, escute os webhooks
yarn stripe:listen
```

---

## 📁 Estrutura do Projeto

```
altavia/
├── 📂 src/
│   ├── 📂 app/                    # App Router (Next.js 13)
│   │   ├── 📂 api/                # API Routes
│   │   │   ├── auth/              # Autenticação (NextAuth)
│   │   │   ├── payment/           # Processamento de pagamentos
│   │   │   ├── trips/             # Endpoints de viagens
│   │   │   └── user/              # Endpoints de usuário
│   │   ├── 📂 components/         # Componentes da página inicial
│   │   ├── 📂 trips/              # Páginas de viagens
│   │   ├── 📂 my-trips/           # Minhas reservas
│   │   └── 📂 about/              # Sobre
│   ├── 📂 components/             # Componentes compartilhados
│   │   ├── Button.tsx
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── ...
│   ├── 📂 lib/                    # Utilitários e helpers
│   │   ├── prisma.ts              # Cliente Prisma
│   │   └── seed.ts                # Seed do banco de dados
│   └── 📂 providers/              # Context Providers
│       ├── auth.tsx               # Provider de autenticação
│       └── toast.tsx              # Provider de notificações
├── 📂 prisma/
│   ├── schema.prisma              # Schema do banco de dados
│   ├── dev.db                     # Banco SQLite (dev)
│   └── 📂 migrations/             # Migrações do banco
├── 📂 public/                     # Assets estáticos
│   ├── logo.svg                   # Logo da Altavia
│   └── ...
└── 📄 Arquivos de configuração
```

---

## 🌐 Deploy

### Vercel (Recomendado)

O projeto está otimizado para deploy na **Vercel**:

1. **Conecte seu repositório** no [Vercel](https://vercel.com)
2. **Configure as variáveis de ambiente** no painel da Vercel
3. **Deploy automático** a cada push para a branch principal

### Variáveis de Ambiente na Vercel

Certifique-se de configurar todas as variáveis de ambiente no painel da Vercel:

- `DATABASE_URL` (para produção, use PostgreSQL ou outro banco)
- `NEXTAUTH_URL` (URL da sua aplicação em produção)
- `NEXTAUTH_SECRET`
- `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET`
- `STRIPE_SECRET_KEY` e `STRIPE_WEBHOOK_SECRET`

### Banco de Dados em Produção

Para produção, recomendamos usar **PostgreSQL** ou **MySQL** ao invés de SQLite:

```env
DATABASE_URL="postgresql://usuario:senha@host:5432/database"
```

---

## 📝 Licença

Este projeto é destinado para **uso interno/educacional**. Ajuste conforme sua necessidade.

---

<div align="center">

**Desenvolvido com ❤️ para Altavia**

[⬆ Voltar ao topo](#-altavia)

</div>

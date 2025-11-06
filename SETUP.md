# Guia de Configuração - Fullstack Week Trips

Este projeto requer algumas configurações antes de rodar. Siga os passos abaixo:

## 📋 Pré-requisitos

1. **Node.js** (versão 18 ou superior)
2. **PostgreSQL** (versão 12 ou superior)
3. **Conta no Google** (para autenticação OAuth - opcional)
4. **Conta no Stripe** (para pagamentos - opcional)

## 🚀 Passos para Rodar o Projeto

### 1. Instalar Dependências

```bash
npm install
```

### 2. Configurar Banco de Dados PostgreSQL

Você precisa ter um banco PostgreSQL rodando. Você pode:

**Opção A: PostgreSQL Local**

- Instale o PostgreSQL no seu sistema
- Crie um banco de dados:

```sql
CREATE DATABASE "fullstackweek-trips";
```

**Opção B: Docker (Recomendado - Mais Fácil)**

```bash
docker run --name postgres-trips -e POSTGRES_PASSWORD=senha123 -e POSTGRES_DB=fullstackweek-trips -p 5432:5432 -d postgres
```

**Opção C: Serviço Online Gratuito**

- Use [Supabase](https://supabase.com) (gratuito)
- Use [Neon](https://neon.tech) (gratuito)
- Use [Railway](https://railway.app) (gratuito)

### 3. Configurar Variáveis de Ambiente

Edite o arquivo `.env` com suas credenciais:

```env
# Database - Substitua com suas credenciais PostgreSQL
DATABASE_URL="postgresql://usuario:senha@localhost:5432/fullstackweek-trips?schema=public"

# NextAuth - Gere uma chave secreta aleatória
NEXTAUTH_SECRET="gere-uma-chave-secreta-longa-e-aleatoria-aqui"
NEXTAUTH_URL="http://localhost:3000"

# Google OAuth (opcional - para autenticação)
# Obtenha em: https://console.cloud.google.com/apis/credentials
GOOGLE_CLIENT_ID="seu-google-client-id"
GOOGLE_CLIENT_SECRET="seu-google-client-secret"

# Stripe (opcional - para pagamentos)
# Obtenha em: https://dashboard.stripe.com/apikeys
STRIPE_SECRET_KEY="sk_test_sua-chave-secreta"
STRIPE_WEBHOOK_SECRET_KEY="whsec_sua-webhook-secret"

# Host URL
HOST_URL="http://localhost:3000"
```

**Para gerar NEXTAUTH_SECRET:**

```bash
openssl rand -base64 32
```

### 4. Rodar Migrações do Banco de Dados

```bash
npx prisma migrate deploy
```

### 5. Popular o Banco com Dados de Exemplo (Opcional)

```bash
npx prisma db seed
```

### 6. Iniciar o Servidor de Desenvolvimento

```bash
npm run dev
```

O projeto estará disponível em: **http://localhost:3000**

## ⚠️ Notas Importantes

- **Autenticação Google**: O projeto funciona sem isso, mas algumas funcionalidades podem estar limitadas
- **Stripe**: O projeto funciona sem isso, mas pagamentos não funcionarão
- **Banco de Dados**: É **OBRIGATÓRIO** ter PostgreSQL configurado

## 🐛 Problemas Comuns

### Erro: "Environment variable not found: DATABASE_URL"

- Verifique se o arquivo `.env` existe e está na raiz do projeto
- Verifique se a URL do banco está correta

### Erro: "Can't reach database server"

- Verifique se o PostgreSQL está rodando
- Verifique se a porta 5432 está acessível
- Verifique usuário, senha e nome do banco no `.env`

### Erro nas migrações

- Certifique-se de que o banco de dados existe
- Verifique se você tem permissões para criar tabelas

## 📝 Scripts Disponíveis

- `npm run dev` - Inicia servidor de desenvolvimento
- `npm run build` - Build para produção
- `npm run start` - Inicia servidor de produção
- `npm run lint` - Verifica código
- `npx prisma studio` - Abre interface visual do banco de dados


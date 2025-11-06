## Altavia 

Aplicação web de reservas de viagens construída com Next.js 13 (App Router), Tailwind CSS, Prisma e NextAuth. Projeto personalizado para a marca Altavia.

### Tecnologias

- Next.js 13 (App Router)
- React 18
- TypeScript
- Tailwind CSS
- Prisma + SQLite (dev)
- NextAuth (Google OAuth)
- Stripe (pagamentos)

### Requisitos

- Node.js 18+
- yarn ou npm ou pnpm

### Configuração

1. Instale as dependências:

```bash
yarn
# ou npm i / pnpm i
```

2. Configure variáveis de ambiente em `.env` (crie se não existir):

```bash
DATABASE_URL="file:./dev.db"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="gerar-um-segredo-seguro"

GOOGLE_CLIENT_ID="sua-google-client-id"
GOOGLE_CLIENT_SECRET="seu-google-client-secret"

STRIPE_SECRET_KEY="sua-stripe-secret-key"
STRIPE_WEBHOOK_SECRET="seu-stripe-webhook-secret"
```

3. Gere o client do Prisma e rode as migrações (opcional, já há DB dev):

```bash
yarn prisma generate
yarn prisma migrate dev
```

### Desenvolvimento

```bash
yarn dev
```

Acesse `http://localhost:3000`.

### Scripts úteis

- `yarn dev`: inicia o servidor de desenvolvimento
- `yarn build`: build de produção
- `yarn start`: inicia em produção
- `yarn stripe:listen`: escuta webhooks do Stripe para `api/payment/success`

### Estrutura

- `src/app`: rotas, layouts e páginas
- `src/components`: componentes compartilhados
- `src/providers`: providers (auth, toast)
- `src/lib`: utilitários e seed
- `prisma`: schema e migrações
- `public`: assets estáticos (inclui `logo.png` da Altavia)

### Deploy

O projeto está pronto para deploy na Vercel. Configure as variáveis de ambiente na plataforma e faça deploy a partir do seu repositório do GitHub.

### Licença

Uso interno/educacional. Ajuste conforme sua necessidade.

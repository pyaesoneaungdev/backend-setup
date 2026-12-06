# Express + TypeScript + Prisma ORM 7 Backend Setup

## 1. လိုအပ်ချက်များ

- Node.js နဲ့ npm
- PostgreSQL (Option A အတွက်)
- Prisma Account (Option B အတွက်)


## 2. Project ဖန်တီးခြင်း

```bash
mkdir my-backend
cd my-backend
npm init -y
npm pkg set type="module"
```

## 3. Packages Install လုပ်ခြင်း

Production packages -

```bash
npm install express cors helmet morgan dotenv zod bcrypt jsonwebtoken @prisma/client@^7 @prisma/adapter-pg@^7 pg
```

Development packages -

```bash
npm install -D prisma@^7 typescript tsx @types/node @types/express @types/cors @types/morgan @types/pg @types/bcrypt @types/jsonwebtoken vitest supertest @types/supertest @faker-js/faker
```

## 4. TypeScript Setup

```bash
npx tsc --init
```

`tsconfig.json` မှာ အောက်ပါ Settings တွေ သတ်မှတ်ပါ။

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "sourceMap": true,
    "types": ["node"]
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

`package.json` ရဲ့ `scripts` ထဲမှာ ထည့်ပါ။

```json
{
  "dev": "tsx watch src/server.ts",
  "build": "tsc",
  "start": "node dist/server.js",
  "typecheck": "tsc --noEmit",
  "test": "vitest",
  "test:run": "vitest run",
  "prisma:generate": "prisma generate",
  "prisma:migrate": "prisma migrate dev",
  "prisma:deploy": "prisma migrate deploy",
  "prisma:studio": "prisma studio"
}
```

ရှိပြီးသား scripts တွေကို မဖျက်ဘဲ ပေါင်းထည့်ပါ။

## 5. Prisma 7 Initialize လုပ်ခြင်း

### Option A — Local PostgreSQL

ကိုယ့်စက်ထဲက PostgreSQL ကို အသုံးပြုရန်။

Ubuntu မှာ PostgreSQL စတင်ပါ။

```bash
sudo systemctl start postgresql
```

Database နဲ့ User မရှိသေးရင် ဖန်တီးပါ။

```bash
sudo -u postgres psql
```

```sql
CREATE USER my_app_user WITH PASSWORD 'your_password';
CREATE DATABASE my_app_db OWNER my_app_user;
ALTER USER my_app_user CREATEDB;
\q
```

Prisma Initialize လုပ်ပါ။

```bash
npx prisma init --datasource-provider postgresql --output ../generated/prisma
```

`.env` ထဲမှာ Local Database URL ထည့်ပါ။

```env
DATABASE_URL="postgresql://my_app_user:your_password@localhost:5432/my_app_db?schema=public"
PORT=4000
NODE_ENV=development
```

### Option B — Prisma Postgres + Prisma Console

Prisma ကနေ Cloud Database ဖန်တီးပြီး Prisma Console နဲ့ စီမံချင်ရင် ဒီ Command ကို သုံးပါ။

```bash
npx prisma init --db --output ../generated/prisma
```

ပြီးရင် -

1. Browser မှာ Prisma Account နဲ့ Sign in လုပ်ပါ။
2. Region ရွေးပါ။
3. Project Name ထည့်ပါ။
4. Prisma Postgres Database ဖန်တီးပါ။

CLI က `.env` ထဲမှာ Database URL ထည့်ပေးပါမယ်။ Prisma Console မှာလည်း Project နဲ့ Database ကို ကြည့်ရှုစီမံနိုင်ပါတယ်။

Prisma Console: https://console.prisma.io/

လိုအပ်ရင် Console ရဲ့ Connect နေရာက Pooled URL နဲ့ Direct URL ကို ယူပါ။

```env
DATABASE_URL="your-pooled-database-url"
DIRECT_URL="your-direct-database-url"
PORT=4000
NODE_ENV=development
```

- `DATABASE_URL` ကို Application ချိတ်ဆက်ဖို့ သုံးပါ။
- `DIRECT_URL` ကို Prisma CLI Migration အတွက် သုံးပါ။

> `--datasource-provider postgresql` က PostgreSQL Provider ကို Initialize လုပ်တာပါ။ `--db` က Prisma Postgres Cloud Database ကို ဖန်တီးတာပါ။ Command နှစ်ခုကို မပေါင်းပါနဲ့။

### 5.1 Prisma Config

Prisma 7.10+ မှာ `prisma7.config.ts` ကို Generate လုပ်နိုင်ပါတယ်။ `prisma.config.ts` လည်း Prisma 7 CLI က Support လုပ်ပါတယ်။ Config file တစ်ခုတည်းပဲ ထားပါ။

`prisma7.config.ts` (သို့) `prisma.config.ts` -

```ts
import "dotenv/config";
import { defineConfig } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  datasource: {
    url: process.env["DIRECT_URL"] ?? process.env["DATABASE_URL"],
  },
});
```

### 5.2 Prisma Schema

`prisma/schema.prisma` -

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}
```

## 6. Model ထည့်ပြီး Migration လုပ်ခြင်း

`prisma/schema.prisma` ထဲမှာ Model နှစ်ခု ထည့်ပါ။

```prisma
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  authorId  Int
  author    User     @relation(fields: [authorId], references: [id])
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

Schema စစ်ပြီး Migration လုပ်ပါ။

```bash
npx prisma validate
npx prisma migrate dev --name init
npx prisma generate
```

## 7. Prisma Client ချိတ်ဆက်ခြင်း

`src/config/database.ts` ဖိုင်ဖန်တီးပါ။

```ts
import "dotenv/config";
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../../generated/prisma/client.js";

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error("DATABASE_URL is not defined");
}

const adapter = new PrismaPg({ connectionString });

export const prisma = new PrismaClient({ adapter });
```

## 8. Express Server

`src/app.ts` -

```ts
import express from "express";
import cors from "cors";
import helmet from "helmet";
import morgan from "morgan";

const app = express();

app.use(helmet());
app.use(cors());
app.use(morgan("dev"));
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.get("/health", (_req, res) => {
  res.status(200).json({
    success: true,
    message: "API is running",
  });
});

export default app;
```

`src/server.ts` -

```ts
import "dotenv/config";
import app from "./app.js";

const PORT = Number(process.env.PORT) || 4000;

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

Run လုပ်ရန် -

```bash
npm run dev
```

## 9. Prisma Studio

Database Records တွေကို Browser မှာ ကြည့်ရှု၊ ပြင်ဆင်ရန် -

```bash
npx prisma studio
```

Prisma Studio က Local Browser GUI ဖြစ်ပါတယ်။ Local PostgreSQL နဲ့ Prisma Postgres နှစ်မျိုးလုံးကို အသုံးပြုနိုင်ပါတယ်။

**Prisma Studio နဲ့ Prisma Console မတူပါ။**

- Prisma Studio — Database Records တွေကို Browser မှာ စီမံရန်။
- Prisma Console — Prisma Project နဲ့ Prisma Postgres Cloud Database ကို စီမံရန်။

## 10. အသုံးများတဲ့ Commands

| Command | အသုံးပြုပုံ |
|---|---|
| `npx prisma validate` | Schema စစ်ရန် |
| `npx prisma generate` | Prisma Client ထုတ်ရန် |
| `npx prisma migrate dev --name init` | Migration ပြုလုပ်ရန် |
| `npx prisma migrate deploy` | Production Migration လုပ်ရန် |
| `npx prisma migrate status` | Migration အခြေအနေကြည့်ရန် |
| `npx prisma studio` | Prisma Studio ဖွင့်ရန် |
| `npm run dev` | Express Server Run ရန် |


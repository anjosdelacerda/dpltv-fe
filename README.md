# dpltv-fe

Frontend React do CaseCellShop. Consome a API do orquestrador de estoque (deployada no Railway).

## Stack

- React 18.2 + TypeScript 5.2
- Vite 5.0
- Material UI 5.15 (com Emotion)
- TanStack React Query 5.0
- Axios 1.6

## Pré-requisitos

- Node.js 18+ e npm

## Instalação

```bash
npm install
```

## Variáveis de ambiente

Copie o template e preencha:

```bash
cp .env.example .env
```

`.env`:

```
VITE_API_URL=https://dpltv-bk-production.up.railway.app
```

O valor **não** deve incluir `/api` no final — os paths das requisições (`/api/products`, `/api/checkout`) já trazem esse prefixo. Para apontar para um backend local, use `VITE_API_URL=http://localhost:3001`.

## Scripts

| Comando | O que faz |
|---|---|
| `npm run dev` | Sobe o dev server em `http://localhost:3000` (porta definida em [vite.config.ts](vite.config.ts)) |
| `npm run build` | Roda `tsc` e gera o build de produção em `dist/` |
| `npm run preview` | Serve o build de produção para inspeção local |

## Estrutura

```
src/
├── main.tsx              # entry point
├── App.tsx               # QueryClientProvider + StorePage
├── index.css
├── vite-env.d.ts
├── services/
│   ├── api.ts            # instância Axios com baseURL = VITE_API_URL
│   └── checkoutService.ts# hooks React Query (useProducts, useCheckout)
└── app/
    ├── components/
    │   ├── Navbar/
    │   ├── ProductCard/
    │   ├── CheckoutModal/
    │   └── CheckoutForm/
    └── views/
        ├── StorePage/
        └── CheckoutPage/
```

## API consumida

Endpoints usados pelo frontend:

| Método | Path | Hook |
|---|---|---|
| GET | `/api/products` | `useProducts()` |
| POST | `/api/checkout` | `useCheckout()` |

Backend em produção: `https://dpltv-bk-production.up.railway.app`.

## Build de produção

```bash
npm run build
```

Saída em `dist/`. Para publicar em qualquer host estático (Vercel, Netlify, Railway, S3+CloudFront, etc.), defina `VITE_API_URL` no ambiente de build antes de rodar `npm run build` — o Vite injeta o valor no bundle no momento do build, não em runtime.

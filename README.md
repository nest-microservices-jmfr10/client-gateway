# client-gateway

API gateway HTTP de la app de microservicios (productos y órdenes).

## Stack

- NestJS 11.2.9
- TypeScript 5.7.3
- RxJS 7.8.1
- Jest 30.0.0

## Arquitectura

- REST (prefijo `api`) → `ClientProxy` TCP → microservicios.
- Sin base de datos; `RpcCustomExceptionFilter` traduce errores.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/products/` | Endpoints que delegan a products-ms |
| `src/orders/` | Endpoints que delegan a orders-ms |
| `src/common/` | Paginación y filtro de errores RPC |
| `src/config/` | Env validado con Joi y tokens de servicios |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npm run start:dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `PORT`
- `PRODUCTS_MICROSERVICE_HOST`
- `PRODUCTS_MICROSERVICE_PORT`

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run build` | `nest build` |
| `npm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `npm start` | `nest start` |
| `npm run start:dev` | `nest start --watch` |
| `npm run start:debug` | `nest start --debug --watch` |
| `npm run start:prod` | `node dist/main` |
| `npm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `npm test` | `jest` |
| `npm run test:watch` | `jest --watch` |
| `npm run test:cov` | `jest --coverage` |
| `npm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `npm run test:e2e` | `jest --config ./test/jest-e2e.json` |

## Notas

- Arrancar products-ms y orders-ms antes.

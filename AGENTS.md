# AGENTS.md — client-gateway

API gateway HTTP de la app de microservicios (productos y órdenes).

## Stack

- NestJS 11.2.9
- TypeScript 5.7.3
- RxJS 7.8.1
- Jest 30.0.0

## Comandos

Gestor de paquetes: `npm`.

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

## Estructura

| Ruta | Contenido |
|---|---|
| `src/products/` | Endpoints que delegan a products-ms |
| `src/orders/` | Endpoints que delegan a orders-ms |
| `src/common/` | Paginación y filtro de errores RPC |
| `src/config/` | Env validado con Joi y tokens de servicios |

## Arquitectura

- REST (prefijo `api`) → `ClientProxy` TCP → microservicios.
- Sin base de datos; `RpcCustomExceptionFilter` traduce errores.

## Convenciones

- El gateway no tiene lógica de negocio: solo DTOs y envío de mensajes.

## Precauciones

- Arrancar products-ms y orders-ms antes.
- Variables de entorno: `PORT`, `PRODUCTS_MICROSERVICE_HOST`, `PRODUCTS_MICROSERVICE_PORT`. No versionar valores reales.

Más detalle en [README.md](./README.md).

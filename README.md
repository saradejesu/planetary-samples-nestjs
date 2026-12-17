# 🪐 Planetary Samples API

Servidor **NestJS** para la base científica de exploración planetaria. Cataloga **muestras geológicas y anomalías biológicas** y expone, sobre el mismo servicio de dominio:

- una **API REST** (`/api/samples`) con documentación interactiva en **Swagger** (`/docs`),
- una **API GraphQL** (`/graphql`) con esquema *code-first* y Apollo Sandbox,
- una **interfaz web** (`/`) para consultar, crear, editar y eliminar registros usando cualquiera de las dos APIs.

Taller de *Programación Orientada a Aspectos, GitFlow y Clean Code*.

## Índice

1. [Requisitos y puesta en marcha](#requisitos-y-puesta-en-marcha)
2. [Variables de entorno y privacidad](#variables-de-entorno-y-privacidad)
3. [Modelo de datos](#modelo-de-datos)
4. [API REST y Swagger](#api-rest-y-swagger)
5. [API GraphQL](#api-graphql)
6. [Interfaz web](#interfaz-web)
7. [Programación Orientada a Aspectos (AOP)](#programación-orientada-a-aspectos-aop)
8. [Documentación JSDoc](#documentación-jsdoc)
9. [Logs](#logs)
10. [Arquitectura del proyecto](#arquitectura-del-proyecto)
11. [Pruebas](#pruebas)
12. [GitFlow](#gitflow)

## Requisitos y puesta en marcha

- Node.js ≥ 20.12 y npm

```bash
git clone https://github.com/saradejesu/planetary-samples-nestjs.git
cd planetary-samples-nestjs
npm install
cp .env.example .env      # configurar variables locales/privadas (ignorado en Git)
npm run start:dev         # modo desarrollo con ts-node
# o bien:
npm run build && npm start
```

Al arrancar el servidor:

| Recurso | URL por defecto |
| --- | --- |
| Interfaz web | http://localhost:3000/ |
| API REST | http://localhost:3000/api/samples |
| Swagger UI (documentación REST) | http://localhost:3000/docs |
| API GraphQL / Apollo Sandbox | http://localhost:3000/graphql |

## Variables de entorno y privacidad

Toda configuración sensible o de privacidad (orígenes CORS, rutas expuestas, campos redactados en los logs, persistencia y puerto) se carga desde `.env` a través de [`src/config/env.config.ts`](src/config/env.config.ts). El archivo `.env` está excluido en `.gitignore` y nunca debe subirse al repositorio; use `.env.example` como plantilla.

| Variable | Por defecto | Descripción |
| --- | --- | --- |
| `NODE_ENV` | `development` | Entorno de ejecución (`development`, `production`, `test`) |
| `HOST` | `localhost` | Host usado para mostrar las URLs de arranque |
| `PORT` | `3000` | Puerto HTTP del servidor |
| `CORS_ORIGIN` | `http://localhost:3000` | Origen permitido para CORS (control de privacidad) |
| `SWAGGER_PATH` | `docs` | Ruta donde se expone Swagger UI |
| `GRAPHQL_PATH` | `/graphql` | Ruta del endpoint GraphQL |
| `GRAPHQL_INTROSPECTION` | `true` | Habilita o deshabilita la introspección de GraphQL |
| `LOG_LEVEL` | `debug` | Nivel máximo de logs (`fatal`, `error`, `warn`, `log`, `debug`, `verbose`) |
| `LOG_DIR` | `logs` | Directorio local donde se guardan `app.log` y `error.log` |
| `SENSITIVE_FIELDS` | `password,token,secret,authorization,apiKey` | Campos enmascarados automáticamente como `[REDACTED]` en los logs |
| `DATA_FILE` | `data/samples.json` | Archivo de persistencia (`:memory:` para ejecutar solo en memoria) |

## Modelo de datos

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `id` | UUID | Identificador único (generado por el servidor) |
| `title` | string (≤120) | Título de la muestra |
| `description` | string (≤1000) | Descripción detallada |
| `status` | enum | `Quarantined` (por defecto), `Scanning`, `Cataloged`, `Decommissioned` |
| `properties` | enum[] | Cualquier combinación de `Radioactive`, `Organic`, `Crystalline`, `Volatile` |
| `collectedAt` | fecha ISO 8601 | Fecha de recolección |
| `sector` | enum | `CraterNorte` (Cráter Norte), `SubsueloAlpha` (Subsuelo Alpha), `ZonaAbisal` (Zona Abisal) |
| `createdAt` / `updatedAt` | fecha ISO 8601 | Fechas de auditoría gestionadas por el servidor |

**Regla de negocio:** una muestra en estado `Decommissioned` es definitiva y no puede editarse (`409 Conflict`), aunque sí puede eliminarse.

## API REST y Swagger

- Controlador REST: [`src/samples/samples.controller.ts`](src/samples/samples.controller.ts) (`/api/samples`).
- Documentación interactiva **Swagger UI**: `http://localhost:3000/docs` (generada con `@nestjs/swagger` incluyendo esquemas de DTO, ejemplos y códigos de respuesta).

| Método | Ruta | Descripción | Códigos |
| --- | --- | --- | --- |
| `GET` | `/api/samples` | Lista muestras. Filtros opcionales: `status`, `sector`, `property`, `search` | 200, 400 |
| `GET` | `/api/samples/:id` | Obtiene una muestra por UUID | 200, 400, 404 |
| `POST` | `/api/samples` | Crea una muestra | 201, 400 |
| `PATCH` / `PUT` | `/api/samples/:id` | Edita una muestra (actualización parcial) | 200, 400, 404, 409 |
| `DELETE` | `/api/samples/:id` | Elimina y devuelve la muestra eliminada | 200, 400, 404 |

Ejemplos con `curl`:

```bash
# Crear
curl -X POST http://localhost:3000/api/samples -H 'Content-Type: application/json' -d '{
  "title": "Cristal bioluminiscente",
  "description": "Formación cristalina con emisión de luz pulsante",
  "properties": ["Crystalline", "Radioactive"],
  "collectedAt": "2026-12-10T08:30:00.000Z",
  "sector": "SubsueloAlpha"
}'

# Listar con filtros
curl 'http://localhost:3000/api/samples?status=Quarantined&sector=SubsueloAlpha&search=cristal'

# Editar
curl -X PATCH http://localhost:3000/api/samples/<id> -H 'Content-Type: application/json' -d '{"status":"Cataloged"}'

# Eliminar
curl -X DELETE http://localhost:3000/api/samples/<id>
```

## API GraphQL

- Resolver GraphQL: [`src/samples/samples.resolver.ts`](src/samples/samples.resolver.ts) (`POST /graphql`).
- Esquema generado *code-first* desde las entidades y DTOs, explorable en el **Apollo Sandbox** en `http://localhost:3000/graphql`.

| Operación | Tipo | Descripción |
| --- | --- | --- |
| `samples(filter: FilterSamplesDto)` | Query | Lista muestras con filtros opcionales |
| `sample(id: ID!)` | Query | Obtiene una muestra por ID |
| `createSample(input: CreateSampleDto!)` | Mutation | Crea una nueva muestra |
| `updateSample(id: ID!, input: UpdateSampleDto!)` | Mutation | Actualiza parcialmente una muestra |
| `removeSample(id: ID!)` | Mutation | Elimina y devuelve la muestra borrada |

```graphql
mutation {
  createSample(input: {
    title: "Alga abisal"
    description: "Organismo bioluminiscente"
    properties: [Organic, Volatile]
    collectedAt: "2026-12-11T14:00:00Z"
    sector: ZonaAbisal
  }) { id status sector }
}

query {
  samples(filter: { status: Quarantined, property: Organic }) {
    id title properties collectedAt
  }
}

mutation { updateSample(id: "<id>", input: { status: Scanning }) { id status } }
mutation { removeSample(id: "<id>") { id title } }
```

## Interfaz web

Disponible en `http://localhost:3000/` (`public/`). Permite listar, filtrar, crear, editar y eliminar muestras. El selector **“API a usar”** cambia en vivo entre **REST** y **GraphQL**, mostrando en la consola inferior la petición y respuesta crudas.

## Programación Orientada a Aspectos (AOP)

Las preocupaciones transversales están desacopladas de la lógica de negocio mediante decoradores, interceptores, filtros y pipes de NestJS:

| Aspecto | Implementación | Tipo de *advice* | Dónde se aplica |
| --- | --- | --- | --- |
| Log de ejecución, tiempos y privacidad | [`@LogExecution()`](src/common/aspects/decorators/log-execution.decorator.ts) | *Around* | Métodos de `SamplesService` |
| Trazabilidad de peticiones REST/GraphQL | [`LoggingInterceptor`](src/common/aspects/interceptors/logging.interceptor.ts) | *Around* | Global (`APP_INTERCEPTOR`) |
| Auditoría de operaciones de escritura | [`@Audit()`](src/common/aspects/decorators/audit.decorator.ts) + [`AuditInterceptor`](src/common/aspects/interceptors/audit.interceptor.ts) | *After returning / throwing* | Crear, editar y eliminar (REST y GraphQL) |
| Manejo centralizado de errores | [`AllExceptionsFilter`](src/common/aspects/filters/all-exceptions.filter.ts) | *After throwing* | Global (`APP_FILTER`) |
| Validación y transformación de entrada | `ValidationPipe` + `class-validator` | *Before* | Global (`APP_PIPE`) |

## Documentación JSDoc

Todo el código fuente (`src/` y `public/app.js`) está documentado en español usando etiquetas estándar **JSDoc** (`@param {tipo} nombre descripción`, `@returns {tipo}`, `@throws {Error}`, `@enum`).

## Logs

El logger [`FileLogger`](src/common/logger/file-logger.ts) escribe simultáneamente en consola (con colores) y en disco:

- `logs/app.log` — historial completo de todos los niveles activos.
- `logs/error.log` — únicamente errores críticos (`ERROR`) con su *stack trace*.

La carpeta `logs/` está ignorada en `.gitignore` y los campos declarados en `SENSITIVE_FIELDS` se redactan automáticamente como `[REDACTED]`.

## Arquitectura del proyecto

```
src/
├── main.ts                      # arranque, CORS, Swagger, archivos estáticos y FileLogger
├── app.module.ts                # configuración GraphQL y registro global de aspectos AOP
├── config/
│   └── env.config.ts            # carga centralizada de variables de entorno y privacidad
├── common/
│   ├── aspects/                 # decorators/, interceptors/, filters/, utils/
│   └── logger/file-logger.ts    # logger en consola y archivos en disco
└── samples/
    ├── dto/                     # CreateSampleDto, UpdateSampleDto, FilterSamplesDto
    ├── entities/sample.entity.ts
    ├── enums/sample.enums.ts
    ├── samples.controller.ts    # API REST + Swagger
    ├── samples.resolver.ts      # API GraphQL (Queries y Mutations)
    ├── samples.service.ts       # lógica de negocio
    └── samples.repository.ts    # persistencia (memoria + JSON)
public/                          # interfaz web (HTML, CSS y cliente JS con JSDoc)
test/                            # pruebas e2e REST y GraphQL
```

## Pruebas

```bash
npm test          # pruebas unitarias (servicio y aspecto @LogExecution)
npm run test:e2e  # pruebas de extremo a extremo (REST y GraphQL)
```

## GitFlow

Ramas principales: `main` (producción) y `develop` (integración), con desarrollo modular en ramas `feature/*` fusionadas mediante `--no-ff`, estabilización en `release/1.0.0` y etiqueta `v1.0.0`.

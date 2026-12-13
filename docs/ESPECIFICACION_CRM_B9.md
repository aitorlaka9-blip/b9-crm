# B9 CRM — Especificación funcional y técnica completa

> **Para quién es este documento:** cualquier desarrollador (interno o externo) que tenga que entender, mantener o **integrar este CRM dentro del CRM universal** de B9 (proyecto `github.com/benatsanz/b9-tracker`, TypeScript).
> Describe **todo** lo que hace el sistema, **quién lo usa**, **cómo está construido**, **qué reglas de negocio aplica** y **cómo portarlo** sin perder funcionalidad.

| | |
|---|---|
| **Producto** | B9 CRM — CRM interno de propuestas comerciales, clientes y renovaciones |
| **Empresa** | B9 Creative Studios, S.L. (agencia de contenido para redes sociales con estudio de grabación propio) |
| **Repositorio** | `github.com/aitorlaka9-blip/b9-crm` (privado, rama `main`) |
| **Producción** | `https://b9-crm-b9-studios.vercel.app` (dominio previsto: `https://crm.b9studios.com`, DNS pendiente) |
| **Estado** | En producción desde el 19/11/2026, con datos reales |
| **Versión del documento** | 1.0 — 13/12/2026 |
| **Datos de uso citados** | Verificados en producción el 20/11/2026 (ver §2.3) |

---

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Quién lo usa y cómo](#2-quién-lo-usa-y-cómo)
3. [Glosario del dominio](#3-glosario-del-dominio)
4. [Arquitectura](#4-arquitectura)
5. [Estructura del repositorio (archivo por archivo)](#5-estructura-del-repositorio-archivo-por-archivo)
6. [Modelo de datos](#6-modelo-de-datos)
7. [Reglas de negocio en la base de datos (triggers y funciones)](#7-reglas-de-negocio-en-la-base-de-datos-triggers-y-funciones)
8. [Seguridad, autenticación y roles](#8-seguridad-autenticación-y-roles)
9. [Funcionalidades, módulo a módulo](#9-funcionalidades-módulo-a-módulo)
10. [Referencia de endpoints HTTP](#10-referencia-de-endpoints-http)
11. [Catálogo de Server Actions](#11-catálogo-de-server-actions)
12. [Variables de entorno y secretos](#12-variables-de-entorno-y-secretos)
13. [Servicios externos e integraciones](#13-servicios-externos-e-integraciones)
14. [Datos cargados en producción y su procedencia](#14-datos-cargados-en-producción-y-su-procedencia)
15. [Guía de integración en el CRM universal (TypeScript)](#15-guía-de-integración-en-el-crm-universal-typescript)
16. [Desarrollo local, pruebas y verificación](#16-desarrollo-local-pruebas-y-verificación)
17. [Operación: despliegue, registros, copias, secretos](#17-operación-despliegue-registros-copias-secretos)
18. [Limitaciones conocidas, deuda técnica y decisiones de diseño](#18-limitaciones-conocidas-deuda-técnica-y-decisiones-de-diseño)
19. [Anexos](#19-anexos)

---

## 1. Resumen ejecutivo

### 1.1 Qué problema resuelve

B9 envía muchas propuestas comerciales (planes de contenido, podcast, anuncios, branding…) y no tenía un registro único de **qué se envió, a quién, por cuánto y qué pasó después**. El CRM:

1. **Registra cada propuesta** (a mano, arrastrando el PDF/Markdown, en bloque, desde una carpeta de Google Drive o **directamente desde Claude** mediante un conector MCP). Una IA (Claude, API de Anthropic) **lee el documento y rellena los datos**.
2. **Pregunta qué pasó con ella**: a los 7 días aparece el aviso "¿Qué ha pasado con esta propuesta?" y a los 30 días propone marcarla como "Sin respuesta".
3. **Si se acepta** → crea (o actualiza, si ya era cliente) la **ficha de cliente** con un **contrato**.
   **Si se deniega** → **obliga** a indicar categoría y comentario del motivo (regla impuesta en la base de datos).
4. **Gestiona las renovaciones**: 30, 15 y 7 días antes del fin de cada contrato avisa por la app y por email (a Dirección y al responsable comercial, incluidos los comerciales externos de ABX) con 4 acciones: *renovar igual*, *renovar con cambios*, *no renueva* (motivo obligatorio) y *posponer*.
5. **Muestra un panel** con MRR frente al objetivo de 50.000 €/mes, tasas de cierre y renovación, MRR en riesgo, motivos de rechazo y rendimiento por vendedor (interno vs ABX).
6. **Controla el acceso por roles**: Dirección (todo), Comercial (propuestas y clientes, sin Ajustes), Equipo (solo sus clientes asignados y **nunca importes**).

### 1.2 Cifras clave (20/11/2026)

| Métrica | Valor |
|---|---|
| MRR (facturación recurrente mensual) | **15.231 €/mes** (30 % del objetivo de 50.000 €) |
| Clientes con cuota activa | 13 |
| Clientes totales registrados (incl. bajas y trabajos puntuales de 2026) | 37 |
| Facturación 2026 importada de Holded | 88.387 € sin IVA en 65 facturas |
| Usuarios con acceso | 1 activo (Dirección) + 1 invitado (Comercial) |
| Personas en el equipo interno (asignables / destinatarios de avisos) | 13 B9 + 2 ABX + 1 canal "B9 Business (anuncios)" |

### 1.3 Funcionalidades en una tabla

| # | Funcionalidad | Dónde | Estado |
|---|---|---|---|
| F1 | Login con Google + invitación por email | `/login`, `/auth/*` | ✅ Producción (app de Google en modo prueba) |
| F2 | Propuestas: alta manual / edición / versiones A-B-final | `/propuestas/*` | ✅ |
| F3 | Extracción de datos con IA al subir PDF/MD | Formulario de propuesta | ✅ Verificado con clave real |
| F4 | Seguimiento 7 / 30 días | Lista, ficha, dashboard, comprobación diaria | ✅ |
| F5 | Aceptar → crea/actualiza cliente + contrato (+ descarta otras versiones) | Modal en ficha de propuesta | ✅ |
| F6 | Denegar con motivo obligatorio + recordatorio "volver a contactar" | Modal | ✅ |
| F7 | Ficha de cliente: contratos, responsables, notas, archivos, estado, historial | `/clientes/[id]` | ✅ |
| F8 | Renovaciones: aviso 30/15/7, 4 acciones, fecha de fin editable | Ficha de cliente + comprobación diaria | ✅ (emails simulados hasta configurar Resend) |
| F9 | Dashboard de KPIs | `/` | ✅ |
| F10 | Notificaciones en la app (campanita) | `/avisos` | ✅ |
| F11 | Emails de aviso (Resend) | Comprobación diaria | ⚠️ Código listo; falta `RESEND_API_KEY` y DNS del dominio |
| F12 | Comprobación diaria automática | `GET /api/cron/diario` (Vercel Cron 06:00 UTC) | ✅ |
| F13 | Importación en bloque desde carpeta local | `npm run importar` | ✅ |
| F14 | Entrada automática desde carpeta de Google Drive | Apps Script + `POST /api/ingesta` | ✅ Código listo; script de Google no instalado aún |
| F15 | **Conector de Claude (MCP)**: Claude sube las propuestas al CRM | `POST /api/mcp/[token]` | ✅ Verificado en producción |
| F16 | Roles y RLS (Dirección / Comercial / Equipo) | Base de datos + UI | ✅ Probado con usuarios de cada rol |
| F17 | Gestión de usuarios, equipo, servicios, objetivo | `/ajustes` | ✅ |
| F18 | Exportación a CSV (Excel-friendly) | `/api/export/*` | ✅ |

---

## 2. Quién lo usa y cómo

### 2.1 Personas y roles

| Persona | Empresa | Rol en el CRM | Cómo lo usa |
|---|---|---|---|
| **Aitor** (dueño) | B9 | **Dirección** (activo) | Usuario principal. Crea/recibe propuestas (sobre todo vía Claude), las marca aceptadas/denegadas, gestiona renovaciones, consulta el dashboard, administra Ajustes. Recibe todos los avisos y emails. |
| **Oier** | B9 | **Comercial** (invitado; entra cuando se le añada como usuario de prueba en Google) | Verá todas las propuestas, clientes e importes; no Ajustes. |
| Ana, Cristian, Cristian 2, Bea, Ricardo, Javi, Maider, Kiara | B9 | Sin acceso (fichas en *Equipo interno*) | Se asignan como **responsables internos** por cliente (director/a de contenido, guionista, filmmaker, community manager, editor/a, anuncios). Su función **varía por cliente**. Pueden recibir acceso con rol *Equipo* (verían solo sus clientes, sin importes). |
| **Iñaki** | ABX (empresa comercial externa) | Sin acceso (ficha en *Equipo interno*, con email) | Responsable comercial de Lorea Bihotz, Benta Berri y Drunkat (y de las futuras propuestas de Rosario y Ania). **Recibe los emails de renovación** de sus clientes. |
| **Raquel** | ABX | Sin acceso (ficha sin email aún) | Comercial de ABX. Pendiente: email y clientes. |
| **B9 Business (anuncios)** | Sociedad hermana (B9 Business & Digital Consulting) | Canal, no persona | Varios clientes contratan anuncios con esta sociedad y después contenido con B9; esas facturas van a nombre de la sociedad. Se usa como valor de "Vendida por". |
| **Claude** (asistente) | — | Cliente MCP | Cuando Aitor termina una propuesta en claude.ai, Claude llama a la herramienta `subir_propuesta_al_crm`. |
| **Vercel Cron** | — | Sistema | Lanza la comprobación diaria. |
| **Google Apps Script** (opcional) | — | Sistema | Envía al CRM los PDF de la carpeta "B9 · Propuestas CRM" de Drive. |

### 2.2 Recorridos principales (cómo se usa en el día a día)

1. **Propuesta nueva desde Claude (el flujo más usado):** Aitor prepara la propuesta en claude.ai → Claude llama al conector → el CRM la lee con IA, decide si es lead nuevo / nueva versión / upsell, la guarda como *Enviada · Por revisar* y notifica a Dirección → Aitor la revisa y pulsa "Está bien" o corrige.
2. **Seguimiento:** a los 7 días aparece en la lista, la ficha y el dashboard "¿Qué ha pasado con esta propuesta?" → *Aceptada / Denegada / Sigue en negociación*. A los 30 días, botón destacado *Sin respuesta*.
3. **Cierre:** *Aceptada* → modal (fecha de inicio, responsable comercial, responsables internos) → ficha de cliente. *Denegada* → modal con motivo obligatorio.
4. **Renovación:** la comprobación diaria abre el aviso a 30 días (email + campanita), recuerda a 15 y a 7 → en la ficha, una de las 4 acciones.
5. **Revisión semanal:** dashboard (MRR, cierre, motivos de rechazo, vendedores, renovaciones, recordatorios).

### 2.3 Volumen de datos en producción (20/11/2026)

| Tabla | Filas aprox. | Notas |
|---|---|---|
| `usuarios` | 1 | Aitor (Dirección). |
| `invitaciones` | 2 | Aitor (Dirección), Oier (Comercial). |
| `equipo` | 16 | 13 B9 (incl. Aitor y "B9 Business (anuncios)") + 2 ABX. |
| `clientes` | 37 | 14–15 activos, resto bajas y trabajos puntuales de 2026. |
| `contratos` | 38 | Uno por periodo; incluye un periodo histórico "renovado" (Asier Arteaga). |
| `propuestas` | 1 | Dezetaa (aceptada). Las propuestas históricas aún no se han importado (estaban en conversaciones de Claude). |
| `servicios` | 13 | Catálogo inicial. |
| `funciones_internas` | 6 | Catálogo inicial. |
| `motivos` | 1 | Baja de Home Rental (trabajo puntual terminado). |

---

## 3. Glosario del dominio

El código, la base de datos y la interfaz están **en español**. Tabla de equivalencias sugeridas si el CRM universal usa nombres en inglés:

| Término (ES, en el código) | Significado | Sugerencia EN |
|---|---|---|
| Oportunidad (`oportunidades`) | Agrupa todas las **versiones** de una propuesta para un mismo lead/cliente y necesidad. Guarda los datos de contacto. | `opportunity` / `deal` |
| Propuesta (`propuestas`) | Una **versión** concreta (A, B, final…) enviada. | `proposal` / `quote` |
| Versión | Etiqueta libre de la propuesta dentro de su oportunidad (`A`, `B`, `final`…). Única por oportunidad. | `version` |
| Cliente (`clientes`) | Empresa que ha aceptado al menos una propuesta (o importada como cliente). | `client` / `account` |
| Contrato (`contratos`) | Un **periodo** contratado (plan, importe mensual, único, inicio, fin). Cada renovación crea un contrato nuevo encadenado. | `contract` / `subscription_period` |
| Importe mensual | Cuota recurrente sin IVA (€). Suma = MRR. | `monthly_amount` |
| Importe único | Pago único (setup, producción, branding…) sin IVA. | `one_off_amount` |
| MRR | Suma de importes mensuales de contratos **en vigor** de clientes que pagan. | `mrr` |
| Motivo (`motivos`) | Razón de rechazo, no renovación o baja. Siempre categoría + comentario. | `reason` / `loss_reason` |
| Aviso de renovación (`avisos_renovacion`) | Estado de los avisos 30/15/7 y de la acción tomada por contrato. | `renewal_notice` |
| Recordatorio (`recordatorios`) | Tarea con fecha (p. ej. "volver a contactar"). | `reminder` / `task` |
| Notificación (`notificaciones`) | Aviso en la campanita de un usuario. | `notification` |
| Equipo (`equipo`) | Personas de B9/ABX asignables y destinatarias de emails; **no necesitan login**. | `team_member` |
| Usuario (`usuarios`) | Persona con login (enlazada a `auth.users`). | `user` |
| Funciones internas | Roles por cliente (guionista, filmmaker…). | `client_roles` |
| Dirección / Comercial / Equipo | Roles de acceso. | `admin` / `sales` / `staff` |
| ABX | Empresa comercial externa que vende servicios de B9 a comisión. | `abx` (canal externo) |
| Upsell / Renovación | Tipos de propuesta a un cliente existente. | `upsell` / `renewal` |
| Baja / Baja programada | Cliente que deja de serlo / que lo dejará en una fecha. | `churned` / `churn_scheduled` |
| Trabajo puntual | Cliente sin cuota (solo importe único). Se registra con estado `baja`. | `one_off_client` |

---

## 4. Arquitectura

### 4.1 Stack

| Capa | Tecnología | Versión |
|---|---|---|
| Framework web | **Next.js** (App Router, Server Components, Server Actions, Route Handlers, Middleware) | 15.5.29 |
| UI | React 19.1, **Tailwind CSS 4** (utilidades propias `@utility` en `globals.css`), iconos `lucide-react` | — |
| Lenguaje | **TypeScript 5** (estricto, `tsc --noEmit` limpio) | — |
| Base de datos | **Supabase Postgres** (RLS, funciones PL/pgSQL, triggers, vistas `security_invoker`) | Proyecto `bnrjuydxtknihghkslil`, región `eu-central-1` (Frankfurt) |
| Autenticación | **Supabase Auth** con proveedor **Google OAuth** (email/contraseña desactivado en producción) | — |
| Archivos | **Supabase Storage** (buckets privados `propuestas`, `clientes`, URLs firmadas 1 h) | — |
| IA | **API de Anthropic** con `@anthropic-ai/sdk` 1.9, modelo `claude-opus-5-5`, salida estructurada con **Zod 4** (`betaZodOutputFormat`) y *fallbacks* de servidor | — |
| Email | **Resend** (REST, sin SDK) | — |
| Hosting | **Vercel** (proyecto `b9-crm`, equipo `b9-studios`, región de funciones `fra1`, **Vercel Cron**) | Plan Hobby |
| Integraciones | Conector **MCP** propio para Claude; **Google Apps Script** para Drive | — |
| Scripts | `tsx` (importación), Node 22 | — |

### 4.2 Diagrama de componentes

```mermaid
flowchart LR
  subgraph Usuarios
    A[Navegador / móvil<br/>Dirección · Comercial · Equipo]
    C[Claude (claude.ai)<br/>conector MCP]
    G[Google Apps Script<br/>carpeta de Drive]
    CR[Vercel Cron<br/>06:00 UTC]
    CLI[Script de importación<br/>npm run importar]
  end
  subgraph Vercel["Vercel · Next.js 15 (fra1)"]
    MW[middleware.ts<br/>sesión + rutas públicas]
    UI[Páginas App Router<br/>Server Components]
    SA[Server Actions]
    API1[/api/ingesta/]
    API2[/api/mcp/[token]/]
    API3[/api/cron/diario/]
    API4[/api/export/*/]
    LIB[lib: extraccion · ingesta · diario · email]
  end
  subgraph Supabase["Supabase (Frankfurt)"]
    AUTH[Auth + Google]
    DB[(Postgres<br/>RLS · triggers · RPC)]
    ST[(Storage<br/>propuestas · clientes)]
  end
  ANT[API Anthropic<br/>claude-opus-5-5]
  RS[Resend]
  A --> MW --> UI --> SA --> DB
  UI --> ST
  A -->|OAuth| AUTH
  C --> API2 --> LIB
  G --> API1 --> LIB
  CR --> API3 --> LIB
  CLI --> LIB
  LIB --> ANT
  LIB --> DB
  LIB --> ST
  LIB --> RS
```

### 4.3 Principios de diseño

- **Las reglas de negocio críticas viven en la base de datos**, no solo en la interfaz: no se puede denegar sin motivo, aceptar es atómico (una función PL/pgSQL), la fecha de fin se calcula sola, las bajas exigen motivo. Así, **cualquier cliente** (UI, script, conector, otro CRM) respeta las mismas reglas.
- **Seguridad por filas (RLS)**: el rol *Equipo* no puede leer importes **aunque llame a la API directamente**, porque los importes viven en tablas (`contratos`, `propuestas`) a las que su rol no tiene acceso.
- **Idempotencia** en todo lo automático: hash SHA-256 de cada archivo (no hay propuestas duplicadas), clave única por notificación y por email (la comprobación diaria puede ejecutarse varias veces sin duplicar nada).
- **El servidor es la única parte que habla con la IA y con los servicios con secreto** (Anthropic, Resend, `service_role`). El navegador solo usa la clave pública `anon` + sesión del usuario (sujeta a RLS).
- **Todo en español y móvil primero** (barra de navegación inferior en móvil, modales tipo *bottom sheet*, sin desbordamiento horizontal: verificado a 390 px).

### 4.4 Entornos

| Entorno | Base de datos | Web | Notas |
|---|---|---|---|
| Producción | Supabase `bnrjuydxtknihghkslil` | Vercel `prj_QoRvMGIIUhy8Te64riIEZo9x1X12` (equipo `team_p86ozt99t0zcLt2VXQ64sTI5`), alias `b9-crm-b9-studios.vercel.app` | Despliegue automático en cada push a `main`. |
| Previews | La misma de producción (⚠️ no hay base de datos de staging) | URLs de preview de Vercel, protegidas por *Vercel Authentication* | Ver §18. |
| Local | `supabase start` (Docker) + `scripts/datos-demo.mjs` | `npm run dev` | Login de pruebas con email/contraseña (`NEXT_PUBLIC_DEV_LOGIN=1`). |

---

## 5. Estructura del repositorio (archivo por archivo)

```
b9-crm/
├── src/
│   ├── middleware.ts                       Sesión de Supabase en cada petición, rutas públicas, 404 para descubrimiento OAuth
│   ├── app/
│   │   ├── layout.tsx                      HTML raíz (lang="es"), metadatos, viewport
│   │   ├── globals.css                     Tailwind 4 + utilidades propias (input, label, btn-*, tarjeta) + color "marca"
│   │   ├── login/page.tsx · actions.ts     Pantalla de login (Google + login de pruebas solo en local)
│   │   ├── auth/callback/route.ts          Intercambio del código OAuth por sesión
│   │   ├── auth/salir/route.ts             POST: cerrar sesión
│   │   ├── auth/sin-acceso/route.ts        Cierra la sesión de cuentas no invitadas y vuelve al login con aviso
│   │   ├── (app)/layout.tsx                Layout autenticado: exige usuario activo, cuenta notificaciones sin leer, navegación
│   │   ├── (app)/page.tsx                  Dashboard (Inicio)
│   │   ├── (app)/acciones-inicio.ts        Server actions: completar recordatorio, objetivo MRR, notificaciones
│   │   ├── (app)/propuestas/page.tsx       Lista de propuestas agrupadas por oportunidad, filtros, aviso de seguimiento
│   │   ├── (app)/propuestas/nueva/page.tsx Alta (lead nuevo / otra versión / cliente actual / renovación con cambios)
│   │   ├── (app)/propuestas/[id]/page.tsx  Ficha de propuesta: datos, versiones, acciones de estado, motivos, historial
│   │   ├── (app)/propuestas/[id]/editar/page.tsx  Edición
│   │   ├── (app)/propuestas/actions.ts     guardar, cambiar estado, eliminar, aceptar, denegar, marcar revisada
│   │   ├── (app)/propuestas/extraer.ts     Server action: extracción con IA del archivo recién subido
│   │   ├── (app)/clientes/page.tsx         Lista de clientes con MRR, próximo fin y filtros
│   │   ├── (app)/clientes/[id]/page.tsx    Ficha de cliente (contratos, renovación, propuestas, notas, archivos, responsables)
│   │   ├── (app)/clientes/actions.ts       Contacto, estado, responsables, notas, archivos, baja, 4 acciones de renovación, fecha de fin
│   │   ├── (app)/avisos/page.tsx           Notificaciones del usuario
│   │   ├── (app)/ajustes/page.tsx · actions.ts  Usuarios/roles/invitaciones, conector Claude, objetivo, equipo, servicios
│   │   └── api/
│   │       ├── cron/diario/route.ts        GET protegido con CRON_SECRET → comprobación diaria
│   │       ├── ingesta/route.ts            POST protegido con INGESTA_SECRET → alta automática (Drive)
│   │       ├── mcp/[token]/route.ts        Conector MCP para Claude (JSON-RPC sobre HTTP)
│   │       ├── export/propuestas/route.ts  CSV de propuestas
│   │       └── export/clientes/route.ts    CSV de clientes
│   ├── components/
│   │   ├── navegacion.tsx                  Barra lateral (escritorio) / barra inferior (móvil), filtrada por rol, contador de avisos
│   │   ├── ui.tsx                          EtiquetaEstado, Cabecera, Vacio
│   │   ├── formulario-propuesta.tsx        Formulario completo de propuesta + integración con la extracción IA
│   │   ├── subida-archivo.tsx              Arrastrar/soltar PDF/MD, SHA-256 en el navegador, subida a Storage
│   │   ├── aviso-seguimiento.tsx           Bloque "¿Qué ha pasado con estas propuestas?"
│   │   ├── acciones-estado.tsx             Botones de estado en la ficha de propuesta + apertura de modales
│   │   ├── modales-propuesta.tsx           Modales Aceptar / Denegar
│   │   ├── cliente-ui.tsx                  Componentes cliente de la ficha (estado, baja, renovación, fecha fin, contacto, responsables, archivos)
│   │   ├── modal.tsx                       Modal accesible (Escape, bloqueo de scroll, bottom sheet en móvil)
│   │   ├── graficos.tsx                    Barras horizontales (motivos de rechazo) con tooltip y vista de tabla
│   │   └── copiar.tsx                      Botón copiar al portapapeles
│   └── lib/
│       ├── supabase/server.ts              createClient (cookies, RLS del usuario) y createAdminClient (service_role)
│       ├── supabase/client.ts              Cliente del navegador
│       ├── sesion.ts                       usuarioActual() (cacheado por petición) y exigirRol(...roles)
│       ├── etiquetas.ts                    Enums de UI, etiquetas y colores, formato €, fechas (zona Europe/Madrid)
│       ├── opciones.ts                     Catálogos para el formulario (servicios, equipo, oportunidades, clientes)
│       ├── extraccion.ts                   Lectura de propuestas con Claude (esquema Zod, prompt, fallbacks)
│       ├── ingesta.ts                      Mapeo de datos IA → formulario, detección de cliente/versión, alta, subida, notificación
│       ├── diario.ts                       Comprobación diaria (renovaciones, bajas, seguimiento, recordatorios, resumen)
│       ├── email.ts                        Envío con Resend, idempotencia, plantilla HTML
│       └── csv.ts                          Generación de CSV (BOM + punto y coma)
├── supabase/
│   ├── config.toml                         Configuración de Supabase local
│   ├── migrations/                         7 migraciones (ver §6 y §7)
│   └── instalar.sql                        Todas las migraciones concatenadas (generado con `npm run sql-instalacion`)
├── scripts/
│   ├── importar.ts                         Importación en bloque (tsx)
│   ├── datos-demo.mjs                      Datos de ejemplo (solo local; se niega a ejecutarse contra un host remoto)
│   └── sql-instalacion.mjs                 Genera supabase/instalar.sql
├── integraciones/drive-propuestas.gs       Google Apps Script de la carpeta de Drive
├── docs/capturas/                          Capturas de cada fase
├── vercel.json                             Región fra1 + cron diario
├── .env.example                            Plantilla de variables (sin valores)
└── README.md                               Guía de instalación y despliegue para no técnicos
```

Scripts de `package.json`: `dev`, `build`, `start`, `lint`, `importar` (`tsx --env-file=.env.local scripts/importar.ts`), `sql-instalacion`.

---

## 6. Modelo de datos

Esquema `public` de Postgres. Todas las tablas tienen **RLS activado** (§8). Claves primarias `uuid` (`gen_random_uuid()`) salvo indicación. Fechas sin hora en `date`; marcas temporales en `timestamptz`.

### 6.1 Diagrama entidad-relación

```mermaid
erDiagram
  usuarios ||--o| equipo : "usuario_id (opcional)"
  equipo ||--o{ cliente_responsables : persona
  funciones_internas ||--o{ cliente_responsables : funcion
  clientes ||--o{ cliente_responsables : tiene
  equipo ||--o{ clientes : "responsable_comercial_id"
  clientes ||--o{ oportunidades : "cliente_id (upsell/renovación)"
  oportunidades ||--|{ propuestas : versiones
  propuestas ||--o{ propuesta_servicios : incluye
  servicios ||--o{ propuesta_servicios : ""
  propuestas ||--o{ propuesta_eventos : historial
  equipo ||--o{ propuestas : "preparada_por / vendida_por"
  clientes ||--o{ contratos : periodos
  propuestas ||--o{ contratos : origina
  contratos ||--o| contratos : "contrato_anterior_id"
  propuestas }o--o| contratos : "contrato_renovado_id"
  contratos ||--o| avisos_renovacion : aviso
  propuestas ||--o{ motivos : rechazo
  contratos ||--o{ motivos : no_renovacion
  clientes ||--o{ motivos : baja
  clientes ||--o{ notas : ""
  clientes ||--o{ archivos : ""
  usuarios ||--o{ notificaciones : ""
  usuarios ||--o{ recordatorios : asignado_a
```

### 6.2 Tipos enumerados

| Enum | Valores | Uso |
|---|---|---|
| `rol_usuario` | `direccion`, `comercial`, `equipo` | Rol de acceso |
| `estado_propuesta` | `borrador`, `enviada`, `en_negociacion`, `aceptada`, `denegada`, `sin_respuesta`, `descartada_otra_version` | Ver máquina de estados §9.2.6 |
| `tipo_propuesta` | `nueva`, `upsell`, `renovacion` | |
| `vendedor_tipo` | `interno`, `abx` | Se deriva de `equipo.empresa` de quien vende |
| `estado_cliente` | `onboarding`, `activo`, `en_pausa`, `baja_programada`, `baja` | |
| `tipo_motivo` | `rechazo_propuesta`, `no_renovacion`, `baja` | |
| `categoria_motivo` | `precio`, `timing`, `no_encaja`, `competencia`, `interno`, `sin_respuesta`, `resultados_insuficientes`, `presupuesto`, `otro` | Las dos últimas antes de `otro` solo para no renovación/baja |
| `estado_renovacion` | `vigente`, `aviso_abierto`, `en_negociacion`, `pospuesto`, `renovado`, `no_renueva` | Estado del contrato respecto a su renovación |

Etiquetas de interfaz (en `src/lib/etiquetas.ts`): *Borrador, Enviada, En negociación, Aceptada, Denegada, Sin respuesta, Descartada por otra versión*; categorías: *Precio, Timing / no es el momento, No encaja el servicio, Se fue con la competencia, Lo hace internamente, Sin respuesta, Otro, Resultados insuficientes, Problema de presupuesto*.

### 6.3 Tablas

#### `usuarios` — personas con login
| Columna | Tipo | Restricciones / defecto | Descripción |
|---|---|---|---|
| `id` | uuid | PK, FK → `auth.users(id)` ON DELETE CASCADE | Mismo id que el usuario de Supabase Auth |
| `nombre` | text | not null | Nombre de Google (`full_name`/`name`) o parte local del email |
| `email` | text | not null, unique | En minúsculas |
| `rol` | rol_usuario | not null, def. `equipo` | |
| `activo` | boolean | not null, def. `false` | Solo los activos pueden usar la app |
| `created_at` | timestamptz | def. now() | |

Se rellena **automáticamente** con el trigger `on_auth_user_created` (§7.1). Trigger `usuarios_proteger`: nadie puede cambiarse su propio rol ni desactivarse.

#### `invitaciones` — quién puede entrar y con qué rol
| Columna | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `email` | text | PK | Email exacto de la cuenta de Google |
| `rol` | rol_usuario | not null | Rol que tendrá al entrar |
| `created_at` | timestamptz | def. now() | |

#### `equipo` — personas asignables (B9 y ABX), no necesitan login
| Columna | Tipo | Restricciones / defecto | Descripción |
|---|---|---|---|
| `id` | uuid | PK | |
| `nombre` | text | not null | |
| `email` | text | null | Destino de los emails de renovación si es responsable comercial |
| `usuario_id` | uuid | FK → usuarios ON DELETE SET NULL | Enlace con su login (se enlaza solo por email) |
| `empresa` | text | not null, def. `b9`, check in (`b9`,`abx`) | |
| `activo` | boolean | def. true | Los inactivos no aparecen en desplegables |
| `created_at` | timestamptz | | |

#### `funciones_internas` — catálogo de funciones por cliente
`id` uuid PK · `nombre` text unique · `orden` int. Valores iniciales: Director/a de contenido (10), Guionista (20), Filmmaker (30), Community manager (40), Editor/a (50), Anuncios (60).

#### `servicios` — catálogo de servicios
`id` uuid PK · `nombre` text unique · `orden` int · `activo` bool. Valores iniciales: Gestión de redes, Grabación en estudio, Podcast, Reels, YouTube, VSL, Anuncios Meta, Anuncios Google, Branding, Web, UGC, Entrevistas, Eventos. La IA solo puede elegir entre los **activos**.

#### `clientes`
| Columna | Tipo | Restricciones / defecto | Descripción |
|---|---|---|---|
| `id` | uuid | PK | |
| `empresa` | text | not null | Nombre comercial (p. ej. "Drunkat (Okey Okao Soluciones Online)") |
| `nombre_contacto`, `sector`, `email`, `telefono`, `instagram` | text | null | `instagram` sin @ |
| `estado` | estado_cliente | def. `onboarding` | |
| `fecha_alta` | date | def. current_date | "Cliente desde" |
| `fecha_baja` | date | null | Fecha efectiva o programada de baja |
| `responsable_comercial_id` | uuid | FK → **equipo** ON DELETE SET NULL | Recibe los avisos de renovación (puede ser de ABX) |
| `notas` | text | null | Notas generales (p. ej. procedencia de los datos) |
| `created_at`, `updated_at` | timestamptz | trigger `set_updated_at` | |

Trigger `clientes_control_baja`: no se puede pasar a `baja` (salvo desde `baja_programada`) sin un motivo `baja` o `no_renovacion` del cliente.

#### `cliente_responsables` — quién hace qué en cada cliente
PK (`cliente_id`, `funcion_id`) · `persona_id` → equipo. Una persona por función y cliente; una persona puede tener funciones distintas en clientes distintos.

#### `oportunidades` — agrupador de versiones + datos de contacto del lead
| Columna | Tipo | Descripción |
|---|---|---|
| `id` | uuid PK | |
| `empresa` | text not null | |
| `nombre_contacto`, `sector`, `email`, `telefono`, `instagram` | text | Datos del lead (se heredan al cliente al aceptar) |
| `cliente_id` | uuid FK → clientes | Si la oportunidad es de un cliente existente (upsell/renovación) o tras aceptar |
| `created_by` | uuid FK → usuarios | |
| `created_at`, `updated_at` | timestamptz | |

#### `propuestas` — cada versión enviada
| Columna | Tipo | Restricciones / defecto | Descripción |
|---|---|---|---|
| `id` | uuid | PK | |
| `oportunidad_id` | uuid | not null, FK ON DELETE CASCADE | |
| `version` | text | not null, def. `A`; **unique (oportunidad_id, version)** | |
| `tipo` | tipo_propuesta | def. `nueva` | |
| `titulo_plan` | text | not null | "Content Pro", "Lead Boost"… |
| `importe_mensual` | numeric(10,2) | ≥ 0, def. 0 | € sin IVA |
| `importe_unico` | numeric(10,2) | ≥ 0, def. 0 | |
| `duracion_meses` | int | > 0, null | Obligatoria para aceptar |
| `fecha_envio` | date | null | Se pone hoy al pasar a `enviada` si estaba vacía |
| `preparada_por` | uuid | FK → equipo | Persona de B9 |
| `vendida_por` | uuid | FK → equipo | Persona B9/ABX o "B9 Business (anuncios)" |
| `vendida_por_tipo` | vendedor_tipo | def. `interno` | Derivado de la empresa del vendedor |
| `vendida_por_nombre` | text | null | Texto libre si la IA leyó un vendedor que no está en el equipo |
| `estado` | estado_propuesta | def. `borrador` | |
| `fecha_decision` | timestamptz | null | Se rellena al pasar a un estado cerrado |
| `archivo_path`, `archivo_nombre` | text | null | Ruta en el bucket `propuestas` |
| `archivo_hash` | text | **índice único parcial** (no nulos) | SHA-256 del archivo → evita duplicados |
| `extraccion_ia` | jsonb | null | Respuesta completa de la IA + modelo + fecha |
| `contrato_renovado_id` | uuid | FK → contratos | Solo en propuestas de renovación con cambios |
| `revisada` | boolean | def. true | `false` si la creó un proceso automático (importación/Drive/Claude) |
| `origen` | text | def. `manual`, check in (`manual`,`importacion`,`drive`,`claude`) | |
| `notas` | text | | |
| `created_by` | uuid | FK → usuarios | |
| `created_at`, `updated_at` | timestamptz | | |

Índice `propuestas_estado_idx (estado, fecha_envio)`.

#### `propuesta_servicios`
PK (`propuesta_id`, `servicio_id`); `servicio_id` ON DELETE RESTRICT.

#### `propuesta_eventos` — historial de estados
`id` bigint identity · `propuesta_id` · `estado_anterior` (null al crear) · `estado_nuevo` · `usuario_id` (`auth.uid()`) · `comentario` · `created_at`. Lo escribe el trigger `propuestas_log_estado`.

#### `contratos` — un periodo contratado
| Columna | Tipo | Restricciones / defecto | Descripción |
|---|---|---|---|
| `id` | uuid | PK | |
| `cliente_id` | uuid | not null, FK CASCADE | |
| `propuesta_id` | uuid | FK SET NULL | Propuesta que lo originó (si existe) |
| `contrato_anterior_id` | uuid | FK → contratos | Encadena periodos renovados |
| `titulo_plan` | text | not null | |
| `importe_mensual`, `importe_unico` | numeric(10,2) | def. 0 | Puntual ⇒ mensual 0 |
| `duracion_meses` | int | not null, > 0 | |
| `fecha_inicio` | date | not null | |
| `fecha_fin` | date | not null | **Calculada** = inicio + duración (trigger), salvo `fecha_fin_editada` |
| `fecha_fin_editada` | boolean | def. false | Si es `true`, el trigger respeta la fecha manual |
| `estado_renovacion` | estado_renovacion | def. `vigente` | |
| `created_at`, `updated_at` | timestamptz | | |

Índice parcial `contratos_fin_idx (fecha_fin) where estado_renovacion <> 'renovado'`.

#### `motivos` — rechazo, no renovación, baja
`id` · `tipo` · `propuesta_id` · `contrato_id` · `cliente_id` · `categoria` (not null) · `comentario` (not null, **check `length(trim(comentario)) > 0`**) · `recontactar_el` date · `created_by` · `created_at`.
Check de coherencia: `rechazo_propuesta` exige `propuesta_id`; `no_renovacion` exige `contrato_id`; `baja` exige `cliente_id`.

#### `avisos_renovacion` — 1 a 1 con contrato
`contrato_id` (unique) · `abierto_at` · `aviso_30_at`, `aviso_15_at`, `aviso_7_at` (cuándo se envió cada aviso) · `pospuesto_hasta` date · `ultimo_aviso_pospuesto_at` · `accion` (check: `renovar_igual`, `renovar_con_cambios`, `no_renueva`, `posponer`) · `gestionado_por` · `gestionado_at`.

#### `recordatorios`
`tipo` (check: `recontactar`, `seguimiento`, `renovacion`, `otro`) · `fecha` date · `titulo` · `oportunidad_id` · `propuesta_id` · `cliente_id` · `asignado_a` → usuarios · `completado_at` · `created_at`.

#### `notificaciones`
`usuario_id` (not null) · `tipo` (`renovacion`, `seguimiento`, `recordatorio`, `propuesta_nueva`, `importacion`) · `titulo` · `cuerpo` · `enlace` (ruta interna) · `clave` · `leida_at` · `created_at`. **unique (usuario_id, clave)** → idempotencia.

#### `notas`
`cliente_id` / `oportunidad_id` (al menos uno) · `autor_id` · `texto` · `created_at`.

#### `archivos` — archivos del cliente
`cliente_id` · `tipo` (check: `contrato`, `propuesta`, `factura`, `otro`) · `nombre` · `path` (bucket `clientes`, primera carpeta = id del cliente) · `subido_por` · `created_at`.

#### `configuracion`
`clave` text PK · `valor` jsonb. Única clave hoy: `objetivo_mrr` = `50000`.

#### `emails_enviados` — registro e idempotencia de emails
`id` bigint identity · `clave` **unique** · `destinatarios` text[] · `asunto` · `estado` (check: `enviado`, `simulado`, `error`) · `error` · `created_at`.

### 6.4 Vistas (con `security_invoker = true`, respetan RLS)

**`v_propuestas`** = `propuestas.*` + de la oportunidad: `empresa, nombre_contacto, sector, email, telefono, instagram, cliente_id` + `preparada_por_nombre` + `vendedor_nombre` (`coalesce(equipo.nombre, vendida_por_nombre)`) + `dias_desde_envio` (`current_date - fecha_envio`) + `servicios` (array de nombres ordenado por `servicios.orden`) + `num_versiones` (propuestas de la misma oportunidad).

**`v_contratos`** = `contratos.*` + `empresa`, `estado_cliente`, `responsable_comercial_id` + `dias_para_fin` (`fecha_fin - current_date`) + `pospuesto_hasta` (del aviso) +
- **`renovacion_pendiente`** = `estado_renovacion in (vigente, aviso_abierto, pospuesto, en_negociacion)` **y** `dias_para_fin <= 30` **y** (no está pospuesto **o** `pospuesto_hasta` es nulo o ya ha llegado).
- **`en_vigor`** (cuenta para el MRR) = `fecha_inicio <= hoy` **y** (`fecha_fin > hoy` **o** `estado_renovacion in (vigente, aviso_abierto, pospuesto, en_negociacion)`). Es decir: un contrato cuenta mientras está en su periodo, **aunque ya esté marcado como renovado**, y sigue contando si venció sin que se haya decidido la renovación.

### 6.5 Almacenamiento (Supabase Storage)

| Bucket | Público | Límite | Tipos | Ruta | Quién accede |
|---|---|---|---|---|---|
| `propuestas` | No | 30 MB | pdf, markdown, texto, octet-stream | `{año}/{hash[0:12]}_{nombre_saneado}` | Dirección y Comercial |
| `clientes` | No | 50 MB | cualquiera | `{cliente_id}/{timestamp}_{nombre}` | Dirección/Comercial (todo); Equipo: solo lectura de sus clientes |

Los archivos se sirven con **URLs firmadas de 1 hora** generadas en el servidor.

---

## 7. Reglas de negocio en la base de datos (triggers y funciones)

Todas las funciones de negocio son **PL/pgSQL**, se llaman desde la app con `supabase.rpc(nombre, params)` y son `security invoker` (se ejecutan con los permisos del usuario, por lo que RLS sigue aplicando) salvo que se indique `security definer`. **Todas comprueban el rol al principio** (`es_comercial_o_direccion()` o `es_direccion()`) y lanzan una excepción en español si no se cumple una precondición; la app muestra el mensaje tal cual.

### 7.1 Funciones auxiliares de seguridad (`security definer`, estables)

| Función | Devuelve | Lógica |
|---|---|---|
| `mi_rol()` | `rol_usuario` o null | Rol del `auth.uid()` **solo si está activo** |
| `es_direccion()` | boolean | `mi_rol() = 'direccion'` |
| `es_comercial_o_direccion()` | boolean | `mi_rol() in ('direccion','comercial')` |
| `cliente_asignado(p_cliente uuid)` | boolean | Existe un `cliente_responsables` del cliente cuya persona de `equipo` tiene `usuario_id = auth.uid()` |

### 7.2 Alta automática de usuarios — trigger `on_auth_user_created` → `alta_usuario()`

Se ejecuta **después de insertar en `auth.users`** (primer login con Google):
1. Busca una invitación con ese email (sin distinguir mayúsculas).
2. `v_primero` = no hay ningún usuario **y no hay ninguna invitación** (así, si el dueño está pre-invitado, nadie puede "adelantarse" y quedarse como Dirección).
3. Inserta en `usuarios`: nombre de Google, email en minúsculas, rol = `direccion` si es el primero; si no, el rol de la invitación (o `equipo`); `activo` = primero **o** invitado.
4. Enlaza `equipo.usuario_id` con la ficha de equipo que tenga el mismo email.

Un usuario sin invitación queda creado pero **inactivo**: la app le cierra la sesión (`/auth/sin-acceso`) y muestra "Tu cuenta todavía no tiene acceso".

### 7.3 Triggers de propuestas

| Trigger | Momento | Lógica |
|---|---|---|
| `propuestas_control_estado` → `control_estado_propuesta()` | BEFORE INSERT/UPDATE (si cambia `estado`) | **No se puede pasar a `denegada` si no existe un motivo `rechazo_propuesta` de la propuesta** (excepción `check_violation`: "No se puede denegar una propuesta sin indicar el motivo"). Si el estado es cerrado (`aceptada`, `denegada`, `sin_respuesta`, `descartada_otra_version`) rellena `fecha_decision` (si estaba vacía); si es abierto, la vacía. Si pasa a `enviada` sin `fecha_envio`, pone hoy. |
| `propuestas_log_estado` → `log_estado_propuesta()` | AFTER INSERT/UPDATE (si cambia `estado`) | Inserta en `propuesta_eventos` (estado anterior, nuevo, `auth.uid()`). |
| `propuestas_updated` | BEFORE UPDATE | `updated_at = now()` |

### 7.4 Trigger de contratos — `contratos_fecha_fin` → `calcular_fecha_fin()`

BEFORE INSERT/UPDATE: si `fecha_fin_editada = false` (o `fecha_fin` es nula), `fecha_fin = fecha_inicio + duracion_meses meses` y fuerza `fecha_fin_editada = false`. Si es `true`, respeta la fecha manual. Actualiza `updated_at`.

### 7.5 Trigger de clientes — `clientes_control_baja` → `control_baja_cliente()`

BEFORE UPDATE: si el estado pasa a `baja` desde algo distinto de `baja` o `baja_programada`, exige que exista un motivo `baja` o `no_renovacion` del cliente. (Las bajas programadas que llegan a su fecha no lo necesitan: el motivo se registró al programarlas.)

### 7.6 Trigger de usuarios — `usuarios_proteger` → `proteger_usuario()`

BEFORE UPDATE: si `old.id = auth.uid()` y cambia `rol` o `activo` → excepción "No puedes cambiar tu propio rol ni desactivarte." (evita quedarse sin administrador).

### 7.7 Funciones RPC de negocio

#### `aceptar_propuesta(p_propuesta uuid, p_fecha_inicio date, p_cliente uuid = null, p_responsable_comercial uuid = null, p_responsables jsonb = '[]') → uuid` (id del cliente)
**Precondiciones:** rol comercial/dirección; la propuesta existe y está en `borrador | enviada | en_negociacion | sin_respuesta`; tiene `duracion_meses`; hay fecha de inicio.
**Efectos (en una sola transacción):**
1. Cliente destino = `p_cliente` o, si no, `oportunidad.cliente_id`.
2. Si no hay cliente: **crea** uno con los datos de contacto de la oportunidad, estado `onboarding`, `fecha_alta = p_fecha_inicio`, responsable comercial = `p_responsable_comercial` o el vendedor de la propuesta.
   Si hay cliente: si estaba en `baja`/`baja_programada` vuelve a `onboarding` y se vacía `fecha_baja`; se actualiza el responsable comercial; se completan email/teléfono/Instagram vacíos con los de la oportunidad.
3. `oportunidad.cliente_id = cliente`.
4. La propuesta pasa a `aceptada`; **las demás versiones abiertas de la misma oportunidad pasan a `descartada_otra_version`**.
5. Si es una renovación con cambios (`contrato_renovado_id`): el contrato anterior pasa a `renovado` y su aviso queda gestionado (`renovar_con_cambios`).
6. Inserta el **contrato** (plan, importes y duración de la propuesta; `contrato_anterior_id` si renueva; fecha de fin calculada por trigger).
7. Responsables: por cada `{funcion_id, persona_id}` del JSON hace *upsert*; si `persona_id` viene vacío, borra la asignación de esa función.

#### `denegar_propuesta(p_propuesta uuid, p_categoria categoria_motivo, p_comentario text, p_recontactar date = null) → void`
Precondiciones: rol; categoría no nula y **distinta de** `resultados_insuficientes`/`presupuesto`; comentario no vacío; propuesta abierta.
Efectos: inserta el motivo `rechazo_propuesta` → cambia el estado a `denegada` (el trigger lo permite porque el motivo ya existe) → si hay `p_recontactar`, crea un recordatorio `recontactar` ("Volver a contactar a {empresa}") asignado al usuario → si la propuesta era de renovación con cambios y el contrato estaba `en_negociacion`, lo devuelve a `aviso_abierto`.

#### `renovar_igual(p_contrato uuid) → uuid` (nuevo contrato)
Crea un nuevo periodo: mismo cliente, propuesta, plan, **mismo importe mensual**, **importe único 0 (sin setup)**, misma duración, `fecha_inicio = fecha_fin` del anterior, `contrato_anterior_id` = anterior. El anterior pasa a `renovado`; aviso → `renovar_igual`. Error si el contrato ya está `renovado`/`no_renueva`.

#### `renovacion_en_negociacion(p_contrato uuid, p_propuesta uuid) → void`
La llama la app tras crear la propuesta de "renovar con cambios": marca la propuesta `tipo = renovacion` y `contrato_renovado_id`; el contrato pasa a `en_negociacion`; aviso → `renovar_con_cambios`.

#### `no_renueva(p_contrato uuid, p_categoria, p_comentario) → void`
Inserta motivo `no_renovacion` (con contrato y cliente) → contrato `no_renueva` → aviso `no_renueva` → si el cliente **no tiene otro contrato abierto que termine después**, el cliente pasa a `baja` (si la fecha de fin ya pasó) o `baja_programada` con `fecha_baja = fecha_fin`.

#### `posponer_renovacion(p_contrato uuid, p_fecha date) → void`
Exige fecha posterior a hoy. Contrato → `pospuesto`; aviso → `posponer`, `pospuesto_hasta = p_fecha` y reinicia `ultimo_aviso_pospuesto_at` (para que la comprobación diaria vuelva a avisar ese día).

#### `cambiar_fecha_fin(p_contrato uuid, p_fecha date) → void` (solo Dirección)
`p_fecha` nula → vuelve a la fecha calculada (`fecha_fin_editada = false`). Si no, fija la fecha y `fecha_fin_editada = true`.

#### `dar_de_baja(p_cliente uuid, p_categoria, p_comentario, p_fecha date = hoy) → void`
Inserta motivo `baja` → cliente `baja` (fecha ≤ hoy) o `baja_programada` (fecha futura) con `fecha_baja` → todos sus contratos abiertos pasan a `no_renueva`.

#### `procesar_bajas_programadas() → int` (`security definer`, sin permiso para `authenticated`)
`baja_programada` con `fecha_baja <= hoy` → `baja`. (La comprobación diaria hace el equivalente con el cliente de servicio.)

#### `_aviso(p_contrato, p_accion, p_pospuesto)` — interna
*Upsert* del registro `avisos_renovacion` con la acción, quién y cuándo.

---

## 8. Seguridad, autenticación y roles

### 8.1 Autenticación

- **Producción:** solo **Google OAuth** (Supabase Auth). Registro con email/contraseña y teléfono **desactivados** en el proyecto (`external_email_enabled=false`).
- **Flujo:** `/login` → server action `entrarConGoogle()` → `signInWithOAuth({ provider: "google", redirectTo: {origen}/auth/callback, prompt: "select_account" })` → Google → Supabase → `/auth/callback?code=…` → `exchangeCodeForSession` → `/`.
- **Origen de redirección:** `NEXT_PUBLIC_SITE_URL` si está definida; si no, cabeceras `x-forwarded-host/proto`. (Hoy no está definida a propósito, para que funcione en el dominio `*.vercel.app`; ponerla cuando el dominio propio esté activo.)
- **URLs permitidas en Supabase Auth:** `https://crm.b9studios.com/auth/callback`, `https://*.vercel.app/auth/callback`, `http://localhost:3000/auth/callback`. *Site URL*: `https://crm.b9studios.com`.
- **Google Cloud:** proyecto `b9-crm`, cliente OAuth "Aplicación web" con redirección `https://bnrjuydxtknihghkslil.supabase.co/auth/v1/callback`. **App en modo prueba**: cada persona que vaya a entrar debe añadirse en *Audience → Test users* (máx. 100), además de invitarla en el CRM.
- **Sesión:** cookies de `@supabase/ssr`; el middleware refresca la sesión en cada petición.
- **Local:** `NEXT_PUBLIC_DEV_LOGIN=1` muestra un formulario email/contraseña (usuario de demo `aitor@demo.local` / `demo1234`, creado por `datos-demo.mjs`). La server action se niega si la variable no está.

### 8.2 Autorización en tres capas

1. **Middleware (`src/middleware.ts`):** sin sesión → redirige a `/login`, salvo rutas públicas `["/login", "/auth", "/api/cron", "/api/ingesta", "/api/mcp"]` (cada una tiene su propio secreto). Las rutas de descubrimiento OAuth (`/.well-known/*`, `/register`, `/authorize`, `/token`) responden **404** para que Claude entienda que el conector no usa OAuth.
2. **Servidor (`exigirRol(...roles)` en `src/lib/sesion.ts`):** cada página y server action exige sesión, usuario activo y rol. Sin sesión → `/login`; inactivo → `/auth/sin-acceso`; rol no permitido → `/` (o `/clientes` para Equipo).
3. **Base de datos (RLS + funciones):** la barrera real. Aunque alguien llame a la API REST de Supabase con su sesión, solo obtiene lo que su rol permite.

### 8.3 Matriz de permisos (RLS)

| Tabla | Dirección | Comercial | Equipo | Sin rol/inactivo |
|---|---|---|---|---|
| `usuarios` | todo | leer | leer | solo su fila |
| `invitaciones` | todo | — | — | — |
| `equipo`, `funciones_internas`, `servicios`, `configuracion` | todo | leer | leer | — |
| `clientes` | todo | todo | **leer solo asignados** | — |
| `cliente_responsables` | todo | todo | leer de sus clientes | — |
| `oportunidades`, `propuestas`, `propuesta_servicios` | todo | todo | — | — |
| `propuesta_eventos` | leer | leer | — | — |
| `contratos`, `motivos`, `avisos_renovacion` | todo | todo | **— (nunca ve importes)** | — |
| `recordatorios` | todo | todo | los asignados a él | — |
| `notificaciones` | las suyas | las suyas | las suyas | — |
| `notas` | leer todo; crear; editar/borrar las suyas o (Dirección) todas | leer todo; crear; editar/borrar las suyas | leer y crear en sus clientes | — |
| `archivos` | todo | todo | leer de sus clientes | — |
| `emails_enviados` | leer | — | — | — |
| Storage `propuestas` | todo | todo | — | — |
| Storage `clientes` | todo | todo | leer carpetas de sus clientes | — |

El rol `anon` no tiene permisos sobre ninguna tabla (`revoke all`). Verificado el 19/11/2026 con un usuario de cada rol accediendo **directamente a la base de datos**: Equipo → clientes 2 (los suyos), contratos 0, propuestas 0, motivos 0; usuario no invitado → todo 0.

### 8.4 Qué ve cada rol en la interfaz

| Pantalla | Dirección | Comercial | Equipo |
|---|---|---|---|
| Inicio (dashboard) | ✅ | ✅ | ❌ → redirige a Clientes |
| Propuestas (lista, ficha, alta, edición, aceptar/denegar) | ✅ (+ eliminar) | ✅ | ❌ |
| Clientes (lista) | ✅ con importes | ✅ con importes | ✅ solo asignados, **sin importes ni filtro de renovación** |
| Ficha de cliente | todo | todo (salvo editar fecha de fin) | contacto, responsables (solo lectura), notas (puede añadir), archivos (solo lectura); **sin contratos, propuestas, motivos ni importes** |
| Avisos | ✅ | ✅ | ✅ |
| Ajustes | ✅ | ❌ | ❌ |
| Exportar CSV | ✅ | ✅ | ❌ (403) |

### 8.5 Secretos de las rutas máquina a máquina

| Ruta | Secreto | Cómo se comprueba |
|---|---|---|
| `GET /api/cron/diario` | `CRON_SECRET` | Cabecera `Authorization: Bearer {CRON_SECRET}` (la pone Vercel Cron automáticamente) |
| `POST /api/ingesta` | `INGESTA_SECRET` | `Authorization: Bearer …`, comparación en tiempo constante (`timingSafeEqual`) |
| `POST /api/mcp/{token}` | `MCP_SECRET` | El token va **en la ruta** (Claude no permite cabeceras en conectores sin OAuth); comparación en tiempo constante |

### 8.6 Protección de Vercel

`ssoProtection.deploymentType = "prod_deployment_urls_and_all_previews"`: las previews y las URLs únicas de despliegue están protegidas por *Vercel Authentication*; **el alias de producción es público** (necesario para el equipo y para el conector de Claude). ⚠️ El valor por defecto de Vercel (`all_except_custom_domains`) bloqueaba el alias `*.vercel.app` con un 401 antes de llegar a la app: era la causa del error "No se ha podido completar el registro en el servicio de inicio de sesión" al añadir el conector en Claude.

---

## 9. Funcionalidades, módulo a módulo

### 9.1 Acceso (login, invitaciones, cierre de sesión)

| Paso | Detalle |
|---|---|
| Pantalla `/login` | Logo B9, botón **Entrar con Google** (`prompt=select_account`). En local, además, formulario de pruebas. Mensajes de error por `?error=`: `sin_acceso` ("Tu cuenta todavía no tiene acceso. Pide a Dirección que te invite."), `credenciales`, `google`. |
| Primer login | Trigger §7.2. Si no está invitado → inactivo → `/auth/sin-acceso` cierra la sesión → login con aviso. |
| Invitar | Ajustes → *Acceso al CRM* → email + rol → `invitaciones` (upsert). Si la persona ya había entrado alguna vez, se activa con ese rol y se enlaza con su ficha de equipo por email. |
| Cambiar rol / quitar acceso | Ajustes. Quitar acceso borra también la invitación (para que no la recupere al volver a entrar). No se puede sobre uno mismo. |
| Salir | `POST /auth/salir` → `signOut` → `/login`. |

### 9.2 Propuestas

#### 9.2.1 Lista (`/propuestas`)
- **Filtros (pestañas):** *Abiertas* (borrador, enviada, en negociación) · *Por revisar* (`revisada = false`) · *Aceptadas* · *Denegadas* · *Sin respuesta* · *Todas*. Desplegable de vendedor (interno/ABX) y buscador (`ilike` sobre empresa, título del plan y contacto). Todo por query string (`?filtro=&q=&vendedor=`), renderizado en servidor.
- **Orden:** `fecha_envio` descendente con nulos (borradores) primero, luego versión.
- **Agrupación por oportunidad:** una tarjeta por oportunidad con sus versiones; si hay más de una, "N versiones".
- **Cada fila muestra:** versión, título, etiqueta *Por revisar* si procede, servicios, €/mes, + importe único, fecha de envío, vendedor (interno/ABX), estado.
- **Bloque de seguimiento** arriba (ver 9.2.5).
- Botones **CSV** y **Nueva propuesta**.

#### 9.2.2 Alta (`/propuestas/nueva`)
Cuatro modos (selector en la sección "Cliente o lead"):
1. **Lead nuevo** → crea oportunidad nueva, tipo `nueva`, versión `A`.
2. **Otra versión de una propuesta** → elige una oportunidad existente; se copian sus datos de contacto y se **sugiere la siguiente letra libre** (A→B→C; si solo hay versiones no alfabéticas, como "final", se toma la letra que corresponde al número de versiones). Desde la ficha, el botón *Otra versión* (`?oportunidad=…&desde={propuesta}`) **copia además el plan** (tipo, título, servicios, importes, duración, preparada/vendida por).
3. **Cliente actual (upsell / renovación)** → elige un cliente no dado de baja; se copian sus datos; tipo `upsell` por defecto; la oportunidad nueva queda con `cliente_id`.
4. **Renovación con cambios** (solo desde el aviso de renovación: `?cliente=…&tipo=renovacion&contrato=…`) → parte del contrato actual (plan, importe mensual, setup 0, duración, servicios y personas de la propuesta original) y guarda `contrato_renovado_id`; al guardar se llama a `renovacion_en_negociacion`.

#### 9.2.3 Formulario (campos y validaciones)
| Sección | Campo | Obligatorio | Notas |
|---|---|---|---|
| Documento | Archivo PDF/MD | No | Arrastrar o elegir; extensiones `pdf, md, markdown, txt`. Al subirlo se lanza la extracción IA (9.7). |
| Cliente | Empresa / marca | **Sí** | |
| | Persona de contacto, sector, email, teléfono, Instagram | No | Email en minúsculas; Instagram sin "@". |
| Plan | Título del plan | **Sí** | |
| | Versión | No (def. A) | Única por oportunidad (error traducido: "Ya existe una versión con ese nombre para este cliente."). |
| | Tipo | — | Cliente nuevo / Upsell / Renovación |
| | Servicios | No | Chips multiselección del catálogo activo |
| | Importe mensual (€), importe único (€) | No (def. 0) | `type=number step=0.01`, ≥ 0 |
| | Duración (meses) | No (obligatoria para aceptar) | entero ≥ 1 |
| Envío | Fecha de envío | No (def. hoy) | |
| | Preparada por | No | Solo personas de B9 |
| | Vendida por | No | Desplegable agrupado *Equipo interno B9* / *ABX*; deriva `vendida_por_tipo`. Si la IA leyó un nombre que no está en el equipo, se muestra "Según el documento: …". |
| | Notas | No | |
| | Guardar como | — | Enviada (def.) o Borrador (solo en alta) |

**Guardado (`guardarPropuesta`):** crea o actualiza la oportunidad → crea o actualiza la propuesta (`revisada = true` siempre que la guarda una persona) → reemplaza `propuesta_servicios` → si es renovación con cambios, `renovacion_en_negociacion` → redirige a la ficha. Si falla el alta de la propuesta tras crear una oportunidad nueva, la borra (no deja oportunidades huérfanas). Errores traducidos: versión duplicada y "Este archivo ya está subido en otra propuesta" (hash duplicado).

#### 9.2.4 Subida de archivo
Componente `SubidaArchivo`: valida la extensión → calcula **SHA-256 en el navegador** (`crypto.subtle`) → sube directamente al bucket `propuestas` con la sesión del usuario (`upsert: true`) a `{año}/{hash[0:12]}_{nombre_saneado}` → devuelve `{path, nombre, hash}` al formulario (campos ocultos). Subir desde el navegador evita el límite de tamaño de las server actions.

#### 9.2.5 Seguimiento ("¿Qué ha pasado con esta propuesta?")
- **Condición:** `estado = enviada` y `dias_desde_envio >= 7`, ordenadas de la más antigua a la más reciente.
- **Dónde:** bloque ámbar en la lista, texto en la ficha, lista "pendientes" del dashboard (ámbar ≥ 7 días, rojo ≥ 30) y notificación + resumen diario por email (§9.13).
- **Botones:** *Aceptada* y *Denegada* (abren el modal: `?accion=aceptar|denegar`), *Sigue en negociación* (→ `en_negociacion`). A partir de 30 días: *Marcar sin respuesta* (→ `sin_respuesta`), destacado en la ficha.

#### 9.2.6 Máquina de estados de la propuesta

| Desde \ A | enviada | en_negociacion | sin_respuesta | aceptada | denegada | descartada_otra_version |
|---|---|---|---|---|---|---|
| **borrador** | "Marcar como enviada" | — | — | — | — | (automático si se acepta otra versión) |
| **enviada** | — | "Sigue en negociación" | "Sin respuesta" | modal Aceptar | modal Denegar | automático |
| **en_negociacion** | "Reabrir como enviada" | — | "Sin respuesta" | modal Aceptar | modal Denegar | automático |
| **sin_respuesta** | "Reabrir como enviada" | — | — | modal Aceptar | modal Denegar | automático |
| **aceptada / denegada / descartada** | — (cerradas) | | | | | |

`cambiarEstado()` (server action) **rechaza** `aceptada`, `denegada` y `descartada_otra_version`: solo se llega a ellos por las funciones RPC.

#### 9.2.7 Ficha de propuesta (`/propuestas/[id]`)
Cabecera (empresa, plan · versión, estado, tipo, enlace a la ficha de cliente si existe, "Enviada hace N días" en ámbar a partir de 7) · pestañas de versiones de la misma oportunidad · barra de acciones de estado (+ papelera solo para Dirección) · aviso **"Creada automáticamente… revisa los datos"** con los avisos de la IA y los botones *Corregir* / *Está bien* (`marcarRevisada`) · bloque rojo con el **motivo del rechazo** · **Plan** (mensual, único, duración, **valor total = mensual × meses + único**, servicios, fecha de envío, preparada por, vendida por, vendedor, notas) · **Contacto** (enlaces `mailto:`, `tel:`, Instagram) · **Documento** (URL firmada de 1 h) · **Historial** de estados con fecha, hora y usuario.

#### 9.2.8 Eliminar (solo Dirección)
Borra el archivo del Storage y la propuesta; si la oportunidad se queda sin propuestas, la borra también.

### 9.3 Aceptar una propuesta (modal)

| Campo | Comportamiento |
|---|---|
| Ficha de cliente | Si la oportunidad ya tiene cliente: texto informativo ("Se añadirá a la ficha de X", "…como renovación del contrato actual"). Si no: desplegable *Crear cliente nuevo* / *Añadir a {cliente}*, con **candidatos detectados automáticamente** por mismo email o mismo nombre de empresa (comparación sin mayúsculas). Si hay candidatos, se preselecciona el primero y se avisa "Parece que este cliente ya existe. Revisa para no duplicarlo." |
| Fecha de inicio * | Hoy por defecto; en renovaciones con cambios, la **fecha de fin del contrato que se renueva**. |
| Responsable comercial | Equipo (B9 y ABX, ABX marcado); por defecto el vendedor de la propuesta o el responsable actual del cliente. Recibe los avisos de renovación. |
| Responsables internos | Un desplegable por función interna (solo personas de B9); preseleccionados los actuales del cliente. |

Al confirmar → `aceptar_propuesta` (§7.7) → redirección a `/clientes/{id}?nuevo=1` con el mensaje "Propuesta aceptada. Ficha de cliente actualizada."

### 9.4 Denegar una propuesta (modal)
Categoría * (radio: Precio, Timing / no es el momento, No encaja el servicio, Se fue con la competencia, Lo hace internamente, Sin respuesta, Otro) · Comentario * (mín. 3 caracteres) · "Volver a contactar el" (opcional, ≥ hoy; crea un recordatorio). Validación en el navegador, en la server action y en la base de datos (triple barrera).

### 9.5 Clientes

#### 9.5.1 Lista (`/clientes`)
- **Filtros:** *Actuales* (onboarding, activo, en pausa, baja programada) · *Renovación próxima* (algún contrato con `renovacion_pendiente`; no visible para Equipo) · *Bajas* · *Todos*; buscador por empresa o contacto.
- **Por cliente:** empresa; contacto · sector · planes no renovados (sin duplicados); **€/mes** (suma de contratos `en_vigor`), **fin del próximo contrato abierto** (en ámbar si su renovación está pendiente), estado. Equipo no ve importes ni fechas de fin.
- Botón **CSV** (no para Equipo).

#### 9.5.2 Ficha (`/clientes/[id]`)
| Bloque | Contenido y acciones | Roles |
|---|---|---|
| Cabecera | Empresa, **selector de estado** (Onboarding / Activo / En pausa / *Dar de baja…* → modal con motivo obligatorio y fecha; fecha futura = baja programada), "Cliente desde", fecha de baja, **facturación mensual** (suma `en_vigor`) | Editar: Dirección/Comercial |
| Aviso de renovación | Uno por contrato con `renovacion_pendiente`: "termina en N días (fecha)" o "terminó el … y no se ha gestionado", importe y duración, **4 acciones** (§9.6). Si hay una renovación en negociación, solo informa. | Dirección/Comercial |
| Contratos | Cada periodo: plan, €/mes, inicio → **fin** ("(editada)" si es manual; lápiz para editarla, solo Dirección), meses, estado de renovación (Vigente, Renovación pendiente, Decisión pospuesta hasta…, En negociación, Renovado, No renueva). En los contratos abiertos sin aviso: desplegable "Gestionar renovación ahora". Botón **Upsell** (nueva propuesta para el cliente). | Dirección/Comercial |
| Propuestas | Todas las propuestas de sus oportunidades, con estado y enlace | Dirección/Comercial |
| Notas | Añadir (cualquier rol con acceso al cliente); borrar las propias (Dirección: todas); autor y fecha | Todos |
| Motivos de baja / no renovación | Categoría, comentario, fecha | Dirección/Comercial |
| Contacto | Datos con enlaces; modal **Editar** (empresa, contacto, sector, email, teléfono, Instagram, responsable comercial) | Ver: todos · Editar: Dirección/Comercial |
| Responsables internos | Un desplegable por función (solo B9); botón "Guardar responsables" al cambiar | Ver: todos · Editar: Dirección/Comercial |
| Archivos | Lista con tipo (contrato, factura, propuesta, otro) y URL firmada; subir (al bucket `clientes/{cliente_id}/…`) y borrar | Ver: todos · Subir/borrar: Dirección/Comercial |

### 9.6 Renovaciones

- **Fecha de fin** = inicio + duración (trigger), editable a mano por Dirección (y reversible).
- **Cuándo hay aviso:** `renovacion_pendiente` (§6.4): contrato abierto que termina en ≤ 30 días (o ya vencido sin decidir), salvo pospuesto hasta una fecha futura.
- **Las 4 acciones:**

| Acción | UI | Efecto |
|---|---|---|
| **Renovar igual** | Modal de confirmación: "Se renueva {plan} por otros {N} meses a {€}/mes, sin setup. El nuevo periodo empieza el {fin}." | RPC `renovar_igual`: nuevo contrato encadenado, mismo €/mes, setup 0. |
| **Renovar con cambios** | Enlace a "Nueva propuesta" en modo renovación | Propuesta de renovación (flujo normal de aceptar/denegar). Al aceptarla, el contrato nuevo empieza en la fecha de fin del anterior y el anterior pasa a `renovado`. Al denegarla, el contrato vuelve a `aviso_abierto`. |
| **No renueva** | Modal: motivo (9 categorías, incl. *Resultados insuficientes* y *Problema de presupuesto*) + comentario obligatorios | RPC `no_renueva`: el cliente pasa a **Baja programada** hasta la fecha de fin (o a Baja si ya venció), salvo que tenga otro contrato posterior. |
| **Posponer** | Modal: nueva fecha (> hoy). Aviso si es posterior al fin del contrato. | RPC `posponer_renovacion`. La comprobación diaria vuelve a avisar ese día. |

- **Avisos automáticos:** ver §9.14 (30/15/7 días + fecha de posponer).

### 9.7 Extracción de datos con IA (`src/lib/extraccion.ts`)

| Aspecto | Valor |
|---|---|
| SDK | `@anthropic-ai/sdk` 1.9, `client.beta.messages.parse(...)` |
| Modelo | `claude-opus-5-5` |
| Parámetros | `max_tokens: 16000`, `output_config: { effort: "medium", format: betaZodOutputFormat(esquema) }` |
| Respaldo ante rechazo | `betas: ["server-side-fallback-2026-07-01"]`, `fallbacks: "default"` (la API reintenta con otro modelo si el primero rechaza) |
| Entrada | PDF → bloque `document` con `source: { type: "base64", media_type: "application/pdf" }`; Markdown/texto → bloque `document` con `source: { type: "text" }`. Más un texto con el nombre del archivo y el catálogo de servicios. |
| Clave | `ANTHROPIC_API_KEY` (variable de entorno, solo servidor). Sin clave → error explícito. |
| Errores | `stop_reason = refusal` → "La IA no ha podido procesar este documento. Rellena los datos a mano." · `max_tokens` o sin `parsed_output` → "La IA no ha devuelto datos válidos…" |
| Coste orientativo | Céntimos por propuesta (PDF de pocas páginas) |

**Esquema de salida (Zod, construido en cada llamada con el catálogo de servicios activos):**

| Campo | Tipo | Descripción dada al modelo |
|---|---|---|
| `es_propuesta_comercial` | boolean | true si es una propuesta/presupuesto de B9 para un cliente |
| `empresa` | string \| null | Empresa o marca del cliente (no B9) |
| `nombre_contacto`, `sector`, `email`, `telefono` | string \| null | |
| `instagram` | string \| null | Usuario sin @ |
| `titulo_plan` | string \| null | p. ej. "Content Pro" |
| `version` | string \| null | "A", "B", "C", "final"… solo si el documento lo indica |
| `servicios` | enum[] | **Solo valores del catálogo** |
| `importe_mensual` | number \| null | Cuota mensual en € sin IVA |
| `importe_unico` | number \| null | Pago único sin IVA (0 si no hay) |
| `duracion_meses` | int \| null | |
| `fecha_documento` | string \| null | AAAA-MM-DD |
| `preparada_por` | string \| null | Persona de B9 que firma |
| `vendedor` | string \| null | Comercial (puede ser de ABX) |
| `avisos` | string[] | Dudas para revisión humana |

**Instrucciones del sistema (resumen fiel):** el cliente nunca es B9 ni ABX; importes en euros sin IVA (si solo hay precios con IVA, calcula la base al 21 % y avísalo); el mensual es la cuota recurrente (trimestral/anual → pasa a mensual y avisa); el único es lo que se paga una vez; con varias opciones de precio, extrae la recomendada o la primera y explica las demás en avisos; servicios solo del catálogo; si un dato no aparece → null, sin inventar.

**Uso en el formulario (`extraerDatos`, server action):** comprueba duplicado por hash (si existe, enlace "Ver la propuesta de X") → descarga el archivo del Storage → extrae → `mapearDatos` → `planificar` → devuelve valores, plan, avisos y la extracción completa. El formulario **sobrescribe** los campos con lo extraído (solo los no nulos), cambia de modo si detecta oportunidad abierta (→ versión) o cliente existente (→ upsell) y muestra un recuadro verde con los avisos. La extracción se guarda en `propuestas.extraccion_ia`.

### 9.8 Mapeo y decisión de destino (`src/lib/ingesta.ts`)

- **`mapearDatos`**: servicios por nombre → ids; email a minúsculas; Instagram sin @; importe único nulo → 0; fecha solo si cumple `AAAA-MM-DD`; **búsqueda de personas** (`buscarPersona`) por nombre normalizado (minúsculas, sin tildes ni signos): coincidencia exacta → mismo primer nombre → uno contiene al otro. `preparada_por` solo entre personas de B9; `vendida_por` entre todo el equipo (si es de ABX, `vendida_por_tipo = abx`); si no se encuentra, se guarda el texto en `vendida_por_nombre`.
- **`planificar`** — ¿dónde va la propuesta?
  1. Clave de comparación de empresa: normalizada y **sin sufijos societarios** al final (`S.L.`, `SLU`, `S.A.`, "sociedad limitada", `SLP`, `SC`). Coincide si el **email es igual** o la **clave de empresa es igual**.
  2. Si hay una **oportunidad coincidente con alguna propuesta abierta** (borrador/enviada/en negociación) → **nueva versión** de esa oportunidad: usa la versión del documento si está libre; si no, la siguiente letra.
  3. Si no, si hay un **cliente coincidente** → oportunidad nueva enlazada al cliente, tipo **upsell**.
  4. Si no → **lead nuevo**.
  (Verificado: "PODCAST DEMO EMPRENDE S.L." → versión B de la oportunidad abierta; "Clinica Demo Sonrisa" sin tilde → upsell del cliente; "Gimnasio demo fuerte, SL" → upsell.)
- **`crearPropuesta`**: crea la oportunidad si hace falta (nombre = empresa o nombre del archivo), inserta la propuesta (`revisada = false`, `origen`, estado `enviada` por defecto, fecha = la del documento o la del archivo), servicios; si falla, deshace la oportunidad creada.
- **`procesarEntrante`** (Drive y Claude): hash → duplicada | extracción → no es propuesta | mapear → planificar → subir archivo → crear → notas → **notificación a Dirección** ("Nueva propuesta: {empresa}") → devuelve `creada` con destino, versión y avisos.

### 9.9 Importación en bloque (`npm run importar -- "carpeta" [--si] [--borrador]`)
1. Lista recursivamente `*.pdf`, `*.md`, `*.markdown` (ignora carpetas ocultas).
2. Quita duplicados (por hash, dentro de la carpeta y contra la base de datos).
3. Extrae con IA, **3 en paralelo**, con caché por hash en `{carpeta}/.b9-extracciones.json` (no paga dos veces).
4. **Resumen en tabla** antes de crear nada: archivo, cliente, plan, €/mes, setup, meses, fecha (con `*` si se tomó la del archivo), destino (lead nuevo / versión nueva de… / upsell de… / otra versión en esta carpeta), nº de avisos; listado de avisos, de archivos que no son propuestas y de errores; total mensual propuesto.
5. Pregunta `¿Crear estas N propuestas? (s/N)` (salvo `--si`).
6. Crea por orden de fecha (para que las versiones queden A, B, C…), recalculando el destino antes de cada una; estado `enviada` (o `borrador` con `--borrador`), origen `importacion`, "Por revisar".
7. Notifica a Dirección ("N propuestas importadas").
Requiere `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`.

### 9.10 Entrada automática desde Google Drive
- **Apps Script** (`integraciones/drive-propuestas.gs`), en la cuenta de Google de B9. Propiedades del script: `CRM_URL`, `INGESTA_SECRET`.
- `instalar()` (una vez): crea la carpeta **"B9 · Propuestas CRM"** con subcarpetas **"Procesadas"** y **"No son propuestas"**, y un disparador cada **10 minutos** de `revisarCarpeta()`.
- `revisarCarpeta()`: máximo **10 archivos por ejecución**; solo `.pdf/.md/.markdown`; se salta los de **más de 4 MB** (límite de cuerpo de Vercel); envía `POST {CRM_URL}/api/ingesta` con `{nombre, contenido_base64, fecha}`; respuesta `creada`/`duplicada` → mueve a *Procesadas*; `no_es_propuesta`/`ignorado` → a *No son propuestas*; error → se queda y se reintenta en la siguiente pasada.
- **Estado:** código listo y documentado en el README; **el script no está instalado** (el flujo principal es el conector de Claude).

### 9.11 Conector de Claude (MCP) — `POST /api/mcp/{MCP_SECRET}`
- **Qué hace:** desde cualquier conversación de claude.ai, Claude puede llamar a la herramienta **`subir_propuesta_al_crm`** con la propuesta en Markdown; el CRM la procesa como en 9.8 y devuelve el enlace.
- **Protocolo:** MCP *Streamable HTTP*, **sin estado y sin sesiones**, respuestas JSON (no SSE). Métodos: `initialize` (devuelve `protocolVersion` = la del cliente, p. ej. `2025-11-25`; `capabilities.tools`; `serverInfo {name: "B9 CRM", version: "1.0.0"}`; `instructions`), `ping`, `tools/list`, `tools/call`, `notifications/*` (→ 202 sin cuerpo). Admite lotes (arrays JSON-RPC). `GET`/`DELETE` → 405. Método desconocido → error `-32601`.
- **Herramienta:**
  ```json
  {
    "name": "subir_propuesta_al_crm",
    "title": "Subir propuesta al CRM de B9",
    "inputSchema": {
      "type": "object",
      "properties": {
        "titulo": { "type": "string", "description": "Título corto para el archivo, p. ej. \"Clínica Sonrisa - Content Pro - Opción A\"" },
        "contenido_markdown": { "type": "string", "description": "La propuesta completa en Markdown" },
        "notas": { "type": "string", "description": "Opcional: contexto interno útil" }
      },
      "required": ["titulo", "contenido_markdown"],
      "additionalProperties": false
    },
    "annotations": { "destructiveHint": false, "idempotentHint": true, "openWorldHint": false }
  }
  ```
- **Comportamiento de `tools/call`:** contenido < 50 caracteres → `isError` "Falta el contenido completo…"; título saneado (sin `\/:*?"<>|`, máx. 120) → archivo `{titulo}.md` → `procesarEntrante(origen: "claude", notas)`. Textos de respuesta: *"Propuesta guardada en el CRM como {lead nuevo | versión X de la propuesta abierta de Y | upsell del cliente Z}: {empresa} · {plan} (versión V). Queda como "Enviada" y "Por revisar". Enlace: {url}"* (+ avisos de la IA) · *"Esta misma propuesta ya estaba en el CRM: {url}"* · *"El CRM no la ha reconocido como una propuesta comercial… No se ha guardado."* (`isError`).
- **Autenticación:** el token va en la ruta porque los conectores personalizados de claude.ai sin OAuth no permiten cabeceras. La URL completa la ve Dirección en **Ajustes → Conectar con Claude** (con botón copiar) y **es secreta**.
- **Detalles imprescindibles para que Claude lo acepte** (aprendidos en producción):
  1. Las rutas de descubrimiento OAuth (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`, `/register`, `/authorize`, `/token`) deben responder **404**, nunca una redirección al login.
  2. El dominio debe ser **público** (sin la protección de Vercel; §8.6).
- **Configuración en claude.ai (una vez por usuario):** *Ajustes → Conectores → Añadir conector personalizado* → nombre "B9 CRM" + URL. En *Ajustes → Perfil → Preferencias personales*, el texto (también copiable desde Ajustes del CRM): *"Trabajo en B9 Creative Studios. Cada vez que terminemos una propuesta comercial para un cliente o lead (y cada versión u opción de una misma propuesta), súbela al CRM con la herramienta subir_propuesta_al_crm del conector B9 CRM, enviando la propuesta completa en Markdown, y dime el enlace que devuelve."*
- **Verificado** el 19/11/2026: secuencia real de Claude (`server/discover`, `initialize@2025-11-25`, `notifications/initialized`, `tools/list`, `tools/call`; agentes `python-httpx/0.28.1` y `Claude-User`) y propuesta de prueba extraída correctamente (1.200 €/mes, setup 300 €, 6 meses).

### 9.12 Dashboard (`/`)

| Indicador | Fórmula exacta |
|---|---|
| **MRR** (cifra principal, ≥ 48 px) | Σ `importe_mensual` de `v_contratos` con `en_vigor` y `estado_cliente ∈ {onboarding, activo, baja_programada}` |
| Objetivo / faltan / % | `configuracion.objetivo_mrr` (def. 50.000); faltan = max(objetivo − MRR, 0); barra de progreso (`role="meter"`) |
| Clientes pagando | nº de clientes distintos en el conjunto anterior |
| En pausa | Σ de los contratos en vigor de clientes `en_pausa` (se muestra aparte, no suma) |
| **Tasa de cierre este mes** | Propuestas con `fecha_decision ≥ día 1 del mes`: ganadas / decididas, donde decididas = {aceptada, denegada, sin_respuesta} (las descartadas por otra versión **no** cuentan). También en €: Σ mensual ganado / Σ mensual decidido. |
| **Tasa de cierre 90 días** | Igual con `fecha_decision ≥ hoy − 90`; muestra €/mes ganados de €/mes decididos |
| **MRR en riesgo (30 días)** | Σ mensual de contratos con `renovacion_pendiente` y `dias_para_fin ≤ 30` |
| **Tasa de renovación 12 meses** | Contratos con `importe_mensual > 0`, `fecha_fin ≥ hoy − 365` y estado ∈ {renovado, no_renueva}: renovados / total. (Los trabajos puntuales no cuentan.) |
| Renovaciones próximas | Contratos con `renovacion_pendiente`, por fecha de fin; días restantes o "vencido" |
| Recordatorios | No completados con fecha ≤ hoy + 7; "Atrasado"/"Hoy"/fecha; botón **Hecho** |
| Pendientes de respuesta | Propuestas `enviada`/`en_negociacion` por fecha de envío ascendente; días en ámbar (≥ 7) o rojo (≥ 30) |
| Motivos de rechazo | Recuento de motivos `rechazo_propuesta` de los últimos 12 meses, por categoría, ordenado de mayor a menor. Barras horizontales de una sola serie (azul `#2a78d6`), valor al final, tooltip con % y vista de tabla. |
| Rendimiento por vendedor | Propuestas con `fecha_envio` en los últimos 12 meses, sin borradores ni descartadas. Filas por tipo (Equipo interno / ABX) con desglose por persona: enviadas, cerradas, tasa de cierre (decididas), MRR ganado. |

Rol Equipo → redirigido a `/clientes`.

### 9.13 Notificaciones y emails
- **Notificaciones (campanita):** contador de no leídas en la navegación; `/avisos` lista las 100 últimas; pulsar una la marca como leída **y abre su enlace**; "Marcar todo como leído".

| Tipo | Clave (idempotencia) | Destinatarios | Cuándo |
|---|---|---|---|
| `renovacion` | `renovacion-{contrato}-{30\|15\|7}` / `…-pospuesto-{fecha}` | Dirección + usuario enlazado al responsable comercial | Comprobación diaria |
| `seguimiento` | `seguimiento7-{propuesta}` / `seguimiento30-{propuesta}` | Dirección | Comprobación diaria |
| `recordatorio` | `recordatorio-{id}` | Asignado (o Dirección) | Comprobación diaria |
| `propuesta_nueva` | `propuesta-{id}` | Dirección | Alta por Drive/Claude |
| `importacion` | `importacion-{timestamp}` | Dirección | Fin del script de importación |

- **Emails (`src/lib/email.ts`):** Resend REST (`POST https://api.resend.com/emails`), remitente `EMAIL_REMITENTE`. Antes de enviar inserta en `emails_enviados` con su **clave única** (si ya existe → "repetido", no se envía). Sin `RESEND_API_KEY` → estado `simulado` (se registra, no se envía). Error de Resend → se borra el registro para reintentar al día siguiente. Destinatarios deduplicados y en minúsculas. Plantilla HTML propia (logo B9, título, párrafos, lista, botón).

| Email | Clave | Para | Asunto |
|---|---|---|---|
| Renovación 30 días | `renovacion-{contrato}-30` | Dirección + responsable comercial (aunque sea de ABX) | "Renovación próxima: {empresa} ({N} días)" |
| Renovación 15 / 7 días | `…-15`, `…-7` | Ídem | "Renovación sin gestionar: {empresa} ({N} días \| vencido)" |
| Recordatorio de posponer | `renovacion-{contrato}-pospuesto-{fecha}` | Ídem | "Recordatorio: decidir la renovación de {empresa}" |
| Resumen diario | `resumen-{AAAA-MM-DD}` | Dirección | "B9 CRM · N cosas pendientes hoy" (seguimientos nuevos y recordatorios) |

### 9.14 Comprobación diaria (`GET /api/cron/diario`, `src/lib/diario.ts`)
Vercel Cron `0 6 * * *` (07:00 en invierno / 08:00 en verano, hora de Madrid). `maxDuration` 300 s. Usa el cliente de servicio. "Hoy" = fecha en `Europe/Madrid` (en local, o con `PERMITIR_FECHA_SIMULADA=1`, se puede pasar `?hoy=AAAA-MM-DD`). Pasos:
1. **Bajas programadas** con `fecha_baja ≤ hoy` → `baja`.
2. **Renovaciones:** contratos `vigente | aviso_abierto | pospuesto` con `fecha_fin ≤ hoy + 30` de clientes que no estén en baja ni baja programada.
   - Pospuesto: solo si `pospuesto_hasta ≤ hoy` y no se ha avisado ya por ese posponer → aviso "pospuesto"; si no, se ignora.
   - Resto: umbral = 7 si quedan ≤ 7 días, 15 si ≤ 15, si no 30. Si ese umbral no se ha avisado: se marcan como avisados ese umbral **y los mayores** (si la primera comprobación ocurre a 10 días, solo se envía el de 15).
   - Crea el registro del aviso si no existe y pasa el contrato a `aviso_abierto`.
   - Envía notificación + email (§9.13).
3. **Seguimiento de propuestas** `enviada` con ≥ 7 días: notificación de 7 o de 30 días (una vez cada una).
4. **Recordatorios** pendientes con fecha ≤ hoy: notificación (una vez).
5. **Un único email resumen** a Dirección si en los pasos 3–4 hubo algo nuevo.
Devuelve JSON `{hoy, bajas, avisosRenovacion, emails[], seguimientos, recordatorios}`. **Probado** simulando días: avisos a 30/15/7 sin duplicados, ejecución repetida sin efectos, recordatorio de posponer el día elegido, baja programada ejecutada en su fecha.

### 9.15 Ajustes (`/ajustes`, solo Dirección)
1. **Acceso al CRM:** usuarios (nombre, email, rol, dar/quitar acceso; "Tú · Dirección" sin controles), invitaciones pendientes (cancelar), invitar (email + rol con descripción: *Dirección — ve y gestiona todo*, *Comercial — propuestas y clientes, sin Ajustes*, *Equipo — solo sus clientes asignados, sin importes*).
2. **Conectar con Claude:** URL del conector y texto de preferencias, con botones copiar.
3. **Objetivo de facturación mensual** (€/mes).
4. **Equipo interno:** personas (nombre, email, B9/ABX), activar/desactivar; al añadir con un email que ya tiene login, se enlaza.
5. **Servicios:** añadir; pulsar un servicio lo activa/desactiva (los inactivos no salen en el formulario ni en la IA).

### 9.16 Exportación CSV
Formato: **UTF-8 con BOM, separador `;`**, CRLF, comillas solo si hace falta (abre bien en Excel en español); decimales con coma.
- **Propuestas** (`propuestas-AAAA-MM-DD.csv`): Empresa, Contacto, Sector, Email, Teléfono, Instagram, Plan, Versión, Tipo, Servicios (separados por " | "), Importe mensual (€), Importe único (€), Duración (meses), Fecha envío, Estado, Preparada por, Vendida por, Vendedor, Fecha decisión.
- **Clientes** (`clientes-AAAA-MM-DD.csv`): Empresa, Contacto, Sector, Email, Teléfono, Instagram, Estado, Planes, Facturación mensual (€), Cliente desde, Próximo fin de contrato, Fecha de baja, Responsable comercial, Responsables internos ("Función: Persona").

---

## 10. Referencia de endpoints HTTP

| Método y ruta | Autenticación | Entrada | Salida | Uso |
|---|---|---|---|---|
| `GET /login` | Pública | `?error=` | HTML | Pantalla de acceso |
| `GET /auth/callback` | Pública | `?code=` | 302 → `/` o `/login?error=google` | Retorno de OAuth |
| `POST /auth/salir` | Sesión | — | 303 → `/login` | Cerrar sesión |
| `GET /auth/sin-acceso` | Sesión | — | 302 → `/login?error=sin_acceso` | Cuenta no invitada |
| `GET /api/cron/diario` | `Bearer CRON_SECRET` | `?hoy=` (solo local o con `PERMITIR_FECHA_SIMULADA=1`) | `200 {hoy, bajas, avisosRenovacion, emails, seguimientos, recordatorios}` · 401 | Comprobación diaria |
| `POST /api/ingesta` | `Bearer INGESTA_SECRET` | `{"nombre": "x.pdf", "contenido_base64": "...", "fecha": "ISO"}` (≤ 4,5 MB) | `{estado: "creada", propuesta_id, empresa, titulo, version, destino, avisos}` · `{estado: "duplicada", propuesta_id}` · `{estado: "no_es_propuesta"}` · `{estado: "ignorado"}` · 400/401/500 `{error}` | Drive (o cualquier integración) |
| `POST /api/mcp/{token}` | Token en la ruta | JSON-RPC 2.0 (objeto o lote) | JSON-RPC · 202 para notificaciones · 401 | Conector de Claude |
| `GET /api/export/propuestas` | Sesión (Dirección/Comercial) | — | `text/csv` · 403 | CSV |
| `GET /api/export/clientes` | Sesión (Dirección/Comercial) | — | `text/csv` · 403 | CSV |
| `GET /.well-known/*`, `/register`, `/authorize`, `/token` | — | — | **404** | Señal de "sin OAuth" para Claude |

Ejemplo de llamada al conector:
```bash
curl -X POST "https://b9-crm-b9-studios.vercel.app/api/mcp/$MCP_SECRET" \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"subir_propuesta_al_crm","arguments":{"titulo":"Prueba - Content Pro","contenido_markdown":"# Propuesta Content Pro para Prueba SL\n\n1.200 €/mes durante 6 meses. Setup 300 €."}}}'
```

---

## 11. Catálogo de Server Actions

| Archivo | Acción | Rol | Qué hace |
|---|---|---|---|
| `login/actions.ts` | `entrarConGoogle()` | Público | Inicia OAuth con Google |
| | `entrarConPassword(form)` | Solo local | Login de pruebas |
| `propuestas/actions.ts` | `guardarPropuesta(prev, form)` | Dir/Com | Alta/edición (§9.2.3) |
| | `cambiarEstado(id, estado)` | Dir/Com | Transiciones simples (no aceptar/denegar/descartar) |
| | `eliminarPropuesta(id)` | Dir | §9.2.8 |
| | `aceptarPropuesta(prev, form)` | Dir/Com | RPC `aceptar_propuesta`; campos `resp_{funcion_id}` |
| | `denegarPropuesta(prev, form)` | Dir/Com | RPC `denegar_propuesta` |
| | `marcarRevisada(id)` | Dir/Com | `revisada = true` |
| `propuestas/extraer.ts` | `extraerDatos(path, nombre, hash)` | Dir/Com | Extracción IA para el formulario |
| `clientes/actions.ts` | `actualizarCliente`, `cambiarEstadoCliente`, `guardarResponsables` | Dir/Com | Contacto, estado (no baja), responsables |
| | `anadirNota`, `borrarNota` | Todos con acceso | Notas |
| | `registrarArchivo`, `borrarArchivo` | Dir/Com | Archivos del cliente |
| | `darDeBaja` | Dir/Com | RPC `dar_de_baja` |
| | `renovarIgual`, `noRenueva`, `posponerRenovacion` | Dir/Com | RPC de renovación |
| | `cambiarFechaFin` | Dir | RPC `cambiar_fecha_fin` (campo `recalcular` = volver a la calculada) |
| `ajustes/actions.ts` | `anadirPersona`, `alternarPersona`, `anadirServicio`, `alternarServicio` | Dir | Catálogos |
| | `invitarUsuario`, `borrarInvitacion`, `cambiarRol`, `alternarUsuario` | Dir | Acceso |
| `acciones-inicio.ts` | `completarRecordatorio` | Dir/Com | |
| | `guardarObjetivo` | Dir | `configuracion.objetivo_mrr` |
| | `marcarNotificacion(id, enlace)`, `marcarTodasLeidas` | Todos | Notificaciones propias |

Todas validan el rol con `exigirRol` **y** dependen de RLS/RPC en la base de datos. Las que devuelven `ResultadoForm` (`{error?}`) se usan con `useActionState` y muestran el error en la UI.

---

## 12. Variables de entorno y secretos

| Variable | Dónde | Secreta | Valor/uso |
|---|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Vercel, local | No | `https://bnrjuydxtknihghkslil.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Vercel, local | No (pública, sujeta a RLS) | Clave `anon` |
| `SUPABASE_SERVICE_ROLE_KEY` | Vercel (Production/Preview, *sensitive*), script de importación | **Sí** — salta RLS | Cron, ingesta, MCP, importación |
| `ANTHROPIC_API_KEY` | Vercel (Production) | **Sí** | Extracción IA. La puso el dueño en Vercel; nadie más la ha visto. |
| `CRON_SECRET` | Vercel (*sensitive*) | **Sí** | Vercel Cron la envía automáticamente |
| `INGESTA_SECRET` | Vercel (*encrypted*, visible para el dueño) | **Sí** | Compartida con el Apps Script de Drive |
| `MCP_SECRET` | Vercel (*encrypted*) | **Sí** | Llave del conector de Claude (va en la URL) |
| `RESEND_API_KEY` | — (pendiente) | **Sí** | Sin ella los emails se simulan |
| `EMAIL_REMITENTE` | Vercel | No | `B9 CRM <avisos@b9studios.com>` (requiere dominio verificado en Resend) |
| `NEXT_PUBLIC_SITE_URL` | — (pendiente, a propósito) | No | Ponerla a `https://crm.b9studios.com` cuando el DNS esté activo (enlaces de emails y redirección OAuth) |
| `NEXT_PUBLIC_DEV_LOGIN` | Solo local | No | `1` habilita login con contraseña. **Nunca en producción.** |
| `PERMITIR_FECHA_SIMULADA` | Solo pruebas | No | Permite `?hoy=` en el cron fuera de desarrollo |

Plantilla sin valores en `.env.example`. Ningún secreto está en el repositorio (verificado con `git ls-files`).

---

## 13. Servicios externos e integraciones

| Servicio | Cuenta / recurso | Para qué | Estado | Coste |
|---|---|---|---|---|
| **GitHub** | `aitorlaka9-blip/b9-crm` (privado) | Código; Vercel despliega en cada push | Activo. App de Vercel instalada solo en este repo. | Gratis |
| **Supabase** | Organización "B9 Creative Studios", proyecto `b9-crm` (`bnrjuydxtknihghkslil`), Frankfurt | Postgres, Auth (Google), Storage | Activo. ⚠️ **Plan Free**: el proyecto se pausa tras 7 días sin actividad y las copias son limitadas → **pasar a Pro (25 $/mes)**. | Free |
| **Vercel** | Equipo `b9-studios`, proyecto `b9-crm`, región `fra1` | Hosting, funciones, cron | Activo. Plan Hobby (no permite añadir miembros al equipo). | Gratis |
| **Anthropic** | Cuenta de API del dueño | Extracción IA (`claude-opus-5-5`) | Activo (verificado con propuesta real) | Por uso, céntimos por propuesta |
| **Google Cloud** | Proyecto `b9-crm`, cliente OAuth web | Login con Google | Activo en **modo prueba** (usuarios de prueba: el dueño; pendiente Oier) | Gratis |
| **Resend** | — | Emails | **Pendiente**: crear cuenta, verificar `b9studios.com` (registros DNS), poner `RESEND_API_KEY` | Gratis hasta 3.000/mes |
| **DNS de b9studios.com** | Registrador por confirmar | `crm.b9studios.com` | **Pendiente**: `CNAME crm → 73e541fc1c622ba1.vercel-dns-017.com` y `TXT _vercel → vc-domain-verify=crm.b9studios.com,06ff54a8e167f7e131b5` | — |
| **claude.ai** | Cuenta del dueño | Conector personalizado "B9 CRM" + preferencias | Activo | — |
| **Google Drive / Apps Script** | Cuenta de Google de B9 | Ingesta automática desde carpeta | Código listo, no instalado | Gratis |
| **Holded** | Cuenta de facturación de B9 | **Carga inicial puntual** (no hay integración permanente) | Usado una vez el 19/11/2026 | — |

---

## 14. Datos cargados en producción y su procedencia

### 14.1 Origen
- **Clientes y contratos de 2026**: reconstruidos a partir de las **65 facturas de venta de 2026 de Holded** (API `GET /api/invoicing/v1/documents/invoice` y `/contacts`) + aclaraciones del dueño. Los datos de Holded se procesaron fuera de la app (script puntual); **no hay sincronización continua**.
- **Equipo**: dado por el dueño (B9: Ana, Cristian, Cristian 2, Bea, Ricardo, Oier, Javi, Maider, Kiara; ABX: Iñaki, Raquel; canal "B9 Business (anuncios)").
- **Drunkat**: orden de ejecución de ABX encontrada en Google Drive (plan *Content Boost 360*, 1.290 €/mes, permanencia 3 meses, contacto Imanol Salvador).

### 14.2 Reglas aplicadas en la carga (para replicarlas si se reimporta)
| Situación | Tratamiento |
|---|---|
| Facturado en oct/nov 2026 con concepto recurrente | Cliente **activo**; €/mes = última factura; planes trimestrales ÷ 3; inicio = primera factura; duración 6 meses (3 si trimestral) |
| Sigue facturándose después de terminar su periodo de 6 meses | Se considera renovado: el contrato actual empieza en el último múltiplo de 6 meses (evita avisos de "vencido" falsos); `fecha_alta` conserva la primera factura |
| Plan recurrente que dejó de facturarse | Cliente **baja**, contrato `no_renueva` con fechas reales |
| Trabajo suelto (grabación, locución, branding, consultoría…) | Cliente **baja** con nota "Trabajo puntual", contrato con `importe_mensual = 0`, `importe_unico = total`, `no_renueva`. **No cuenta para la tasa de renovación.** |
| Facturas emitidas a **B9 Business & Digital Consulting** | El cliente es la **empresa final** que figura en el concepto (Gabi Sola, MTX, Valeria, Beatriz Sellés, Dental Amezola, Asier Arteaga, Izpira…), con nota "Facturado a través de B9 Business & Digital Consulting (anuncios)" |
| Persona física con sociedad | Una sola ficha: "Asier Arteaga (AAACOACHING SL)"; el plan anterior queda como contrato `renovado` en su historial |

### 14.3 Correcciones confirmadas por el dueño
Leire Psicóloga: plan de 6 meses prepagado (4.859 € → 809,83 €/mes, 13/08/2026–13/02/2027) · Asier Arteaga: activo vía AAACOACHING, 2.100 €/mes · Home Rental San Sebastián: branding en 2 pagos de 1.500 € (puntual) · Lorea Bihotz: 3.000 € de bienvenida (pago único; cuota posterior por confirmar) · Drunkat = Okey Okao Soluciones Online · Iñaki (ABX) es responsable comercial de Lorea Bihotz, Benta Berri y Drunkat · Propuesta "gchjgvkjmnb – Podcast 10" = Dezetaa Value Consulting (aceptada).

### 14.4 Pendientes de datos
Email y clientes de Raquel (ABX) · cuota posterior de Lorea Bihotz · responsables internos por cliente · dos facturas de B9 Business sin cliente asignable (890 € "Gestión de contenido", abril; 1.488 € "Plan estudio 2 meses", abril) · propuestas históricas (estaban en conversaciones de Claude; pueden importarse con el script o subirse con el conector) · propuestas de Rosario y Ania (vendidas por Iñaki).

---

## 15. Guía de integración en el CRM universal (TypeScript)

> No se ha podido inspeccionar `benatsanz/b9-tracker` (repositorio privado sin acceso al redactar este documento). Esta guía es válida para cualquier proyecto TypeScript; adaptar los nombres al stack real del CRM universal.

### 15.1 Qué se integra (alcance funcional mínimo, sin pérdida)
1. Modelo de datos completo (§6) y **todas** las reglas de §7.
2. Flujos de propuesta: alta, versiones, seguimiento 7/30, aceptar, denegar, máquina de estados (§9.2–9.4).
3. Clientes, contratos encadenados, responsables, notas, archivos (§9.5).
4. Renovaciones con las 4 acciones y la comprobación diaria (§9.6, §9.14).
5. Extracción IA y lógica de destino (lead nuevo / versión / upsell) (§9.7–9.8).
6. Entradas automáticas: conector MCP para Claude, endpoint de ingesta, importación en bloque (§9.9–9.11).
7. Dashboard con las fórmulas exactas (§9.12).
8. Notificaciones y emails idempotentes (§9.13).
9. Roles con la garantía "Equipo nunca ve importes" (§8).
10. CSV (§9.16).

### 15.2 Estrategias posibles

| Estrategia | Descripción | Pros | Contras | Recomendación |
|---|---|---|---|---|
| **A. Módulo nativo** | Portar esquema, lógica y pantallas al CRM universal (un módulo "Ventas / Propuestas") | Una sola app, un solo login, datos unificados | Más trabajo de UI; hay que traducir RLS si el CRM universal no usa Postgres/Supabase | ✅ Si el CRM universal usa Postgres (idealmente Supabase) |
| **B. Servicio enlazado** | Mantener este CRM como servicio y consumirlo desde el universal (API/iframe/SSO) | Rápido; nada se rompe | Dos apps, dos logins (salvo SSO), datos duplicados | Transición temporal |
| **C. Híbrida** | Mover primero **base de datos + lógica de servidor** (`lib/`, RPC) al universal; la UI actual sigue apuntando a la nueva base de datos hasta reescribirla | Migración gradual sin parar el negocio | Coordinación de despliegues | ✅ Si se quiere migrar sin corte |

### 15.3 Qué se puede reutilizar tal cual y qué hay que reescribir

| Pieza | Reutilización | Notas |
|---|---|---|
| `supabase/migrations/*.sql` (o `instalar.sql`) | **Tal cual** en Postgres/Supabase | Si el universal es multi-empresa, añadir `organizacion_id` (§15.5). Si se usan nombres en inglés, renombrar con el glosario (§3). |
| `src/lib/extraccion.ts` | **Tal cual** | Depende de `@anthropic-ai/sdk` y `zod`. Mantener modelo, esquema, prompt y *fallbacks*. |
| `src/lib/ingesta.ts` | Casi tal cual | Recibe un `SupabaseClient`; con otro ORM, sustituir las consultas manteniendo `planificar` (normalización + sufijos societarios + prioridad versión > upsell > nuevo). |
| `src/lib/diario.ts`, `src/lib/email.ts` | Casi tal cual | Mantener claves de idempotencia y umbrales. Programar con el cron del universal (o Vercel Schedules). |
| `src/app/api/mcp/[token]/route.ts` | **Tal cual** como Route Handler (Next.js) o adaptado a otro framework HTTP | Respetar el 404 de descubrimiento OAuth y que el dominio sea público. Si el universal tiene OAuth, se puede migrar a un conector con OAuth en lugar del token en la URL. |
| `src/app/api/ingesta/route.ts`, `api/export/*` | Casi tal cual | |
| `src/lib/etiquetas.ts`, `csv.ts` | Tal cual | Etiquetas, colores y formatos en español. |
| Componentes React (`src/components`, páginas) | Reutilizables si el universal usa React + Tailwind | Las utilidades `btn-*`, `input`, `tarjeta`… están en `globals.css` (`@utility`). Sustituir por el sistema de diseño del universal si lo tiene. |
| Server Actions | Si el universal es Next.js App Router, tal cual | En otros frameworks, convertirlas en endpoints/handlers equivalentes conservando validaciones. |
| Auth (`sesion.ts`, middleware, trigger `alta_usuario`) | **Reescribir** según la autenticación del universal | Mantener: invitación por email, roles, usuario inactivo sin acceso, dueño pre-registrado, no poder cambiarse el propio rol. |

### 15.4 Si el CRM universal **no** usa Supabase/Postgres con RLS
Las garantías de RLS deben reimplementarse en la capa de servidor del universal (una función de autorización por recurso):
- **Equipo**: filtrar clientes por asignación (`cliente_responsables` → `equipo.usuario_id = usuario`), y **no devolver nunca** `contratos`, `propuestas`, `motivos` ni campos de importe en ninguna respuesta (incluidos listados, exportaciones y búsquedas).
- **Comercial**: todo salvo administración.
- Las funciones RPC (§7.7) deben convertirse en **servicios transaccionales** (una transacción por operación) con las mismas precondiciones y efectos, y los triggers en lógica de dominio que se ejecute siempre (no solo desde la UI): denegar sin motivo imposible, fecha de fin calculada, baja con motivo, historial de estados, descarte automático de versiones al aceptar.

### 15.5 Multi-empresa (si el CRM universal da servicio a varias marcas/sociedades)
- Añadir `organizacion_id uuid not null` a todas las tablas de negocio (`clientes`, `oportunidades`, `propuestas`, `contratos`, `equipo`, `servicios`, `funciones_internas`, `configuracion`, `notificaciones`, `recordatorios`, `motivos`, `notas`, `archivos`, `avisos_renovacion`, `emails_enviados`, `invitaciones`).
- Añadir la condición de organización a **todas** las políticas RLS y funciones (`mi_rol()` pasaría a ser por organización).
- La detección de cliente/versión (`planificar`) y la deduplicación por hash deben acotarse a la organización.
- `configuracion.objetivo_mrr` por organización.
- B9 Creative Studios, B9 Business & Digital Consulting y ABX podrían modelarse como organizaciones distintas o como "canales" de una misma organización (hoy son: B9 = organización, ABX = `equipo.empresa`, B9 Business = persona-canal en `equipo`).

### 15.6 Plan de migración paso a paso (estrategia A/C)
1. **Acceso y lectura**: dar acceso al repositorio del universal; leer este documento y `README.md`; levantar este CRM en local (§16).
2. **Esquema**: aplicar las migraciones en la base de datos del universal (en un esquema propio, p. ej. `ventas`, o en `public` con prefijos), con los cambios de §15.5 si aplica. Ejecutar las pruebas de §16.3 contra la nueva base de datos.
3. **Lógica de servidor**: copiar `lib/extraccion.ts`, `lib/ingesta.ts`, `lib/diario.ts`, `lib/email.ts`, `lib/csv.ts`, `lib/etiquetas.ts`; adaptar el cliente de base de datos.
4. **Endpoints**: portar `api/mcp`, `api/ingesta`, `api/cron/diario`, `api/export/*`. Programar la comprobación diaria.
5. **UI**: portar pantallas (o reescribirlas con el sistema de diseño del universal) siguiendo §9 (campos, validaciones, textos, estados).
6. **Auth y roles**: mapear usuarios del universal a `direccion/comercial/equipo` (o a los roles equivalentes) y replicar §8.
7. **Migración de datos** (corte):
   - Exportar de producción: `pg_dump` del esquema `public` (tablas de §6) o `COPY` por tabla, más los objetos de los buckets `propuestas` y `clientes` (Storage API o `supabase storage cp`). Respetar el orden de claves foráneas: `equipo` → `funciones_internas`/`servicios` → `clientes` → `cliente_responsables` → `oportunidades` → `propuestas` → `propuesta_servicios`/`propuesta_eventos` → `contratos` → `avisos_renovacion` → `motivos` → `recordatorios`/`notas`/`archivos` → `notificaciones`/`emails_enviados`/`configuracion`.
   - **Conservar los UUID** (los enlaces internos de notificaciones, emails y el historial dependen de ellos).
   - Los usuarios (`usuarios`) dependen de `auth.users`: recrearlos en la autenticación del universal y reasignar por email.
8. **Cambiar integraciones al nuevo dominio**: URL del conector en claude.ai (nuevo `MCP_SECRET`), `CRM_URL` del Apps Script, cron, redirecciones de Google OAuth, `NEXT_PUBLIC_SITE_URL`, remitente de Resend.
9. **Verificación** (checklist §15.7) y apagado de este proyecto (pausar Vercel, mantener Supabase en solo lectura unas semanas).

### 15.7 Checklist de aceptación de la integración
- [ ] Denegar sin motivo es imposible también llamando a la API directamente.
- [ ] Aceptar una versión descarta las otras versiones abiertas y crea/actualiza el cliente sin duplicarlo (mismo email o mismo nombre sin sufijos societarios).
- [ ] La fecha de fin se calcula sola y se puede editar y revertir.
- [ ] Las 4 acciones de renovación producen exactamente los efectos de §7.7.
- [ ] La comprobación diaria envía 30/15/7 una sola vez por contrato y umbral, y no duplica nada al ejecutarse dos veces.
- [ ] Un usuario Equipo no obtiene ningún importe por ninguna vía (UI, API, exportación).
- [ ] El conector de Claude funciona desde claude.ai (descubrimiento OAuth = 404, dominio público, `tools/call` crea la propuesta).
- [ ] La extracción IA rellena los campos y no duplica archivos (hash).
- [ ] Los KPIs del dashboard coinciden con los de este CRM para los mismos datos (MRR, cierre mes/90 días, MRR en riesgo, tasa de renovación excluyendo puntuales).
- [ ] CSV abren correctamente en Excel en español.
- [ ] Todo el texto de la interfaz sigue en español y la vista móvil no desborda.

---

## 16. Desarrollo local, pruebas y verificación

### 16.1 Puesta en marcha
```bash
npm install
npx supabase start            # Docker; aplica supabase/migrations
cp .env.example .env.local    # pegar URL y claves que muestra el comando anterior; NEXT_PUBLIC_DEV_LOGIN=1
node --env-file=.env.local scripts/datos-demo.mjs   # usuario aitor@demo.local / demo1234 y datos de ejemplo
npm run dev
```
En entornos sin acceso a `ghcr.io`/ECR, `SUPABASE_INTERNAL_IMAGE_REGISTRY=docker.io npx supabase start -x realtime,edge-runtime,logflare,vector,imgproxy,supavisor,mailpit,studio,postgres-meta`.

### 16.2 Datos de ejemplo (`scripts/datos-demo.mjs`)
Se niega a ejecutarse contra un host que no sea local. Crea: usuario de Dirección, equipo (Aitor, Laura guionista, Marcos filmmaker, Comercial ABX), 4 oportunidades abiertas (una con versiones A/B, una enviada hace 35 días vendida por ABX, una en negociación con versión "final", un borrador), 2 clientes activos (uno con renovación a 21 días), 7 propuestas históricas decididas con motivos y un recordatorio para hoy.

### 16.3 Pruebas realizadas (manuales y automatizadas con Playwright y SQL)
| Área | Prueba | Resultado |
|---|---|---|
| Base de datos | Denegar sin motivo vía SQL | Rechazado por el trigger |
| | `aceptar_propuesta` | Cliente creado, versión B descartada, contrato con fin calculado, responsables asignados |
| | `denegar_propuesta` con comentario vacío / válido + recontactar | Error / denegada + recordatorio |
| | `renovar_igual`, `no_renueva` | Nuevo periodo con setup 0 / cliente a baja programada |
| | Instalación completa (`instalar.sql`) en base de datos vacía | 22 tablas/vistas, sin errores |
| Roles | Acceso directo a la base de datos con usuarios Equipo, Comercial y no invitado | Equipo: 2 clientes, 0 contratos, 0 propuestas; no invitado: 0 en todo |
| | UI por rol | Equipo: solo Clientes y Avisos, sin €, CSV 403; Comercial: sin Ajustes |
| E2E (Playwright) | Login, alta con PDF, versión B, aceptar desde aviso, denegar con recontactar, renovar igual, no renueva, renovar con cambios + aceptar, dashboard, avisos | Correcto, sin errores de consola |
| Móvil | Ancho de documento en iPhone 13 (390 px) en todas las pantallas | Sin desbordamiento |
| Cron | Simulación de días (hoy, repetición, +8, +15, +16, +17, +20) | 30/15/7 una vez, sin duplicados, posponer y baja programada correctos |
| Ingesta | 401 sin secreto, error claro sin clave de IA | Correcto |
| Detección de cliente | Mayúsculas, sin tilde, sufijos "S.L."/", SL" | Correcto |
| MCP | `initialize`, `notifications/initialized` (202), `tools/list`, `tools/call`, token inválido (401), descubrimiento OAuth (404) | Correcto; verificado desde claude.ai en producción |
| IA | Propuesta real desde Claude en producción | Datos extraídos correctamente |

No hay una batería de tests automatizados en el repositorio (las pruebas se hicieron con scripts ad hoc); **recomendado** añadir tests de integración SQL (pgTAP o scripts) para §7 y E2E con Playwright para §9 al integrarlo.

---

## 17. Operación: despliegue, registros, copias, secretos

- **Despliegue**: push a `main` → Vercel compila (`next build`) y publica en producción. Vercel bloquea versiones de Next.js con vulnerabilidades conocidas (ocurrió con 15.5.4 → se actualizó a 15.5.29).
- **Migraciones**: aplicar los SQL nuevos en Supabase (SQL Editor o `supabase db push`) **antes** de desplegar el código que los usa; regenerar `instalar.sql` (`npm run sql-instalacion`).
- **Registros**: Vercel → proyecto → *Logs* (funciones, cron); *Settings → Cron Jobs* para lanzar la comprobación diaria a mano. Tabla `emails_enviados` para auditar emails.
- **Copias de seguridad**: plan Free de Supabase = limitadas → contratar Pro (copias diarias y sin pausas).
- **Rotación de secretos**: generar nuevo valor en Vercel → *Redeploy*. Para `MCP_SECRET`, actualizar después la URL del conector en claude.ai (Ajustes del CRM muestra la nueva). Para `INGESTA_SECRET`, actualizar la propiedad del Apps Script.
- **Tokens temporales usados durante la construcción** (Supabase y Vercel, para configurar por API): eran de corta duración; revisar y borrar en *Supabase → Account → Access Tokens* y *Vercel → Account → Tokens* si siguen existiendo.

---

## 18. Limitaciones conocidas, deuda técnica y decisiones de diseño

### 18.1 Limitaciones y deuda
| # | Tema | Impacto | Propuesta |
|---|---|---|---|
| L1 | Sin base de datos de staging: las previews de Vercel usan la de producción | Riesgo al probar previews | Crear un proyecto Supabase de staging y variables por entorno |
| L2 | Emails simulados hasta configurar Resend y DNS | No llegan avisos por email | Completar Resend + DNS |
| L3 | App de Google en modo prueba | Cada usuario debe añadirse a mano en Google Cloud | Completar la página de marca y publicar la app |
| L4 | Supabase Free | Pausa por inactividad, copias limitadas | Plan Pro |
| L5 | Sin tests automatizados en el repositorio | Regresiones posibles | Ver §16.3 |
| L6 | Holded solo como carga inicial | Facturación real y CRM pueden divergir | Integración periódica (contactos/facturas) o webhook |
| L7 | "Vendida por" es por propuesta; los clientes importados no tienen propuesta → no aparecen en "Rendimiento por vendedor" | KPI de vendedores incompleto para el histórico | Añadir `canal`/`vendedor` a `clientes` o crear propuestas históricas |
| L8 | Trabajos puntuales se guardan como clientes `baja` | Semántica forzada | Estado o tipo de cliente "puntual" |
| L9 | El conector de Claude usa token en la URL | Si la URL se filtra, cualquiera puede crear propuestas (no leer) | Rotar `MCP_SECRET`; a futuro, conector con OAuth |
| L10 | Límite de 4,5 MB en `/api/ingesta` (Vercel) | PDFs grandes desde Drive se saltan | Subida directa a Storage + aviso |
| L11 | `planificar` carga hasta 5.000 oportunidades/clientes en memoria | Correcto a esta escala; no escala indefinidamente | Columna normalizada indexada (`empresa_clave`) |
| L12 | Comprobación diaria sin bloqueo concurrente | Dos ejecuciones simultáneas podrían intentar el mismo email (la clave única lo impide, pero se registra un "repetido") | Advisory lock |

### 18.2 Decisiones de diseño (y por qué)
- **Oportunidad + versiones**: un cliente recibe varias opciones (A, B, final); agruparlas permite que al aceptar una se descarten las demás y que las métricas de cierre no cuenten opciones descartadas como pérdidas.
- **Contratos como periodos encadenados** (en lugar de actualizar uno): conserva el historial de importes, permite medir la tasa de renovación y que el MRR cuente el periodo en curso aunque ya esté renovado.
- **Responsable comercial y personas en `equipo` (no en `usuarios`)**: los comerciales de ABX y el equipo de B9 deben recibir avisos y asignarse sin necesitar login.
- **Reglas en la base de datos**: hay cuatro vías de entrada (UI, script, Drive, Claude); solo así se garantiza que todas cumplen las mismas reglas.
- **IA solo en el servidor y con salida estructurada**: la clave nunca llega al navegador; el esquema Zod garantiza datos válidos y limita los servicios al catálogo.
- **Idempotencia por hash y por clave**: las integraciones automáticas pueden reintentar sin crear duplicados.
- **Conector MCP sin estado**: compatible con funciones *serverless* sin almacenamiento de sesión.
- **Región `fra1` + Supabase Frankfurt**: latencia baja desde España y datos en la UE (RGPD).
- **Registro por email/contraseña desactivado**: con invitaciones por email, una cuenta con contraseña sin verificar podría suplantar a un invitado.

---

## 19. Anexos

### 19.1 Migraciones (orden y contenido)
| Archivo | Contenido |
|---|---|
| `20261117000001_modelo_datos.sql` | Enums, todas las tablas base, vistas `v_propuestas`, triggers de propuestas/contratos, alta de usuarios, RLS, buckets y políticas de Storage, catálogos iniciales |
| `20261118000001_aceptar_denegar_clientes.sql` | `equipo.empresa`, `propuestas.vendida_por` y `contrato_renovado_id`, responsable comercial → equipo, `v_contratos`, RPC de aceptar/denegar/renovaciones/baja, trigger de baja |
| `20261119000001_ingesta_ia.sql` | `propuestas.revisada` y `origen`, recreación de `v_propuestas` |
| `20261120000001_dashboard_avisos.sql` | `configuracion` (objetivo 50.000), `emails_enviados` |
| `20261121000001_roles.sql` | `alta_usuario` con enlace a equipo, trigger `usuarios_proteger` |
| `20261122000001_dueno.sql` | "Primer usuario = Dirección" solo si no hay invitaciones |
| `20261123000001_origen_claude.sql` | `origen` admite `claude` |

### 19.2 Colores de estado (Tailwind)
Borrador `zinc-100/700` · Enviada `sky-100/800` · En negociación `amber-100/800` · Aceptada `emerald-100/800` · Denegada `red-100/800` · Sin respuesta `zinc-200/600` · Descartada `zinc-100/500` tachado. Cliente: Onboarding `sky`, Activo `emerald`, En pausa `amber`, Baja programada `orange`, Baja `zinc`. Color de marca `#7c3aed` (`marca-500`).

### 19.3 Formatos
- Moneda: `Intl.NumberFormat("es-ES", { style: "currency", currency: "EUR" })`, sin decimales en listados y con 2 en la ficha de propuesta.
- Fechas: `dd/mm/aaaa`; fecha-hora en `Europe/Madrid`; "hoy" calculado en `Europe/Madrid`.

### 19.4 Historial del proyecto
| Fecha | Hito |
|---|---|
| 17/11/2026 | Fase 1: modelo de datos y propuestas |
| 18/11/2026 | Fase 2: aceptar/denegar, clientes, renovaciones |
| 18/11/2026 | Fase 3: IA, importación, Drive |
| 18/11/2026 | Fase 4: dashboard, emails, comprobación diaria |
| 19/11/2026 | Fase 5: roles, instalación, README; despliegue en Supabase + Vercel; Google OAuth |
| 19/11/2026 | Conector de Claude (MCP) operativo en producción |
| 19–20/11/2026 | Carga de datos reales desde Holded y correcciones del dueño |
| 13/12/2026 | Este documento |

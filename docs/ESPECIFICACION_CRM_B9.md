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


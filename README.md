# Padel Weekend · App de torneos de pádel amateur

Aplicación web para organizar un torneo de pádel amateur en Belén (Catamarca): inscripción online, armado de zonas y fixture, resultados en vivo y cuadro final, con un panel para el organizador.
La diseñé y desarrollé de punta a punta como freelance.

**App en producción:** [padelweekend.web.app](https://padelweekend.web.app)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white)
![Preact](https://img.shields.io/badge/Preact-673AB8?logo=preact&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)

<p>
  <img src="img/escritorio.png" alt="Padel Weekend en escritorio: próximos partidos y últimos resultados" width="68%">
  <img src="img/movil.png" alt="Padel Weekend en el celular" width="28%">
</p>

<sub>Los nombres de los jugadores están difuminados en las capturas.</sub>

> 🔒 El código es privado. Acá documento el proyecto y puedo mostrar el código en una entrevista.

## El problema

Un torneo amateur con varias categorías implica inscripciones, comprobantes de pago, zonas según la disponibilidad de cada pareja, horarios sin choques de cancha y resultados que jugadores y público quieren seguir. Sin una herramienta propia, todo eso se hace a mano.

## Mi rol

- Relevamiento con el organizador: categorías, cupos, sedes, horarios y reglas del torneo.
- Definición de un **contrato de datos y API** como fuente única de verdad antes de programar.
- Desarrollo de la app pública, el panel, el backend y la lógica del torneo.
- Pruebas, despliegue y acompañamiento durante cada edición.

## Qué hace

**App pública**
- Inicio con próximos partidos y últimos resultados en vivo, cupos por categoría y cuenta regresiva.
- Inscripción de parejas en 3 pasos, con el **comprobante de pago cifrado en el navegador**.
- Inscripción de jugadores sin pareja, que el organizador empareja después.
- Vista del torneo: zonas, posiciones, cuadro final, campeones y sponsors.

**Panel del organizador**
- Gestión de inscripciones y estado de pago, carga manual de parejas y exportación a CSV.
- **Zonas armadas según la disponibilidad horaria** de cada pareja.
- **Fixture que rechaza choques** de cancha o de pareja.
- Resultados al mejor de 3 sets con súper tie-break y cuadro final automático.
- Configuración editable: categorías, precios, fechas, sedes y canchas.
- Mensajes de WhatsApp listos para enviar a cada pareja.

## Stack

- **Monorepo con npm workspaces, todo en TypeScript:**
  - `landing`: Astro (sitio estático).
  - `admin`: Preact + Vite.
  - `shared`: esquemas Zod y lógica del torneo (zonas, fixture, horarios, cupos, cifrado).
  - `functions`: 22 Cloud Functions (Node.js 22) entre funciones invocables y triggers.
- **Firebase:** Firestore, Authentication (Google con claim de administrador), App Check con reCAPTCHA Enterprise y Hosting con 2 sitios.
- **Email** transaccional con Nodemailer.

## Arquitectura

```mermaid
flowchart LR
    J[Jugadores y público] --> L[Landing Astro]
    O[Organizador] --> A[Panel Preact]
    L -->|inscripción + comprobante cifrado| F[Cloud Functions<br/>Zod + transacciones]
    A --> F
    F --> DB[(Firestore)]
    DB -->|solo datos públicos| L
    SH[shared: esquemas y lógica del torneo] -.-> L & A & F
```

La lógica del torneo vive en un paquete compartido y probado, que usan la landing, el panel y las funciones.

## Seguridad

- **Escrituras solo por servidor:** el navegador nunca escribe directo en la base; todo pasa por Cloud Functions con validación Zod y transacciones.
- **Comprobantes cifrados de extremo a extremo:** AES-256-GCM con la clave envuelta en RSA-OAEP 3072 en el navegador; solo el panel puede descifrarlos, con una clave privada guardada en Secret Manager.
- **Lecturas públicas mínimas:** muestran nombres y resultados, sin datos personales.
- **Anti-abuso:** App Check con tokens de un solo uso, límites por IP y por email, y protección contra payloads sobredimensionados.
- **Encabezados estrictos:** CSP, HSTS preload, X-Frame-Options y Permissions-Policy.
- **Auditoría de seguridad y dependencias** documentada (diciembre de 2026).

## Calidad

Alrededor de 200 tests con Vitest:
- Unitarios de la lógica del torneo y de las funciones.
- De integración con los emuladores de Auth, Firestore y Functions.
- De reglas de seguridad.

## Desarrollo asistido por IA

Desarrollado con **Claude Code**:
- `CLAUDE.md` con decisiones y estado.
- Un contrato de datos (`CONTRACT.md`) que guía a la IA y a mí.
- 5 subagentes especializados: backend Firebase, panel, lógica del torneo, auditoría de seguridad y video.
- Una skill propia con el sistema de diseño.

La IA genera y propone; yo reviso, pruebo y decido.

## Resultados

- **6.ª edición** (octubre de 2026): 74 inscripciones en 7 categorías, torneo completo con zonas, cuadro y campeones gestionados desde la app.
- **7.ª edición** (diciembre de 2026): 43 parejas.

---

**Mateo Laureano Hernández** · Desarrollador Full Stack · [GitHub](https://github.com/mateolaureano-dev) · [tomcomsoftware.com](https://tomcomsoftware.com)

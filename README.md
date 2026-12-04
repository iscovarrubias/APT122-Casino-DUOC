<p align="center">
  <img src="https://raw.githubusercontent.com/iscovarrubias/APT122-Casino-DUOC/main/FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/frontend/public/logo.svg#gh-light-mode-only" alt="Casinos DuocUC" width="320">
  <img src="https://raw.githubusercontent.com/iscovarrubias/APT122-Casino-DUOC/main/FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/frontend/public/logooscuro.svg#gh-dark-mode-only" alt="Casinos DuocUC" width="320">
</p>

# Proyecto APT122: Plataforma de gestión y análisis de la oferta gastronómica del Casino DUOC UC

Plataforma web para el casino de la sede Valparaíso de DUOC UC, los estudiantes consultan el menú del día desde el celular o el computador antes de ir al casino, y el personal planifica el menú, controla la jornada de almuerzos y analiza la demanda con datos.

**Aplicación publicada:** [casino-duoc-web.onrender.com](https://casino-duoc-web.onrender.com/)

## Equipo

| Integrante | Usuario GitHub | Rol en el proyecto | Rol Scrum |
|---|---|---|---|
| **Isabella Covarrubias** | [@iscovarrubias](https://github.com/iscovarrubias) | Líder técnica y desarrolladora full-stack | Product Owner y equipo de desarrollo |
| **Diego Díaz** | [@diediazp](https://github.com/diediazp) | Aseguramiento de calidad, infraestructura y documentación | Scrum Master y equipo de desarrollo |

**Isabella** hizo el levantamiento con usuarios, definió la arquitectura y el modelo de datos, y programó los módulos del sistema (backend y frontend). También priorizó el backlog y grabó los manuales en video.

**Diego** se encargó de la calidad del producto: probó y corrigió cada módulo, escribió el plan y las pruebas automatizadas, y armó la integración continua, la revisión de seguridad y Docker. También hizo los diagramas UML, los requisitos no funcionales y la organización de los entregables.

### Cómo trabajamos

Gran parte del sistema se hizo **en pareja**: Isabella programaba un módulo y Diego lo probaba, corregía los errores que encontraba y hacía el commit de esas correcciones. Por eso el historial de Git no muestra el reparto completo: muchos commits de Diego son pruebas y correcciones de módulos programados por Isabella, y la tabla siguiente registra quién hizo qué.

### Aporte por integrante

| Área | Isabella | Diego |
|---|---|---|
| Levantamiento: entrevista al casino, encuesta y consulta a la nutricionista | ✔ Lo hizo | — |
| Documento de alcance y Guía 1.5 | Redactó el contenido | Revisó y dio formato |
| Product Vision y Product Backlog | ✔ Lo hizo (Product Owner) | — |
| Sprint Backlog, Sprint Reviews y retrospectivas | Participó | Registró las actas (Scrum Master) |
| Definition of Done y requisitos no funcionales | — | ✔ Lo hizo |
| Arquitectura e identidad visual | ✔ Lo hizo | — |
| Modelo de datos | Lo diseñó | Hizo el diagrama ER y lo validó |
| Migraciones y datos de prueba | Escribió las migraciones | Preparó los datos de prueba |
| Diagramas UML | — | ✔ Lo hizo |
| Backend: autenticación JWT y roles | ✔ Lo hizo | — |
| Backend: Microsoft Entra ID, menú, jornada, stock, SSE, predicción de demanda y de agotamiento, nutrición y alergias | Programó | Probó y corrigió |
| Avisos por correo y envío programado | — | ✔ Lo hizo |
| Frontend: interfaz, panel de gestión, menú público, perfil del estudiante y diseño responsivo | Programó | Probó y corrigió |
| Términos y política de privacidad | — | ✔ Lo hizo |
| Plan de pruebas e informe de resultados | — | ✔ Lo hizo |
| Pruebas automatizadas (unitarias, integración, E2E y rendimiento) | Apoyó en sus módulos | Las lideró |
| Integración continua, CodeQL y Dependabot | Configuró | Probó y corrigió |
| Docker | — | ✔ Lo hizo |
| Despliegue en Render y validación con usuarios | En pareja | En pareja |
| Manual técnico | ✔ Lo hizo | — |
| Manuales de usuario y videos | ✔ Lo hizo | — |
| Informes de Fase 2 y Fase 3 | Redactó | Redactó |
| Presentaciones y video de simulación | En pareja | En pareja |
| Organización del repositorio y entregables | — | ✔ Lo hizo |

## Componente de innovación

La idea inicial era que los estudiantes pudieran consultar el menú desde el celular. Eso por sí solo es un CRUD de menú, como observó la docente. La innovación del proyecto está en **pasar de publicar el menú a gestionar la oferta del casino con datos**:

| Innovación | Qué resuelve | Cómo funciona |
|---|---|---|
| **Predicción de demanda por categoría** | El casino prepara a ojo: algunos días sobra comida y otros se agota temprano. | Sugiere cuántas porciones preparar con un rango mínimo-máximo. Usa los últimos mismos días de la semana y corrige al alza los días en que el plato se agotó, porque lo vendido ese día fue menos que la demanda real. |
| **Validación de la predicción (backtesting)** | Una predicción sin medir no sirve para decidir. | El sistema prueba la predicción contra días pasados y muestra su error promedio comparado con un promedio simple, para saber si realmente aporta. |
| **Hora estimada de agotamiento** | El estudiante llega y el plato ya no está. | Con el ritmo de venta del día y la curva histórica, estima a qué hora se agotará cada plato. |
| **Disponibilidad real en tiempo real** | La planificación mensual no refleja lo que pasa durante el día (confirmado en la entrevista con la encargada del casino). | Cada venta en caja descuenta el stock exacto, y el menú público se actualiza al instante (SSE) mostrando lo que queda y lo agotado. |
| **Personalización por alergias** | Los estudiantes confían poco en la información de alérgenos (2,23/5 en la encuesta, n=31). | El estudiante marca sus alergias y el menú le avisa en los platos que las contienen. La información nutricional se calcula desde los ingredientes y nunca se inventa: si falta un dato, se muestra "No disponible". |
| **Diseño preparado para el concesionario** | El casino lo opera Campomar Ltda., no DUOC, así que no hay acceso garantizado a sus datos de caja. | El modelo distingue el origen de cada venta (real, importada o simulada) y funciona en los tres escenarios (A, B o C) sin rediseñarse. |

Detalle completo en [07_Componente_Innovacion_Casino_DUOC.md](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/07_Componente_Innovacion_Casino_DUOC.md).

**Alcance de la innovación:** la predicción es estadística (promedio ponderado con corrección por agotamientos), no aprendizaje automático. Además, hoy se valida con datos de venta simulados (escenario C). Con datos reales de Campomar (escenarios A o B) solo cambia la fuente de datos.

## Hallazgo clave del levantamiento

El casino no lo administra DUOC directamente, sino un concesionario externo, **Campomar Ltda.**, lo que confirmamos con información pública de la empresa y con el jefe de carrera. Por eso la integración con el sistema de caja del concesionario se trata como una funcionalidad condicionada a la factibilidad técnica y a una autorización institucional, y no como un requisito del MVP. El proyecto contempla tres escenarios:

| Escenario | Qué requiere | Estado |
|---|---|---|
| A, integración real | Un acuerdo entre DUOC y Campomar para conectarse a su caja | Pendiente |
| B, importación de datos | Que Campomar acceda a exportar sus ventas | Pendiente |
| C, datos simulados | Nada externo, es el camino base | En uso |

Las ventas simuladas quedan marcadas como `simulado` en la base de datos y la predicción avisa cuando trabaja con ellas. Si se concreta el escenario A o B, cambia la fuente de los datos y el modelo se mantiene igual.

## Levantamiento de información (Fase 1)

- **Entrevista con la encargada del casino:** confirmó que la planificación del menú puede cambiar durante el día por razones operativas, por eso el sistema separa lo planificado de lo que realmente está disponible.
- **Encuesta a 31 estudiantes:** el 87 % usaría una plataforma web para revisar el menú, y la confianza en la información actual de alérgenos e ingredientes fue de 2,23 sobre 5.
- **Afiche de planificación mensual de Campomar:** muestra que la información del menú ya existe, pero llega a docentes y administrativos y no a los estudiantes. El menú cargado en la demostración se basa en este afiche.
- **Respuesta de la nutricionista:** confirmó que los alérgenos se declaran por preparación y que hoy no existe información nutricional completa documentada para cada plato.

## Qué hace la plataforma

**Estudiantes.** Consultan el menú del día por categoría (General, JUNAEB, Vegetariano e Hipocalórico) con precio, calorías, ingredientes, tabla nutricional y alérgenos, sin necesidad de cuenta. Ven en tiempo real cuántas porciones quedan, y el menú les avisa en qué momento está la jornada: antes de iniciarse muestra "Aún no inicia la jornada", después del cierre indica que la jornada de almuerzos terminó, y los fines de semana los invita a revisar el menú de la semana siguiente. Con su cuenta institucional pueden registrar alergias, elegir su categoría favorita, marcar platos favoritos y dejar calificaciones con comentario.

**Personal del casino.** Según su rol (Administrador, Personal Casino, Cajero o Nutricionista), planifica el menú por día o por mes con sugerencias de cantidad, revisa la receta de cada plato y crea variaciones cuando un día se prepara distinto, gestiona ingredientes y preparaciones con cálculo nutricional automático, vende combos en caja con un toque, controla el stock durante la jornada, cierra con conteo de sobrantes y analiza ventas, agotamientos, predicción y opiniones.

## Estado del proyecto

**Fase 1, definición del proyecto APT:** cerrada. Incluyó el levantamiento, la especificación de requerimientos, el documento de alcance y el backlog de historias de usuario.

**Fase 2, diseño y desarrollo:** cerrada. El sistema está publicado y funcionando de punta a punta tras 22 sprints. Cada sprint se refleja en una migración de la base de datos:

| Sprint | Contenido |
|---|---|
| 1 | Login con JWT, roles y gestión de preparaciones |
| 2 | Planificación del menú, alérgenos e información nutricional |
| 3 | Disponibilidad del día, historial de menús, análisis básico y zona horaria de Chile |
| 4 | Tipo de componente y subida de imágenes |
| 5 | Ingredientes con composición por 100 g y cálculo nutricional desde la receta |
| 6 | Jornada (inicio, venta y cierre), stock exacto por movimientos, roles Cajero y Nutricionista, tiempo real con SSE |
| 7 | Vista mensual, copia de menús entre fechas y precio por categoría |
| 8 | Perfil del estudiante (alergias, favoritos y calificaciones) y predicción de demanda con backtesting |
| 9 | Categoría preferida del estudiante |
| 10 y 11 | Historial de opiniones que conserva las editadas y eliminadas, con el correo del autor |
| 12 | Inicio de sesión con Microsoft Entra ID y tickets de acceso de un solo uso |
| 13 | Índices de rendimiento en la planificación |
| 14 | Tema claro u oscuro guardado por usuario |
| 15 | Imágenes de las preparaciones guardadas en la base de datos |
| 16 y 17 | Composición del combo por categoría (ensalada, sopa, pan, postre o fruta y bebida) |
| 18 | La categoría "Principal" pasa a llamarse "General" |
| 19 y 20 | Tipos de venta (combo, solo plato y completo con bebida de máquina) y corrección del cierre de jornada |
| 21 | Variaciones de receta en la planificación |
| 22 | Hora estimada de agotamiento para los estudiantes, avisos por correo del menú semanal y de los favoritos, y páginas de Términos y Privacidad |

**Fase 3, cierre y presentación:** en curso. Incluye los documentos de cierre, la validación con usuarios y la presentación final ante la comisión.

## Resultados del cierre (Fase 3)

| Indicador | Resultado |
|---|---|
| Objetivos específicos | OE1 a OE6 cumplidos |
| Avance del backlog | 231 de 231 puntos entregados en 22 sprints, con 12 cambios de alcance registrados y justificados |
| Pruebas automatizadas | 708 pruebas aprobadas: 166 del backend, 372 del frontend y 170 de punta a punta en navegador |
| Cobertura de código | 89,6 % de líneas en el backend y 92,9 % en el frontend |
| Accesibilidad | WCAG 2.1 AA verificada con axe en las pantallas principales |
| Validación con usuarios | Encuesta de cierre con 21 respuestas: usabilidad sobre 4,4 de 5, intención de uso 9,1 de 10 y NPS +76, sin detractores. 19 de 21 personas habían llegado al casino sin encontrar lo que querían |

El detalle está en el [acta de cierre](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/01_Acta_Cierre_Aceptacion_Casino_DUOC.docx), el [informe de resultados de pruebas](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/02_Informe_Resultados_Pruebas_Casino_DUOC.docx) y el [informe de validación con usuarios](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/06_Informe_Validacion_Usuarios_Casino_DUOC.docx).

## Tecnologías

| Capa | Herramientas |
|---|---|
| Frontend | React 19 y Vite 8, aplicación de página única responsive con tema claro y oscuro |
| Backend | Node.js 20+ y Express 5, API REST con eventos en tiempo real (SSE) |
| Base de datos | PostgreSQL 14+, elegido por el historial de menús y las relaciones muchos a muchos entre preparaciones e ingredientes |
| Autenticación | JWT, contraseña para el personal y Microsoft Entra ID (OIDC con PKCE) para los estudiantes |
| Calidad | 708 pruebas con `node:test`, Vitest y Playwright (unitarias, integración, seguridad, robustez, carga de hora punta, contrato entre frontend y backend, de punta a punta en navegador para cada funcionalidad y rol, y accesibilidad WCAG 2.1 AA con axe), 89 % de cobertura en el backend y 93 % en el frontend, oxlint, Prettier, Dependabot, CodeQL e integración continua con GitHub Actions |
| Despliegue | Render (frontend y backend) y Neon (PostgreSQL), también se puede levantar con Docker Compose |

## Metodología

Trabajamos con un enfoque ágil, usamos técnicas de Design Thinking para validar los requerimientos en la Fase 1 y Scrum adaptado a dos personas en la Fase 2: los tres primeros sprints duraron dos semanas y, desde el Sprint 4, de 3 a 5 días, con 22 sprints en total. Descartamos las metodologías tradicional y RUP porque ambas exigen requerimientos cerrados antes de diseñar, y al comienzo el proyecto todavía no los tenía, sobre todo por la incertidumbre sobre el acceso a los datos del concesionario.

La gestión del proyecto (Product Backlog, sprints, tareas y su estado) se llevó en Notion:
[Tablero del proyecto en Notion](https://iscovarrubias.notion.site/CASINOS-DUOC-UC-4256d8391b588044b985c4da29f753a9)

## Arquitectura

La aplicación está organizada en capas:

- **Presentación:** aplicación React que consume la API REST y se conecta por SSE para recibir los cambios de stock y disponibilidad al instante.
- **Lógica de negocio:** backend Express organizado en rutas, controladores (validación de la entrada y respuesta HTTP) y modelos (acceso a datos y transacciones).
- **Persistencia:** PostgreSQL con un modelo relacional que separa la planificación del menú de lo que realmente ocurre durante la jornada, y que guarda el historial de stock y de opiniones sin borrarlo.
- **Seguridad:** JWT con control de acceso por rol en cada ruta del personal.

El detalle de las capas, las decisiones de diseño y los diagramas están en el [documento de arquitectura](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/01_Documento_Arquitectura_Casino_DUOC.docx).

## Ejecución local

El código está en [`FASE 2/Evidencias Proyecto/Evidencias de sistema/Aplicacion`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion). Hay dos formas de levantarlo en un computador.

### Opción A: con Docker (recomendada)

Requisitos: Git y Docker Desktop (o Docker Engine con Compose).

1. Clonar el repositorio y entrar a la carpeta de la aplicación:

   ```bash
   git clone https://github.com/iscovarrubias/APT122-Casino-DUOC.git
   cd "APT122-Casino-DUOC/FASE 2/Evidencias Proyecto/Evidencias de sistema/Aplicacion"
   ```

2. Crear el archivo de variables a partir del ejemplo y cambiar `JWT_SECRET` y `POSTGRES_PASSWORD`:

   ```bash
   cp .env.example .env
   ```

3. Construir y levantar la base de datos, el backend y el frontend. Las migraciones se aplican solas al arrancar:

   ```bash
   docker compose up --build
   ```

4. Cargar los usuarios y datos de demostración (solo la primera vez):

   ```bash
   docker compose exec backend npm run seed
   docker compose exec -T db psql -U casino -d casino_duoc < backend/database/seed_demo.sql
   docker compose exec backend npm run seed:ventas
   ```

5. Abrir la aplicación en http://localhost:8080. La API responde en http://localhost:3000/api/health.

Para detenerla se usa `docker compose down` (los datos se conservan).

### Opción B: sin Docker

Requisitos: Git, Node.js 22 o superior y PostgreSQL 14 o superior.

1. Clonar el repositorio (paso 1 de la opción A) y crear la base de datos:

   ```bash
   createdb casino_duoc
   ```

2. Instalar y configurar el backend. En `.env` se completan `DATABASE_URL` y `JWT_SECRET`:

   ```bash
   cd backend
   npm install
   cp .env.example .env
   npm run migrar
   npm run seed
   psql "$DATABASE_URL" -f database/seed_demo.sql
   npm run seed:ventas
   npm start
   ```

   La API queda en http://localhost:3000.

3. En otra terminal, instalar y levantar el frontend:

   ```bash
   cd frontend
   npm install
   cp .env.example .env
   npm run dev
   ```

4. Abrir la aplicación en http://localhost:5173.

Usuarios de prueba, con contraseña `Test1234`: `admin@duocuc.cl`, `personal@duocuc.cl` y `estudiante@duocuc.cl`. Son solo para desarrollo local. Las variables de cada parte están descritas en el [README de la aplicación](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/README.md) y en el [README del backend](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/README.md).

## Pruebas

El [Plan de Pruebas](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/03_Plan_de_Pruebas_Casino_DUOC.docx) define los tipos, casos y criterios. Las pruebas están en el código y corren en GitHub Actions en cada cambio:

| Tipo | Dónde está | Cómo se ejecuta |
|---|---|---|
| Unitarias | [`backend/tests`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/tests) y pruebas de componentes en [`frontend/src`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/frontend/src) | `npm test` en `backend` y en `frontend` |
| Integración (API con base de datos) | [`backend/tests/integracion`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/tests/integracion) | `npm run test:db` en `backend` |
| Seguridad y robustez | [`seguridad.test.js`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/tests/seguridad.test.js), [`seguridad.bd.test.js`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/tests/bd/seguridad.bd.test.js) y [`robustez.bd.test.js`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/tests/bd/robustez.bd.test.js) | `npm test` y `npm run test:bd` en `backend` |
| Rendimiento (carga de hora punta) | [`rendimiento.bd.test.js`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/tests/bd/rendimiento.bd.test.js): 80 estudiantes consultando a la vez, con meta de 2 segundos | `npm run test:bd` en `backend` |
| De punta a punta y accesibilidad | [`e2e`](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/e2e): Playwright en navegador real, con revisión WCAG 2.1 AA usando axe | `npx playwright test` en `e2e` |

En total son 708 pruebas aprobadas (166 del backend, 372 del frontend y 170 de punta a punta).

## Estructura del repositorio

```text
APT122-Casino-DUOC/
├── FASE 1/
│   ├── Evidencias Grupales/          Presentación, formativa y definición del proyecto
│   ├── Evidencias Individuales/      Autoevaluaciones y diarios de reflexión
│   └── Evidencias Proyecto/
│       └── Evidencias de documentacion/
│           └── Levantamiento/        Entrevista, afiche, encuesta y respuesta de la nutricionista
├── FASE 2/
│   ├── Evidencias Grupales/          Formativa de avance y guías
│   ├── Evidencias Individuales/      Diarios de reflexión y autoevaluaciones
│   └── Evidencias Proyecto/
│       ├── Evidencias de documentación/   Arquitectura, modelo ER, plan de pruebas, UML y backlog
│       │   ├── Diagramas UML/        Diagramas en imagen
│       │   └── Manuales/             Manual técnico, manuales de usuario por rol y videos
│       ├── Evidencias de sistema/
│       │   ├── Aplicacion/           Código del sistema (backend, frontend y documentación técnica)
│       │   └── Base de datos/        Modelo inicial y esquema de la base de datos
│       └── Presentación Proyecto/    Videos del recorrido guiado y del anuncio a estudiantes
├── FASE 3/
│   ├── Evidencias Grupales/          Guía de la presentación y pauta de evaluación
│   ├── Evidencias Individuales/      Diarios de reflexión y autoevaluaciones
│   └── Evidencias Proyecto/
│       ├── Evidencias de documentación/   Acta de cierre, pruebas, trazabilidad, métricas, sprint review y validación
│       └── Presentación Proyecto/    Presentación final
└── README.md
```

La instalación, las pruebas y el despliegue se explican en el README de la aplicación, y cada parte tiene el suyo:

- [Aplicación](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/README.md)
- [Backend](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/backend/README.md)
- [Frontend](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Aplicacion/frontend/README.md)

## Documentación

| Documento | Contenido |
|---|---|
| [Entrevista con la encargada del casino](./FASE%201/Evidencias%20Proyecto/Evidencias%20de%20documentacion/Levantamiento/01_Entrevista_Encargada_Casino.md) | Hallazgos sobre la planificación del menú y cómo se ejecuta en la práctica |
| [Afiche de Campomar](./FASE%201/Evidencias%20Proyecto/Evidencias%20de%20documentacion/Levantamiento/02_Comunicacion_Menu_Actual.png) | Cómo se comunica hoy el menú y por qué no llega a los estudiantes |
| [Resultados de la encuesta](./FASE%201/Evidencias%20Proyecto/Evidencias%20de%20documentacion/Levantamiento/03_Resultados_Encuesta.pdf) | Resumen de resultados, n=31 |
| [Instrumento de la encuesta](./FASE%201/Evidencias%20Proyecto/Evidencias%20de%20documentacion/Levantamiento/04_Encuesta_Estudiantes.pdf) | Formulario aplicado a los estudiantes |
| [Respuesta de la nutricionista](./FASE%201/Evidencias%20Proyecto/Evidencias%20de%20documentacion/Levantamiento/05_Respuesta_Nutricionista.pdf) | Alérgenos e información nutricional disponible |
| [Documento de alcance](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/08_Documento_Alcance_APT122_Casino_DUOC.docx) | Alcance del MVP, escenarios y exclusiones |
| [Especificación de requerimientos](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/07_Especificacion_Requerimientos.docx) | Requerimientos funcionales |
| [Requisitos no funcionales](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/10_Requisitos_No_Funcionales.docx) | Seguridad, rendimiento y usabilidad |
| [Modelo entidad relación](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/02_Modelo_Entidad_Relacion.pdf) | Modelo de datos |
| [Diagramas UML](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/06_Diagramas_UML.docx) | Casos de uso, secuencia y estados de la jornada |
| [Plan de pruebas](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/03_Plan_de_Pruebas_Casino_DUOC.docx) | Estrategia y casos de prueba |
| [Backlog de historias de usuario](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/11_Backlog_Historias_Usuario_Casino_DUOC.xlsx) | Historias, prioridades y estado |
| [Sprint backlog](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/12_Sprint_Backlog.docx) | Planificación de los sprints |
| [Actas de retrospectiva](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/04_Actas_Retrospectiva_Sprints.docx) | Retrospectivas de cada sprint |
| [Definition of Done](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/05_Definition_of_Done.docx) | Criterios para dar por terminada una historia |
| [Product Vision](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/09_Product_Vision.docx) | Visión del producto |
| [Manuales de usuario y manual técnico](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/Manuales/Docs) | Un manual por rol (estudiante, personal del casino y caja, nutricionista y administrador) y el manual técnico |
| [Videos de los manuales](./FASE%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/Manuales/V%C3%ADdeos) | Recorridos en video de cada módulo |

### Documentos de cierre (Fase 3)

| Documento | Contenido |
|---|---|
| [Acta de cierre y aceptación](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/01_Acta_Cierre_Aceptacion_Casino_DUOC.docx) | Estado final de los objetivos, entregables, criterios de aceptación y pendientes |
| [Informe de resultados de pruebas](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/02_Informe_Resultados_Pruebas_Casino_DUOC.docx) | Resultados de las 708 pruebas, cobertura, accesibilidad e incidencias |
| [Matriz de trazabilidad](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/03_Matriz_Trazabilidad_Casino_DUOC.docx) | Relación entre objetivos, requisitos, historias, código y pruebas |
| [Métricas del proyecto](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/04_Metricas_Proyecto_Casino_DUOC.docx) | Velocidad, burnup, cambios de alcance y calidad |
| [Actas de sprint review](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/05_Actas_Sprint_Review_Casino_DUOC.docx) | Revisión del incremento de cada sprint |
| [Informe de validación con usuarios](./FASE%203/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/06_Informe_Validacion_Usuarios_Casino_DUOC.docx) | Encuesta de cierre con 21 respuestas |
| [Presentación final](./FASE%203/Evidencias%20Proyecto/Presentaci%C3%B3n%20Proyecto/Presentacion_Final_APT122.pptx) | Presentación ante la comisión |

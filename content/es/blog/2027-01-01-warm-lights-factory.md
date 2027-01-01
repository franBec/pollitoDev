---
author: "Franco Becvort"
title: "Fábrica de luces cálidas"
date: 2027-01-01
description: "Mi fábrica de luces cálidas en la práctica: las skills que tomé prestadas y las que escribí, guardrails que viven en el build, un harness de USD 12.30 por mes, y el único loop de review que ejecuto antes de cada commit en mi proyecto actual."
categories: ["Programming talk"]
thumbnail: /uploads/2027-01-01-warm-lights-factory/thumbnail.png
draft: true
---

Este post es parte de mi [serie de blogs sobre Programming talk](/es/categories/programming-talk/), y es la segunda parte de [fábricas de software oscuras](/es/blog/2027-01-01-dark-software-factories). Ahí repasé la teoría: fábricas donde los agentes construyen todo y ningún humano lee el código, y por qué tienden a podrir el codebase mientras los tests quedan en verde. Mi respuesta es mantener las luces prendidas, y este post es la versión práctica: lo que mi fábrica necesita antes de poder correr, y cómo trabajo en un proyecto real con ella.

¿Por qué "luces cálidas"? Me gustan las luces cálidas. En casa me niego a prender el tubo blanco grande del techo y vivo con la lámpara del escritorio. Es tenue, es amarilla, y veo todo lo que necesito ver. La oscuridad total me incomoda, y también operar con reflectores de estadio. En algún punto del medio hay un nivel de luz donde trabajo cómodo, y es también donde quiero mis fábricas.

## El proyecto

El proyecto es un monorepo privado donde estoy portando dos sistemas a Java 11, una versión dictada por las limitaciones de runtime e infraestructura. Uno es el portal ciudadano de una municipalidad, el otro es su sistema de compras. Las apps legacy son Grails 3 de mediados de la década de 2010, las rewrites son Spring Boot 2.7 contra los mismos backups de staging de SQL Server, y las dos UIs son Thymeleaf con htmx. Los repos legacy están congelados y en solo lectura, lo que significa que el spec es el código viejo: mensajes verbatim, orden de validación exacto, desvíos registrados cuando la rewrite lo hace mejor.

Tristemente no puedo compartir el codebase. Lo que puedo compartir es la forma de la cosa y cómo trabajo sobre ella, que es la parte que se transfiere igual.

## Prerrequisitos

### Skills

Las skills son archivos markdown que el agente carga cuando la tarea coincide. Las mías van en dos grupos.

Las globales viajan conmigo a todos los proyectos, y las presenté en [un post anterior](/es/blog/2026-12-02-guardrails-not-prompts):

- [caveman](https://github.com/JuliusBrussee/caveman), respuestas cortas que mantienen cada dato técnico
- [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling), me interroga los planes antes de escribir código
- [ponytail](https://github.com/DietrichGebert/ponytail), el cambio más chico que resuelve la tarea
- [no-comments](https://github.com/cursor/plugins/tree/main/pstack/skills/no-comments), mata los comentarios que repiten el código
- [unslop](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop), saca las marcas de IA de la escritura
- [cavecrew](https://github.com/franBec/nixos-dotfiles/tree/main/home-manager/opencode/skills/cavecrew), mi propio trío de subagents: uno encuentra código, uno hace ediciones chicas, uno revisa diffs

Algunas las tomé tal cual de sus repos, otras están fuertemente modificadas para mi gusto y workflow. Si querés alguna, seguí su readme e instalalas como indican, o clonalas y customizalas a tus necesidades y harness. Las skills son markdown al final.

Las custom creadas para este proyecto son:

- `spring-hexagon`, la anatomía de módulos y las convenciones para ambas apps
- `grails-to-spring`, el ciclo de porteo: leer el legacy, verificar contra el schema y los datos de staging, registrar desvíos
- `pr-flow`, el procedimiento de entrega: branches, verificación, evidencia del PR
- `htmx-guidance` y `htmx-debugging`, para el stack de UI, tomadas de [las propias agent skills de htmx](https://github.com/bigskysoftware/htmx/tree/four/src/skills)
- `staging-e2e` y `staging-mssql-backup`, para correr contra las bases de staging reales

### Guardrails

Los guardrails son donde la fábrica toma su forma. Dos cosas antes de los detalles.

Primero, no todos existían el día 0, y ninguno está grabado en piedra. Crecieron con el proyecto, y cambian cuando el proyecto cambia. Un guardrail no es una constitución, es un check que se ganó su lugar.

Segundo, no todos son objetivos. Algunos fuerzan constraints realmente buenos, como "no cambios de schema" o "no stored procedures en código de app". Otros fuerzan que el código se organice de una forma en la que me siento cómodo trabajando. Eso es totalmente subjetivo, mis preferencias y mis gustos, porque al final del día es mi codebase y me gusta navegarlo y leerlo a veces. Sí, ya sé, gracioso.

La mayoría son tests de convención, y un tour rápido muestra el rango.

Algunos convierten best practices de Java y Spring Boot en fallas de build. `HexagonShapeTest` falla cuando un módulo deja de ser hexagonal, `WebPermissionConventionTest` falla cualquier ruta de página que no nombre su permiso, y `NoStoredProceduresTest` falla cualquier llamada a stored procedure en código de app, porque los objetos de base de datos legacy quedan intocados y sin uso. Su falla se ve así:

```text
HexagonShapeTest: <module> declares application/port/out/<Entity>RepositoryPort.java.
  CRUD modules go service -> JPA repository, with no port/out pair. Delete
  the port, or move the module to the outbound allowlist with a reason.
```

Algunos son puro gusto. `WebRouteConventionTest` fija el naming de URLs, `StateLiteralConventionTest` fija los ids de estado legacy en un solo lugar en vez de regar números mágicos, y `TemplateConventionTest` mantiene los templates con la forma en que me gusta editarlos. Su falla se ve así:

```text
WebRouteConventionTest: GET /<entity>/detail/{id} is not a page route.
  Pages are server-rendered hypermedia: detail is /view/{id}, edit is
  /edit/{id}, create is /add. External contracts belong to @RestController.
```

Y algunos son los que defendería para cualquier codebase, con gusto o sin él. `ModuleBoundaryTest` fuerza los límites de módulo, así que ningún feature mete las manos en los internos de otro. `CommentPolicyTest` fuerza la política de comentarios: no narración, no ensayos de javadoc, un dato en un solo hogar. Y `TestLaneConventionTest` fuerza que BDD sea la prueba por defecto del comportamiento visible por el usuario: un test unitario nuevo hace fallar el build hasta que nombra por qué los escenarios de navegador no pueden alcanzar ese comportamiento. Su falla se ve así:

```text
ModuleBoundaryTest: <module-a> imports <module-b>.adapter.in.web.ThingController.
  Modules touch each other only through use-case ports. Import the port,
  not someone else's web adapter.
```

```text
dev.pollito.<app>.turnos.application.service.TurnoBookingLockTest:
write the scenario under src/test/resources/features, or add a
CURRENT_REASONS entry naming why Cucumber cannot reach it
```

El mensaje de error te dice qué hacer, que es la mitad de la razón por la que esto funciona.

Todo esto se sienta en la punta de arriba de [la pirámide de confianza de un post anterior](/es/blog/2026-12-02-guardrails-not-prompts): una regla sobre la que el build falla le gana a una regla en prosa, siempre.

### Un harness de LLM

Esto es una madriguera de conejos aparte. Hay muchos harnesses, muchos planes de suscripción, muchas formas de combinarlos y rotarlos, y no me voy a hacer el que relevó todo el mercado.

Mi setup, desde la experiencia personal: [opencode v2 en desktop](https://opencode.ai/desktop), con una suscripción de [opencode go](https://opencode.ai/console/go) de USD 12.30 por mes, corriendo [deepseek-v4.1-flash](https://artificialanalysis.ai/models/deepseek-v4-1-flash) en la variante max. Es el mejor deal por el dinero que encontré. Nunca llegué al límite mensual, y no soy un usuario liviano: mi historial muestra de 45 a 175 sesiones por mes con ese modelo, 300+ en los últimos tres meses, la mayoría en este proyecto.

Lo que importa más que el precio: el harness es agnóstico del modelo. Las skills, los guardrails y los comandos viven en los repos, no en el modelo. Si mañana cambio de proveedor, o un modelo desaparece, la fábrica sigue corriendo.

## Cómo la ejecuto

Ahora sí, el workflow. Una feature nueva va más o menos así:

{{< mermaid >}}
flowchart TD
  Z[backlog, specs y notas] --> A["/next-slice en una sesión vieja"]
  A --> B[sesión fresca, pegar el plan]
  B --> C{decisiones abiertas}
  C -->|yo elijo, o pido reexplicar| D[plan aprobado]
  D --> E[el agente implementa y ejecuta la app él mismo]
  E --> F[subagent cavecrew-reviewer, contexto fresco]
  F -->|findings que vale la pena arreglar| E
  F -->|sin issues| G[commit y abrir el PR]
  G --> H[yo hago scroll del diff]
  classDef human fill:#fdf3d8,stroke:#c8a24a,color:#5a4a1f
  classDef ai fill:#e8eef7,stroke:#5b7fb5,color:#1f3a5f
  class Z,D,H human
  class A,B,C,E,F,G ai
{{< /mermaid >}}

Los nodos amarillos son los pasos humanos. Los azules se ejecutan solos.

### Paso cero: el backlog

¿Cómo sabe el LLM cuál es la "próxima slice"? Algo tiene que llevar la cuenta de qué está hecho y qué falta. Este es el paso cero de toda la fábrica, y es más viejo que la IA: el rango va desde herramientas corporativas como Jira, Trello o Redmine hasta simples archivos markdown en una carpeta especial, versionados o git ignorados, lo que prefieran los devs del proyecto.

En este repo es markdown. Un árbol simplificado de la carpeta, con qué trackea cada archivo:

```text
.opencode/plan/
├── roadmap.md        el orden de oleadas: qué se construye, en qué secuencia
├── ledger.md         el log de decisiones, los hard constraints, el estado por área
└── contexts/
    ├── <area-a>.md   una nota por área de feature, con una lista Pending
    └── <area-b>.md   misma forma; la próxima slice es el primer ítem abierto acá
```

La próxima slice es el primer ítem abierto en una context note, cotejado contra lo que el código realmente muestra.

Hay frameworks de spec-driven development hechos para ayudar exactamente con este paso, como [GSD](https://github.com/open-gsd/gsd-core) y [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD). Este paso no es el make or break de un proyecto, y podés entrar y salir de un framework rápido, o directamente no adoptar ninguno. Personalmente esta es la parte que más vibeo cuando arranco un proyecto.

### Paso uno: /next-slice

Ejecuto `/next-slice` en una sesión existente. Es un comando custom, y en una frase arma un prompt de handoff para que una sesión fresca planee la próxima slice. La idea no es mía: la mayoría de los frameworks de spec-driven development tienen su propia implementación, y la idea es la misma en todos. Mirá el backlog, comparalo contra el estado de git, determiná qué sigue. El mío lee ese backlog, junta el hash baseline del legacy, la evidencia de base de datos y el código que la slice va a tocar, y escupe exactamente un bloque markdown que arranca con `Paste this into a fresh session:`. Acá va un pedazo redactado de un output real:

```markdown
Paste this into a fresh session:

You are planning <slice>: <title> for <app>. Work in <repo path>.
Start from main at <hash> (<subject>), last merged PR #<n>.
Do not assume features exist because the roadmap says so. Read the code first.

## Read first, in order
1. AGENTS.md
2. the roadmap, the ledger and the context note for this slice
3. the module this slice changes: entity, repository, service, port,
   controller, templates, feature file
4. the legacy file this slice replaces, at the recorded baseline hash

## Current state after the last increment
- what works today, where it lives, which routes and permissions are wired
- which prior-slice gaps this slice inherits

## Goal
Build:
- <what this slice adds>
Acceptance:
- <how we'll know it works>
Hard constraints that apply here: no schema changes, verbatim legacy
messages, one slice per PR, no comment unless it fits a policy category.

## What the plan must resolve
1. where the state transition lives, and what history it writes
2. which validation order the legacy app imposes, message by message
3. what the scenarios seed, and what stays mocked

## Output
Return open decisions in this shape, one item each:
- Fact. What the code, the legacy source or the restored DB actually does.
- Options. Two or three named alternatives, with trade-offs.
- Recommendation. One option and the reason.
- If you choose otherwise. The concrete change it implies.

End with `Reply "confirm N-M defaults" or name the numbers to change.`,
and a final line: `Ready for approval: <one-line scope>`.

No code or repo edits. Plan only. Wait for the user's go-ahead.
```

La decisión de diseño detrás de este comando: planear y implementar nunca comparten sesión. El planner recibe un contexto limpio y un brief escrito. El implementer recibe un contexto limpio y un plan aprobado. Nadie hereda tres horas de scroll de chat.

### Paso dos: una sesión fresca planea

Abro una sesión fresca y pego el plan. Casi siempre tal cual. A veces hago ediciones chicas cuando veo algo que lee mal, y el hecho de que yo pueda ver esas cosas es justo el punto de mantener las luces prendidas.

El planner vuelve con "Open decisions", una por cada pregunta de diseño que no pudo zanjar desde el código, cada una en esa forma de cuatro partes: qué hace realmente el código, las opciones en competencia con sus trade-offs, una recomendación, y qué cambia si elijo la otra. Yo elijo entre las opciones, y cuando la elección no está clara digo "explicámelo en otras palabras" en vez de elegir a ciegas. Cuando una decisión es de UI, también genera mockups HTML lado a lado que abro en el navegador. Acá va un ejemplo redactado de cómo se ve un plan:

```markdown
## Open decisions

1. Where does the state transition live?
   - Fact. The legacy controller updates the row and writes its history
     entry inside the same request.
   - Options. (a) keep that order in the service, (b) move it after commit.
   - Recommendation. (a): the CAS token and the history stay atomic.
   - If you choose otherwise. Add an outbox table, a poller, and a scenario
     proving the out-of-order case.

2. What does the list show when the area filter is empty?
   - Fact. The legacy view shows every row when no area is selected.
   - Options. (a) keep that, (b) force a pick.
   - Recommendation. (a): verbatim parity with the legacy app.
   - If you choose otherwise. Add a validation message and record the
     deviation in the ledger.
```

Cuando el plan recibe el visto bueno, la misma sesión pasa a la implementación.

### Paso tres: el agente implementa y se chequea solo

El agente implementa la slice y ejecuta la app él mismo para chequear su propio trabajo. En este repo eso significa:

- los test lanes: comandos gradle escalonados, desde un lane rápido sin base de datos hasta la suite completa
- los escenarios de [Cucumber](https://cucumber.io/docs/) para el área tocada
- screenshots, cuando el cambio es visible

Lo importante: el agente tiene que testear comportamiento, no implementación. Manejar la app como un usuario prueba que la feature funciona. Afirmar que su propio código coincide consigo mismo no prueba nada. No pregunto "¿funciona?". El build y la suite BDD responden eso.

### Paso cuatro: el loop de review, el único loop

Antes de cada commit, la sesión principal le manda la slice sin commitear a un subagent [cavecrew-reviewer](https://github.com/JuliusBrussee/caveman/blob/main/agents/cavecrew-reviewer.md). El reviewer arranca con contexto fresco, así que no carga ninguna de las suposiciones de la sesión principal, y juzga el código. Los findings vienen de a una línea, etiquetados por severidad: rojo para bugs, amarillo para riesgos, azul para nits, y un signo de pregunta cuando necesita intención del autor. Sin elogios, sin "looks good".

La sesión principal lee el feedback y considera cada finding. Si alguno vale la pena, lo arregla y le manda la slice actualizada a un subagent reviewer nuevo, que una vez más tiene contexto fresco y ninguna memoria del review anterior. Ese loop, review, fix, reviewer fresco, es el único loop de todo mi workflow, y corre antes de un commit, no después de un PR.

Cuando un review vuelve sin issues, la slice está lista.

### Paso cinco: los gateways del PR

El PR mismo pasa por gateways, y todos viven en el repo. El template, redactado:

````markdown
## What and why
<!-- Two or three sentences. -->

## Flow
<!-- Required when the change alters a request or state flow. -->
```mermaid
sequenceDiagram
  actor User
  participant UI
  participant UseCase
  participant DB
```

## Verification
<!-- Exact commands and the observed result. "Tests pass" is not evidence. -->

## Screenshots
<!-- UI changes only, embedded as image attachments. A bare URL is a link,
     not an image, and the CI evidence job requires the embedded image. -->

## Checklist
- [ ] The fast test lane passes for every touched module.
- [ ] BDD ran for the touched area, or the change has no user-visible behavior.
- [ ] UI changes upload screenshots; no screenshot files were committed.
- [ ] This PR is open for review; I did not merge it without explicit approval.
- [ ] No direct push to `main`; the change arrives through this PR.
````

Después del template, más gateways:

1. Los branches siguen `feature/<slug>` o `fix/<slug>`.
2. Un job de CI parsea cada bloque mermaid del body, así que un diagrama roto no puede mergear.
3. Un hook local de pre-push se niega a pushear `main` directo.
4. El agente abre el PR, reporta la URL y el resultado de los checks, y ahí se detiene. Mergear es mi instrucción explícita, siempre.

### Paso seis: yo hago scroll, y las rarezas se vuelven tests de convención

En el PR mayormente hago scroll, buscando antipatrones o cosas que se ven raras, más que leer línea por línea. Llamalo flojo, llamalo inteligente, llamalo como quieras. El trabajo pesado ya pasó río arriba: el plan lo revisé yo, el comportamiento lo probó la suite, y el diff lo juzgó un reviewer con contexto fresco. Lo que queda para mis ojos es la forma de la cosa, y la forma es donde vive el gusto.

Sí, hay veces que veo un comportamiento raro. Siguiendo la política de guardrails de poteto, esos se vuelven algún tipo de test de convención, así que la misma rareza no puede volver. Uno real: en un PR reciente de hardening el review marcó broad catches tragándose errores. En vez de arreglarlos y esperar que las futuras sesiones de LLM no reintroduzcan el patrón, el arreglo que se quedó fue un test que hace fallar el build cada vez que un catch traga sin rethrowear, con una allowlist para los tres interceptores de auditoría donde tragarse el error es deliberado:

```java
private static final Pattern BROAD =
    Pattern.compile("\\b(?:Exception|RuntimeException|Throwable)\\b");

@Test
void broadCatchesMustRethrow() { ... }
```

Así cierra el círculo. Cada rareza que veo hace imposible el error de la próxima sesión, y la fábrica queda un poco más mía.

## Es un work in progress constante

No tengo una gran conclusión, pero tengo tres cosas a las que sigo volviendo.

Primera: lo que describo acá me funciona a mí, y no es aplicable a cada proyecto al detalle fino. Cada proyecto tiene su propia realidad, sus constraints, su perfil de riesgo. Por eso exactamente no existe la fábrica de software común. Creo que la skill de developer que importa ahora es poder agarrar la herramienta general que son los LLMs, y adaptarla al contexto y a las limitaciones del proyecto. Las fábricas que fallan son las que no adaptaron nada.

Segunda, esta screenshot:

![Un tweet de ThePrimeagen: I have officially hit the 'I cannot believe I use to program by hand' phase](/uploads/2027-01-01-warm-lights-factory/primagen-tweet.png)

El enfoque que explico acá puede quedar obsoleto en los próximos seis meses. Los modelos mejoran con cada release, y cada capacidad que se muda al modelo es una cosa menos que mi workflow tiene que cargar. Algo no va a quedar obsoleto igual. Los guardrails viven en el build, no en el modelo, así que sobreviven cada release. El hábito de probar el trabajo en vez de afirmarlo sobrevive. Y la parte donde decido dónde van las luces, esa se queda en mi setting de lámpara de escritorio un rato más.

Tercera, y esta es una confesión: llamar a lo que hago fábrica es bastante exagerado. Una fábrica es muchos loops con harness corriendo a la vez. La mía es una slice por vez, conmigo parado al lado. Puede que algún día el backlog se llene solo y una flota de agentes reviewers discuta con una flota de agentes implementers mientras yo leo. Hasta entonces: una slice por vez, luces cálidas, y markdown engineering.

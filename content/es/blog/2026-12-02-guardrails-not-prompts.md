---
author: "Franco Becvort"
title: "Guardrails, no prompts"
date: 2026-12-02
description: "Cómo el equipo de una ingeniera de SpaceX mergea miles de pull requests por mes, las reglas de código que no negocio cuando cambia el stack, y cómo convertí esas reglas en checks para un proyecto de hackathon en un framework que casi no uso."
categories: ["Programming talk"]
thumbnail: /uploads/2026-12-02-guardrails-not-prompts/thumbnail.png
---

Este post es parte de mi [serie de blogs sobre Programming talk](/es/categories/programming-talk/).

## Un equipo que mergea 11.000 pull requests por mes

[Lauren Tan](https://github.com/poteto), principal engineer en SpaceX, dio una [charla llamada *All Code is Slop Except Mine*](https://ai.engineer/code/2026/talks/lauren-tan). En internet es [poteto](https://x.com/poteto). Los números que mostró en pantalla: su equipo mergeó casi 11.000 pull requests en un mes, y la porción de commits que tuvieron que revertir quedó alrededor del medio por ciento. Un equipo que shippea tanto no está revisando cada línea a mano. Entonces, ¿cómo hace el código para seguir siendo usable?

Su respuesta es un conjunto de checks que hacen fallar la versión mala del código antes de que alguien la lea.

## Los 183 timers

Cuenta una historia del codebase de Cursor. Un menú parpadea cuando se cierra. El menú tiene dos pedazos de estado que deberían coincidir, uno en el menú y otro en su padre, y se actualizan con un frame de diferencia. En ese frame, un lado dice cerrado mientras el otro todavía dice abierto, así que el navegador pinta mal por un momento.

El agente lo arregla envolviendo el cierre en un `setTimeout` con delay cero. Eso empuja el cierre para después del próximo paint, así el usuario nunca ve el frame malo. Deja un comentario diciendo que el arreglo de verdad sería un cambio más grande. El parpadeo desapareció, así que el diff se aprueba, comentario incluido.

Cinco semanas después había 183 de esos timers. El siguiente agente encontró el primero, leyó el comentario como justificación, y copió el patrón en el modal, después en el tooltip, después en todos lados. La slide muestra un timer convertido en 183.

Eso es calmante, no cura. Las dos fuentes de estado siguen en desacuerdo. El timer solo agenda el desacuerdo para más tarde, y el codebase ahora tiene un ejemplo funcionando del truco.

The Pragmatic Programmer le puso nombre a esto: la [ventana rota](https://blog.codinghorror.com/the-broken-window-theory/). Un defecto que queda solo le dice a la próxima persona que está bien agregar otro. Con agentes, la próxima persona no tiene contexto más allá del repo. Cada ejemplo en el codebase parece el estilo de la casa, incluidos los malos. Y un comentario al lado de código malo se lee como permiso, porque eso es lo que es.

En la charla dice que su equipo borró casi todos los comentarios del codebase de producto, de unos 66.000 a cerca de una docena. Los que sobrevivieron explican una decisión real. El resto eran excusas que la próxima sesión habría copiado.

## El triángulo que dibuja

En vez de escribir más reglas en un archivo markdown, cada corrección se convierte en un check. Ordena los checks en un triángulo con la banda ancha arriba:

1. El codebase en sí. Diseño de API y arquitectura, donde el error no se puede expresar.
2. Análisis estático. Lint, tipos, el compilador, tests, CI.
3. Verificación. El agente corre la app y prueba el comportamiento.
4. Prosa. Reglas, skills, `AGENTS.md`.
5. Revisión humana en la punta de abajo.

![La pirámide de confianza: codebase, análisis estático, verificación, prosa y revisión humana, con el costo aumentando hacia abajo](/uploads/2026-12-02-guardrails-not-prompts/trust-pyramid.svg)

La flecha de al lado apunta para abajo y dice costo. Un error que se frena en la banda de arriba cuesta un check de máquina que configurás una vez. Un error que llega abajo cuesta una persona leyendo cada pull request que lo contiene.

La versión práctica del triángulo es una pregunta que hago después de cada corrección: ¿el código puede hacer que esto sea imposible? Si no, ¿un check lo puede agarrar? Si no, ¿el agente puede probar el comportamiento de alguna forma? Recién ahí se convierte en un párrafo en `AGENTS.md`.

Ese ranking es independiente del lenguaje y del framework. Así que antes de contarte lo que hice en el hackathon, te cuento lo que no negocio en ningún proyecto.

## Mis no negociables

Escribo Java Spring Boot casi todos los días. Algunos de estos hábitos vienen de ese mundo, otros son simplemente lo que considero buen código. Ninguno es sobre un framework específico. También funcionan como restricciones sobre lo que un agente puede generar, porque una sesión copia el patrón que le resulte más fácil encontrar en el repo.

### La base de datos termina en el adapter

La UI recibe un DTO armado para la pantalla, nunca una row shape, nunca un tipo inferido del schema, nunca un campo llamado `created_at`. Un cambio de schema no debería ondear hasta los componentes, y un componente no debería necesitar saber cómo está organizada una tabla para renderizar un formulario.

Pensá en un restaurante. El menú te dice qué podés pedir y cuánto sale. No te dice en qué estante están los tomates. La cocina puede reacomodar los estantes sin reimprimir el menú, y la persona que lee el menú no necesita que le importe. Esa es la frontera que quiero entre la base de datos y la pantalla.

{{< mermaid >}}
sequenceDiagram
  autonumber
  actor Asesor
  participant UI as Pantalla
  participant UC as Caso de uso
  participant Puerto
  participant Adapter as Adapter de Drizzle
  participant DB as Postgres

  Asesor->>UI: abre el claim
  UI->>UC: getClaimDetail(id)
  UC->>Puerto: find(id)
  Puerto->>Adapter: SQL
  Adapter->>DB: SELECT
  DB-->>Adapter: filas
  Adapter-->>Puerto: Claim
  Puerto-->>UC: Claim
  UC-->>UI: ClaimDetail (DTO)
  Note over Puerto,Adapter: acá termina el schema
  UI-->>Asesor: campos en pantalla
{{< /mermaid >}}

### Hexagonal por feature, no por capa técnica

Una carpeta por feature, con cuatro cuartos adentro:

```text
src/features/claims/
├── domain/        reglas puras, sin framework
├── application/   casos de uso y puertos
├── ui/            componentes de esta feature
├── adapters/      base de datos y terceros
└── index.ts       la única puerta pública
```

El domain guarda las reglas que sobrevivirían a una reescritura del framework. La capa de application guarda los casos de uso y los puertos, que son promesas como "alguien puede guardar un claim" sin decir quién ni cómo. Los adapters cumplen esas promesas con Drizzle o un cliente HTTP. El `index.ts` decide qué puede ver el resto de la app.

La razón es la localidad. Cuando cambia una regla, el cambio se queda dentro de la feature. Cuando se rompe una frontera, el grafo de imports lo muestra. También le da al agente un lugar chico y obvio donde poner código nuevo, en vez de una carpeta gigante de `services` donde todo toca todo.

### El framework puede ser transversal

No voy a reconstruir auth, paginación o manejo de formularios porque un framework ya los resolvió. La pureza hexagonal no vale una capa de sesión casera. La línea que me importa es la que filtra persistencia a la vista, no la que deja que el framework exista en todas las capas.

Esta es la parte donde los instintos de Java necesitan una corrección. Spring ya está en todos lados en una app Spring. Next.js ya está en todos lados en una app Next. Fingir lo contrario produce ceremonia, no arquitectura.

### Los errores se mapean una vez, en el borde

Una server action devuelve un tipo resultado. Un route handler devuelve un documento de problema. Un crash de render llega a una página de error. La UI siempre recibe una forma con un código, un mensaje seguro y si la operación se puede reintentar. Las fallas esperadas son valores de retorno, no excepciones.

{{< mermaid >}}
sequenceDiagram
  actor Usuario
  participant Puerta as Server action / route
  participant UC as Caso de uso
  participant Mapa as Mapper de errores

  Usuario->>Puerta: envía
  Puerta->>UC: ejecuta
  alt camino feliz
    UC-->>Puerta: data
    Puerta-->>Usuario: ok: true, data
  else error esperado
    UC-->>Puerta: AppError
    Puerta->>Mapa: toShape(error)
    Mapa-->>Puerta: código, mensaje, retryable
    Puerta-->>Usuario: ok: false, error
  else crash inesperado
    UC--xPuerta: defecto
    Puerta->>Mapa: toShape(defecto)
    Mapa-->>Puerta: INTERNAL
    Puerta-->>Usuario: página de error
  end
{{< /mermaid >}}

La analogía de la recepción funciona acá. Un visitante no entra al edificio y empieza a abrir puertas hasta que algo se rompe. Llega a un mostrador, explica el problema, y se va con un formulario que dice qué pasa después. El edificio mapea cada queja al mismo formulario.

El estado de negocio tampoco es un error. Un claim esperando documentos son datos en la pantalla, no un stack trace. Si la UI tiene que clasificar fallas para decidir qué renderizar, el mapeo está pasando en el lugar equivocado.

### Probá comportamiento, no funciones

No confío en un unit test que arma cinco mocks para probar un caso ideal. Quiero un escenario que corra la app real contra una base de datos seedeada, con terceros falsos. Los unit tests son para las piezas que un navegador no puede manejar, como un adapter de PDF o la clasificación de reintentos.

![Un unit test chequea una función contra tres mocks, mientras que un escenario BDD maneja un navegador por la app y una base de datos real, con solo los terceros mockeados](/uploads/2026-12-02-guardrails-not-prompts/unit-vs-bdd.svg)

Una prueba de banco te puede decir que el motor arranca. No te puede decir que el auto anda. Las dos son útiles, pero solo una prueba lo que hace un usuario. Los mocks prueban, en general, que los mocks coinciden con el código. Un escenario prueba que el flujo funciona.

### El formato no se discute

El estilo de código es la discusión más barata de eliminar. No quiero discutir llaves en un review, y no quiero que un agente invente su propio estilo en cada archivo. Corre un formatter, y el build chequea el resultado.

En Java uso [Spotless](https://github.com/diffplug/spotless) con google-java-format. `./gradlew spotlessApply` reescribe el código, y `spotlessCheck` hace fallar el build cuando algo no está formateado. En TypeScript y TSX uso [Prettier](https://prettier.io/). `pnpm format` escribe los archivos, y `pnpm format:check` es el primer paso de `pnpm verify`.

El punto no es el estilo específico. Es que nadie tenga que tener la misma opinión dos veces. El formatter decide, el build lo hace cumplir, y el diff se queda en el comportamiento. Para un agente esto importa todavía más: elimina toda una clase de ediciones ruidosas, y la próxima sesión no tiene que adivinar cómo formateó las cosas la anterior.

### Los tests de convención le ganan a la documentación

En Java uso [ArchUnit](https://www.archunit.org/) para afirmar la forma del código: dependencias entre capas, convenciones de controllers, límites entre módulos. El build falla cuando alguien importa lo que no debe, incluso si el código compila.

Una regla en un documento es una sugerencia. Una regla en el build es una restricción. La documentación se desvía, el build no. También es la diferencia entre decirle a un agente "por favor mantené el dominio puro" y hacer que un dominio puro sea lo único que compila.

### Un pull request tiene que probarse

El comportamiento nuevo va en una branch, llega por un pull request, y el PR muestra qué cambió y cómo verificarlo. Quiero el diagrama de flujo y una grabación, no un párrafo afirmando que funciona. [Acá hay uno real](https://github.com/franBec/perito/pull/18) del proyecto del hackathon: un diagrama de secuencia en Mermaid del flujo, los comandos exactos, y un video adjunto como comentario.

Pienso un PR como un trailer del cambio. Un trailer no reemplaza la película, pero te dice en treinta segundos si querés verla. Revisar un diff es mirar la película frame por frame. Mirar un flujo es mirar el trailer.

## Mi setup del editor viaja conmigo

Uso [opencode](https://opencode.ai/) como agente de código, y la mayor parte de lo que me importa vive en la configuración global en vez de un solo repo. Eso hace que el comportamiento me siga de proyecto en proyecto.

La parte interesante son las skills. Una skill es un archivo markdown con una descripción, y el agente la carga cuando la tarea coincide. No están todas activas a la vez. Mantengo un set chico que aplica a casi cualquier cosa:

- [**caveman**](https://github.com/JuliusBrussee/caveman) hace que el agente responda en la forma más corta que conserve los hechos. Leo las respuestas en una terminal, y no quiero tres párrafos alrededor de una respuesta de una línea.
- [**grilling**](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) hace que el agente me interrogue sobre un plan antes de escribir código. Pregunta por límites, permisos, casos borde y cosas que yo asumí que eran obvias.
- [**ponytail**](https://github.com/DietrichGebert/ponytail) empuja por el cambio más chico que resuelve la tarea por completo. Es mi defensa contra una abstracción de cincuenta líneas para un problema de cinco.
- [**no-comments**](https://github.com/cursor/plugins/tree/main/pstack/skills/no-comments) es una política de comentarios que invoco sobre un diff. Borra comentarios que repiten el código, y no tiene paciencia con un comentario que justifica uno malo.
- [**cavecrew**](https://github.com/franBec/nixos-dotfiles/tree/main/home-manager/opencode/skills/cavecrew) me da tres subagentes: uno busca código, uno hace ediciones chicas, uno revisa un diff. Su salida vuelve comprimida, así mi contexto principal sobrevive una sesión larga.
- [**unslop**](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) saca las marcas que hacen que un texto suene generado. Lo corro sobre docs, descripciones de PR y posts como este.

El set es deliberadamente chico. Una skill que se dispara en cada tarea compite con la tarea. Una skill que se dispara en la tarea correcta se siente como un colega que ya sabe cómo trabajo.

Una skill es solo markdown, así que está pensada para editarse. La mayoría de las mías son adaptaciones de las versiones upstream: corto pasos que no coinciden con mi workflow y cambio los que casi coinciden. No necesitás instalar la colección entera de Matt Pocock o poteto. Tomá las dos skills que resuelven un problema que realmente tenés, cambialas hasta que encajen, y dejá el resto.

## Llevando las reglas a un stack que casi no uso

El fin de semana pasado me sumé al [hackathon FRANK Winter 2026](https://www.fct.unl.pt/noticias/agenda/2026/11/frank-hackathon-winter-2026) y construí [perito](https://github.com/franBec/perito), un operador de claims con IA para asesores de seguros portugueses. El stack era [Next.js](https://nextjs.org/) 16, [React](https://react.dev/) 19, [Effect](https://effect.website/), [Drizzle](https://orm.drizzle.team/) y [Postgres](https://www.postgresql.org/). No había construido nada serio en Next o Effect recientemente, y el repo arrancó como un scaffold. Hay un [walkthrough de un minuto](https://youtu.be/KYu75xpbhXk) si querés ver el producto antes de la plomería.

Mis primeros commits después del scaffold fueron un roadmap, después los guardrails, después el workflow. El commit de guardrails llegó más o menos una hora después del scaffold. El primer commit de feature vino casi cuatro horas después.

La forma se transfirió directo. Las features tienen `domain`, `application`, `ui` y `adapters`, con un `index.ts` como única API pública. El schema vive en `src/db` y solo los adapters, auth y scripts lo importan. La UI recibe DTOs. El worker comparte el composition root en vez de importar el cliente de la base de datos.

```text
src/
├── app/                 páginas, layouts, server actions
├── worker/              poller de la cola, un proceso
├── features/
│   ├── claims/          el producto: domain, application, ui, adapters
│   ├── jobs/            la cola sobre Postgres
│   ├── llm/             puerto, adapter fixture, adapter de OpenRouter
│   ├── email/           puerto y gateway mock
│   ├── insurer/         puerto y gateway mock
│   └── evals/           la suite de 18 casos del pipeline
├── effect/              runtime y servicios compartidos
├── composition/         elige los adapters según el entorno
├── db/                  solo schema y cliente
└── lib/                 auth, env, errores, wrappers de borde
```

Lo que cambió fue cómo se hacen cumplir las reglas.

## Reglas que el build puede chequear

TypeScript no tiene bytecode, así que ArchUnit no existe acá. Usé [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) en su lugar. Lee el grafo de imports y falla cuando un archivo importa algo que no debería tocar. Pensalo como un inspector de obra que chequea qué puertas conectan con qué cuartos, sin correr el programa.

Entraron nueve reglas. Tres son de higiene:

- sin dependencias circulares
- sin imports que no se resuelven
- sin dependencias de dev filtrándose a `src`

Seis son de capas:

- `domain` se mantiene puro
- `application` se mantiene libre de framework
- `ui` no puede llegar a persistencia
- solo los adapters y auth pueden importar el schema
- los imports entre features pasan por el `index.ts` público
- composition es el único lugar que cablea adapters

![El grafo de imports de perito colapsado a las carpetas de primer nivel, generado con dependency-cruiser y Graphviz. Azul es delivery, crema es features, verde es infraestructura, durazno es el composition root. Las flechas son imports.](/uploads/2026-12-02-guardrails-not-prompts/dependency-graph.svg)

Esa imagen no es un dibujo que hice para el post. Es el grafo que dependency-cruiser lee del repo, colapsado a las carpetas de primer nivel y renderizado por Graphviz. La misma config que lo produce es la que hace fallar el build.

Después, una carpeta de policy tests que leen el AST y el árbol de archivos:

- `process.env` solo detrás del módulo de env
- `console` solo a través del logger
- `runEffect` afuera de las server actions y los componentes de React
- índices de feature que nunca exportan adapters
- tipos de fila de Drizzle que se quedan dentro de persistencia
- un test de contrato por enum del schema, para que la base de datos y el dominio no puedan contradecirse

Los dos checks corren dentro de `pnpm verify`. Un import del schema desde un componente hace fallar el build antes de que alguien revise el diff.

## Qué hace CI en cada pull request

CI es el robot que corre los checks en una máquina limpia. No confía en mi laptop, en mis paquetes instalados ni en mi memoria. Arranca del repo, instala las dependencias, y corre los mismos comandos que correría un reviewer.

`pnpm verify` se encarga del formato, lint, generación de tipos, chequeo de tipos, la suite de arquitectura y los unit tests. `pnpm verify:full` agrega el build de producción, un reset de la base de datos de test, el smoke test del worker, los evals con fixtures y los escenarios de navegador. `main` está protegida y requiere el check `ci-gate`, así que nada mergea en rojo.

![La pestaña de checks de un pull request real de perito: detect, verify, e2e y ci-gate en verde](/uploads/2026-12-02-guardrails-not-prompts/ci-gate.png)

El proceso de PR es parte del mismo gate. Las branches de feature siguen `feature/<epoch>-<slug>`, los fixes siguen `fix/<epoch>-<slug>`, y dos scripts las crean para que la convención sobreviva. El template pide qué cambió y por qué, un diagrama de secuencia en Mermaid por flujo, los comandos exactos de verificación, y una grabación. Un script corre los escenarios de Gherkin taggeados con video activado, frena el navegador, y convierte el resultado a H.264 MP4. Después `gh pr create --attach` lo sube, dentro del límite de 10MB de GitHub.

Un check en verde no prueba que la feature sea buena. Prueba que la feature no rompió las reglas que acordamos, que es una pregunta distinta y más barata.

## Probando contra lo real

La capa de navegador es [Playwright](https://playwright.dev/), una herramienta que abre un navegador real y hace clics por la app como una persona. Con [playwright-bdd](https://github.com/vitalets/playwright-bdd), los escenarios se escriben en Gherkin, que está cerca de inglés simple: *given a claim with a missing document, when the advisor loads the packet, then the checklist shows the missing item*.

Los escenarios corren contra un servidor Next real y un Postgres real. Las partes falsas son los terceros: un LLM fixture, un gateway mock de email y un gateway mock del insurer. Eso no es un compromiso con el realismo. Las partes caras, lentas y no deterministas son exactamente las que quiero reemplazar en un test.

El composition root elige los adapters según el entorno, que es la razón práctica por la que me importa la inyección de dependencias. Pensalo como una zapatilla con el mismo enchufe y distintos plugs para cada país. La aplicación pide "algo que mande emails". En los tests recibe el mock. En la demo recibe el real. Nada más cambia.

Si querés la versión larga de por qué este patrón rinde, [Dependency Injection, The Best Pattern](https://youtu.be/J1f5b4vcxCQ) es uno de mis videos favoritos sobre el tema.

Si la elección de adapter vive en un solo archivo, la suite puede correr todo el producto offline. Si vive en cada import, la suite de tests se convierte en un sandbox de red y una plegaria.

## El archivo que lee cada sesión

`AGENTS.md` es un archivo en la raíz del repo que el agente lee al principio de una sesión. En mis proyectos guarda el estado actual, y cada sesión lo paga en contexto, así que tiene que ganarse su lugar. Lo trato como un mapa, no como un manual de reglas.

Dice qué es el producto, qué funciona hoy, qué comandos existen, y las trampas que un check estático no puede ver, como Next 16 reemplazando `middleware.ts` por `proxy.ts`. También dice que no asumas que una feature existe porque el README la describe. El README vende el producto. `AGENTS.md` describe el repo actual, incluidas las partes que no están terminadas.

Ese archivo es barato de escribir y caro de mantener verdadero. Nada falla cuando se desvía del código, así que el mapa de a poco deja de coincidir con el territorio. Por eso la prosa está abajo de los checks en el triángulo. Si una frase puede convertirse en una aserción, debería. Si no, mantenela corta y honesta sobre ser prosa.

## Cómo corro una sesión

Las reglas aplican a cómo manejo el agente, no solo al código que escribe.

Primero leo el plan y el estado actual del repo, porque un roadmap viejo es peor que no tener roadmap. Después verifico los datos antes de asumir cualquier cosa sobre ellos: la base de datos, el seed, el request real. Un spec que no coincide con la base de datos es un bug del spec hasta que se demuestre lo contrario.

Después de eso quiero que el agente me grille con las ambigüedades. ¿Qué significa "hecho" para este slice? ¿Qué permiso aplica? ¿Qué pasa con las filas que ya existen? Las suposiciones silenciosas son la forma en que una tarea chica se convierte en una reescritura.

Después un plan en el chat, en lenguaje simple, con los archivos que espera tocar y los checks que espera correr. Lo apruebo o lo corrijo. Recién ahí se escribe código, un incremento a la vez. Un incremento significa una cosa que se puede verificar sola, no una branch con cinco features y una plegaria.

## Arreglá el loop antes de automatizarlo

El punto final de Lauren es el que me repito todo el tiempo. Si el loop que ya corrés produce slop, automatizar ese loop produce más slop, más rápido. El arreglo no es un prompt más grande o un modelo mejor. Es una regla por corrección, escrita donde falla, con un mensaje de error que diga qué hacer en su lugar. Después borrás los ejemplos que la contradicen, porque la próxima sesión los va a encontrar.

No inventé nada de esto. Copié una charla, un hábito de Java y un fin de semana de hackathon en un repo. Ese fin de semana es lo que me hizo repensar cómo automatizo mi propio loop, y el loop sigue siendo la parte en la que más trabajo.

Si querés ver la versión actual, [perito](https://github.com/franBec/perito) es público. El documento de arquitectura y el CI gate son los dos que leería primero. Después robá las partes que encajen con tu loop. El mío sigue siendo un work in progress, y dudo que alguna vez deje de serlo.

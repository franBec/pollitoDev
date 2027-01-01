---
author: "Franco Becvort"
title: "Fábricas de software oscuras"
date: 2027-01-01
description: "Un amigo me preguntó si estaba haciendo 100% vibe coding y no pude contestar de forma limpia. Así que leí un montón de posts sobre fábricas de software oscuras: de dónde viene el término, cómo se arma una, y por qué fallan."
categories: ["Programming talk"]
thumbnail: /uploads/2027-01-01-dark-software-factories/thumbnail.png
draft: true
---

Este post es parte de mi [serie de blogs sobre Programming talk](/es/categories/programming-talk/).

## Cómo empezó todo

Hace unos días un amigo me mandó esto por WhatsApp.

![Una conversación de WhatsApp donde un amigo me pregunta si tengo algún desarrollo activo con IA, algún proyecto con full IA, tipo 100% vibe coding](/uploads/2027-01-01-dark-software-factories/hector-whatsapp.png)

> bro: tenés algún desarrollo activo con IA? O sea, actualmente estás desarrollando algún proyecto con full IA? Tipo 100% vibe coding?

Llevo meses experimentando con workflows de IA en proyectos personales y todavía no tenía una respuesta limpia. Peor: vengo hablando del tema con mi pareja, que no es de tecnología, y en terapia, donde la persona que me pregunta por el trabajo tampoco es de tecnología. Cada versión del cuento salía distinta. Tenía las ideas hechas un desorden, y los cabeceos amables de vuelta no eran una buena señal.

Este post es yo ordenando esas ideas. Se hizo largo, así que sale en dos partes. Esta es la teoría: qué es una fábrica de software oscura, cómo se arman, y por qué fallan. La segunda, [fábrica de luces cálidas](/es/blog/2027-01-01-warm-lights-factory), es lo que hago en mi propio proyecto, que es mucho menos oscuro.

## Sacate los lentes rosas

Si venís codeando desde antes de la IA, puede que hayas tenido la (buena o mala) suerte de toparte con un código horrible y preguntarte "quién escribió esta porquería", solo para descubrir que fuiste vos, hace un año.

El slop existía antes de la IA, y la mayoría parece haberse olvidado de eso.

Así que no me compro el argumento de "antes era mejor". Antes también había parches slop. Si no me creés, sos invitado a reírte con estos reviews de codebases filtradas:

{{< youtube R_b2B5tKBUM >}}

{{< youtube T-BoDW1_9P4 >}}

{{< youtube akZinGn4vgI >}}

{{< youtube zNdChCP0l_4 >}}

Con eso fuera del camino, vamos al asunto del blog.

## Qué es una fábrica de software oscura

La parte "oscura" viene de la industria. [FANUC](https://www.organizedergi.com/News/5493/robots-the-maker-of-robots-in-fanuc-s-dark-factory), el fabricante japonés de robots, hace décadas que corre fábricas atendidas por robots:

> Las fábricas oscuras, totalmente equipadas con sistemas automáticos y sin necesidad de presencia humana, están ganando cada vez más protagonismo en la producción día tras día.

Sin humanos en el piso, nadie necesita las luces prendidas. De ahí lo de "oscura", también llamada manufactura sin luces. [Addy Osmani](https://addyosmani.com/blog/software-factories/) señala que FANUC las corre desde 2001, y que Xiaomi abrió una propia en 2024.

La parte "fábrica de software" es más vieja de lo que pensás. Addy la rastrea hasta el [paper de Bob Bemer](https://en.wikipedia.org/wiki/R._W._Bemer) "The economics of program production", de 1968. El sueño de entonces era el mismo de ahora: hacer del software un proceso de producción repetible en vez del craft de individuos aislados. Durante medio siglo no terminó de pegar, porque estampar ideas es más difícil que estampar autopartes.

Juntá las dos ideas y tenés el término. [Alexey Grigorev](https://aishippingblog.com/p/dark-software-factories) lo define sin vueltas:

> El término "fábrica de software oscura" es una combinación de dos ideas: las fábricas oscuras, también conocidas como "manufactura sin luces", y las fábricas de software.

La versión que pegó es de [Dan Shapiro](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/). Arma cinco niveles de programación asistida por IA, desde el autocomplete condimentado del nivel 0 hasta la fábrica de software en el nivel 5, y le presta el nombre de fábrica oscura a la punta:

> ¿Por qué oscura? Puede que hayas oído hablar de la Fanuc Dark Factory, la fábrica de robots atendida por robots. Es oscura, porque es un lugar donde los humanos no son ni necesarios ni bienvenidos.

Después [Simon Willison](https://simonwillison.net/2026/Jan/28/the-five-levels/) habló con un equipo chico que realmente tiene una corriendo (resultaron ser el equipo de IA de StrongDM). Describió el patrón así:

> - Nadie revisa el código producido por IA, nunca. Ni siquiera lo miran.
> - El objetivo del sistema es probar que el sistema funciona. Una enorme cantidad del trabajo de los coding agents va a testing, tooling, simular sistemas relacionados y correr demos.
> - El rol de los humanos es diseñar ese sistema: encontrar nuevos patrones que ayuden a los agentes a trabajar de forma más efectiva y demostrar que el software que están construyendo es robusto y efectivo.

Leé esa tercera viñeta dos veces. Los humanos no desaparecieron. Se mudaron arriba, de escribir código a diseñar la máquina que escribe código.

## Cómo se arma una

Los bloques vienen del modelo mental de Addy, apilados de chico a grande.

### Loop, harness y fábrica

Un loop es un agente haciendo un solo trabajo en repetición: juntar contexto, tomar una acción, chequear el resultado, y otra vez hasta que se cumple una condición. Los loops tienen que quedarse chicos. [Los 12-factor agents de HumanLayer](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-10-small-focused-agents.md) lo dice en una línea:

> A medida que crece el contexto, los LLMs son más propensos a perderse o perder el foco

Mantené cada agente entre 3 y 10 pasos, 20 como mucho, y el rendimiento se queda alto. Más contexto, peores resultados.

Un harness es todo lo que rodea al loop: el sandbox donde corre, las tools que puede alcanzar, la memoria que sobrevive entre ejecuciones, y los gates que deciden qué significa "terminado". Le pasás un modelo crudo sin harness y se va a quedar girando eternamente feliz.

Una fábrica es muchos loops con harness corriendo a la vez, alimentados por una cola de trabajo y drenados por un review gate. Alimentar la cola es una disciplina aparte. La investigación de Alexey sobre fábricas que realmente corren encontró las mismas prácticas en todos lados: tener un backlog de tareas, usar spec-driven development para refinar las tareas, y hacer que agentes verifiquen a otros agentes. El backlog importa porque los agentes no tienen memoria de largo plazo. Los specs importan porque un agente felizmente llena los huecos de una tarea vaga, solo que no como lo necesitabas.

### Entregá código que probaste que funciona

Después viene la parte que más me importa: probar el trabajo. [Simon Willison](https://simonwillison.net/2025/Dec/18/code-proven-to-work/) repite la misma frase:

> Tu trabajo es entregar código que probaste que funciona.

La prueba tiene que ser honesta, y ahí viven las trampas. [John Wilger](https://johnwilger.com/blog/somebody-has-to-design-the-factory/) se las encontró armando una fábrica propia:

- un comando que termina sin errores no probó que hizo su trabajo: un agente puede aparentar terminar una tarea sin terminarla de verdad, así que un deploy solo cuenta como hecho cuando la URL en vivo responde
- una aprobación no debería sobrevivir al cambio que aprobó: cuando el código cambia, el visto bueno de antes describe un código que ya no existe, así que los checks se vuelven a correr después de cada cambio
- los autores no deberían firmar su propio trabajo: la sesión que escribió el código carga sus propias suposiciones, así que un agente aparte revisa cada tarea en una sesión fresca, sin poder editar mientras juzga

La última pieza es saber cuándo llamar a un humano. [Brian McQuay](https://brianmcquay.com/blog/going-dark/) construyó Sandstorm, un pipeline que lleva los tickets del backlog al merge, y su regla es decidir de antemano cuándo un agente necesita meter a una persona. El trabajo de riesgo bajo mergea solo. El de riesgo alto o ambiguo se frena y lo espera a él.

Tirá el review gate humano del todo, y esa es la fábrica oscura. Todo lo de arriba es la misma maquinaria.

## Por qué las fábricas de software fallan

[Dex Horthy, de HumanLayer](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), escribió la versión larga de esto, y vale la lectura. En pocas palabras: se pasó a full luces apagadas en julio de 2025. Unos meses después su equipo estaba buceando por meses de código de agente sin leer intentando averiguar qué se rompió, su cofundador se pasó dos semanas en VS Code pelado sacando patrones a mano, y el proyecto terminó reescrito desde cero.

Su diagnóstico es sobre cómo se entrenan estos modelos. Los benchmarks de código premian un aprobado o un desaprobado, uno o cero. En ese setup:

> no hay penalización por erosionar la mantenibilidad del codebase

Los tests pasan, cae la recompensa, y nadie mide el desorden que quedó:

> Los tests te dan feedback en segundos, pero la función de costo de la arquitectura mala se mide en semanas, meses, quizás hasta años

Y delegar el juzgar tampoco, porque juzgar es la parte difícil:

> si un modelo pudiera distinguir de forma confiable el código bueno del malo, quizás habría escrito la versión buena desde el principio

Encima hay una segunda deuda. Addy la llama [comprehension debt](https://addyosmani.com/blog/comprehension-debt/): la brecha entre cuánto código existe y cuánto entiende todavía cualquier humano. Una fábrica oscura la contrae lo más rápido que puede, con los tests en verde todo el tiempo. La factura aparece cuando agregar una feature que antes tardaba minutos empieza a tardar horas, y cuando los bugs que arreglaste cinco veces vuelven por sexta.

La conclusión de Dex es donde aterricé yo también:

> Por ahora, el juez sos vos

Volvé a poner el code review. Planificá un poco de antemano, para reducir las probabilidades de un review largo y difícil. Lo que me lleva a las luces.

## Prendé algunas luces en la fábrica

Una [fábrica iluminada](https://addyosmani.com/blog/software-factories/) es el mismo pipeline que una oscura, con las luces prendidas donde vive el juicio. Los agentes siguen haciendo la mayor parte de la construcción. Un humano lee lo que sale antes de que se shipee. Y el juicio no vive solo al final de la línea: el pedazo más grande se mueve hacia arriba, al producto, al diseño y a la arquitectura, antes de que un agente arranque un loop. Revisar un plan de 200 líneas es más barato que revisar 2.000 líneas generadas.

En el próximo post paso de la teoría a mi setup real: las skills, los guardrails, el harness, y el único loop de review que corro. [Fábrica de luces cálidas](/es/blog/2027-01-01-warm-lights-factory).

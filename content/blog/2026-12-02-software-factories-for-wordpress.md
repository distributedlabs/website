+++
title = "Software factories para WordPress"
description = "Cómo una agencia WordPress puede dejar de empezar cada proyecto desde cero: plantilla común, componentes con versión, pipeline de calidad y agentes de IA dentro del proceso."
date = 2026-12-02
slug = "software-factories-para-wordpress"

[extra]
cover = "images/blog/factory.svg"
category = "Ingeniería para agencias"
author = "Victor Castell"
+++

Entre 2009 y 2013 fui cofundador y CTO de Season, una agencia. Hicimos muchísimo WordPress y Drupal, además de aplicaciones en Rails, para clientes como BMW Premium Selection, Autoscout24, DDB, BBDO u Ogilvy. Y el problema que teníamos entonces es el mismo que veo hoy en muchas agencias: cada proyecto nuevo empieza casi desde cero.

En una agencia WordPress suele verse así: un tema base distinto en cada proyecto, plugins que dependen de quién monte el sitio, un servidor configurado a mano y un despliegue que "funciona en mi máquina". Talento hay. Lo que falla es cómo se gestiona la repetición.

<!-- more -->

El resultado ya lo conoces: presupuestos que se desvían, sitios que solo entiende quien los hizo, actualizaciones que dan miedo y un equipo apagando fuegos en vez de construir.

Una software factory sirve para resolver justo eso. No es una herramienta que se compra, es una forma de organizar el trabajo para que el proyecto número cincuenta cueste mucho menos que el primero y salga con menos errores. Aquí cuento qué es, por qué encaja tan bien con WordPress y cómo la montaría yo en una agencia, con un ejemplo de principio a fin.

## Qué es una software factory

Es un sistema que convierte requisitos en software funcionando de forma repetible y medible, con una calidad constante. Tiene cuatro piezas: activos reutilizables, procesos definidos, automatización y métricas.

La idea viene de la industria. Una fábrica de coches no diseña un motor nuevo para cada modelo. Parte de plataformas y componentes estándar y reserva el talento para lo que diferencia al coche. En software pasa lo mismo: el esfuerzo creativo va a lo que es único del cliente y el resto sale de la línea de montaje.

Se suele confundir con otras cosas:

- un tema base o una plantilla es un activo. La factory lo incluye, pero además define cómo se actualiza, cómo se prueba y cómo se despliega.
- un framework resuelve una parte del código. La factory cubre todo el ciclo, del briefing al mantenimiento.
- las buenas prácticas en un wiki se olvidan. En una factory viven dentro de pipelines, plantillas y comprobaciones automáticas que se ejecutan siempre.

Mi prueba para saber si una agencia tiene una es sencilla: un desarrollador nuevo crea un proyecto con la configuración correcta el primer día, sin preguntar a nadie. Si eso pasa, la tiene; si no, lo que tiene es documentación.

## Por qué WordPress (y por qué agencias)

Creo que WordPress es donde una factory devuelve más por cada hora invertida, por tres motivos.

El primero es que el trabajo se repite muchísimo. Webs corporativas, tiendas WooCommerce, landings y microsites con estructuras muy parecidas, y debajo un núcleo común enorme: seguridad, rendimiento, SEO técnico, accesibilidad, RGPD y cookies, formularios, analítica. Resolver eso una vez, bien, y reutilizarlo es exactamente lo que significa industrializar.

El segundo es que el ecosistema es frágil. Un sitio WordPress es núcleo + tema + plugins de terceros, cada uno con su ritmo de versiones. Sin un proceso que fije versiones, pruebe las actualizaciones y permita volver atrás, cada actualización es una apuesta.

El tercero es el equipo. En una agencia conviven desarrolladores, diseñadores, project managers y freelances, y la gente rota. Los estándares tienen que estar en el sistema, no en la cabeza de los dos seniors de siempre (que además se van de vacaciones 😜).

Y luego está el dinero. El mantenimiento recurrente es el negocio más estable de una agencia y es el que más gana con la automatización. Con actualizaciones controladas, copias verificadas, monitorización y regresión visual, una persona puede cuidar muchos más sitios sin perder garantías.

## Las seis capas

Yo la organizaría en seis capas. Se pueden adoptar por separado, pero el valor aparece cuando están conectadas.

| Capa | Qué resuelve | Herramientas habituales |
|---|---|---|
| 1. Plataforma base | Un punto de partida único para todos los proyectos: estructura de repositorio, dependencias con Composer, configuración por entorno | Bedrock de Roots, Composer, WP-CLI |
| 2. Biblioteca de componentes | Bloques, patrones y un plugin de funcionalidad propio que se reutilizan entre clientes | Gutenberg, theme.json, block patterns, plugin de utilidades interno |
| 3. Entornos reproducibles | Que local, staging y producción se comporten igual y que cualquiera levante el proyecto en minutos | Docker, DDEV, wp-env, entornos de preview por rama |
| 4. Pipeline de calidad y despliegue | Que nada llegue a producción sin pasar por las mismas comprobaciones | GitHub Actions o GitLab CI, PHPCS con WordPress Coding Standards, PHPStan, PHPUnit, Playwright, Lighthouse CI |
| 5. Operación y mantenimiento | Actualizaciones controladas, copias verificadas, monitorización y alertas | Renovate o Dependabot, WP-CLI, UptimeRobot o similar, regresión visual |
| 6. Gobierno y métricas | Catálogo de plugins aprobados, estándares, decisiones documentadas y medición del proceso | ADRs, panel de métricas de entrega |

Hay dos reglas que atraviesan todas las capas.

La primera es que el código y el contenido van por separado. El código vive en Git y se despliega por pipeline. El contenido y la configuración dinámica viven en la base de datos y se sincronizan de forma explícita. Esa frontera es la que evita el clásico "alguien tocó producción a mano".

La segunda es que lo que se repite se convierte en un activo con versión. Si dos proyectos necesitan el mismo bloque de testimonios, el mismo formulario con consentimiento RGPD o la misma configuración de caché, se deja de copiar y pasa a ser un componente con su versión y su changelog.

## Cómo la montaría en una agencia

Pongamos una agencia que hace webs corporativas y tiendas WooCommerce y quiere dejar de construir cada proyecto a mano. Yo empezaría con tres repositorios propios y una convención de proyecto.

Los tres repositorios:

- factory-starter: la plantilla de proyecto, basada en Bedrock. Trae Composer, configuración por entorno, el entorno local con DDEV y la estructura de carpetas ya decidida.
- factory-components: un paquete Composer privado con el tema padre basado en bloques, los patrones, los bloques propios y un mu-plugin con lo que necesita cualquier sitio: endurecimiento de seguridad, cabeceras, ajustes de rendimiento y utilidades RGPD.
- factory-pipelines: workflows de CI/CD reutilizables que cada proyecto llama en lugar de copiarlos.

Un proyecto de cliente queda así:

```text
cliente-acme/
  composer.json            # núcleo, plugins y componentes, con versiones fijadas
  composer.lock
  config/
    application.php
    environments/          # desarrollo, staging, producción
  web/
    app/
      mu-plugins/          # factory-components y lógica del cliente
      plugins/             # solo los del catálogo aprobado
      themes/
        acme/              # tema hijo: theme.json con la marca del cliente
  tests/
    e2e/                   # flujos críticos con Playwright
    visual/                # capturas de referencia
  .ddev/                   # entorno local reproducible
  .github/workflows/       # llama a factory-pipelines
```

Lo específico del cliente se queda en el tema hijo, en sus bloques o integraciones propias y en el contenido. Todo lo demás viene heredado y con versión.

El pipeline compartido se invoca así:

```yaml
name: calidad-y-despliegue
on:
  pull_request:
  push:
    branches: [main]
jobs:
  pipeline:
    uses: agencia/factory-pipelines/.github/workflows/wordpress.yml@v2
    with:
      php-version: "8.2"
      visual-regression: true
    secrets: inherit
```

Ese workflow ejecuta, por orden: validación de Composer, PHPCS para el estilo y PHPStan para el análisis estático, tests unitarios, tests end-to-end y regresión visual contra un entorno efímero, y una auditoría de rendimiento y accesibilidad. Si todo pasa, publica en staging. Producción pide aprobación manual.

Los plugins se instalan por Composer desde WPackagist (o desde un repositorio privado para los de pago), siempre con versión fijada. Renovate abre una pull request cada vez que sale una versión nueva y el pipeline la prueba antes de que nadie la mire. Actualizar un plugin deja de ser un acto de fe y pasa a ser una rama con resultados de tests.

## Un proyecto de principio a fin

Donde mejor se entiende es siguiendo un proyecto desde el briefing hasta el mantenimiento.

1. Briefing. En vez de empezar con un folio en blanco, comercial y técnico marcan qué módulos del catálogo necesita el cliente: blog, tienda, multidioma, área privada, formularios avanzados. Eso alimenta la estimación y quita sorpresas.
2. Alta del proyecto. Un comando de scaffolding crea el repo desde factory-starter, configura los entornos y deja el esqueleto en staging el mismo día.
3. Diseño. Se traduce a theme.json: colores, tipografías y espaciados como tokens. El tema hijo hereda el resto del tema padre.
4. Desarrollo. Cada pull request levanta una URL de preview donde el cliente o el project manager revisan el cambio sin pedir acceso a nadie.
5. Calidad. Estilo, análisis estático, tests, regresión visual, rendimiento y accesibilidad se comprueban en cada cambio. Los fallos llegan al desarrollador en minutos y no al cliente en semanas.
6. Despliegue. Staging se actualiza solo. Producción necesita aprobación, se despliega con el mismo mecanismo y se puede volver a la versión anterior.
7. Operación. Monitorización, copias verificadas y pull requests de actualización automáticas. El mantenimiento mensual pasa de trabajo manual a revisar resultados.
8. Vuelta al catálogo. Si algo hecho para este cliente le sirve a otros, vuelve a factory-components con su documentación. Este paso es el que hace que la factory mejore con cada proyecto en lugar de limitarse a acumularlos.

## Agentes de IA dentro de la factory

Trabajo a diario con agentes, en Katara y con Hermes Agent en nuestro propio proyecto, y tengo una opinión bastante clara: encajan mucho mejor en una factory que en un proyecto artesanal. Una factory ya tiene convenciones explícitas, tests y puertas de calidad, que es justo lo que un agente necesita para trabajar con seguridad. Sin eso, un agente produce código que parece correcto y que nadie sabe validar.

Mi regla es que los agentes trabajan dentro del pipeline, nunca por encima. Abren pull requests, no despliegan, y sus cambios pasan por las mismas comprobaciones que los de cualquier persona.

Hay quien va mucho más lejos. La [software factory de StrongDM](https://factory.strongdm.ai/) tiene como principio que el código no lo escriben ni lo revisan humanos. Es un experimento interesante, pero en una agencia que responde ante sus clientes yo mantendría a una persona aprobando todo lo que sale a producción.

| Tarea | Qué puede hacer un agente | Qué sigue siendo humano |
|---|---|---|
| Scaffolding de bloques y patrones | Generar el esqueleto siguiendo la convención del repositorio | Decidir qué componente merece existir |
| Tests | Proponer casos de prueba y regresiones para bloques nuevos | Definir qué flujos son críticos para el negocio |
| Actualizaciones | Leer el changelog de un plugin, resumir el riesgo y preparar la pull request | Aprobar la subida a producción |
| Contenido y accesibilidad | Sugerir textos alternativos, revisar encabezados, detectar enlaces rotos | Validar tono, marca y veracidad |
| Code review | Primera pasada contra los estándares de la agencia | Revisión final de arquitectura y seguridad |
| Migraciones | Preparar scripts y mapeos entre estructuras de contenido | Verificar los datos y decidir el corte |

Para que funcione, los agentes necesitan contexto persistente: un archivo de instrucciones en factory-starter con las convenciones del proyecto, el catálogo de plugins aprobados y las decisiones técnicas registradas. Cuanto mejor documentada está la factory, mejor trabajan los agentes, y los propios agentes ayudan a mantener esa documentación al día.

También hay que tratarlos como a cualquier otro actor con acceso: permisos mínimos, credenciales separadas por entorno, registro de lo que han hecho y, si la agencia maneja datos de clientes, control sobre qué información pueden ver y enviar a un modelo externo. Sin esa parte, el departamento legal del cliente pondrá el freno, y con razón.

## Calidad, seguridad y gobierno

Una factory sin gobierno acaba siendo una colección de scripts que nadie se atreve a tocar. Esto es lo que la mantiene sana.

Un catálogo de plugins aprobados. Cada plugin se evalúa una vez: mantenimiento activo, historial de seguridad, impacto en rendimiento, licencia y alternativas. Si un proyecto necesita algo que no está, lo pide, y si se aprueba entra para todos.

Seguridad por defecto. Todo el endurecimiento (cabeceras, bloquear la edición de archivos desde el panel, límites en la API REST, política de contraseñas, 2FA para administradores) vive en el mu-plugin de la factory, así que no depende de que alguien se acuerde de activarlo.

Los secretos no van en el repositorio. Se inyectan por entorno desde el gestor de secretos del proveedor de CI o de la infraestructura.

Las decisiones técnicas quedan escritas. Por qué este plugin de caché, por qué este enfoque multidioma: cada decisión relevante se guarda como un ADR corto en el repo. Lo agradecen los equipos que rotan, y los agentes también.

El proceso se mide. Yo usaría una adaptación de las [métricas DORA](https://dora.dev/guides/dora-metrics/): tiempo desde el briefing hasta el primer despliegue en staging, frecuencia de despliegues, porcentaje de cambios que provocan incidencias y tiempo medio de recuperación. Si no mejoran, algo en la línea de montaje no funciona.

Y la propia factory tiene versiones. Los componentes y pipelines compartidos usan versionado semántico, y cada proyecto sube de versión cuando le conviene, con un changelog que explica qué cambia. Tocar la factory sin versionarla puede romper decenas de sitios de golpe.

## Cómo empezar sin parar la agencia

No hace falta tenerla entera para empezar a usarla. Yo iría por fases, cada una útil por sí sola, y no pasaría a la siguiente hasta que la anterior se use de verdad.

1. Una base común. Crea factory-starter con Bedrock, Composer y un entorno local reproducible, y úsalo en el siguiente proyecto nuevo aunque sea pequeño. Está hecha cuando entregas un proyecto desde la plantilla.
2. Calidad automática. Añade el pipeline con PHPCS, análisis estático y despliegue a staging. Está hecha cuando nadie despliega a staging a mano.
3. Componentes reutilizables. Extrae al paquete compartido lo que ya has copiado entre dos o más proyectos: el tema padre, los bloques que más se repiten, el mu-plugin de endurecimiento. Está hecha cuando un proyecto nuevo reutiliza componentes sin copiarlos.
4. Operación. Automatiza actualizaciones, copias verificadas, monitorización y regresión visual, empezando por los clientes de mantenimiento recurrente. Está hecha cuando las actualizaciones mensuales llegan como pull requests con tests.
5. Agentes y métricas. Con la base estable, mete agentes dentro del pipeline y empieza a medir. Está hecha cuando el equipo revisa las métricas de forma periódica.

Y unos cuantos errores que conviene evitar:

- migrar todos los sitios antiguos a la vez. Empieza por los nuevos y por los de mantenimiento más rentable.
- querer una factory perfecta antes de usarla. Se afina con proyectos reales, no en abstracto.
- estandarizar tanto que los diseños pierdan personalidad. La factory automatiza lo común y deja en paz lo que el cliente paga por diferenciar.
- dejarla sin responsable. Alguien del equipo tiene que tratarla como un producto interno, con roadmap, versiones y tiempo asignado.
- olvidarse del equipo no técnico. Si diseñadores y project managers no entienden el flujo, lo van a rodear.

## Para cerrar

Una software factory saca la experiencia de la agencia de la cabeza de unas pocas personas y la convierte en un sistema que funciona solo. Cada proyecto nuevo cuesta menos, y el mantenimiento recurrente se vuelve más rentable y menos arriesgado.

Tampoco es todo o nada. Puedes empezar esta semana con una plantilla de proyecto y un pipeline mínimo, y dejar que crezca con cada entrega.

En Distributed Labs trabajamos con sistemas distribuidos, automatización y agentes de IA. Si llevas una agencia y quieres ver cómo sería la factory en tu caso, escríbenos y lo hablamos.

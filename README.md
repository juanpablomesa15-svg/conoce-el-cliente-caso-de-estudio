# Conoce el cliente · caso de estudio

**Juan Pablo Mesa · Customer Success**

Conoce el cliente es el expediente vivo de cada cuenta: reúne correos, tickets, reuniones, contratos, consumo y facturación en una sola página, y se actualiza y se verifica solo todos los días. Es parte de [CSM Center](https://github.com/juanpablomesa15-svg/csm-center-caso-de-estudio), la plataforma de Customer Success que construí en mi rol actual en una empresa SaaS de identidad digital en Latinoamérica, entre agosto y noviembre de 2026. Hoy mantiene cerca de 400 expedientes.

> **Sobre este repositorio.** Es un caso de estudio. No contiene el código, los datos ni la configuración de mi empleador: el texto explica el problema, la arquitectura y las decisiones. Las capturas son de **la aplicación real corriendo en mi equipo sobre una base falsa**: cada consulta a la base la respondió un script con **clientes inventados**, así que en las imágenes no hay un solo dato real.

▶ **[Video: cómo funciona por dentro (2 min)](video/conoce-el-cliente-por-dentro.mp4)**

🛠 **[La parte técnica: arquitectura, herramientas y cómo trabajé con agentes de IA](TECNICO.md)**

![La noticia de una cuenta](docs/app-noticia.png)

*La parte de arriba del expediente de una cuenta ficticia: la noticia, el plan de intervención y el Health Score.*

---

## Logros en números

- **~400 expedientes escritos y verificados cada día**, uno por cuenta.
- **El anclaje por identificador pasó de cubrir el 8,5% al 91% de las cuentas**, sin escribir el registro a mano. La versión por nombre atribuía mal el 8% de las piezas.
- **~460 piezas recuperadas** en seis cuentas que aparecían sin evidencia, y más de 1.000 que un error de marca de agua dejaba invisibles.
- **203 contratos releídos en 6 minutos** con un formato fijo y cada cita verificada en código. Los contratos de cuentas clave confirmados pasaron de 123 a 160 de 226.
- **906 fechas falsas del CRM corregidas**, recuperando la fecha real del hilo (677 de 677 aciertos en el control).
- **Proceso diario de casi una hora a ~20 minutos.** Un solo paso bajó de 2.261 llamadas HTTP a 71.
- **~89% de precisión medida a mano** en lo que dijo el cliente, con una segunda lectura que refuta el 31% de lo que propone el modelo.
- **229 tickets de otras cuentas detectados y retirados** por un juez de dos lecturas.

## El problema

Antes de una llamada importante, preparar una cuenta era leer meses de correos, revisar tickets, escuchar reuniones grabadas y buscar el contrato en carpetas compartidas. Tomaba horas, y aun así se escapaba lo más importante:

- **Un contrato que se renueva solo** y cuyo plazo para avisar ya pasó.
- **Una queja que se repite** en tres canales distintos y que nadie junta.
- **Un cliente que deja de escribir:** paga a tiempo, no reclama y deja de usar el producto. Ninguna alerta lo ve.

## Qué construí

Un proceso diario que barre todas las fuentes, ancla cada pieza a la cuenta correcta y reescribe el expediente con lo nuevo, más una página donde cualquier persona del equipo lo lee.

| Sección del expediente | Qué muestra |
|---|---|
| **La noticia** | Qué cambió en la cuenta y por qué importa ahora |
| **Contexto · quién es** | La empresa, su caso de uso y para qué nos usa |
| **Crecimiento** | Consumo y MRR de 13 meses, leídos en vivo de la base, no copiados al texto |
| **Caja · cómo paga** | Rating de pago y mora vigente |
| **Hoja de éxito** | El objetivo del cliente, si lo que le proponemos toca su negocio y si el producto puede hacerlo |
| **Hoja de ruta y diagnóstico** | Qué hacer, quién, para cuándo y con qué mensaje |
| **Línea de tiempo** | Cada hito con su fecha y su etiqueta (riesgo, consumo, contrato, cobranza…), filtrable |
| **Contrato vigente** | Trece campos fijos con la cita del documento firmado |
| **Personas y bitácora** | Quién es quién en el cliente y las notas del CSM |

Un botón descarga el expediente completo para Google Docs, con sus tablas, el recuadro de la noticia y la gráfica de consumo. Lo escribe un generador propio de Word, sin dependencias externas.

![Consumo y MRR de 13 meses](docs/app-crecimiento.png)

![Línea de tiempo filtrable](docs/app-timeline.png)

*Capturas de la aplicación real con una cuenta ficticia.*

## Lo difícil: saber de qué cliente es cada pieza

Traer los datos es lo fácil. Lo difícil es atribuir bien cada correo, ticket y reunión.

![Anclaje de cada pieza](docs/anclaje.png)

- **El nombre no sirve como llave.** Al auditar la primera versión, el 8% de las piezas asignadas por nombre eran de otra cuenta. El error más común fue el nombre que también es una palabra común: un cliente cuyo nombre es un verbo en portugués, el idioma de otro equipo de la compañía, se quedaba con los tickets internos de ese equipo.
- **Cada pieza se ancla por dominio, identificador y contactos.** El identificador de la cuenta se deriva del CRM, sin escribir el registro a mano: la cobertura pasó del 8,5% al 91% de las cuentas.
- **Lo que falta no se mide desde adentro.** Revisé seis cuentas que aparecían sin evidencia y las seis tenían evidencia real perdida: unas 460 piezas entre todas. Desde entonces el recall se mide sondeando la fuente original, no la tabla propia.
- **Las fallas silenciosas fueron las peores.** Una marca de agua comparaba la fecha del correo en lugar de la fecha de carga, y dejaba invisibles para siempre más de mil piezas ya guardadas. Ningún log mostraba un error.

## El contrato, con su cita

El contrato tiene su propia caja con trece campos fijos: tipo, documento y prueba de firma, partes, firmantes, vigencia, **qué pasa si nadie actúa**, preaviso, **cuándo cierra la ventana para avisar**, salida anticipada, productos, costo unitario, mínimo (comparado con lo que factura Finanzas) y ajuste de precio.

![Caja de contrato](docs/app-contrato.png)

- **Se releyeron más de 200 contratos** con un formato fijo. Las reglas encuentran candidatos con su frase, un modelo de lenguaje asigna y cita, y un verificador en código comprueba que cada cita y cada cifra existan en el documento. Los contratos de las cuentas clave confirmados con cita pasaron de 123 a 160 de 226.
- **Lo que no se pudo leer dice "no leído", nunca queda en blanco.** Hay cuatro estados: confirmado, por revisar, sin contrato y no leído. Este último es un hueco nuestro, no una afirmación sobre el cliente.
- **La fecha que importa es la ventana, no el vencimiento.** En un contrato que se renueva solo, la fecha útil es el aniversario menos el preaviso. Al calcularla aparecieron ventanas que ya habían cerrado sin que nadie avisara.
- **Escribir nunca borra lo verificado.** El inventario automático borraba relojes que una lectura ya había confirmado; desde entonces puede agregar, pero no pisar.

## El modelo redacta, el código verifica

Un modelo de lenguaje actualiza la noticia, el diagnóstico y la línea de tiempo con la evidencia nueva de cada día. Pero no escribe solo:

![El modelo redacta, el código verifica](docs/verificacion.png)

- **Ningún número ni fecha nuevos sin fuente.** Un verificador en código compara cada cifra del texto propuesto con la evidencia y con los datos vivos de consumo y facturación. Si no la encuentra, el cambio no se escribe.
- **Los números viven en la base, no en el texto.** Al principio el expediente era una foto: decía "consume poco" meses después de que el cliente creciera. Ahora el consumo, el MRR y las facturas se leen en vivo, y el texto solo los interpreta.
- **Los hitos de facturación los escribe el código.** El modelo repetía el mismo estado de una factura cinco veces. Ahora los hitos de pago (30, 60 y 90 días de atraso, pagos tardíos) salen de una regla, una sola vez cada uno.
- **Las fechas también mienten.** Cuando alguien carga correos viejos al CRM de una sola vez, el CRM les pone la fecha de la carga. Detecté 906 correos así; en la mayoría recuperé la fecha real del mensaje citado en el mismo hilo, y el resto quedó marcado como aproximado o fuera del expediente.

## Decisiones de ingeniería que más me enseñaron

- **El costo estaba en el fan-out, no en la ventana.** Pedir una ventana de tres días o de dieciocho meses tardaba lo mismo; lo caro era hacer una llamada por cliente. Pasar a un barrido único con marca de agua bajó un paso de 2.261 llamadas a 71, y el proceso diario completo de casi una hora a unos 20 minutos.
- **Pruebas en sombra.** Cada cambio al pipeline corre primero sin escribir y se compara contra la salida anterior: una pérdida es una regresión; cada pieza nueva se justifica.
- **Un chequeo que nunca corre se ve igual que uno que no encontró nada.** Cada verificador tiene casos de control con errores inyectados.
- **Privacidad en la ingesta.** Antes de guardar un correo, la ingesta oculta las credenciales que los clientes a veces pegan en sus mensajes.
- **Permisos.** Todo el equipo lee todos los expedientes; solo el dueño de la cuenta escribe en su bitácora.

## Lo que no funcionó

- **Una cola de tareas escrita por el modelo.** Empecé con un tablero que proponía tareas por cuenta. Duplicaba, reabría lo ya decidido y en un momento 108 de sus 109 tareas abiertas no se podían cerrar por tres protecciones que se bloqueaban entre sí. Lo retiré y el orden de atención pasó al Health Score de la plataforma.
- **Un puntaje de salud propio.** El expediente llegó a publicar una nota de 1 a 10 que nadie había validado. La retiré: un número con nombre oficial termina guiando decisiones aunque nadie lo haya firmado.

## Cómo se construyó

| Periodo | Qué salió |
|---|---|
| Ago 2026 | Primeros expedientes de mi cartera, uno por uno, y su formato |
| Sep 2026 | Ingesta diaria, anclaje de entidades y escalamiento a las carteras de todo el equipo |
| Sep 2026 | Relectura de contratos con formato fijo y ventana de renovación |
| Oct 2026 | Datos vivos en el expediente, verificador de cifras y la página Conoce el cliente |
| Oct 2026 | Corrección de fechas del CRM y limpieza de piezas mal atribuidas |
| Nov 2026 | Correos y tickets completos, sin recorte, y anclas para identificadores heredados |

Lo construí con **Claude Code como copiloto**. Yo definí el formato, las reglas y qué contaba como evidencia, verifiqué cada número contra su fuente y decidí qué salía; Claude Code escribió buena parte del código y documentó cada decisión. El pipeline por dentro (ingesta, anclaje, verificación, contratos y señales) está en [TECNICO.md](TECNICO.md).

**Stack:** Python · Postgres / Supabase · React + TypeScript · modelos de lenguaje (redacción, extracción y segunda lectura) · CRM · Jira · Google Drive · grabaciones de reuniones.

## Qué haría distinto

- Medir el recall de la ingesta desde el primer día, sondeando las fuentes, no la tabla propia.
- Separar desde el principio lo que escribe el código (números, hitos) de lo que redacta el modelo.
- Versionar el pipeline desde el inicio: vivió semanas en una sola máquina.

## Contenido del repositorio

| Ruta | Qué es |
|---|---|
| `TECNICO.md` | La parte técnica: el pipeline, el anclaje en cuatro vías, el verificador, los contratos y cómo se probó cada cambio |
| `video/conoce-el-cliente-por-dentro.mp4` | El video |
| `video/escenas.html` | Las escenas del video: una página que se dibuja cuadro a cuadro, con movimiento de cámara sobre las capturas |
| `video/real/` | Capturas de la aplicación real con clientes ficticios |
| `video/guion.json`, `video/voz.py` | El guion y la narración (voz sintética multilingüe, edge-tts) |
| `video/render.cjs` | Render cuadro a cuadro con Playwright y ffmpeg |
| `docs/` | Imágenes de este README |

Todos los nombres de clientes, personas, cifras de cuentas, contratos y citas que aparecen en las pantallas y el video son **ficticios**. Las cifras del proyecto (expedientes, contratos, tiempos) son las reales.

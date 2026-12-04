# Conoce el cliente · la parte técnica

**Juan Pablo Mesa · Customer Success**

Conoce el cliente es un pipeline diario que convierte correos, tickets, reuniones, contratos y datos financieros en un expediente por cuenta que se puede creer. Este documento explica cómo está armado, cómo se ancla cada pieza a la cuenta correcta y cómo se verifica lo que escribe un modelo de lenguaje.

Como el resto del repositorio, no contiene código ni datos de mi empleador. La forma general de trabajar con agentes está en [la parte técnica de CSM Center](https://github.com/juanpablomesa15-svg/csm-center-caso-de-estudio/blob/main/TECNICO.md).

[← Volver al caso de estudio](README.md)

---

## El pipeline

```mermaid
flowchart TD
  subgraph F[Fuentes]
    F1[CRM · correos]
    F2[Jira · tickets]
    F3[Reuniones grabadas<br/>con transcripción]
    F4[Drive · contratos]
    F5[Consumo, MRR y facturas]
  end
  F1 & F2 & F3 --> B[Barridos con marca de agua]
  B --> G{Compuerta por cuenta<br/>dominio · identificador · contactos}
  G -->|entra| EV[(Evidencia<br/>una fila por fuente, pieza y cuenta)]
  G -->|dudoso| J[Juez de dos lecturas] --> EV
  EV --> R[Modelo redacta<br/>noticia, diagnóstico, línea de tiempo]
  F5 --> R
  R --> V{Verificador<br/>cada cifra y fecha con fuente}
  V -->|pasa| EX[Expediente]
  V -->|no pasa| X[No se escribe<br/>y se reporta]
  F5 --> HF[Hitos de factura<br/>escritos por código] --> EX
  F4 --> MC[Mapa de contratos] --> LC[Lectura con cita] --> VC{Verificador<br/>de citas} --> EX
  EV --> S[Extractor de señales] --> S2[Segunda lectura] --> EX
```

## 1. Ingesta: barridos, no búsquedas

| Fuente | Cómo se trae | Lo que aprendí |
|---|---|---|
| Correos del CRM | Un barrido global por ventanas para las cuentas con dominio conocido; una búsqueda individual solo para las que no lo tienen | El CRM corta cualquier búsqueda en 10.000 resultados, así que el barrido va por ventanas de tiempo |
| Reuniones | Un barrido con cursor y marca de agua; la cuenta se atribuye en local por los invitados | El cupo depende de lo que pidas (60 llamadas por minuto sin resumen, 10 con resumen). Una página vacía no significa que se acabaron los datos: es el límite de llamadas. Un parámetro mal escrito se ignora en silencio |
| Tickets | Un barrido de los tickets que llevan el identificador del cliente, más una búsqueda por nombre acotada y con juez | 55 cuentas no tienen un solo ticket con su identificador, así que la búsqueda por nombre no se puede apagar |

Tres reglas de ingesta:

- **La marca de agua solo avanza si el barrido llegó al final.** Si se cortó, se repite: un hueco no puede quedar marcado como "al día".
- **Privacidad en la entrada.** Antes de guardar un correo, la ingesta oculta las credenciales que los clientes a veces pegan en sus mensajes. Si no puede revisarlo, no lo guarda.
- **Una fila por fuente, pieza y cuenta.** Al principio la llave era solo fuente y pieza. Una reunión con dos clientes tenía una sola fila, y el segundo guardado la movía de una cartera a otra sin ningún error.

## 2. Anclaje: cuatro vías, cada una con un trabajo distinto

| Vía | Qué hace |
|---|---|
| Nombre corto de la empresa | **Recupera.** Buscar por el nombre corto trae los correos; la razón social completa casi nunca aparece |
| Dominio derivado del identificador | **Decide si entra.** El identificador de la cuenta lleva a su empresa en el CRM, y de ahí a su dominio, sin escribir nada a mano |
| Direcciones exactas de contacto | **Rescata** a quien nunca escribe el nombre de su empresa |
| Contactos por dominio propio | **Completa** con los contactos que el CRM no asoció a la empresa |

**Medido, no supuesto:**

- La versión por nombre atribuía mal el **8%** de las piezas. El error más común: un cliente cuyo nombre es un verbo común en portugués se quedaba con los tickets internos de otro equipo de la compañía.
- Derivar el ancla del identificador llevó la cobertura del **8,5% al 91%** de las cuentas.
- El recall no se mide desde adentro. **Seis de seis** cuentas que aparecían "sin evidencia" tenían evidencia real perdida: unas **460 piezas**.
- Una marca de agua comparaba la fecha del correo en lugar de la fecha de carga y dejaba **más de 1.000 piezas** ya guardadas invisibles para siempre.

**Las guardas que nacieron de errores:**

- Un dominio compartido (el de un banco matriz, por ejemplo) nunca entra como dominio propio: sumar uno le atribuyó **348 contactos** ajenos a una sola cuenta.
- El filtro por dominio exige que el correo *termine* en ese dominio. Que lo contenga no basta.
- Contener un nombre no es ser una palabra: "ares" está dentro de "titulares".
- **Regenerar el archivo de anclas nunca borra.** Una regeneración completa bajó de 410 entradas a 336 porque ese día varias empresas no respondieron. Ahora conserva lo que no resolvió y la lista de contactos solo crece.
- Un **juez de dos lecturas** clasificó los 1.879 tickets anclados solo por nombre: **229 eran de otra cuenta**. El juez guarda lo que vetó, porque sin esa memoria lo purgado volvía al día siguiente.

## 3. El modelo redacta, el código verifica

Cada día, un modelo de lenguaje reescribe la noticia, el diagnóstico y la línea de tiempo de las cuentas con evidencia nueva.

- **Recibe hechos vivos.** Consumo, MRR, facturas y alertas llegan calculados. El modelo los interpreta, no los calcula.
- **Verificador de cifras.** Cada número y cada fecha del texto propuesto tiene que existir en la evidencia o en los datos vivos. Si no, el cambio no se escribe y el expediente queda en la lista de frenados, con el motivo. El verificador también aprendió de sus falsos rechazos: acepta una cifra abreviada que la fuente respalda y un porcentaje calculado con dos números de la misma frase.
- **Lo que se puede calcular lo escribe el código.** El modelo repetía cinco veces el estado de la misma factura. Ahora los hitos de pago (30, 60 y 90 días de atraso y el pago tardío) salen de una regla, una vez cada uno: se borraron **961 líneas repetidas** y entraron **1.066 hitos** exactos.
- **Una marca de agua por expediente, con hora.** "Lo nuevo desde el día X" con una fecha sin hora comparaba contra la medianoche: se regeneraban 136 expedientes cuando solo 40 tenían algo nuevo.
- **Presupuesto de tiempo.** Si no alcanza, se procesa primero el expediente más desactualizado y los que quedan se nombran en el resumen.

## 4. Contratos: dos derivaciones independientes

| Paso | Qué hace |
|---|---|
| Mapa | Detecta documentos nuevos por tres vías: el inventario de Finanzas, un barrido de lo modificado en 30 días y la API de cambios de Drive, que ve lo que se comparte por enlace y no aparece al listar una carpeta. **Detecta, no declara**: dice que existe algo que la ficha no menciona |
| Lectura | Las reglas encuentran candidatos con su frase, el modelo asigna cada campo y lo cita, y un verificador en código comprueba que cada cita y cada cifra existan en el documento |
| Contraste | Un dato es "verificado" cuando coinciden la lectura del modelo y lo que unas reglas sacan del documento **sin ver la base** |

- **Formato fijo de 13 campos**, entre ellos qué pasa si nadie actúa, el preaviso y la ventana para avisar.
- **Cuatro estados**: confirmado, por revisar, sin contrato y no leído. "No leído" existe porque un hueco nuestro no es una afirmación sobre el cliente.
- **La fecha útil es la ventana**, no el vencimiento. En un contrato que se renueva solo, la ventana es el aniversario menos el preaviso. En 13 de 19 contratos de ese tipo la fecha de fin ni siquiera existe.
- **Los PDF escaneados se leen renderizados** como imagen.
- **Prueba de firma.** El nombre del producto de firma aparece en la cláusula que describe *cómo* se firmará, y la cédula del representante propio viene preimpresa en todos los contratos. La regla final tiene tres estados (firmado, indeterminado y sin firmar) y 11 casos de control. Los contratos "firmados" bajaron de 22 a 11 reales.
- **Escribir nunca borra lo verificado.** Un proceso de inventario pisaba en cada corrida los relojes y los enlaces que una lectura ya había confirmado. Ahora puede agregar, pero no pisar.

Resultado: **203 contratos** releídos en 6 minutos por **USD 12,55**, con **58 casos de control** en el verificador. Los contratos de cuentas clave confirmados con cita pasaron de **123 a 160 de 226**.

## 5. Lo que dijo el cliente

- La cita tiene que estar **en la voz del cliente**: no en la parte citada del correo (en la mitad de los correos es el 88% del texto o más), no en el resumen automático de la reunión. Sí en el turno de la transcripción de alguien que no es del equipo.
- Cuando el CRM no guardó el correo del cliente pero sí nuestra respuesta, se lee **el mensaje citado debajo de la respuesta**: 731 mensajes recuperados así dieron 167 señales.
- **Segunda lectura con el mismo catálogo:** refutó el **31%** de las señales propuestas. Precisión medida a mano en una muestra no revisada antes: **~89%**.
- Las señales se agrupan en **asuntos** sin fundirse, se resuelven solo con una pieza posterior citada y caducan a los 90 días sin mención.
- Costo: **USD 7,55** para leer los últimos 90 días de toda la cartera y **~USD 0,08** en un día normal.

## 6. Las fechas también mienten

Cuando alguien carga correos viejos al CRM de una sola vez, el CRM les pone la fecha de la carga y un correo de 2024 aparece como de la semana pasada.

- Un detector encuentra las cargas en bloque y avisa.
- La fecha real se recupera del **encabezado del mismo correo citado** en otro mensaje del hilo: 677 de 677 aciertos en el control.
- **906 correos** corregidos. Los que no tienen fecha recuperable quedan marcados como aproximados o salen del expediente.

## 7. Velocidad

| Paso | Antes | Después |
|---|---|---|
| Correos del CRM | 488 s | ~2 s por día |
| Reuniones | 1.178 s | 2-3 páginas por día |
| Tickets por nombre | 310 s | 42 s |
| Cálculo por cuenta | 2.261 llamadas HTTP | 71 llamadas |
| **Proceso diario completo** | **casi una hora** | **~20 minutos** |

## Cómo lo probé

- **En sombra.** Cada cambio corre completo sin escribir y se compara contra la versión anterior en tres salidas: pérdidas (una sola es regresión), extras (se justifican una por una) y choques de atribución.
- **El paralelo encontró lo que el razonamiento no.** Al pasar los correos a un barrido, la comparación mostró tres defectos: se perdían las piezas de hilos internos donde decide el contenido; un atajo por la primera palabra del nombre metió 1.786 piezas ajenas; y buscar contención en lugar de palabra completa dejaba entrar falsos positivos. Quedaron 59 extras justificados y 0 pérdidas.
- **Diferencial.** Cuando un cambio no debe mover el resultado, se compara todo: 226 de 226 expedientes con el mismo juicio.
- **Casos de control con errores inyectados** en cada verificador, porque un chequeo que nunca corre se ve igual que uno que no encontró nada.

---

[← Volver al caso de estudio](README.md) · [CSM Center: la parte técnica y el método con agentes](https://github.com/juanpablomesa15-svg/csm-center-caso-de-estudio/blob/main/TECNICO.md)

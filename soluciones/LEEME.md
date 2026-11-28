# Soluciones: un prompt por análisis

Cada resultado que sale en la clase es lo que devuelve uno de estos prompts. Ninguno lleva datos pegados: le dicen al
asistente que lea del repositorio el contexto (`02_contexto_negocio/`), la descripción de las fuentes
(`01_descripcion_fuentes/`), el XML del análisis de su carpeta y los datos de `00_datos_raw_y_enunciado/`. La
estructura es fija, así que cualquiera puede repetirlo y tiene que salirle lo mismo. Debajo de cada prompt está lo que
tiene que salir.

| Prompt | Qué hace | Láminas |
|---|---|---|
| [`02_calculo_margen.md`](02_calculo_margen.md) | Cálculo del margen (el KPI) desde los ficheros en bruto | Cómo se calcula el margen |
| [`03_dataset_trabajo.md`](03_dataset_trabajo.md) | El dataset de trabajo, desde los ficheros en bruto | El dataset de trabajo: dar expresividad, Una fila, de dónde sale cada dato |
| [`04_segmentacion.md`](04_segmentacion.md) | El análisis de segmentación, de una vez (04a, 04b y 04c juntos) | El dueño no separa; la mascota, sí, Qué mascota deja más, Se repite en septiembre, Quién se está yendo |
| [`04a_exploracion_dueno.md`](04a_exploracion_dueno.md) | Paso 1 · ¿Separa el margen el dueño? | El margen, en conjunto, Primera pregunta: ¿separa el dueño?, La renta del dueño y el margen, Ninguna variable del dueño separa |
| [`04b_exploracion_mascota.md`](04b_exploracion_mascota.md) | Paso 2 · ¿Separa el margen la mascota? (y septiembre, y el canal) | Segunda pregunta: ¿separa la mascota?, El tipo de mascota y el margen, Qué mascota deja más, El dueño no separa; la mascota, sí, Se repite en septiembre, Sin buscarlo: el canal también separa |
| [`04c_fuga.md`](04c_fuga.md) | Paso 3 · Cómo está el cliente (1): quién se está yendo | Ya sabemos quién es; ahora, cómo está, Quién se está yendo |
| [`05_racion_mascota.md`](05_racion_mascota.md) | La ración: lo que come cada mascota (la idea feliz) | Lo que come una mascota, La idea feliz: lo que come cada mascota |
| [`06_cuota_mascota.md`](06_cuota_mascota.md) | Paso 3 · Cómo está el cliente (2): la cuota, frente a lo que come su mascota | Cuánto podría comprarnos, Por debajo, en lo esperado y por encima, Dos varas, dos grupos |
| [`06b_situacion_y_crm.md`](06b_situacion_y_crm.md) | Pasos 4 y 5 · La situación y las tres acciones de CRM | La situación, en una tabla, ¿Qué acciones haríais?, Tres acciones para el trimestre, Acción 1: recuperar al de nicho, Acción 2: proteger a los que más dejan, Acción 3: ganar cuota sin descuento, Campaña de CRM: la decisión |
| [`07_personalizacion_web.md`](07_personalizacion_web.md) | Personalización en vivo: el argumento, la regla y el diseño del test | Caso: personalización en vivo, El argumento: captar clientes de nicho, Lo que hace en la web, Cómo reconocerlo antes de que compre, La regla en vivo, Cómo sabremos si funciona, El prompt del diseño |
| [`08_inversion_mmm.md`](08_inversion_mmm.md) | La inversión en medios con el MMM | El modelo, probado con semanas nuevas, Dónde rinde el siguiente euro, Simulador: mueve el presupuesto, La decisión |

**Orden.** El 02 y el 03 rehacen desde cero lo que ya viene preparado en `tablas/` (no hace falta para el resto).
Después, la guía paso a paso del caso, en este orden: 04a (¿separa el dueño?), 04b (¿separa la mascota?, septiembre y
el canal), 04c (quién se está yendo), 05 (la ración, la idea feliz), 06 (la cuota y los dos grupos) y 06b (la situación
y las tres acciones de CRM). El 04 hace 04a, 04b y 04c de una vez, con `analisis_segmentacion.xml`. El 07 es la
personalización de la web en vivo (el argumento, la regla y el diseño del test, sin datos de test) y el 08, la
inversión en medios.

**Los tres casos juntos.** `TRES_CASOS.md` reúne los prompts del CRM (06b), la web en vivo (07) y el MMM (08), cada
uno completo y con lo que tiene que salir.

**Una salvedad.** El 05 lo recopila un LLM con conocimiento de fuera y puede variar un poco en cada ejecución. Por eso
la ración que usan el 06 y el 06b está fija en `04_crm_por_mascota/racion_revisada.xml`.

Los datos son simulados para la clase.

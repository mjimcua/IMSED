# Soluciones: un prompt por análisis

Cada resultado que sale en la clase es lo que devuelve uno de estos prompts. Ninguno lleva datos pegados: le dicen al
asistente que lea del repositorio el contexto (`02_contexto_negocio/`), la descripción de las fuentes
(`01_descripcion_fuentes/`), el XML del análisis de su carpeta y los datos de `00_datos_raw_y_enunciado/`. La
estructura es fija, así que cualquiera puede repetirlo y tiene que salirle lo mismo. Debajo de cada prompt está lo que
tiene que salir.

| Prompt | Qué hace | Láminas |
|---|---|---|
| [`01_exploracion.md`](01_exploracion.md) | Exploración de los datos, antes del análisis | Cuatro preguntas a los datos, Dónde está el margen en juego |
| [`02_calculo_margen.md`](02_calculo_margen.md) | Cálculo del margen (el KPI) desde los ficheros en bruto | Cómo se calcula el margen |
| [`03_dataset_trabajo.md`](03_dataset_trabajo.md) | El dataset de trabajo, desde los ficheros en bruto | El dataset de trabajo: dar expresividad, Una fila, de dónde sale cada dato |
| [`04_segmentacion.md`](04_segmentacion.md) | El análisis de segmentación | Ejecutamos el análisis, El margen, en conjunto, El dueño no separa; la mascota, sí, Qué mascota deja más, Se repite en septiembre, Quién se está yendo, La propuesta para noviembre |
| [`05_racion_mascota.md`](05_racion_mascota.md) | La ración: lo que come cada mascota (la idea feliz) | Lo que come una mascota, La idea feliz: lo que come cada mascota |
| [`06_cuota_mascota.md`](06_cuota_mascota.md) | La cuota: lo que nos compra frente a lo que come su mascota | Por debajo, en lo esperado y por encima, Campaña de CRM: la decisión |
| [`07_test_primera_compra.md`](07_test_primera_compra.md) | Personalización en vivo: la idea, la regla y su test | Lo que hace en la web, Señales de un visitante nuevo, Cómo se monta el test, Qué salió, Lo que se decidió |
| [`08_inversion_mmm.md`](08_inversion_mmm.md) | La inversión en medios con el MMM | El modelo, probado con semanas nuevas, Dónde rinde el siguiente euro, Simulador: mueve el presupuesto, La decisión |

**Orden.** El 01 explora; el 02 y el 03 rehacen desde cero lo que ya viene preparado en `tablas/` (no hace falta para
el resto); el 04 es el análisis principal; el 05 y el 06 son la campaña de CRM; el 07, la personalización de la web en vivo (la idea, la regla y su test);
el 08, la inversión en medios.

**Los tres casos juntos.** `TRES_CASOS.md` reúne los prompts del CRM (06), la web en vivo (07) y el MMM (08), cada
uno completo y con lo que tiene que salir.

**Una salvedad.** El 05 lo recopila un LLM con conocimiento de fuera y puede variar un poco en cada ejecución. Por eso
la ración que usa el 06 está fija en `04_crm_por_mascota/racion_revisada.xml`.

Los datos son simulados para la clase.

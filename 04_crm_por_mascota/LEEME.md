# 04 · CRM: lo que come la mascota

**Pregunta.** ¿Qué clientes nos compran menos de lo que come su mascota, y qué hacemos con cada grupo en noviembre?

**Orden.** Primero `prompt_racion_mascota.xml`, sin datos: el asistente recopila cuánto come una mascota según su peso
y su edad. Revisa la tabla (de dónde sale cada factor) antes de seguir. `racion_revisada.xml` es esa ración ya
revisada, con la fórmula y los factores exactos. Después, `analisis_cuota_mascota.xml` con 01, 02, `racion_revisada.xml`,
la tabla de clientes de marzo y `brutos/mascotas.csv`.

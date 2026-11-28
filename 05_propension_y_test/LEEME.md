# 05 · Propensión en vivo y test

**Pregunta.** ¿La oferta del 10 % en la primera compra a visitantes con las dos señales compensa?

**De dónde sale la idea.** `propension_senales.xml` busca qué hace en la web un visitante sin cuenta cerca de su
primera compra y lo convierte en una regla en vivo, con su test.

**Qué hay.** `regla_primera_compra.json` es la regla que evalúa la web en vivo (quién, qué señales, qué ve y quién va
a control). `analisis_test_primera_compra.xml` analiza el test con `00_datos_raw_y_enunciado/tablas/test_primera_compra_simulado.csv`.
Las sesiones de las que salen las dos señales están en `00_datos_raw_y_enunciado/tablas/sesiones_visitantes_simulado.csv`.
Los datos del test son simulados para la clase.

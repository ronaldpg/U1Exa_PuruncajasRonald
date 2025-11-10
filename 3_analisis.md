# 3_analisis.md

Para manejar las categorías se uso Mysql y MongoDB para los platos. MySQL nos permitio estructurar la información. En cambio, MongoDB brindó la flexibilidad necesaria para registrar platos con atributos variables según su tipo, como “tamano_ml” o “es_alcoholica” en las bebidas y “alergenos” en los platos, sin necesidad de modificar la estructura de la base de datos.

Usar MongoDB para los platos es una buena desicion ya que este modelo se adapta a datos heterogéneos y en constante cambio. A diferencia de SQL, donde se requerirían múltiples columnas nulas o tablas adicionales, MongoDB permite almacenar cada plato con su propio conjunto de campos, manteniendo validados los datos esenciales y ofreciendo mayor flexibilidad y escalabilidad en la gestión del menú.


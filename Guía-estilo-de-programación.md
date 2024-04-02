# Introducción
El beneficio de esta propuesta principalmente es ofrecerles a los fanáticos del cine y coleccionistas, no simplemente películas, sino una experiencia única, al ofrecer la nostalgia y emoción de disfrutar de una película en formato físico, combinándolo con una experiencia de usuario moderna y simplicidad del proceso, por medio de la plataforma web. La propuesta permitirá que nuestros entusiastas puedan encontrar un mundo dirigido a sus gustos, en donde podrán estar enterados de las noticias relevantes del cine, obteniendo información y tejiendo una comunidad con otros entusiastas. 

# Guía de Estilo de Código

Esta guía detalla las convenciones de nomenclatura, estructura de código, principios de diseño, manejo de errores, seguridad, y prácticas de rendimiento y optimización a seguir.

## Estándares de Nomenclatura

* **Variables**: Utiliza camelCase, por ejemplo, `newMovie`.
* **Funciones y Métodos**: camelCase con verbos, como `show` o `purchase`.
* **Clases**: PascalCase, tal como `CartController`.
* **Constantes**: En mayúsculas con guiones bajos, ej.: `ADMIN_HOME`.
* **Migraciones**: snake_case con fecha y acción, ejemplo: `2024_03_31_010313_create_items_table`.

## Estructura y Formato del Código (usando Laravel Pint)

* **Indentación**: 4 espacios, evitando tabulaciones.
* **Líneas**: No más de 120 caracteres.
* **Espacios**: Después de comas y operadores.
* **Comentarios**: Solo para aspectos complejos o no obvios.

## Principios de Diseño y Patrones

* Seguir los principios SOLID y DRY.
* Mantener un MVC estricto; lógica de negocio en Servicios.

## Manejo de Errores y Excepciones

* Lanzar excepciones específicas como `NotFoundException`, `ValidationException`.

## Seguridad

* Validación de entradas en el servidor.
* Prevenir la exposición de información sensible en errores.

## Uso de Laravel Pint

* Correr `./vendor/bin/pint` antes de cada commit.

## Recursos Adicionales

* Consultar la documentación oficial de Laravel.

## Rendimiento y Optimización

* Implementar Eager Loading en consultas a bases de datos.

## Uso de Laravel Pint en PopMovies

Para mantener un estilo de código coherente en PopMovies, utilizamos **Laravel Pint**. Esta herramienta, basada en PHP-CS-Fixer, asegura que nuestro código siga estándares de estilo limpios y uniformes.

### ¿Qué es Laravel Pint?

Laravel Pint es una herramienta que facilita el cumplimiento de las mejores prácticas de estilo de código en proyectos Laravel. Ayuda a mantener el código legible y uniforme.

### Cómo Usar Laravel Pint

Antes de realizar un merge a la rama principal (`main`), es importante que el código pase por Laravel Pint. Para hacerlo, sigue estos pasos:

1. Abre tu terminal.
2. Navega al directorio de tu proyecto PopMovies.
3. Ejecuta el siguiente comando:

```bash
./vendor/bin/pint
```

Este comando analizará y corregirá el estilo de tu código según las reglas predefinidas.

### Más Información

Para más detalles sobre cómo configurar y utilizar Laravel Pint, consulta la [documentación oficial](https://laravel-docs.com/es/docs/10.x/pint).

Mantener un estilo de código consistente mejora la calidad y mantenibilidad del proyecto. Asegúrate de seguir estos pasos antes de cada merge a `main`.

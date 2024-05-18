## Reglas de repositorio de GitHub para PopMovies

### Rama Principal
- No modifiques directamente la rama principal (`main`).

### Rama de Trabajo
- Antes de empezar a trabajar, ejecuta `git pull`.
- Nombra las ramas según las siguientes directrices:
  - **feature/{nombre-del-feature}**: Para agregar nuevas funcionalidades.
  - **bugfix/{descripcion-corta}**: Para corregir errores.
  - **refactor/{descripcion-corta}**: Para mejorar o reestructurar el código.
  - **task/{descripcion-corta}**: Para tareas específicas.

### Nombres de Ramas
- Usa `kebab-case` para la descripción (ejemplo: `feature/crear-carrito`).

### Commits
- Sigue estas guías:
  - **fix {descripcion}**: Para corregir errores.
  - **add {descripcion}**: Para nuevas funcionalidades.
  - **refactor {descripcion}**: Para mejorar o reestructurar código existente.
- Usa siempre minúsculas.

### Issues
- Cada issue tendrá una rama vinculada.
- Los issues deben tener la primera letra en mayúscula (ejemplo: Estructura del proyecto).
- Todos los issues se cerrarán creando una pull request y vinculando el issue. No cierres los issues manualmente.
- Todas las pull requests serán revisadas por el arquitecto.
- Todos los issues se asignarán en el proyecto vinculado a este repositorio.

## Reglas Generales

### Nombres Descriptivos
- Usa nombres descriptivos y significativos para todas las variables en `camelCase` (ejemplo: `movieTitle`).

### Métodos
- Todos los métodos deben tener un tipo de retorno y cada parámetro debe tener su tipo (ejemplo: `public function getMovieDetails(int $id): Movie {}`).

### CSS
- Habrá dos archivos CSS: uno para vistas de usuarios (`app.css`) y otro para vistas de administrador (`admin.css`).
- Utiliza el framework Bootstrap para el estilizado.

## Reglas para Controladores

### Echo
- Nunca uses `echo`.

### Nombres de Controladores
- Los nombres de los controladores estarán en `PascalCase` (ejemplo: `MovieController.php`).

### Envío de Datos a la Vista
- Usa `$viewData` que es un array.

## Reglas para Modelos

### Nombres de Modelos
- Los nombres de los modelos estarán en `PascalCase` (ejemplo: `Movie.php`).

### Comentarios de Atributos
- Incluye un comentario describiendo los atributos, su tipo y descripción:
  ```php
  /**
   * MOVIE ATTRIBUTES
   * $this->attributes['id'] - int - contiene la clave primaria de la película
   * $this->attributes['title'] - string - contiene el título de la película
   * $this->attributes['director'] - string - contiene el director de la película
   * $this->attributes['genre'] - string - contiene el género de la película
   * $this->attributes['price'] - int - contiene el precio de la película
   * $this->attributes['stock'] - int - contiene el stock de la película
   * $this->attributes['rating'] - float - contiene la calificación de la película
   * $this->attributes['created_at'] - string - contiene la fecha de creación
   * $this->attributes['updated_at'] - string - contiene la fecha de actualización
   */

### Atributos
- Usa `snake_case` para los atributos (ejemplo: `release_date`).
- No uses setter para el atributo `id`.
- Crea getters para los atributos `created_at` y `updated_at`.

## Reglas para Vistas


### Extensión de Layouts
- Todas las vistas de usuario deben extender de `layouts.app`.
- Todas las vistas de administrador deben extender de `layouts.admin`.

### Formato de Vistas
- Todas las vistas deben estar hechas con Blade.
- No uses etiquetas de estilo (`<style>`).
- Todo el texto debe estar en archivos de idiomas (`Lang`).

## Reglas para Rutas

### Asociación con Controladores
- Todas las rutas deben estar asociadas con un controlador.
- Sigue esta convención:
  ```php
  Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');

## Reglas para Interfaces

### Nombres de Interfaces
- Los nombres de las interfaces estarán en `PascalCase` (ejemplo: `MovieRepository`).

## Reglas de Lang

### Claves de Idioma
- Todas las claves estarán en inglés.
- Ejemplo de archivo de idioma:
  ```php
  return [
      'movies' => [
          'title' => 'Título',
          'director' => 'Director',
          'genre' => 'Género',
          'price' => 'Precio',
          'stock' => 'Stock',
          'rating' => 'Calificación',
      ],
      'common' => [
          'save' => 'Guardar',
          'delete' => 'Eliminar',
      ],
  ];

- Las claves estarán en snake_case (ejemplo: release_date).

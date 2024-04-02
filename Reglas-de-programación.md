# Reglas para Controladores

* **Estructura**: Heredar de Controller y seguir la responsabilidad única.
* **Nombres**: Descriptivos y en singular (ej. `CartController`).
* **Acciones**: Limitarse a las acciones RESTful estándar.
* **Validación**: Usar Form Request o validar al inicio.
* **Lógica**: Delegar lógica pesada a servicios.

# Reglas para Modelos

* **Propiedades**: Definir relaciones.
* **Estructura**: Aprovechar Eloquent y sus relaciones.
* **Nombres**: En singular y PascalCase (ej. `Movie`).

# Reglas para Vistas

* **Extensión de Layouts**: Utilizar dos layout base (admin y usuario).
* **Uso de Blade**: Preferir Blade sobre PHP puro.
* **Secciones y Componentes**: Dividir vistas complejas.
* **Datos**: Enviar solo lo necesario a la vista.

# Reglas para Rutas

* **Definición**: Agrupar rutas y usar `Route::resource`.
* **Nombres**: Nombrar todas las rutas y usar esos nombres.

# Reglas Adicionales

* **PHP en Vistas**: Evitar etiquetas PHP; usar Blade.
* **Echo en Controlador**: No usar echo o print; optar por respuestas de Laravel.
* **Rutas y Controladores**: Asociar rutas con controladores.

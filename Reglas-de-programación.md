# Directrices de las reglas de programación de nuestro Proyecto Moda Peluda


## Nomenclatura y Estructura General
- **App Principal en CamelCase**: El nombre de la aplicación principal debe seguir el formato `Palabra1_Palabra2`, para distinguirla de otras apps y mantener la coherencia en la nomenclatura del proyecto.
  - Ejemplo: `MyApp_Main`.

- **Apps Secundarias en snake_case**: Todas las demás apps deben nombrarse con una sola palabra todo en minuscula.
  - Ejemplo: `my_app`.

- **Variables y Clases en snake_case**: Todas las variables y nombres de clases deben seguir el convenio `snake_case`.
  - **Variables**: 
    ```python
    user_name = "john_doe"  # Correcto
    ```
  - **Clases**: La convención estándar de Python para nombres de clases es con `snake_case`:
    ```python
   
    class user_profile(models.Model):  
        name = models.CharField(max_length=100)
    ```

## Modelos
- **Minimizar las Consultas a BD**: Es esencial diseñar modelos y realizar consultas de manera que se minimice el acceso a la base de datos, mejorando el rendimiento de la aplicación.
  - Ejemplo: 
    ```python
    # Uso de select_related para minimizar consultas
    books = Book.objects.select_related('author').all()
    ```

## Vistas
- **Uso del Token CSRF**: Asegurar que todas las vistas que manejen datos de formularios implementen el token CSRF de Django para proteger contra ataques CSRF.
  - Ejemplo:
    ```html
    <form method="post">
        {% csrf_token %}
        <!-- Campos del formulario -->
    </form>
    ```
- **Extensión de `base.html`**: Todas las vistas deben extender de un archivo base para mantener la coherencia y facilitar el mantenimiento del sitio.
  - Ejemplo:
    ```html
    {% extends "base.html" %}
    {% block content %}
    <!-- Contenido específico de la página -->
    {% endblock %}
    ```

## Rutas (URLs)
- **Centralización de URLs**: Definir todas las URLs en el archivo `urls.py` de la app principal, para tener un control centralizado de las rutas disponibles.
  - Ejemplo: 
    ```python
    from django.urls import path
    from . import views

    urlpatterns = [
        path('inicio/', views.home, name='home'),
    ]
    ```

## Plantillas (Templates)
- **Uso de HTML**: Asegurarse de que todas las plantillas sean archivos HTML, lo cual facilita su integración con tecnologías front-end y el mantenimiento.
  - Ejemplo: Archivo `dashboard.html`.

## CSS
- **Inclusión Directa en HTML**: Aunque es una práctica inusual y generalmente se recomienda separar el CSS en archivos externos, en este caso que no estamos separados por roles back y front mantengamos el css adentro del html.
  - Ejemplo:
    ```html
    <style>
    body {
        background-color: lightblue;
    }
    </style>
    ```

## Reglas de Timing para Desarrollo
- **Horarios Específicos de Programación**: Para evitar conflictos y optimizar el tiempo de desarrollo dado que se pierde tiempo con los merge , cada programador tiene asignado un horario específico.
  - Luismiguel: Tarde.
  - Vanessa: Mañana.
  - Santiago: Noche (además, me encargo de hacer los reviews y mandarselos).

## Comunicación del Equipo
- **Correcciones vía WhatsApp**: Para discusiones rápidas y clarificaciones urgentes.
- **Tareas y Seguimiento vía GitHub Projects**: Para la asignación de tareas, seguimiento del progreso, y documentación del proyecto.

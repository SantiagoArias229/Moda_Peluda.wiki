# Introducción

Esta guía de estilo de programación tiene como objetivo definir el estilo de programación del proyecto Moda Peluda. Es un conjunto de pautas para escribir código Python limpio, legible y mantenible, ajustándose al framework del proyecto, el cual es Django.

## Objetivos para lograr

- Escribir código que sea fácil de leer y entender.
- Escribir código que sea fácil de mantener y actualizar.
- Escribir código que sea consistente y siga las mejores prácticas.

## Estilo de programación

### Con respecto al texto

- **Indentación:** Usar tabulaciones tal cual siguiendo la logica de python y en el caso de html de la misma manera para mantener el orden.
- **Espaciado:** Usar un espacio después de las comas, paréntesis, corchetes y llaves.
- **Líneas en blanco:** Usar líneas en blanco para separar bloques de código lógicamente relacionados.
- **Longitud de línea:** Limita la longitud de las líneas a 80 caracteres.
- **Nombres de archivo:** Usar nombres de archivo descriptivos en minúsculas con guiones bajos para separar palabras (snake_case).

### Con respecto a las importaciones

- **Importaciones ordenadas:** Ordenar las importaciones alfabéticamente.
- **Importaciones específicas:** Usa importaciones específicas en lugar de importaciones comodín (*).
- **Importaciones de Django:** Usa las importaciones de Django desde `django.contrib` en lugar de django.

### Con respecto a los comentarios

- **Documentación:** Usar docstrings para documentar tus funciones, clases y métodos.
- **Comentarios explicativos:** Usar comentarios para explicar código complejo o no intuitivo.
- **Evitar los comentarios excesivos:** No usar comentarios para explicar código simple o redundante.

### Con respecto a las convenciones de nombrado (USAR snake_case)

- **Nombres de variables:** Usar nombres de variables descriptivos en minúsculas con guiones bajos para separar palabras.
- **Nombres de funciones:** Usa nombres de funciones descriptivos en minúsculas con guiones bajos para separar palabras.
- **Nombres de clases:** Usa nombres de clases descriptivos .
- **Nombres de argumentos:** Usa nombres de argumentos descriptivos en minúsculas con guiones bajos para separar palabras.

### Con respecto a otros aspectos del código en Python

- **Estilo PEP 8:** Seguir el estilo PEP 8 para la escritura de código Python. [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- **Excepciones:** Usar excepciones para manejar errores de forma controlada.

### Con respecto a otros aspectos del código en Django

- **Modelos:** Usa modelos de Django para representar la estructura de datos de tu aplicación.
- **Vistas:** Usa vistas de Django para manejar las solicitudes HTTP.
- **Plantillas:** Usa plantillas de Django para generar la salida HTML de tu aplicación.
- **Formularios:** Usa formularios de Django para manejar la entrada del usuario.

Guía de estilo de Django: [https://docs.djangoproject.com/en/4.1/internals/contributing/writing-code/](https://docs.djangoproject.com/en/4.1/internals/contributing/writing-code/)

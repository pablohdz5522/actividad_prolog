# Selector de Cursos con Prolog

## Introducción

Este proyecto es una aplicación web simple que utiliza **Tau-Prolog** (un intérprete de Prolog en JavaScript) para gestionar la selección de cursos universitarios. Permite consultar si un alumno puede inscribirse en una materia específica, respetando:

- **Seritación**: Requisitos de prerrequisitos (aprobación de cursos previos).
- **Aprobaciones previas**: Solo se permite inscribir materias no aprobadas previamente.
- **Base de conocimiento**: Definida en Prolog con hechos sobre cursos, prerrequisitos y aprobaciones de alumnos ficticios.

La interfaz es una página HTML con selects para seleccionar alumno y materia, y un botón para consultar la base de conocimiento.

## Prerrequisitos

- Un navegador web moderno (Chrome, Firefox, Edge, Safari).
- No se requiere instalación de software adicional, ya que todo se ejecuta en el navegador.
- Conexión a internet para cargar Bootstrap (opcional, pero recomendado para estilos).

## Descarga

1. Clona o descarga el repositorio de GitHub (si está disponible) o copia el código fuente directamente:
   - Crea un archivo llamado `index.html` y pega el código HTML proporcionado.
   - Descarga el archivo `tau-prolog.js` desde el [sitio oficial de Tau-Prolog](https://tau-prolog.org/) (versión recomendada: 0.3.2 o superior).
     - Enlace directo: [tau-prolog-0.3.2.js](https://tau-prolog.org/tau-prolog-0.3.2.js).
     - Coloca `tau-prolog.js` en la misma carpeta que `index.html`.

## Instalación

No hay instalación compleja, ya que es una aplicación estática:

1. Asegúrate de tener `index.html` y `tau-prolog.js` en la misma carpeta.
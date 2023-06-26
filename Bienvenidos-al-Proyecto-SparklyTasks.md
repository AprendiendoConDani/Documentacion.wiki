# Bienvenidos al Proyecto SparklyTasks 

SparklyTasks es un gestor de tareas del hogar diseñado para ayudar a las familias a mantener sus hogares limpios y organizados. La aplicación permite a los usuarios crear, asignar y gestionar tareas de limpieza.

## Stack Tecnológico

- **Base de Datos**: PostgreSQL
- **Backend**: Java y Spring Boot
- **Frontend**: Angular

## Arquitectura del Proyecto

El proyecto SparklyTasks utiliza una arquitectura monolítica. En esta arquitectura, la lógica de la aplicación, la interfaz de usuario y la base de datos están todos en una única aplicación. Este diseño facilita el desarrollo, las pruebas y la implementación de la aplicación.

## Modelo de Datos

### Tabla de Usuarios

Campo | Descripción
--- | ---
userID | Identificador único para el usuario (clave primaria).
username | Nombre de usuario.
email | Correo electrónico del usuario.
passwordHash | Hash de la contraseña del usuario.
createdDate | Fecha en que se creó la cuenta del usuario.

### Tabla de Tareas de Limpieza

Campo | Descripción
--- | ---
taskID | Identificador único para la tarea (clave primaria).
userID | Identificador del usuario que creó la tarea (clave foránea).
roomID | Identificador único para la habitación (clave foránea).
title | Título de la tarea.
description | Descripción de la tarea.
assignedTo | Persona a la que se le ha asignado la tarea.
dueDate | Fecha y hora en que debe realizarse la tarea.
status | Estado de la tarea (por ejemplo, pendiente, en progreso, completada).
createdDate | Fecha en que se creó la tarea.

### Tabla de Habitaciones

Campo | Descripción
--- | ---
roomID | Identificador único para la habitación (clave primaria).
userID | Identificador del usuario que creó la habitación (clave foránea).
name | Nombre de la habitación.

![Diagrama](https://showme.redstarplugin.com/d/kdi0WFUJ)

## API

SparklyTasks expondrá una serie de APIs que permitirán a los usuarios interactuar con la aplicación desde el frontend. Las APIs permitirán a los usuarios crear cuentas, iniciar sesión, crear tareas, asignar tareas, marcar tareas como completadas, y más.


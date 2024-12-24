# ¡Bienvenido a la wiki de fisbookBE-catalogue!

## Descripción de la Aplicación
Esta aplicación permite la gestión integral de una biblioteca digital, ofreciendo a los usuarios una experiencia completa para la lectura, descarga y organización de libros electrónicos. Las principales funcionalidades incluyen:
* **Gestión de libros**: Información detallada, descarga y lectura en múltiples formatos.
* **Reseñas y calificaciones**: Los usuarios pueden escribir opiniones y dar puntuaciones a libros y a listas de lectura.
* **Listas de lectura**: Creación, seguimiento y descarga de listas temáticas personalizadas.

El sistema está basado en una arquitectura de microservicios, lo que asegura escalabilidad, modularidad y una separación clara de responsabilidades.

## Descomposición en Microservicios
A continuación, se detalla la estructura del sistema en microservicios y las funcionalidades asociadas a cada uno:

**1. Microservicio de Usuarios**
Gestión de los datos personales y la interacción del usuario con la biblioteca digital.

Funcionalidades:
* Seguir listas de lectura.
* Consultar libros según el plan de precios.
* Leer y descargar libros.
* Descargar listas de lectura completas.
* Escribir reseñas y votar otras reseñas.
* Votar listas de lectura.
* CRUD de listas de lectura y reseñas.

Información Gestionada:
* Datos personales: Nombre y apellidos, email, contraseña.
* Plan de precios:
 * Tipo de plan (Activo/No activo).
 * Tipo de usuario.
* Actividad del usuario:
 * Listas de lectura creadas.
 * Listas seguidas de otros usuarios.
 * Número de libros descargados.

**2. Microservicio de Catálogo de Libros**
Este microservicio es responsabilidad de nuestro equipo y se encarga de gestionar y proporcionar información detallada sobre los libros disponibles en la plataforma FISBook. Su función principal es almacenar, consultar y ofrecer datos sobre cada libro, asegurando que otros microservicios y el frontend puedan acceder a esta información de manera eficiente.

Funcionalidades:
* **Gestión de Libros:** Añadir, actualizar y eliminar registros de libros.
* **Consulta de Información:** Proporcionar datos detallados de cada libro, como título, autor, género, fecha de publicación y más.
* **Interacción con Otros Microservicios:** Facilita la integración con otros servicios como Listas de Lectura, Reseñas y Usuarios, proporcionando los datos necesarios para su correcto funcionamiento.

Información Gestionada:
* Datos del libro:
 * ISBN.
 * Título.
 * Autor.
 * Descripción.
 * Idioma.
 * Número de páginas.
 * Categorías.
 * 

Interacciones:
Número de descargas.
Total de reseñas y puntuación promedio.
Número de listas de lectura en las que aparece.
Formatos disponibles: PDF, EPUB, audio.
Nuestro equipo se ha asegurado de que este microservicio sea robusto y eficiente, permitiendo un acceso rápido a la información clave de cada libro, y optimizando la experiencia para los usuarios finales.


## Descripción del Microservicio
El Microservicio de Catálogo de Libros
## Principales Funciones


## ¿Por qué es importante?
Este microservicio es fundamental para la correcta operación de la plataforma FISBook, ya que ofrece la base de datos con la que interactúan otros componentes clave del sistema. Al proporcionar acceso centralizado y actualizado a los datos de los libros, asegura una experiencia de usuario fluida y coherente en toda la plataforma.

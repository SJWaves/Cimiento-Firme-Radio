# Cimiento Firme Radio
## Product Definition Document (PDD)

**Versión:** 1.0  
**Estado:** En planificación  
**Proyecto:** Cimiento Firme Radio  
**Responsable:** ICB Fusagasugá

---

# 1. Visión del proyecto

## Objetivo

Desarrollar una nueva plataforma para **Cimiento Firme Radio** que modernice la experiencia de los usuarios mediante una aplicación multiplataforma (**Android y Web/PWA**), manteniendo la simplicidad de uso de la aplicación actual e incorporando funcionalidades que aporten valor real a la congregación.

La aplicación debe convertirse en el nuevo punto de acceso oficial para escuchar la emisora e interactuar con la comunidad.

---

# 2. Problema actual

Actualmente la emisora utiliza una aplicación desarrollada por un tercero.

Esto presenta varias limitaciones:

- La aplicación tiene una interfaz antigua y poco atractiva.
- No existe control sobre el desarrollo ni sobre futuras actualizaciones.
- La comunicación con la empresa desarrolladora es limitada.
- Los usuarios de iPhone únicamente pueden escuchar la emisora desde la web, pero no pueden participar en el chat.
- No existe una forma organizada de conservar las enseñanzas transmitidas por la emisora.

Estas limitaciones impiden mejorar la experiencia de los usuarios y agregar nuevas funcionalidades.

---

# 3. Objetivos del proyecto

El proyecto busca solucionar estos problemas mediante tres mejoras principales.

## Objetivo 1

### Crear una nueva interfaz moderna

La nueva aplicación debe:

- Mantener una estética elegante.
- Ser extremadamente sencilla.
- Ser cómoda para adultos mayores.
- Respetar la identidad visual de la iglesia.

## Objetivo 2

### Crear una plataforma multiplataforma

La aplicación deberá funcionar en:

- Android
- Navegador Web
- PWA (instalable desde el navegador)

De esta manera, los usuarios de iPhone podrán participar en el chat sin necesidad de una aplicación nativa para iOS.

## Objetivo 3

### Crear una biblioteca de enseñanzas

Las transmisiones principales podrán almacenarse automáticamente para ser escuchadas posteriormente.

Esta funcionalidad permitirá conservar enseñanzas importantes sin modificar la forma en que actualmente opera la emisora.

---

# 4. Público objetivo

La aplicación está dirigida principalmente a:

- Miembros de la iglesia.
- Visitantes.
- Personas que escuchan la emisora diariamente.
- Adultos mayores.
- Usuarios con poca experiencia tecnológica.

La prioridad será siempre la facilidad de uso.

---

# 5. Principios del proyecto

Durante todo el desarrollo se deberán respetar estos principios.

## Simplicidad

La aplicación debe hacer pocas cosas, pero hacerlas muy bien.

## Rapidez

El usuario debe poder comenzar a escuchar la emisora en menos de dos toques.

## Accesibilidad

Toda la interfaz debe ser fácil de comprender incluso para personas mayores.

## Elegancia

El diseño debe transmitir orden, tranquilidad y profesionalismo.

## Escalabilidad

La arquitectura deberá permitir agregar nuevas funciones en el futuro sin rehacer el proyecto.

---

# 6. Funcionalidades principales

## Escuchar la emisora

- Reproducir la transmisión en vivo.

## Chat

- Permitir que cualquier usuario participe en el chat.
- El nombre del usuario quedará almacenado localmente en el dispositivo.
- No existirán cuentas ni contraseñas.

## Compartir

- Compartir la emisora mediante enlaces.

## Grabaciones

- Consultar enseñanzas previamente almacenadas.

## Acerca de

- Mostrar información institucional de la iglesia y de la emisora.

## Configuración

- Opciones mínimas necesarias para el funcionamiento de la aplicación.

---

# 7. Funcionalidades que **NO** tendrá

Para mantener el proyecto simple, la versión inicial **NO** incluirá:

- Inicio de sesión.
- Registro de usuarios.
- Perfiles completos.
- Publicaciones.
- Comentarios sobre grabaciones.
- Programación interactiva.
- Reproductor avanzado.
- Múltiples emisoras.
- Publicidad.
- Tienda.
- Donaciones.
- Noticias.
- Calendario.
- Notificaciones complejas.
- Redes sociales integradas.

---

# 8. Identidad visual

La aplicación deberá mantener coherencia con el resto de proyectos digitales de la iglesia.

## Colores principales

- Blanco
- Negro
- Dorado

## Características visuales

- Minimalismo.
- Mucho espacio en blanco.
- Tarjetas limpias.
- Iconografía Material Design.
- Animaciones discretas.
- Tipografía moderna.

## Inspiración

**Himnario Suplementario ICB Fusagasugá.**

Sin copiar su interfaz.

Solo compartir la misma identidad visual.

---

# 9. Arquitectura general

El sistema estará dividido en cuatro componentes.

## Frontend

- Flutter

## Backend

- FastAPI

## Base de datos

- PostgreSQL

## Servidor

- Ubuntu Server
- Docker

---

# 10. Grabaciones

Las grabaciones serán realizadas automáticamente mediante procesos programados.

No utilizarán inteligencia artificial.

Cada grabación generará:

- Archivo MP3.
- Registro en la base de datos.
- Disponibilidad inmediata dentro de la aplicación.

---

# 11. Objetivo de experiencia de usuario

Queremos que cualquier persona pueda:

- Abrir la aplicación.
- Comenzar a escuchar la emisora.
- Escribir un mensaje.
- Encontrar una grabación.

Todo ello sin necesidad de recibir instrucciones.

---

# 12. Roadmap

## Versión 1

- Reproducción en vivo.
- Chat.
- Compartir.
- Información institucional.
- Aplicación Web.
- Android.

## Versión 2

- Grabaciones automáticas.
- Panel administrativo.
- Moderación del chat.

## Versión 3

Funcionalidades futuras que surjan de las necesidades reales de la iglesia.

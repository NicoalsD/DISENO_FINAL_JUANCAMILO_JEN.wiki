# Sistema de Gestión de Reservas de Canchas Deportivas - CanchaYa

Backend REST para reservar canchas deportivas en la ciudad de Pasto. Desarrollado como proyecto final de Diseño de Software para demostrar Programación Orientada a Objetos (herencia, polimorfismo y abstracción) usando Java con Spring Boot y MongoDB.

> **Nota:** los identificadores **HU-XX** (Historias de Usuario) y **EC-XX** (Escenarios de Calidad) enlazan a su *issue* correspondiente en GitHub. Reemplazar `JuanCamilo/CanchaYa` por el `usuario/repositorio` real cuando se cree el repositorio.

---

## Descripción general del proyecto

**CanchaYa** es el backend de un sistema de reservas de canchas deportivas. Reemplaza el proceso manual (llamadas, WhatsApp, fila en el establecimiento) por una API REST que vincula clientes con canchas en franjas horarias, con validación automática de disponibilidad y reserva instantánea estilo Uber: el usuario elige un horario libre y la reserva queda confirmada al instante.

El sistema gestiona dos actores: el **Cliente**, que busca canchas y reserva; y el **Administrador de Establecimiento**, que registra su complejo deportivo, sus canchas y consulta las reservas. No tiene lógica de pagos en línea ni interfaz gráfica.

---

## Objetivo general

Desarrollar el backend de un sistema de gestión de reservas de canchas deportivas mediante una arquitectura en capas sobre Spring Boot 3.x y MongoDB, aplicando los pilares de la Programación Orientada a Objetos —herencia, polimorfismo, abstracción y encapsulamiento— en el modelado del dominio, exponiendo operaciones CRUD a través de una API REST.

---

## Objetivos específicos

* Modelar la jerarquía de dominio usando una clase abstracta `Usuario` con subclases `Cliente` y `AdminEstablecimiento`, demostrando **herencia** y **polimorfismo de subtipo**.
* Demostrar los distintos tipos de polimorfismo: de subtipo (sobreescritura), ad-hoc (sobrecarga de métodos) y paramétrico (genéricos).
* Implementar las operaciones CRUD de usuarios, establecimientos, canchas y reservas sobre MongoDB con colecciones independientes.
* Calcular la disponibilidad de una cancha generando franjas (slots) a partir de su horario y duración de alquiler, descontando las reservas activas.
* Documentar la arquitectura del sistema mediante diagramas de contexto, componentes, clases y despliegue.

---

## Características principales del sistema

**Reserva instantánea (estilo Uber):** Al elegir una franja libre, la reserva queda en estado `CONFIRMADA` de inmediato, sin aprobación previa del establecimiento.

**Cálculo automático de franjas (slots):** El sistema genera los horarios reservables de cada cancha a partir de su hora de apertura, hora de cierre y duración de alquiler, sin que el usuario tenga que calcularlos.

**Estados de cancha:** Cada cancha puede estar `DISPONIBLE`, `EN_MANTENIMIENTO`, `CERRADA` o `INACTIVA`. Solo las canchas disponibles generan franjas reservables.

**Ciclo de vida de reserva:** Cada reserva nace `CONFIRMADA` y puede pasar a `CANCELADA_USUARIO` o `CANCELADA_ADMIN`. La cancelación es libre y devuelve la franja al catálogo de disponibilidad.

**Control de acceso por roles:** Spring Security con autenticación HTTP Basic y dos roles (CLIENTE, ADMIN_ESTABLECIMIENTO). Cada actor solo accede a los endpoints que le corresponden.

---

## Contenido de la documentación

* **Introducción:** propósito, alcance, convenciones y referencias del proyecto.
* **Vista de Contexto:** actores externos y relaciones con el sistema.
* **Vista Funcional:** diagrama de componentes y flujo de datos.
* **Vista Lógica:** jerarquía de clases, herencia y tipos de polimorfismo.
* **Vista de Despliegue:** nodos de infraestructura y protocolos.
* **Características del Sistema:** módulos y 20 historias de usuario.
* **Requisitos No Funcionales:** objetivos de negocio, restricciones y escenarios de calidad.
* **Guía de Diagramas UML:** especificación de los 5 diagramas (contexto, componentes, clases, clases con capas y despliegue) con su contenido obligatorio y diagramas Mermaid renderizables.

---

## Sobre los autores

El proyecto fue desarrollado por **Juan Camilo [Apellido]** _(y demás integrantes del equipo — reemplazar este placeholder)_, estudiante(s) de Ingeniería de Software de la Universidad Cooperativa de Colombia (UCC), Campus Pasto. El desarrollo cubre la arquitectura del backend, el modelado polimórfico del dominio, la lógica de generación de disponibilidad y la gestión de estados de reserva.

---

## Exploración del proyecto

Se invita a revisar la documentación técnica en esta wiki y el código fuente en el repositorio. El proyecto es un ejercicio de ingeniería orientado a producir software con arquitectura clara y los pilares de la POO aplicados de forma identificable.

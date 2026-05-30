# Resumen del Proyecto - CanchaYa

Documento maestro generado a partir de la entrevista de definición del proyecto. Contiene todas las decisiones técnicas, el modelo de dominio acordado y las justificaciones de diseño.

---

## Datos del Proyecto

| Campo | Valor |
|---|---|
| Nombre | Sistema de Gestión de Reservas de Canchas Deportivas - CanchaYa |
| Autores | Juan Camilo [Apellido] _(+ integrantes del equipo — reemplazar placeholder)_ |
| Universidad | Universidad Cooperativa de Colombia, Campus Pasto |
| Asignatura | Diseño de Software |
| Semestre | 2026-1 |
| Stack | Java 17 + Spring Boot 3.x + Maven + MongoDB |
| Autenticación | HTTP Basic con Spring Security. Roles: CLIENTE, ADMIN_ESTABLECIMIENTO |
| UI | No (solo API REST) |
| Pagos | Excluidos (pago presencial; método elegido se guarda como dato informativo) |
| Swagger | No |

---

## Actores del Sistema

| Actor | Rol | Responsabilidades |
|---|---|---|
| Cliente | CLIENTE | Registrar cuenta, buscar canchas por deporte/zona, consultar disponibilidad, crear/cancelar reservas, ver su historial |
| Administrador de Establecimiento | ADMIN_ESTABLECIMIENTO | Registrar y editar su establecimiento y sus canchas, cambiar el estado de las canchas, consultar y cancelar reservas de su complejo |

---

## Modelo de Dominio

### Jerarquía de Clases (Herencia POO)

```
Usuario (abstracta - @Document colección "usuarios")
├── id: String
├── nombre: String
├── telefono: String
├── email: String
├── passwordHash: String
├── rol: RolUsuario
└── getResumenPerfil(): String  ← método abstracto

    ├── Cliente extends Usuario
    │   └── reservasIds: List<String>
    │       getResumenPerfil() → "nombre + telefono"
    │
    └── AdminEstablecimiento extends Usuario
        └── establecimientoId: String
            getResumenPerfil() → "nombre + nombre del establecimiento"
```

### Entidad Establecimiento

```
Establecimiento (@Document colección "establecimientos")
├── id: String
├── nombre: String
├── direccion: String
├── zona: String              ← barrio / sector de Pasto (texto, sin geo)
├── telefono: String
├── adminId: String           ← referencia al AdminEstablecimiento dueño
├── horaApertura: LocalTime
├── horaCierre: LocalTime
└── activo: boolean
```

### Entidad Cancha

```
Cancha (@Document colección "canchas")
├── id: String
├── establecimientoId: String     ← referencia a Establecimiento
├── numero: String                ← identificador interno (ej. "Cancha 3")
├── deporte: Deporte
├── estado: EstadoCancha
├── horaApertura: LocalTime
├── horaCierre: LocalTime
├── duracionSlotMinutos: int      ← tamaño de la franja de alquiler (ej. 60)
└── precioPorSlot: double         ← informativo
```

### Entidad Reserva

```
Reserva (@Document colección "reservas")
├── id: String
├── canchaId: String          ← referencia a Cancha
├── clienteId: String         ← referencia a Cliente
├── fecha: LocalDate
├── horaInicio: LocalTime
├── horaFin: LocalTime         ← derivada: inicio + duracionSlotMinutos
├── estado: EstadoReserva
├── metodoPagoElegido: MetodoPago    ← informativo (pago presencial)
├── fechaCreacion: LocalDateTime
└── fechaCancelacion: LocalDateTime  ← nullable
```

> **Las franjas (slots) no se persisten.** Se calculan en tiempo de ejecución desde
> `horaApertura / horaCierre / duracionSlotMinutos` de la cancha, descontando las reservas
> `CONFIRMADA` de esa fecha. Esto mantiene el modelo simple.

---

## Enumeraciones

| Enum | Valores |
|---|---|
| RolUsuario | CLIENTE, ADMIN_ESTABLECIMIENTO |
| Deporte | FUTBOL_11, FUTBOL_5, VOLEYBALL, BALONCESTO |
| EstadoCancha | DISPONIBLE, EN_MANTENIMIENTO, CERRADA, INACTIVA |
| EstadoReserva | CONFIRMADA, CANCELADA_USUARIO, CANCELADA_ADMIN |
| MetodoPago | EFECTIVO, NEQUI, TARJETA |

---

## Reglas de Negocio

1. **Reserva instantánea:** al reservar una franja libre, la reserva nace `CONFIRMADA` sin aprobación del establecimiento (estilo Uber).
2. **Validación de solapamiento:** no se puede crear una reserva sobre una franja que ya tenga una reserva `CONFIRMADA` en la misma cancha y fecha.
3. **Cálculo de horaFin:** `horaFin = horaInicio + duracionSlotMinutos`. No se ingresa manualmente.
4. **Cancelación libre:** cualquier reserva `CONFIRMADA` puede cancelarse en cualquier momento, sin penalización. Al cancelar, la franja vuelve a quedar disponible.
5. **Estados de cancha:** solo una cancha `DISPONIBLE` genera franjas reservables. `EN_MANTENIMIENTO`, `CERRADA` e `INACTIVA` no admiten reservas; además `INACTIVA` no aparece en las búsquedas del cliente.
6. **Pagos excluidos:** no hay cobro en línea. El método de pago se guarda solo como dato informativo; el pago es presencial en el establecimiento.

---

## Pilares de la POO Aplicados

| Pilar | Cómo se aplica |
|---|---|
| Abstracción | `Usuario` es clase abstracta: modela el actor genérico, no se instancia, expone solo `getResumenPerfil()` |
| Encapsulamiento | Atributos privados con getters/setters; las reglas de cambio de estado viven en la capa de servicio |
| Herencia | `Cliente` y `AdminEstablecimiento` heredan de `Usuario`, reutilizando atributos y comportamiento común |
| Polimorfismo | Tres tipos aplicados (ver tabla siguiente) |

### Tipos de Polimorfismo

| Tipo | Mecanismo | Ejemplo en CanchaYa |
|---|---|---|
| De subtipo (inclusión) | Sobreescritura `@Override` + enlace dinámico | `getResumenPerfil()` redefinido en cada subclase; se invoca sobre referencia `Usuario` |
| Ad-hoc (sobrecarga) | Overloading de métodos | `buscarCanchas(Deporte)` y `buscarCanchas(Deporte, String zona)` |
| Paramétrico (genéricos) | Tipos `<T>` | `MongoRepository<T, ID>` y envoltorio `ApiResponse<T>` reutilizable |

---

## Arquitectura en Capas

```
com.canchaya
├── model/       → entidades @Document (Usuario, Cliente, AdminEstablecimiento, Establecimiento, Cancha, Reserva) + enums
├── repository/  → MongoRepository + queries de disponibilidad
├── dto/         → clases request/response (separan entidad del exterior)
├── service/     → lógica de negocio, validación de solapamiento, generación de franjas
├── controller/  → endpoints REST organizados por recurso
└── config/      → Spring Security (HTTP Basic + roles)
```

---

## Endpoints REST (resumen)

| Método | Ruta | Rol | Descripción |
|---|---|---|---|
| POST | `/api/usuarios/registro` | Público | Registrar Cliente o Administrador |
| GET | `/api/usuarios/perfil` | Autenticado | Consultar perfil propio |
| PUT | `/api/usuarios/perfil` | Autenticado | Actualizar nombre/teléfono |
| POST | `/api/establecimientos` | ADMIN | Crear establecimiento |
| PUT | `/api/establecimientos/{id}` | ADMIN | Editar establecimiento |
| GET | `/api/establecimientos?zona=` | Cliente | Listar/filtrar establecimientos |
| POST | `/api/establecimientos/{id}/canchas` | ADMIN | Agregar cancha |
| PUT | `/api/canchas/{id}` | ADMIN | Editar cancha |
| PATCH | `/api/canchas/{id}/estado` | ADMIN | Cambiar estado de cancha |
| GET | `/api/canchas?deporte=&zona=` | Cliente | Buscar canchas |
| GET | `/api/canchas/{id}` | Cliente | Detalle de cancha |
| GET | `/api/canchas/{id}/disponibilidad?fecha=` | Cliente | Franjas libres de una fecha |
| POST | `/api/reservas` | Cliente | Crear reserva (CONFIRMADA) |
| GET | `/api/reservas/mias` | Cliente | Historial propio |
| GET | `/api/establecimientos/{id}/reservas` | ADMIN | Reservas del establecimiento |
| PATCH | `/api/reservas/{id}/cancelar` | Cliente/ADMIN | Cancelar reserva |

---

## Decisiones Técnicas Tomadas en la Entrevista

| Decisión | Alternativa descartada | Razón |
|---|---|---|
| `Establecimiento` → muchas `Cancha` | Cancha independiente con su propia ubicación | Refleja el caso real (un complejo con varias canchas) y agrupa horarios/ubicación |
| Franjas (slots) calculadas, no persistidas | Persistir cada slot como documento | Modelo más simple; la disponibilidad se deriva del horario y las reservas |
| Reserva instantánea CONFIRMADA | Flujo de solicitud + aprobación | Experiencia tipo Uber: reservar al instante, menos fricción |
| Cancelación libre sin penalización | Ventana mínima + registro de no-show | Simplifica el alcance; sin lógica económica ni sanciones |
| Deporte y estados como `enum` | Colección/catálogo separado | Más simple de explicar y suficiente para el alcance académico |
| HTTP Basic + roles | JWT / API abierta | Control de acceso estándar y sencillo para el nivel del proyecto |
| Sin lógica de pagos en línea | Integrar pasarela (PSE, Wompi) | El pago es presencial; integrar pasarela añade complejidad sin valor académico |
| Ubicación como texto (`zona`, `direccion`) | Geolocalización con coordenadas | Evita complejidad de búsquedas geoespaciales; suficiente para filtrar por sector |

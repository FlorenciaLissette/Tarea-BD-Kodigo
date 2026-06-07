# Actividad: Consultas CRUD y JOIN sobre base de datos turística

**Estudiante:** Florencia Lissette Flores  
**Motor de base de datos:** PostgreSQL 14+  
**Base de datos:** accommodations_tourism

---

## Descripción

Script SQL con 20 consultas funcionales sobre una base de datos de gestión de alojamientos turísticos. Incluye operaciones INSERT, SELECT, UPDATE, DELETE, JOIN, agregaciones y subconsultas.

---

## Diagrama ERD

![Diagrama ERD](diagrama_erd.png)

---

## Esquema de la base de datos

| Tabla | Descripción |
|---|---|
| `owners` | Propietarios de los alojamientos |
| `accommodations` | Alojamientos registrados |
| `accommodation_types` | Tipos de alojamiento (Hotel, Villa, Hostel, etc.) |
| `accommodation_amenities` | Relación entre alojamientos y sus amenidades |
| `amenities` | Amenidades disponibles (WiFi, Pool, Gym, etc.) |
| `locations` | Ubicaciones de los alojamientos |
| `rooms` | Habitaciones dentro de cada alojamiento |
| `guests` | Huéspedes registrados |
| `bookings` | Reservas realizadas |
| `booking_guests` | Acompañantes registrados en una reserva |
| `booking_statuses` | Estados posibles de una reserva |
| `payments` | Pagos asociados a las reservas |
| `reviews` | Reseñas dejadas por los huéspedes |
| `staff_users` | Usuarios del sistema con roles administrativos |

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `FlorenciaFlores_tareaBD.sql` | Script con las 20 consultas SQL |
| `README.md` | Documentación del proyecto |
| `diagrama_erd.png` | Diagrama entidad-relación de la base de datos |
| `capturas.pdf` | Capturas de pantalla de cada consulta ejecutada |

---

## Consultas incluidas

| N° | Categoría | Descripción |
|---|---|---|
| 01 | INSERT | Agregar un nuevo propietario |
| 02 | INSERT | Crear alojamiento vinculado |
| 03 | INSERT | Registrar huésped y reserva |
| 04 | INSERT | Registrar pago |
| 05 | SELECT | Filtrar alojamientos activos |
| 06 | SELECT | Filtrar huéspedes por nacionalidad |
| 07 | SELECT | Reservas por rango de fechas |
| 08 | UPDATE | Modificar precio de alojamiento |
| 09 | UPDATE | Actualizar estado de reserva |
| 10 | DELETE | Eliminar reseña |
| 11 | INNER JOIN | Reservas con datos del huésped |
| 12 | INNER JOIN | Vista completa del alojamiento |
| 13 | JOIN | Pagos con reserva y huésped |
| 14 | LEFT JOIN | Reservas sin reseña |
| 15 | LEFT JOIN | Alojamientos sin reservas |
| 16 | AGG | Total de ingresos por alojamiento |
| 17 | AGG | Promedio de calificaciones |
| 18 | AGG | Top 5 alojamientos con más reservas |
| 19 | HAVING | Alojamientos con más de 3 reservas |
| 20 | Subconsulta | Alojamiento activo más caro |

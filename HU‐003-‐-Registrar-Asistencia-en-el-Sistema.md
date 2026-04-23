### **HU-003: Registrar asistencia en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HU-003 |
| **Título** | Registrar asistencia en el sistema |
| **Descripción** | Como personal o voluntario del comedor comunitario, quiero registrar la asistencia de uno o varios asistentes activos indicando el tipo de servicio (desayuno o almuerzo) y la fecha, para llevar el control diario de las personas que hacen uso del servicio. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Asistencias |
| **Nivel** | S |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Criterios de Validación (Gherkin)** | **Escenario 1: Registro individual exitoso** <br>Dado que selecciono un asistente activo existente<br>Y el servicio (desayuno o almuerzo) está abierto<br>Y la fecha corresponde al día actual<br>Cuando registro la asistencia<br>Entonces el sistema guarda el registro correctamente<br>Y muestra el mensaje "Asistencia registrada exitosamente"<br><br>**Escenario 2: Registro masivo exitoso**<br>Dado que selecciono varios asistentes activos<br>Y el servicio está abierto<br>Cuando confirmo el registro masivo<br>Entonces el sistema guarda todas las asistencias válidas<br>Y muestra confirmación de registro exitoso<br><br>**Escenario 3: Asistente inactivo**<br>Dado que selecciono un asistente en estado inactivo<br>Cuando intento registrar la asistencia<br>Entonces el sistema rechaza el registro<br>Y muestra el mensaje "El asistente no se encuentra activo"<br><br>**Escenario 4: Registro duplicado**<br>Dado que ya existe un registro para el asistente en la misma fecha y tipo de servicio<br>Cuando intento registrar nuevamente<br>Entonces el sistema bloquea la acción<br>Y muestra el mensaje "La asistencia ya fue registrada para este servicio"<br><br>**Escenario 5: Servicio cerrado**<br>Dado que el servicio (desayuno o almuerzo) se encuentra cerrado<br>Cuando intento registrar la asistencia<br>Entonces el sistema no permite el registro<br>Y muestra el mensaje "El servicio se encuentra cerrado"<br><br>**Escenario 6: Fecha futura**<br>Dado que selecciono una fecha posterior a la actual<br>Cuando intento registrar la asistencia<br>Entonces el sistema rechaza el registro<br>Y muestra el mensaje "No se permite registrar asistencia en fechas futuras"<br><br>**Escenario 7: Validación de campos obligatorios**<br>Dado que no selecciono asistente o tipo de servicio<br>Cuando intento registrar la asistencia<br>Entonces el sistema muestra mensajes de error<br>Y no permite guardar hasta completar los campos obligatorios |

---

##  Variables / Modelo de Datos Asociado

###  Entidad: Asistencia

| Campo | Tipo | Descripción |
|------|------|-------------|
| id_asistencia | BIGINT (PK) - long | Identificador único de la asistencia |
| asistente_id | BIGINT (FK) - long| Referencia al asistente (proviene de HU Registrar Asistente) |
| fecha | DATE - LocalDate | Fecha en la que se registra la asistencia |
| tipo_servicio | ENUM('DESAYUNO','ALMUERZO') - enum | Tipo de servicio recibido |
| observaciones | VARCHAR(255) - String | Comentarios opcionales |
| usuario_creacion | VARCHAR(100) o BIGINT - String o long | Usuario que registra la asistencia |
| fecha_creacion | TIMESTAMP - LocalDateTime| Fecha y hora de creación del registro |
| estado | BOOLEAN o ENUM('ACTIVO','ELIMINADO') - boolean o enum | Estado lógico del registro |

---


### **Tabla INVEST:**

| Característica | ¿Cumple? | Justificación | Auditado por: |
|----------------|----------|---------------|---------------|
| **I** - Independiente | | | |
| **N** - Negociable | | | |
| **V** - Valiosa | | | |
| **E** - Estimable | | | |
| **S** - Corta | | | |
| **T** - Testeable | | | |

---


## Sprint Backlog - HU-003: Registrar asistencia en el sistema

| ID | Tarea | Descripción | Tipo | Responsable | Estimación (horas) | Estado |
|----|------|------------|------|-------------|--------------------|--------|
| SB-001    | Crear entidad Asistencia | Crear clase `Asistencia` con atributos y anotaciones JPA | Backend | | 4h | Pendiente |
| SB-002    | Crear enum TipoServicio | Crear ENUM DESAYUNO / ALMUERZO | Backend | | 1h | Pendiente |
| SB-003    | Crear tabla en BD | Crear tabla manual o por JPA | Backend | | 3h | Pendiente |
| SB-004    | Restricción UNIQUE | Implementar restricción contra duplicados | Backend | | 2h | Pendiente |
| SB-005    | Crear repositorio | JpaRepository básico | Backend | | 2h | Pendiente |
| SB-006 | Crear servicio base | Método para registrar asistencia | Backend | | 4h | Pendiente |
| SB-007 | Validar asistente activo | Consultar y validar estado del asistente | Backend | | 3h | Pendiente |
| SB-008 | Validar duplicados | Verificar si ya existe registro | Backend | | 3h | Pendiente |
| SB-009 | Validar fecha | Evitar fechas futuras | Backend | | 2h | Pendiente |
| SB-010 | Validar servicio abierto | Validar estado del servicio | Backend | | 3h | Pendiente |
| SB-011 | Crear endpoint REST | Endpoint POST `/asistencias` | Backend | | 4h | Pendiente |
| SB-012 | Registro masivo | Permitir lista de asistentes | Backend | | 4h | Pendiente |
| SB-013 | Manejo de errores | Excepciones y mensajes claros | Backend | | 3h | Pendiente |
| SB-014 | Pruebas unitarias | Validar lógica del servicio | QA | | 5h | Pendiente |
| SB-015 | Pruebas de integración | Probar endpoint completo | QA | | 4h | Pendiente |
| SB-016 | Documentación básica | Explicar endpoint y uso | Backend | | 2h | Pendiente |
| SB-017 | Crear formulario asistencia | Formulario para seleccionar asistente(s) y servicio | Frontend | | 5h | Pendiente |
| SB-018 | Consumo API | Conectar frontend con endpoint `/asistencias` | Frontend | | 4h | Pendiente |
| SB-019 | Manejo de respuestas | Mostrar mensajes de éxito o error | Frontend | | 3h | Pendiente |
| SB-020 | Validaciones frontend | Validar campos antes de enviar | Frontend | | 3h | Pendiente |
| SB-021 | Pruebas frontend | Validar flujo completo desde UI | QA | | 4h | Pendiente |
### **HU-003: Registrar asistencia en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HU-003 |
| **Título** | Registrar asistencia en el sistema |
| **Descripción** | Como personal o voluntario del comedor comunitario, quiero registrar la asistencia de uno o varios asistentes activos indicando el tipo de servicio (desayuno o almuerzo) y la fecha, para llevar el control diario de las personas que hacen uso del servicio. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Asistencias |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Criterios de Validación (Gherkin)** | **Escenario 1: Registro individual exitoso** <br>Dado que selecciono un asistente activo existente<br>Y el servicio (desayuno o almuerzo) está abierto<br>Y la fecha corresponde al día actual<br>Cuando registro la asistencia<br>Entonces el sistema guarda el registro correctamente<br>Y muestra el mensaje "Asistencia registrada exitosamente"<br><br>**Escenario 2: Registro masivo exitoso**<br>Dado que selecciono varios asistentes activos<br>Y el servicio está abierto<br>Cuando confirmo el registro masivo<br>Entonces el sistema guarda todas las asistencias válidas<br>Y muestra confirmación de registro exitoso<br><br>**Escenario 3: Asistente inactivo**<br>Dado que selecciono un asistente en estado inactivo<br>Cuando intento registrar la asistencia<br>Entonces el sistema rechaza el registro<br>Y muestra el mensaje "El asistente no se encuentra activo"<br><br>**Escenario 4: Registro duplicado**<br>Dado que ya existe un registro para el asistente en la misma fecha y tipo de servicio<br>Cuando intento registrar nuevamente<br>Entonces el sistema bloquea la acción<br>Y muestra el mensaje "La asistencia ya fue registrada para este servicio"<br><br>**Escenario 5: Servicio cerrado**<br>Dado que el servicio (desayuno o almuerzo) se encuentra cerrado<br>Cuando intento registrar la asistencia<br>Entonces el sistema no permite el registro<br>Y muestra el mensaje "El servicio se encuentra cerrado"<br><br>**Escenario 6: Fecha futura**<br>Dado que selecciono una fecha posterior a la actual<br>Cuando intento registrar la asistencia<br>Entonces el sistema rechaza el registro<br>Y muestra el mensaje "No se permite registrar asistencia en fechas futuras"<br><br>**Escenario 7: Validación de campos obligatorios**<br>Dado que no selecciono asistente o tipo de servicio<br>Cuando intento registrar la asistencia<br>Entonces el sistema muestra mensajes de error<br>Y no permite guardar hasta completar los campos obligatorios |

---

## 🧱 Variables / Modelo de Datos Asociado

### 🔹 Entidad: Asistencia

| Campo | Tipo | Descripción |
|------|------|-------------|
| id_asistencia | BIGINT (PK) | Identificador único de la asistencia |
| asistente_id | BIGINT (FK) | Referencia al asistente (proviene de HU Registrar Asistente) |
| fecha | DATE | Fecha en la que se registra la asistencia |
| tipo_servicio | ENUM('DESAYUNO','ALMUERZO') | Tipo de servicio recibido |
| observaciones | VARCHAR(255) | Comentarios opcionales |
| usuario_creacion | VARCHAR(100) o BIGINT | Usuario que registra la asistencia |
| fecha_creacion | TIMESTAMP | Fecha y hora de creación del registro |
| estado | BOOLEAN o ENUM('ACTIVO','ELIMINADO') | Estado lógico del registro |

---

### 🔹 Entidad relacionada: Asistente (referencia)

| Campo | Tipo | Uso en esta historia |
|------|------|---------------------|
| id_asistente | BIGINT | Identificación del asistente |
| estado | ENUM('ACTIVO','INACTIVO') | Validar si puede recibir asistencia |

---

### **Tabla INVEST:**
|Audita:| |
| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independiente | | |
| **N** - Negociable | | |
| **V** - Valiosa | | |
| **E** - Estimable | | |
| **S** - Corta | | |
| **T** - Testeable | | |

---

### 🔒 Restricción clave (OBLIGATORIA)

```sql
UNIQUE (asistente_id, fecha, tipo_servicio)


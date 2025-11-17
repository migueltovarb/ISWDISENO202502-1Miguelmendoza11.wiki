## Requerimientos Funcionales

### RF-01: Registro de estudiantes

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-01 |
| **Nombre** | Registro de estudiantes |
| **Épica** | A — Gestión de usuarios |
| **Descripción** | El sistema debe permitir a los estudiantes crear una cuenta proporcionando datos personales (nombre, apellidos, documento de identidad), información académica (carrera, semestre) y datos de contacto (email, teléfono), validando la unicidad del email y documento. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • El sistema valida que el email no esté registrado previamente<br>• Se requieren todos los campos obligatorios: nombre, apellidos, documento, email, carrera<br>• El sistema envía un email de verificación tras el registro<br>• La contraseña debe cumplir políticas de seguridad (mínimo 8 caracteres, mayúsculas, números)<br>• Se muestra mensaje de confirmación exitosa |

---

### RF-02: Autenticación de usuarios

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-02 |
| **Nombre** | Autenticación de usuarios |
| **Épica** | A — Gestión de usuarios |
| **Descripción** | Los estudiantes y administradores deben poder iniciar sesión en el sistema utilizando sus credenciales únicas (email/usuario y contraseña), con validación de credenciales y manejo de sesiones seguras. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • El sistema valida credenciales contra la base de datos<br>• Se bloquea temporalmente la cuenta tras 5 intentos fallidos<br>• La sesión expira tras 2 horas de inactividad<br>• Se registran todos los intentos de acceso en logs<br>• Opción de "Recordar sesión" por 30 días |

---

### RF-03: Gestión de perfil

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-03 |
| **Nombre** | Gestión de perfil |
| **Épica** | A — Gestión de usuarios |
| **Descripción** | Los estudiantes pueden consultar y actualizar su información personal (datos de contacto, foto de perfil) y académica (carrera actual, semestre), manteniendo un historial de cambios para auditoría. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • El estudiante puede ver toda su información actual<br>• Puede modificar email, teléfono y foto de perfil<br>• Los cambios de email requieren verificación<br>• No se pueden modificar datos críticos (documento, carrera) sin aprobación administrativa<br>• Se muestra fecha de última actualización |

---

### RF-04: Búsqueda de cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-04 |
| **Nombre** | Búsqueda de cursos |
| **Épica** | B — Descubrir y planear cursos |
| **Descripción** | El sistema debe permitir a los estudiantes buscar cursos utilizando criterios como nombre, código, facultad, número de créditos y modalidad, mostrando resultados que incluyan nombre, código, créditos, cupos disponibles, horario resumido y prerrequisitos. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • El sistema permite búsqueda por nombre, código, facultad, número de créditos y modalidad<br>• Los resultados muestran: nombre, código, créditos, cupos disponibles, horario resumido y prerrequisitos<br>• La búsqueda responde en ≤ 2s bajo carga normal<br>• Se muestran resultados paginados (máximo 20 por página)<br>• Se indica claramente cuando no hay resultados |

---

### RF-05: Consulta de horarios

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-05 |
| **Nombre** | Consulta de horarios |
| **Épica** | B — Descubrir y planear cursos |
| **Descripción** | El sistema debe mostrar horarios detallados de cada curso incluyendo días de la semana, horas de inicio y fin, aulas asignadas, y nombre del profesor, con visualización en formato calendario semanal. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Se muestra horario completo por días y horas<br>• Incluye información de aula y profesor asignado<br>• Vista de calendario semanal interactiva<br>• Detecta y muestra conflictos de horarios automáticamente<br>• Permite exportar horario a calendario personal |

---

### RF-06: Verificación de cupos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-06 |
| **Nombre** | Verificación de cupos |
| **Épica** | B — Descubrir y planear cursos |
| **Descripción** | Los estudiantes pueden consultar la disponibilidad de cupos en tiempo real para cada curso, mostrando cupos totales, ocupados, disponibles y lista de espera si aplica. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Muestra cupos totales, ocupados y disponibles en tiempo real<br>• Actualización automática cada 30 segundos<br>• Indica si hay lista de espera disponible<br>• Muestra posición en lista de espera si el estudiante está inscrito<br>• Alerta visual cuando quedan menos de 5 cupos |

---

### RF-07: Inscripción a cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-07 |
| **Nombre** | Inscripción a cursos |
| **Épica** | C — Inscribirse en cursos |
| **Descripción** | Los estudiantes pueden inscribirse en cursos disponibles, validando automáticamente prerrequisitos, cupos disponibles, conflictos de horarios y límite de créditos por semestre según las políticas académicas. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Valida prerrequisitos automáticamente antes de permitir inscripción<br>• Verifica disponibilidad de cupos en tiempo real<br>• Detecta conflictos de horarios con cursos ya inscritos<br>• Respeta límite máximo de créditos por semestre<br>• Muestra resumen de inscripción antes de confirmar |

---

### RF-08: Gestión de prerrequisitos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-08 |
| **Nombre** | Gestión de prerrequisitos |
| **Épica** | C — Inscribirse en cursos |
| **Descripción** | El sistema debe validar automáticamente que el estudiante cumpla todos los prerrequisitos del curso (materias aprobadas, créditos mínimos, nivel académico) antes de permitir la inscripción. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Valida materias prerrequisito aprobadas con nota mínima<br>• Verifica cumplimiento de créditos mínimos requeridos<br>• Valida nivel académico (semestre/año) requerido<br>• Muestra claramente qué prerrequisitos faltan si no cumple<br>• Permite inscripción solo si cumple todos los prerrequisitos |

---

### RF-09: Cancelación de inscripciones

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-09 |
| **Nombre** | Cancelación de inscripciones |
| **Épica** | C — Inscribirse en cursos |
| **Descripción** | Los estudiantes pueden cancelar inscripciones a cursos dentro del plazo establecido por la política académica, actualizando automáticamente los cupos disponibles y notificando a estudiantes en lista de espera. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Permite cancelación solo dentro del plazo académico establecido<br>• Actualiza cupos disponibles inmediatamente tras cancelación<br>• Notifica automáticamente al primer estudiante en lista de espera<br>• Mantiene registro de cancelaciones para reportes<br>• Muestra confirmación antes de procesar cancelación |

---

### RF-10: Confirmación por email

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-10 |
| **Nombre** | Confirmación por email |
| **Épica** | D — Notificaciones y comunicación |
| **Descripción** | El sistema debe enviar confirmación automática por correo electrónico tras cada inscripción exitosa, incluyendo detalles del curso, horarios, aula, profesor y número de confirmación. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Envío automático inmediato tras inscripción exitosa<br>• Incluye todos los detalles del curso (nombre, código, horario, aula, profesor)<br>• Contiene número único de confirmación<br>• Email con formato profesional y marca universitaria<br>• Sistema de reenvío si no se recibe inicialmente |

---

### RF-11: Notificaciones de cambios

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-11 |
| **Nombre** | Notificaciones de cambios |
| **Épica** | D — Notificaciones y comunicación |
| **Descripción** | Los estudiantes reciben alertas automáticas por email y en la plataforma sobre cambios importantes en sus cursos inscritos como modificaciones de horario, cambio de aula, cancelaciones o cambios de profesor. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Notificación inmediata por email y en plataforma<br>• Incluye detalles específicos del cambio realizado<br>• Permite al estudiante confirmar recepción de la notificación<br>• Historial de notificaciones accesible en el perfil<br>• Diferentes tipos de alerta según criticidad del cambio |

---

### RF-12: Creación de cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-12 |
| **Nombre** | Creación de cursos |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden crear nuevos cursos especificando información completa como nombre, código único, descripción, número de créditos, prerrequisitos, departamento académico y modalidad de enseñanza. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Formulario completo con todos los campos requeridos<br>• Validación de código único de curso<br>• Asignación obligatoria de departamento académico<br>• Configuración de prerrequisitos mediante interfaz intuitiva<br>• Vista previa antes de crear el curso definitivamente |

---

### RF-13: Modificación de cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-13 |
| **Nombre** | Modificación de cursos |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden editar información de cursos existentes incluyendo descripción, número de créditos, prerrequisitos, contenido programático y modalidad, manteniendo historial de cambios para auditoría. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Interfaz de edición con todos los campos modificables<br>• Validaciones para cambios que afecten estudiantes ya inscritos<br>• Historial completo de modificaciones con fecha y usuario<br>• Notificación automática a estudiantes afectados por cambios significativos<br>• Confirmación obligatoria antes de aplicar modificaciones |

---

### RF-14: Activación de cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-14 |
| **Nombre** | Activación de cursos |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden activar cursos previamente creados o desactivados, haciéndolos visibles y disponibles para inscripción en el catálogo público de estudiantes. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Cambio de estado inmediato de inactivo a activo<br>• Aparición automática en catálogo de estudiantes<br>• Validación de que el curso tenga información mínima requerida<br>• Notificación a estudiantes interesados o en lista de espera<br>• Log de activación con timestamp y usuario responsable |

---

### RF-15: Desactivación de cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-15 |
| **Nombre** | Desactivación de cursos |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden desactivar cursos temporalmente sin eliminarlos del sistema, ocultándolos del catálogo e impidiendo nuevas inscripciones mientras mantienen las inscripciones existentes. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Ocultación inmediata del catálogo público<br>• Mantenimiento de inscripciones existentes<br>• Notificación automática a estudiantes ya inscritos<br>• Posibilidad de reactivación posterior<br>• Registro de motivo de desactivación para auditoría |

---

### RF-16: Asignación de profesores

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-16 |
| **Nombre** | Asignación de profesores |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden asignar profesores a cursos específicos, cambiar asignaciones existentes y gestionar múltiples profesores por curso, validando disponibilidad de horarios y competencias académicas. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Lista de profesores disponibles filtrable por departamento<br>• Validación de conflictos de horarios del profesor<br>• Posibilidad de asignar múltiples profesores (titular y auxiliares)<br>• Notificación automática al profesor asignado<br>• Historial de asignaciones por curso y profesor |

---

### RF-17: Configuración de horarios

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-17 |
| **Nombre** | Configuración de horarios |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden definir y modificar horarios de cursos especificando días de la semana, horas de inicio y fin, frecuencia de clases y asignación de aulas, con validación de disponibilidad de espacios. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Interfaz visual tipo calendario para definir horarios<br>• Validación de disponibilidad de aulas en tiempo real<br>• Detección automática de conflictos de horarios<br>• Configuración de horarios recurrentes (semanal, quincenal)<br>• Vista previa del horario antes de confirmar cambios |

---

### RF-18: Gestión de cupos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-18 |
| **Nombre** | Gestión de cupos |
| **Épica** | E — Administración académica |
| **Descripción** | Los administradores pueden establecer y ajustar el límite máximo de estudiantes por curso, considerando capacidad del aula, tipo de curso y recursos disponibles, con posibilidad de lista de espera. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Configuración flexible de límite de cupos por curso<br>• Validación contra capacidad física del aula asignada<br>• Opción de habilitar/deshabilitar lista de espera<br>• Alertas cuando se acerca al límite de cupos<br>• Posibilidad de aumentar cupos si hay justificación académica |

---

### RF-19: Reportes de inscripciones

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-19 |
| **Nombre** | Reportes de inscripciones |
| **Épica** | F — Reportes y análisis |
| **Descripción** | El sistema genera reportes detallados de inscripciones por curso, período académico y estudiante, incluyendo estadísticas de demanda, ocupación y tendencias históricas para toma de decisiones académicas. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Reportes por curso mostrando total de inscritos y lista de espera<br>• Reportes por período con comparativas históricas<br>• Reportes individuales por estudiante con historial académico<br>• Exportación en múltiples formatos (PDF, Excel, CSV)<br>• Gráficos y estadísticas visuales de tendencias |

---

### RF-20: Integración de pagos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-20 |
| **Nombre** | Integración de pagos |
| **Épica** | G — Gestión financiera |
| **Descripción** | El sistema debe conectarse con pasarelas de pago seguras para procesar pagos de cursos de extensión, soportando múltiples métodos de pago y monedas, con confirmación en tiempo real de transacciones. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Integración con al menos 2 pasarelas de pago reconocidas<br>• Soporte para tarjetas de crédito, débito y transferencias<br>• Confirmación de pago en tiempo real<br>• Cumplimiento de estándares PCI DSS para seguridad<br>• Manejo de fallos de pago con reintentos automáticos |

---

### RF-21: Confirmación de pagos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-18 |
| **Nombre** | Confirmación de pagos |
| **Épica** | G — Gestión financiera |
| **Descripción** | Los estudiantes pueden verificar el estado de sus pagos realizados para cursos de extensión, consultando historial de transacciones, estado actual (pendiente, aprobado, rechazado) y detalles específicos de cada pago procesado. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Panel de estado de pagos accesible desde perfil del estudiante<br>• Información en tiempo real del estado de transacciones<br>• Detalles completos por pago: fecha, monto, método, referencia<br>• Filtros por fecha, curso y estado de pago<br>• Notificación automática de cambios de estado |

---

### RF-22: Facturación

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RF-20 |
| **Nombre** | Facturación |
| **Épica** | G — Gestión financiera |
| **Descripción** | El sistema genera automáticamente comprobantes de pago y facturas tras transacciones exitosas, incluyendo información fiscal completa, detalles del curso, datos del estudiante y número de factura único para efectos contables y tributarios. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Generación automática inmediata tras pago exitoso<br>• Comprobante con información fiscal completa y válida<br>• Numeración secuencial única para cada factura<br>• Descarga en formato PDF desde la plataforma<br>• Envío automático por email al estudiante<br>• Cumplimiento con normativas tributarias locales |
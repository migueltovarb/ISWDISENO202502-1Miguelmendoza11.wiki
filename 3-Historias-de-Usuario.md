# Historias de Usuario - Plataforma de Inscripción a Cursos Universitarios

## HU-001: Registro de estudiantes

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-001 |
| **Nombre** | Registro de estudiantes |
| **Descripción** | Como **estudiante nuevo** quiero **crear una cuenta en la plataforma** para **poder acceder al sistema e inscribirme en cursos** |
| **Wireframe**|<img width="976" height="710" alt="image" src="https://github.com/user-attachments/assets/c83abd64-9c61-4767-9538-fc258a0b9296" />|
| **Criterios de Aceptación** | 1. El formulario requiere campos obligatorios: nombre, apellidos, documento, email, carrera, contraseña<br>2. Se valida que el email y documento no estén previamente registrados<br>3. La contraseña debe tener mínimo 8 caracteres, una mayúscula, un número y un carácter especial<br>4. Se envía email de verificación tras registro exitoso<br>5. Se muestra mensaje de confirmación con instrucciones de activación |

---

## HU-002: Autenticación de usuarios

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-002 |
| **Nombre** | Autenticación de usuarios |
| **Descripción** | Como **usuario registrado** quiero **iniciar sesión con mis credenciales** para **acceder a las funcionalidades según mi rol** |
| **Wireframe** |<img width="972" height="348" alt="image" src="https://github.com/user-attachments/assets/98b3154b-586c-467a-a921-2bd2d5650d13" />|
| **Criterios de Aceptación** | 1. El login requiere email y contraseña válidos<br>2. Se redirige al dashboard correspondiente según el rol (estudiante/administrador)<br>3. Tras 5 intentos fallidos se bloquea la cuenta por 15 minutos<br>4. La sesión expira automáticamente tras 2 horas de inactividad<br>5. La opción "Recordar sesión" mantiene acceso por 30 días |

---

## HU-003: Gestión de perfil

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-003 |
| **Nombre** | Gestión de perfil |
| **Descripción** | Como **estudiante** quiero **consultar y actualizar mi información personal** para **mantener mis datos actualizados** |
| **Wireframe** |<img width="977" height="463" alt="image" src="https://github.com/user-attachments/assets/85ff9cbc-10ab-40b2-920b-0e342191d924" />|
| **Criterios de Aceptación** | 1. Se visualiza toda la información personal, académica y de contacto actual<br>2. Se pueden modificar email, teléfono y foto de perfil directamente<br>3. Los cambios de email requieren verificación mediante código<br>4. Los datos críticos (documento, carrera) requieren solicitud de aprobación administrativa<br>5. Se muestra fecha de última actualización de cada campo |

---

## HU-004: Búsqueda de cursos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-004 |
| **Nombre** | Búsqueda de cursos |
| **Descripción** | Como **estudiante** quiero **buscar cursos usando diferentes criterios** para **encontrar las materias que necesito** |
| **Wireframe** |<img width="982" height="506" alt="image" src="https://github.com/user-attachments/assets/c08996a7-f0f8-4bfd-aad8-7cb9bef20713" />|
| **Criterios de Aceptación** | 1. Se puede buscar por nombre, código, facultad, créditos y modalidad<br>2. Los resultados muestran: nombre, código, créditos, cupos disponibles, horario resumido, prerrequisitos<br>3. Se muestran máximo 20 resultados por página con navegación<br>4. Se indica claramente cuando no hay resultados y se sugieren alternativas<br>5. Los filtros avanzados permiten combinar múltiples criterios |

---

## HU-005: Consulta de horarios

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-005 |
| **Nombre** | Consulta de horarios |
| **Descripción** | Como **estudiante** quiero **ver horarios detallados de cada curso** para **planificar mi carga académica** |
| **Wireframe** |<img width="977" height="265" alt="image" src="https://github.com/user-attachments/assets/8b78ceae-7913-421e-8873-d553eec6473e" />|
| **Criterios de Aceptación** | 1. Se muestra horario completo: días, horas, aula, edificio y profesor<br>2. La vista de calendario permite comparar múltiples horarios simultáneamente<br>3. Se detectan y resaltan automáticamente los conflictos de horarios<br>4. Se puede exportar el horario en formato PDF<br>5. Se permite sincronización con calendarios externos (Google, Outlook) |

---

## HU-006: Verificación de cupos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-006 |
| **Nombre** | Verificación de cupos |
| **Descripción** | Como **estudiante** quiero **consultar disponibilidad de cupos en tiempo real** para **saber si puedo inscribirme** |
| **Wireframe** |<img width="979" height="407" alt="image" src="https://github.com/user-attachments/assets/7308b861-c0f5-452a-b290-05c3a04f6e65" />|
| **Criterios de Aceptación** | 1. Se muestra información actualizada: cupos totales, ocupados, disponibles y lista de espera<br>2. La información se actualiza automáticamente cada 30 segundos<br>3. Se muestra alerta visual cuando quedan menos de 5 cupos disponibles<br>4. Se indica posición en lista de espera si el estudiante está registrado<br>5. Se sugieren cursos similares cuando no hay cupos disponibles |

---

## HU-007: Inscripción a cursos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-007 |
| **Nombre** | Inscripción a cursos |
| **Descripción** | Como **estudiante** quiero **inscribirme en cursos disponibles** para **completar mi carga académica** |
| **Wireframe** |<img width="981" height="596" alt="image" src="https://github.com/user-attachments/assets/6f57d4ae-f02b-45f4-aa3a-fddfab13704e" />|
| **Criterios de Aceptación** | 1. Se validan automáticamente prerrequisitos antes de permitir inscripción<br>2. Se verifica disponibilidad de cupos y ausencia de conflictos de horario<br>3. Se respeta el límite máximo de créditos por semestre según la carrera<br>4. Se muestra resumen completo antes de confirmar la inscripción<br>5. Se genera número de confirmación único tras inscripción exitosa |

---

## HU-008: Gestión de prerrequisitos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-008 |
| **Nombre** | Gestión de prerrequisitos |
| **Descripción** | Como **estudiante** quiero **que se validen automáticamente mis prerrequisitos** para **confirmar elegibilidad de inscripción** |
| **Wireframe** |<img width="981" height="445" alt="image" src="https://github.com/user-attachments/assets/05430fb5-a395-443f-addb-28eea10fc18e" />|
| **Criterios de Aceptación** | 1. Se valida automáticamente aprobación de materias prerrequisito con nota mínima<br>2. Se verifica cumplimiento de créditos mínimos y nivel académico requerido<br>3. Se muestra claramente qué prerrequisitos faltan si no se cumple<br>4. Se indica en qué semestres están disponibles las materias faltantes<br>5. Solo se permite inscripción si se cumplen todos los prerrequisitos |

---

## HU-009: Cancelación de inscripciones

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-009 |
| **Nombre** | Cancelación de inscripciones |
| **Descripción** | Como **estudiante** quiero **cancelar inscripciones** para **modificar mi carga académica cuando sea necesario** |
| **Wireframe** |<img width="975" height="496" alt="image" src="https://github.com/user-attachments/assets/df182adc-1ea0-4903-829c-5964a2b531d2" />|
| **Criterios de Aceptación** | 1. Se permite cancelación solo dentro del plazo académico establecido<br>2. Se muestra información sobre consecuencias antes de confirmar<br>3. Se requiere confirmación mediante contraseña para procesar cancelación<br>4. El cupo se libera inmediatamente y se notifica a lista de espera<br>5. Se registra la cancelación en el historial del estudiante |

---

## HU-010: Confirmación por email

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-010 |
| **Nombre** | Confirmación por email |
| **Descripción** | Como **estudiante** quiero **recibir confirmación automática por email** para **tener respaldo de mi inscripción** |
| **Wireframe** |<img width="958" height="661" alt="image" src="https://github.com/user-attachments/assets/ba1124a4-bc04-47e8-b599-46e7024f69c2" />|
| **Criterios de Aceptación** | 1. Se envía email automático dentro de 5 minutos tras inscripción exitosa<br>2. Incluye detalles completos: curso, horario, aula, profesor, número de confirmación<br>3. Contiene información sobre políticas académicas y fechas límite<br>4. Mantiene formato profesional con imagen corporativa universitaria<br>5. Se puede solicitar reenvío desde el perfil si no se recibe |

---

## HU-011: Notificaciones de cambios

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-011 |
| **Nombre** | Notificaciones de cambios |
| **Descripción** | Como **estudiante inscrito** quiero **recibir alertas sobre cambios** para **estar informado de modificaciones importantes** |
| **Wireframe** |<img width="988" height="578" alt="image" src="https://github.com/user-attachments/assets/62bc5d9f-3f22-4e4f-b512-3d815f22c49d" />|
| **Criterios de Aceptación** | 1. Se notifica inmediatamente por email y plataforma sobre cambios críticos<br>2. Se incluyen detalles específicos del cambio y motivo si está disponible<br>3. Se requiere confirmación de lectura para cambios importantes<br>4. Se mantiene historial organizado por fecha y tipo de cambio<br>5. Se pueden configurar preferencias de notificación por tipo de alerta |

---

## HU-012: Creación de cursos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-012 |
| **Nombre** | Creación de cursos |
| **Descripción** | Como **administrador académico** quiero **crear nuevos cursos** para **ampliar la oferta educativa** |
| **Wireframe** |<img width="979" height="608" alt="image" src="https://github.com/user-attachments/assets/2765c418-a6bb-47b7-a056-fb2782237899" />|
| **Criterios de Aceptación** | 1. Se completa información obligatoria: nombre, código único, créditos, departamento, modalidad<br>2. Se configuran prerrequisitos mediante interfaz intuitiva de selección<br>3. Se valida unicidad del código y rangos válidos de créditos<br>4. Se muestra vista previa completa antes de confirmación final<br>5. El curso se crea en estado inactivo con opción de activación inmediata |

---

## HU-013: Modificación de cursos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-013 |
| **Nombre** | Modificación de cursos |
| **Descripción** | Como **administrador académico** quiero **editar información de cursos** para **mantener datos actualizados** |
| **Wireframe** |<img width="974" height="692" alt="image" src="https://github.com/user-attachments/assets/c9a2c190-8194-4661-91c6-b0730fb5c7e3" />|
| **Criterios de Aceptación** | 1. Se pueden modificar todos los campos excepto el código único del curso<br>2. Se alerta sobre impacto cuando hay estudiantes inscritos<br>3. Se registra historial completo de cambios con fecha y usuario responsable<br>4. Se generan notificaciones automáticas a estudiantes afectados<br>5. Los cambios se reflejan inmediatamente en el catálogo público |

---

## HU-014: Activación de cursos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-014 |
| **Nombre** | Activación de cursos |
| **Descripción** | Como **administrador académico** quiero **activar cursos** para **hacerlos disponibles para inscripción** |
| **Wireframe** |<img width="976" height="633" alt="image" src="https://github.com/user-attachments/assets/0fa848bd-3f63-47cd-bd08-6d0bafa3d7f2" />|
| **Criterios de Aceptación** | 1. Se valida información mínima completa antes de activar<br>2. El curso aparece inmediatamente en el catálogo público<br>3. Se notifica automáticamente a estudiantes en lista de espera<br>4. Se registra la activación en logs del sistema<br>5. El curso comienza a aparecer en reportes de cursos activos |

---

## HU-015: Desactivación de cursos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-015 |
| **Nombre** | Desactivación de cursos |
| **Descripción** | Como **administrador académico** quiero **desactivar cursos temporalmente** para **suspender nuevas inscripciones** |
| **Wireframe** |<img width="976" height="633" alt="image" src="https://github.com/user-attachments/assets/367203be-419c-4a08-8e6a-6a0b304b34f5" />|
| **Criterios de Aceptación** | 1. Se requiere motivo obligatorio para proceder con la desactivación<br>2. Se mantienen inscripciones existentes al desactivar<br>3. Se oculta inmediatamente del catálogo público<br>4. Se notifica automáticamente a todos los estudiantes inscritos<br>5. Se puede reactivar posteriormente manteniendo toda la configuración |

---

## HU-016: Asignación de profesores

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-016 |
| **Nombre** | Asignación de profesores |
| **Descripción** | Como **administrador académico** quiero **asignar profesores a cursos** para **completar la información académica** |
| **Wireframe** | <img width="977" height="597" alt="image" src="https://github.com/user-attachments/assets/cbb75eb5-4250-45d7-8384-3add901daf2e" />|
| **Criterios de Aceptación** | 1. Se puede buscar profesores por departamento, especialidad y disponibilidad<br>2. Se validan automáticamente conflictos de horarios del profesor<br>3. Se pueden asignar múltiples profesores con roles específicos (titular, auxiliar)<br>4. Se notifica automáticamente al profesor asignado<br>5. Se mantiene historial de asignaciones por curso y profesor |

---

## HU-017: Configuración de horarios

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-017 |
| **Nombre** | Configuración de horarios |
| **Descripción** | Como **administrador académico** quiero **definir horarios de cursos** para **organizar la programación académica** |
| **Wireframe** |<img width="981" height="708" alt="image" src="https://github.com/user-attachments/assets/dea6b1c7-e827-4362-a198-954bc4881ad8" />|
| **Criterios de Aceptación** | 1. Se usa interfaz visual tipo calendario para programar horarios<br>2. Se valida automáticamente disponibilidad de aulas con capacidad adecuada<br>3. Se detectan y resaltan conflictos de horarios automáticamente<br>4. Se pueden configurar patrones recurrentes y fechas de excepción<br>5. Se genera vista previa del calendario completo antes de confirmar |

---

## HU-018: Gestión de cupos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-018 |
| **Nombre** | Gestión de cupos |
| **Descripción** | Como **administrador académico** quiero **establecer límites de estudiantes** para **controlar la capacidad por curso** |
| **Wireframe** |<img width="975" height="689" alt="image" src="https://github.com/user-attachments/assets/cc5cb0e5-4a7f-48c4-82e3-5a590417b0f9" />|
| **Criterios de Aceptación** | 1. Se define número máximo considerando capacidad del aula y tipo de curso<br>2. Se valida que no exceda la capacidad física del espacio asignado<br>3. Se puede habilitar lista de espera con criterios de prioridad<br>4. Se reciben alertas cuando quedan menos del 20% de cupos<br>5. Se permite ajustar cupos respetando inscripciones existentes |

---

## HU-019: Reportes de inscripciones

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-019 |
| **Nombre** | Reportes de inscripciones |
| **Descripción** | Como **administrador académico** quiero **generar reportes detallados** para **analizar demanda y tomar decisiones** |
| **Wireframe** |<img width="812" height="858" alt="image" src="https://github.com/user-attachments/assets/6f0bb648-725f-487e-a058-f8417ced2f91" />|
| **Criterios de Aceptación** | 1. Se generan reportes por curso con estadísticas de demanda y ocupación<br>2. Se incluyen comparativas históricas y análisis de tendencias<br>3. Se pueden generar reportes individuales por estudiante<br>4. Se exporta en múltiples formatos: PDF, Excel, CSV<br>5. Se incluyen gráficos y recomendaciones basadas en datos históricos |

---

## HU-020: Integración de pagos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-020 |
| **Nombre** | Integración de pagos |
| **Descripción** | Como **estudiante** quiero **realizar pagos en línea seguros** para **completar inscripción en cursos de extensión** |
| **Wireframe** |<img width="814" height="719" alt="image" src="https://github.com/user-attachments/assets/7bb283cc-35cb-4725-84f6-8b1bd9eaaa55" />|
| **Criterios de Aceptación** | 1. Se muestran múltiples métodos de pago con desglose completo de costos<br>2. Se utiliza conexión segura cumpliendo estándares PCI DSS<br>3. Se recibe confirmación en tiempo real del estado del pago<br>4. Se permite reintentos automáticos en caso de fallas<br>5. La inscripción se activa automáticamente tras pago exitoso |

---

## HU-021: Confirmación de pagos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-021 |
| **Nombre** | Confirmación de pagos |
| **Descripción** | Como **estudiante** quiero **verificar el estado de mis pagos** para **confirmar procesamiento correcto** |
| **Wireframe** |<img width="813" height="852" alt="image" src="https://github.com/user-attachments/assets/4f01040b-a2a2-48f8-aa7e-cd8dccd9150a" />|
| **Criterios de Aceptación** | 1. Se muestra historial completo con fecha, monto, método y estado de cada pago<br>2. La información se actualiza en tiempo real desde la pasarela de pago<br>3. Se pueden consultar detalles específicos incluyendo referencias bancarias<br>4. Se incluyen filtros por fecha, curso, estado y monto<br>5. Se reciben notificaciones automáticas por cambios de estado |

---

## HU-022: Facturación

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Identificador** | HU-022 |
| **Nombre** | Facturación |
| **Descripción** | Como **estudiante** quiero **recibir comprobante automático** para **tener respaldo fiscal de la transacción** |
| **Wireframe** |<img width="811" height="775" alt="image" src="https://github.com/user-attachments/assets/e73ce958-4031-4f55-bb49-51ebba11588e" />|
| **Criterios de Aceptación** | 1. Se genera factura automática con numeración única tras pago exitoso<br>2. Incluye información fiscal completa cumpliendo normativas tributarias<br>3. Se puede descargar en formato PDF con diseño profesional<br>4. Se envía automáticamente por email dentro de 10 minutos<br>5. Se mantiene historial de todas las facturas con funcionalidad de búsqueda |
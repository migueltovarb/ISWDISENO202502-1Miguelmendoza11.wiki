

## Épica A — Descubrir y planear cursos

---

### RF-1: Búsqueda de cursos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-1 |
| **Nombre** | Búsqueda de cursos |
| **Épica** | A — Descubrir y planear cursos |
| **Descripción** | El sistema debe permitir a los estudiantes buscar cursos utilizando criterios como nombre, código, facultad, número de créditos y modalidad, mostrando resultados que incluyan nombre, código, créditos, cupos disponibles, horario resumido y prerrequisitos. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • El sistema permite búsqueda por nombre, código, facultad, número de créditos y modalidad<br>• Los resultados muestran: nombre, código, créditos, cupos disponibles, horario resumido y prerrequisitos<br>• La búsqueda responde en ≤ 2s bajo carga normal<br>• Se muestran resultados paginados (máximo 20 por página)<br>• Se indica claramente cuando no hay resultados |

---

### RF-2: Filtrado y ordenamiento de resultados

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-2 |
| **Nombre** | Filtrado y ordenamiento de resultados |
| **Épica** | A — Descubrir y planear cursos |
| **Descripción** | El sistema debe permitir aplicar múltiples filtros simultáneos (horarios, créditos, modalidad, campus) y ordenar resultados por popularidad o nombre alfabético, manteniendo el ordenamiento al cambiar filtros. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Se pueden aplicar múltiples filtros simultáneamente<br>• Filtros disponibles: horarios, créditos, modalidad, campus<br>• Ordenamiento por: popularidad, nombre alfabético<br>• El ordenamiento se mantiene al cambiar filtros<br>• Los filtros activos se muestran claramente<br>• Se puede limpiar todos los filtros con un solo clic |

---

### RF-3: Visualización detallada de cursos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-3 |
| **Nombre** | Visualización detallada de cursos |
| **Épica** | A — Descubrir y planear cursos |
| **Descripción** | El sistema debe mostrar información completa del curso incluyendo descripción, sílabo, docente asignado, prerrequisitos, correquisitos, horarios por grupo, sede, cupos disponibles y estado de lista de espera. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Se muestra: descripción, sílabo, docente asignado, prerrequisitos, correquisitos<br>• Se listan todos los grupos con: horarios, sede, cupos disponibles<br>• Se indica el estado de lista de espera por grupo<br>• El sílabo es descargable en PDF<br>• Se muestra información de contacto del docente<br>• La información se actualiza en tiempo real |

---

### RF-4: Planificador académico (carrito)

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-4 |
| **Nombre** | Planificador académico (carrito) |
| **Épica** | A — Descubrir y planear cursos |
| **Descripción** | El sistema debe proporcionar un planificador donde los estudiantes puedan agregar/remover cursos temporalmente, detectando automáticamente conflictos de horario y exceso de créditos, con capacidad de guardar y recuperar planes. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Los estudiantes pueden agregar y remover cursos del planificador<br>• Se detectan automáticamente conflictos de horario<br>• Se valida el límite máximo de créditos<br>• Se puede guardar múltiples planes (mínimo 3)<br>• Los planes se recuperan automáticamente al iniciar sesión<br>• Se muestra visualización de horario semanal<br>• Se calcula el costo total estimado |

---

## Épica B — Inscripción y lista de espera

---

### RF-5: Inscripción a grupos de curso

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-5 |
| **Nombre** | Inscripción a grupos de curso |
| **Épica** | B — Inscripción y lista de espera |
| **Descripción** | El sistema debe permitir la inscripción a grupos específicos validando prerrequisitos, disponibilidad de cupos y ausencia de conflictos de horario antes de confirmar la inscripción. |
| **Prioridad** | Crítica |
| **Criterios de Aceptación** | • Se validan prerrequisitos antes de permitir inscripción<br>• Se verifica disponibilidad de cupos en tiempo real<br>• Se detectan conflictos de horario con cursos ya inscritos<br>• La inscripción es atómica (todo o nada)<br>• Se genera confirmación inmediata tras inscripción exitosa<br>• Se notifica al estudiante por email y push<br>• Se registra timestamp de la inscripción |

---

### RF-6: Gestión automática de lista de espera

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-6 |
| **Nombre** | Gestión automática de lista de espera |
| **Épica** | B — Inscripción y lista de espera |
| **Descripción** | El sistema debe mantener listas de espera ordenadas por timestamp y prioridad, asignando automáticamente cupos liberados al primer estudiante elegible y notificándole del cambio. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Las listas de espera se ordenan por timestamp y prioridad<br>• Cuando se libera un cupo, se asigna automáticamente al primer elegible<br>• Se notifica inmediatamente al estudiante asignado<br>• El estudiante tiene 24 horas para confirmar la inscripción<br>• Si no confirma, el cupo pasa al siguiente en la lista<br>• Se muestra la posición actual en la lista de espera<br>• Se registra todo el proceso en auditoría |

---

### RF-7: Validación de prerrequisitos y correquisitos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-7 |
| **Nombre** | Validación de prerrequisitos y correquisitos |
| **Épica** | B — Inscripción y lista de espera |
| **Descripción** | El sistema debe validar automáticamente el cumplimiento de prerrequisitos y correquisitos antes de permitir inscripciones, bloqueando el acceso cuando no se cumplan los requisitos y mostrando mensajes descriptivos. |
| **Prioridad** | Crítica |
| **Criterios de Aceptación** | • Se validan prerrequisitos antes de cada inscripción<br>• Se validan correquisitos (deben inscribirse simultáneamente)<br>• Se bloquea la inscripción si no se cumplen requisitos<br>• Se muestran mensajes descriptivos indicando qué falta<br>• Se listan los cursos que cumplen los requisitos faltantes<br>• La validación ocurre en tiempo real<br>• Se consideran excepciones académicas aprobadas |

---

## Épica C — Pagos y estados

---

### RF-8: Cálculo automático de matrícula

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-8 |
| **Nombre** | Cálculo automático de matrícula |
| **Épica** | C — Pagos y estados |
| **Descripción** | El sistema debe calcular el costo total de matrícula basándose en créditos inscritos, tarifas vigentes, exenciones aplicables y recargos, mostrando desglose detallado y fecha límite de pago. |
| **Prioridad** | Crítica |
| **Criterios de Aceptación** | • Se calcula el costo basado en: créditos inscritos, tarifas vigentes, exenciones y recargos<br>• Se muestra desglose detallado por concepto<br>• Se indica claramente la fecha límite de pago<br>• Se aplican automáticamente las exenciones del estudiante<br>• El cálculo se actualiza en tiempo real al cambiar cursos<br>• Se muestra en la moneda institucional<br>• Se genera comprobante preliminar descargable |

---

### RF-9: Procesamiento de pagos en línea

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-9 |
| **Nombre** | Procesamiento de pagos en línea |
| **Épica** | C — Pagos y estados |
| **Descripción** | El sistema debe integrar pasarelas de pago seguras (PSE/tarjeta) para procesar pagos de matrícula, actualizar el estado a "Activa" tras confirmación y generar comprobantes descargables. |
| **Prioridad** | Crítica |
| **Criterios de Aceptación** | • Integración con pasarelas: PSE y tarjeta de crédito/débito<br>• El estado de matrícula cambia a "Activa" tras confirmación de pago<br>• Se genera comprobante descargable en PDF<br>• Se valida firma/nonce de la pasarela<br>• Se manejan estados: aprobado, rechazado, pendiente<br>• Se permite reintentar pagos rechazados<br>• Se envía confirmación por email y SMS<br>• No se almacenan datos de tarjeta (tokenización) |

---

## Épica D — Ajustes y bajas (Add/Drop)

---

### RF-10: Cambio de grupo dentro del curso

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-10 |
| **Nombre** | Cambio de grupo dentro del curso |
| **Épica** | D — Ajustes y bajas (Add/Drop) |
| **Descripción** | El sistema debe permitir a estudiantes cambiar entre grupos del mismo curso verificando disponibilidad de cupos y ausencia de conflictos, manteniendo historial de cambios realizados. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Se permite cambio entre grupos del mismo curso<br>• Se verifica disponibilidad de cupos en el grupo destino<br>• Se valida ausencia de conflictos de horario<br>• El cambio es atómico (libera y asigna simultáneamente)<br>• Se mantiene historial completo de cambios<br>• Se notifica al estudiante sobre el cambio exitoso<br>• Solo se permite dentro de la ventana de ajustes |

---

### RF-11: Cancelación de cursos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-11 |
| **Nombre** | Cancelación de cursos |
| **Épica** | D — Ajustes y bajas (Add/Drop) |
| **Descripción** | El sistema debe permitir la cancelación de cursos dentro de ventanas de tiempo definidas, ajustando costos según políticas vigentes y notificando a las partes correspondientes. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Se permite cancelación dentro de ventanas de tiempo definidas<br>• Se ajusta el costo según política vigente (reembolso total/parcial/ninguno)<br>• Se notifica al estudiante, docente y administración<br>• Se libera el cupo inmediatamente<br>• Se recalcula el costo total de matrícula<br>• Se valida que no quede bajo el mínimo de créditos<br>• Se registra motivo de cancelación (opcional)<br>• Se mantiene en historial académico |

---

## Épica E — Soporte, notificaciones y auditoría

---

### RF-12: Sistema de notificaciones multicanal

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-12 |
| **Nombre** | Sistema de notificaciones multicanal |
| **Épica** | E — Soporte, notificaciones y auditoría |
| **Descripción** | El sistema debe enviar notificaciones por correo electrónico y push sobre eventos importantes (inscripciones, cupos liberados, pagos, cambios), permitiendo configuración de preferencias por canal. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Se envían notificaciones por: email y push<br>• Eventos notificados: inscripciones, cupos liberados, pagos, cambios, recordatorios<br>• El usuario puede configurar preferencias por tipo de evento y canal<br>• Se implementan reintentos con backoff exponencial<br>• Se registra estado de entregabilidad<br>• Las notificaciones incluyen enlaces de acción rápida<br>• Tasa de entrega ≥ 99% |

---

### RF-13: Panel de administración académica

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-13 |
| **Nombre** | Panel de administración académica |
| **Épica** | E — Soporte, notificaciones y auditoría |
| **Descripción** | El sistema debe proporcionar interfaces CRUD para gestionar cursos, grupos, cupos, horarios, docentes y reglas de prerrequisitos, con capacidad de generar reportes de ocupación. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • CRUD completo para: cursos, grupos, cupos, horarios, docentes, prerrequisitos<br>• Se valida integridad referencial antes de eliminar<br>• Se pueden generar reportes de ocupación por curso/facultad/período<br>• Exportación de reportes en CSV y PDF<br>• Se registran todos los cambios en auditoría<br>• Solo usuarios con rol "Administrador" tienen acceso<br>• Interfaz intuitiva con búsqueda y filtros |

---

### RF-14: Accesibilidad web

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-14 |
| **Nombre** | Accesibilidad web |
| **Épica** | E — Soporte, notificaciones y auditoría |
| **Descripción** | El sistema debe cumplir con estándares WCAG 2.0 nivel AA, siendo completamente navegable por teclado, con etiquetas ARIA apropiadas y contrastes de color adecuados. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Cumplimiento WCAG 2.0 nivel AA verificado<br>• Navegación completa por teclado (Tab, Enter, Esc)<br>• Etiquetas ARIA en todos los componentes interactivos<br>• Contraste de color ≥ 4.5:1 para texto normal<br>• Contraste ≥ 3:1 para texto grande<br>• Compatible con lectores de pantalla<br>• Auditoría con Lighthouse/axe ≥ 90 puntos |

---

### RF-15: Autenticación y autorización

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-15 |
| **Nombre** | Autenticación y autorización |
| **Épica** | E — Soporte, notificaciones y auditoría |
| **Descripción** | El sistema debe implementar inicio de sesión único (SSO) mediante OAuth o IdP institucional, con gestión de roles (Estudiante, Docente, Administrador) y expiración de sesiones por inactividad. |
| **Prioridad** | Crítica |
| **Criterios de Aceptación** | • Implementación de SSO mediante OAuth 2.0 o IdP institucional<br>• Roles definidos: Estudiante, Docente, Administrador, Auditor<br>• Permisos específicos por rol (RBAC)<br>• Sesiones expiran tras 30 minutos de inactividad<br>• Tokens JWT con refresh token<br>• Logout en todos los dispositivos simultáneamente<br>• Se registran todos los accesos en auditoría |

---

## Épica F — Comunicación y colaboración

---

### RF-16: Mensajería con docentes

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-16 |
| **Nombre** | Mensajería con docentes |
| **Épica** | F — Comunicación y colaboración |
| **Descripción** | El sistema debe permitir a estudiantes enviar mensajes a docentes desde la vista del curso, manteniendo historial de conversaciones y notificando a los destinatarios. |
| **Prioridad** | Baja |
| **Criterios de Aceptación** | • Los estudiantes pueden enviar mensajes a docentes desde la vista del curso<br>• Se mantiene historial completo de conversaciones<br>• Se notifica al docente por email y push<br>• El docente puede responder desde el sistema<br>• Se pueden adjuntar archivos (máximo 10MB)<br>• Se indica estado de lectura del mensaje<br>• Solo estudiantes inscritos pueden enviar mensajes |

---

### RF-17: Compartir horarios

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-17 |
| **Nombre** | Compartir horarios |
| **Épica** | F — Comunicación y colaboración |
| **Descripción** | El sistema debe generar enlaces públicos temporales para compartir horarios planificados, mostrando información básica y permitiendo revocación de acceso. |
| **Prioridad** | Baja |
| **Criterios de Aceptación** | • Se generan enlaces públicos únicos para compartir horarios<br>• Los enlaces expiran tras 7 días (configurable)<br>• Se muestra información básica: cursos, horarios, créditos totales<br>• No se muestra información sensible (costos, datos personales)<br>• El usuario puede revocar el acceso en cualquier momento<br>• Se registra quién accedió al enlace (opcional)<br>• Visualización responsive para móviles |

---

## Épica G — Análisis y recomendaciones

---

### RF-18: Visualización de progreso curricular

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-18 |
| **Nombre** | Visualización de progreso curricular |
| **Épica** | G — Análisis y recomendaciones |
| **Descripción** | El sistema debe mostrar el historial académico integrado con créditos aprobados, pendientes y en curso, indicando cursos faltantes y créditos necesarios para graduación. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Se muestra historial académico completo por período<br>• Se indican: créditos aprobados, pendientes, en curso<br>• Se listan cursos faltantes para graduación<br>• Se calcula porcentaje de avance del programa<br>• Se muestra promedio acumulado (GPA)<br>• Visualización gráfica del progreso<br>• Se pueden filtrar por tipo de curso (obligatorio/electivo) |

---

### RF-19: Motor de recomendaciones

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-19 |
| **Nombre** | Motor de recomendaciones |
| **Épica** | G — Análisis y recomendaciones |
| **Descripción** | El sistema debe sugerir cursos basándose en el programa académico, historial del estudiante, prerrequisitos cumplidos y patrones de inscripción de estudiantes similares. |
| **Prioridad** | Baja |
| **Criterios de Aceptación** | • Se sugieren cursos basados en: programa académico, historial, prerrequisitos cumplidos<br>• Se consideran patrones de estudiantes similares<br>• Se priorizan cursos críticos para graduación<br>• Se muestran máximo 10 recomendaciones<br>• Cada recomendación incluye justificación<br>• Se puede marcar recomendaciones como "no interesado"<br>• Las recomendaciones se actualizan cada semestre |

---

## Épica H — Integración y exportación

---

### RF-20: Exportación a calendarios externos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-20 |
| **Nombre** | Exportación a calendarios externos |
| **Épica** | H — Integración y exportación |
| **Descripción** | El sistema debe generar archivos .ics compatibles con Google Calendar y Outlook, incluyendo todos los detalles del curso y actualizándose automáticamente ante cambios. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Se generan archivos .ics estándar (RFC 5545)<br>• Compatible con: Google Calendar, Outlook, Apple Calendar<br>• Incluye: nombre del curso, horario, ubicación, docente<br>• Se actualiza automáticamente ante cambios (calendario suscrito)<br>• Se incluyen recordatorios configurables<br>• Se puede exportar horario completo o cursos individuales<br>• Se genera URL de suscripción permanente |

---

### RF-21: Generación de reportes personalizados

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-21 |
| **Nombre** | Generación de reportes personalizados |
| **Épica** | H — Integración y exportación |
| **Descripción** | El sistema debe permitir generar reportes en PDF con formato oficial que incluyan horario, cursos inscritos, créditos, costos e información de contacto de docentes. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Se generan reportes en PDF con formato oficial institucional<br>• Incluye: horario, cursos inscritos, créditos, costos, docentes<br>• Se incluye información de contacto de docentes<br>• El PDF incluye código QR de verificación<br>• Se puede generar en español e inglés<br>• El reporte está firmado digitalmente<br>• Se registra cada generación en auditoría |

---

## Épica I — Funcionalidades avanzadas del administrador

---

### RF-22: Análisis predictivo de demanda

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-22 |
| **Nombre** | Análisis predictivo de demanda |
| **Épica** | I — Funcionalidades avanzadas del administrador |
| **Descripción** | El sistema debe generar proyecciones de demanda basadas en tendencias históricas, identificando cursos con alta demanda y sugiriendo ajustes de cupos. |
| **Prioridad** | Baja |
| **Criterios de Aceptación** | • Se generan proyecciones basadas en datos históricos (mínimo 3 períodos)<br>• Se identifican cursos con alta demanda (≥ 90% ocupación histórica)<br>• Se sugieren ajustes de cupos por curso<br>• Se consideran tendencias de crecimiento del programa<br>• Visualización gráfica de tendencias<br>• Exportación de análisis en PDF y CSV<br>• Se actualiza automáticamente cada semestre |

---

### RF-23: Gestión de excepciones académicas

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-23 |
| **Nombre** | Gestión de excepciones académicas |
| **Épica** | I — Funcionalidades avanzadas del administrador |
| **Descripción** | El sistema debe proporcionar flujos para solicitar, aprobar o rechazar excepciones a prerrequisitos, manteniendo auditoría completa de decisiones con justificaciones. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Los estudiantes pueden solicitar excepciones a prerrequisitos<br>• Se requiere justificación detallada en la solicitud<br>• Los administradores pueden aprobar o rechazar con comentarios<br>• Se notifica al estudiante sobre la decisión<br>• Las excepciones aprobadas se aplican automáticamente<br>• Se mantiene auditoría completa con timestamps y responsables<br>• Las excepciones tienen vigencia limitada (un período académico) |

---

## Épica J — Experiencia móvil y offline

---

### RF-24: Funcionalidad offline

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-24 |
| **Nombre** | Funcionalidad offline |
| **Épica** | J — Experiencia móvil y offline |
| **Descripción** | El sistema debe almacenar en caché la información básica del horario actual del estudiante, permitiendo consultas sin conexión y sincronizando automáticamente al reconectar. |
| **Prioridad** | Baja |
| **Criterios de Aceptación** | • Se almacena en caché: horario actual, cursos inscritos, información básica<br>• Se permite consulta sin conexión<br>• Se sincroniza automáticamente al reconectar<br>• Se indica claramente el modo offline<br>• Se muestra timestamp de última sincronización<br>• No se permiten acciones críticas en modo offline<br>• Implementado como PWA (Progressive Web App) |

---

### RF-25: Notificaciones push móviles

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RF-25 |
| **Nombre** | Notificaciones push móviles |
| **Épica** | J — Experiencia móvil y offline |
| **Descripción** | El sistema debe enviar notificaciones push configurables sobre eventos importantes, con capacidad de ejecutar acciones rápidas directamente desde la notificación. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Se envían notificaciones push para eventos importantes<br>• El usuario puede configurar qué eventos recibir<br>• Se incluyen acciones rápidas en la notificación (ej. "Ver detalles", "Confirmar")<br>• Las notificaciones se agrupan por tipo<br>• Se respeta el modo "No molestar" del dispositivo<br>• Compatible con iOS y Android<br>• Se registra tasa de apertura de notificaciones |

---

## Resumen por Épica

| Épica | Cantidad de RF | Prioridad Dominante |
|-------|----------------|---------------------|
| A — Descubrir y planear cursos | 4 | Alta |
| B — Inscripción y lista de espera | 3 | Crítica |
| C — Pagos y estados | 2 | Crítica |
| D — Ajustes y bajas (Add/Drop) | 2 | Media-Alta |
| E — Soporte, notificaciones y auditoría | 4 | Alta |
| F — Comunicación y colaboración | 2 | Baja |
| G — Análisis y recomendaciones | 2 | Media-Baja |
| H — Integración y exportación | 2 | Media |
| I — Funcionalidades avanzadas del administrador | 2 | Media-Baja |
| J — Experiencia móvil y offline | 2 | Media-Baja |
| **Total** | **25** | — |

---
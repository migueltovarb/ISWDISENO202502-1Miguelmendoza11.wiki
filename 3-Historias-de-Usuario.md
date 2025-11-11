# Historias de Usuario - Sistema de Inscripción Académica

---

## Épica A: Descubrir y planear cursos

### HU-001: Buscar cursos

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-001 |
| **Nombre** | Buscar cursos |
| **Descripción** | Como **estudiante** quiero **buscar cursos por nombre, código, facultad, créditos y modalidad** para **identificar opciones que me sirvan** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Al ingresar un término válido, se listan cursos coincidentes con nombre, código o palabras clave.
2. El listado muestra: nombre, código, créditos, cupos disponibles, horario resumido, prerrequisitos.
3. Si no hay resultados, se muestra mensaje y sugerencias (ortografía, filtros).

---

### HU-002: Filtrar y ordenar resultados

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-002 |
| **Nombre** | Filtrar y ordenar resultados |
| **Descripción** | Como **estudiante** quiero **filtrar por horarios, créditos, modalidad, campus y ordenar por popularidad o nombre** para **refinar mi plan** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Puedo combinar múltiples filtros y ver cuántos cursos cumplen.
2. El ordenamiento se mantiene al cambiar filtros.
3. "Limpiar filtros" restaura el listado completo.

---

### HU-003: Ver detalle de curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-003 |
| **Nombre** | Ver detalle de curso |
| **Descripción** | Como **estudiante** quiero **ver descripción, sílabo, docente, prerrequisitos, correquisitos, horarios, sede, cupos y lista de espera** para **decidir si inscribirme** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Se muestran todos los metadatos del curso y sus grupos/horarios.
2. Si hay prerrequisitos, se indica si los cumplo según mi historial.
3. Si hay conflicto de horario con cursos en mi carrito/inscritos, se advierte.

---

### HU-004: Planificador/Carrito académico

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-004 |
| **Nombre** | Planificador/Carrito académico |
| **Descripción** | Como **estudiante** quiero **añadir cursos a un planificador (carrito)** para **simular mi carga y validar choques de horario** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Puedo añadir/remover cursos sin afectar mi matrícula real.
2. El sistema marca choques de horario y exceso de créditos.
3. Puedo guardar y recuperar mi plan.

---

## Épica B: Inscripción y lista de espera

### HU-005: Inscripción a grupo

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-005 |
| **Nombre** | Inscripción a grupo |
| **Descripción** | Como **estudiante** quiero **inscribirme a un grupo específico** para **asegurar mi cupo** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Solo permite inscribir si cumplo prerrequisitos y no hay choque de horario.
2. Si hay cupos, se confirma y disminuye el cupo disponible.
3. Si no hay cupo, propone unirse a lista de espera.

---

### HU-006: Lista de espera automática

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-006 |
| **Nombre** | Lista de espera automática |
| **Descripción** | Como **estudiante** quiero **unirme a la lista de espera** para **ser asignado automáticamente si se libera un cupo** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. La lista es ordenada por timestamp de solicitud y/o prioridad definida por reglamento.
2. Al liberarse un cupo, el primer estudiante elegible es inscrito automáticamente y notificado.
3. Si la inscripción automática falla (p. ej., choque nuevo), se salta al siguiente y me notifica el motivo.

---

### HU-007: Validación de prerrequisitos

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-007 |
| **Nombre** | Validación de prerrequisitos |
| **Descripción** | Como **sistema (reglas académicas)** quiero **validar prerrequisitos/correquisitos** para **garantizar cumplimiento de mallas** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Bloquea inscripción si falta algún prerrequisito.
2. Permite excepciones solo con autorización del coordinador (flujo de solicitud).
3. Muestra mensajes claros de qué falta.

---

## Épica C: Pagos y estados

### HU-008: Cálculo de matrícula

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-008 |
| **Nombre** | Cálculo de matrícula |
| **Descripción** | Como **estudiante** quiero **ver el costo total según créditos y tarifas** para **saber cuánto pagar** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Calcula automáticamente con base en créditos, exenciones y recargos.
2. Muestra desglose y fecha límite.
3. Se recalcula si cambio carga.

---

### HU-009: Pago en línea

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-009 |
| **Nombre** | Pago en línea |
| **Descripción** | Como **estudiante** quiero **pagar con pasarela (PSE/tarjeta)** para **finalizar mi inscripción** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Redirige a pasarela segura y retorna estado (aprobado, rechazado, pendiente).
2. Al aprobar, estado de matrícula: Activa.
3. Emite comprobante descargable y correo de confirmación.

---

## Épica D: Ajustes y bajas (Add/Drop)

### HU-010: Modificar carga (cambio de grupo)

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-010 |
| **Nombre** | Modificar carga (cambio de grupo) |
| **Descripción** | Como **estudiante** quiero **cambiar de grupo dentro del mismo curso** para **ajustar mi horario** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Verifica cupo y choques antes de confirmar.
2. Mantiene historial de cambios.
3. Si el nuevo grupo falla validaciones, no ejecuta el cambio.

---

### HU-011: Cancelar curso (ventana permitida)

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-011 |
| **Nombre** | Cancelar curso (ventana permitida) |
| **Descripción** | Como **estudiante** quiero **cancelar un curso dentro de fechas** para **evitar afectación académica o económica** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Verifica si estoy dentro de la ventana; si no, muestra procedimiento alterno (solicitud).
2. Ajusta costos si la política aplica.
3. Notifica a docente/registro si corresponde.

---

## Épica E: Soporte, notificaciones y auditoría

### HU-012: Notificaciones

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-012 |
| **Nombre** | Notificaciones |
| **Descripción** | Como **estudiante** quiero **recibir notificaciones por correo/app** para **enterarme de cupos, pagos, cambios** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Notifica: inscripción, fallas por prerrequisito, cupo liberado, pago, add/drop.
2. Permite configurar canales (email, push).
3. Registra auditoría de envíos.

---

### HU-013: Panel del administrador

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-013 |
| **Nombre** | Panel del administrador |
| **Descripción** | Como **administrador académico** quiero **gestionar cursos, cupos, horarios y reglas** para **mantener la oferta al día** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. CRUD de cursos, grupos, cupos y docentes.
2. Reglas de prerrequisito/correquisitos editables con versionado.
3. Reportes de ocupación y listas de espera.

---

### HU-014: Accesibilidad y seguridad (NFR convertidos a HU operativas)

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-014 |
| **Nombre** | Accesibilidad y seguridad |
| **Descripción** | Como **usuario con lector de pantalla** quiero **navegar la plataforma con WCAG AA** para **poder inscribirme sin barreras** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Todo contenido es accesible vía teclado y ARIA.
2. Contrastes cumplen AA.
3. Formularios tienen labels y errores descriptivos.

---

### HU-015: Sesión y roles

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-015 |
| **Nombre** | Sesión y roles |
| **Descripción** | Como **usuario autenticado** quiero **iniciar sesión con SSO y tener permisos por rol** para **acceder a funciones correspondientes** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. SSO (p. ej., OAuth/IdP institucional).
2. Roles: Estudiante, Docente, Admin.
3. Sesiones expiran por inactividad con reautenticación.

---

## Épica F: Comunicación y colaboración

### HU-016: Comunicación con docentes

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-016 |
| **Nombre** | Comunicación con docentes |
| **Descripción** | Como **estudiante** quiero **enviar mensajes o consultas al docente del curso** para **resolver dudas antes de inscribirme o durante el curso** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Puedo enviar mensajes desde la vista del curso con mi identificación.
2. El docente recibe notificación y puede responder.
3. Se mantiene historial de conversaciones por curso.

---

### HU-017: Compartir horario

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-017 |
| **Nombre** | Compartir horario |
| **Descripción** | Como **estudiante** quiero **compartir mi horario planificado con amigos o asesores** para **coordinar actividades o recibir retroalimentación** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Genero un enlace público temporal de mi horario.
2. El enlace muestra solo información básica (cursos, horarios).
3. Puedo revocar el acceso cuando desee.

---

## Épica G: Análisis y recomendaciones

### HU-018: Historial académico integrado

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-018 |
| **Nombre** | Historial académico integrado |
| **Descripción** | Como **estudiante** quiero **ver mi progreso curricular y cursos pendientes** para **planificar mejor mi ruta académica** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Muestra créditos aprobados, pendientes y en curso.
2. Indica cursos obligatorios vs electivos faltantes.
3. Calcula créditos necesarios para graduación.

---

### HU-019: Recomendaciones de cursos

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-019 |
| **Nombre** | Recomendaciones de cursos |
| **Descripción** | Como **estudiante** quiero **recibir sugerencias de cursos basadas en mi historial** para **descubrir opciones relevantes que no había considerado** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Sugiere cursos según mi programa y semestre actual.
2. Considera prerrequisitos cumplidos y carga académica típica.
3. Incluye cursos populares entre estudiantes similares.

---

## Épica H: Integración y exportación

### HU-020: Integración con calendario personal

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-020 |
| **Nombre** | Integración con calendario personal |
| **Descripción** | Como **estudiante** quiero **exportar mi horario a Google Calendar/Outlook** para **tener toda mi agenda en un solo lugar** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Genero archivo .ics con todos mis cursos inscritos.
2. Incluye ubicaciones, docentes y detalles del curso.
3. Se actualiza automáticamente si hay cambios.

---

### HU-021: Reportes personalizados

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-021 |
| **Nombre** | Reportes personalizados |
| **Descripción** | Como **estudiante** quiero **generar reportes de mi carga académica y costos** para **presentar a padres, empleadores o para trámites** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Genero PDF con horario, cursos, créditos y costos.
2. Incluye información de contacto de docentes si autorizo.
3. Tiene formato oficial de la universidad.

---

## Épica I: Funcionalidades avanzadas del administrador

### HU-022: Análisis predictivo de demanda

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-022 |
| **Nombre** | Análisis predictivo de demanda |
| **Descripción** | Como **administrador académico** quiero **ver proyecciones de demanda de cursos** para **ajustar cupos y planificar ofertas futuras** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Muestra tendencias históricas de inscripción por curso.
2. Identifica cursos con alta demanda vs baja oferta.
3. Sugiere ajustes de cupos basados en patrones.

---

### HU-023: Gestión de excepciones

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-023 |
| **Nombre** | Gestión de excepciones |
| **Descripción** | Como **coordinador académico** quiero **aprobar excepciones a prerrequisitos de forma masiva** para **agilizar casos especiales durante inscripciones** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Veo solicitudes pendientes con justificación del estudiante.
2. Puedo aprobar/rechazar con comentarios.
3. Se registra auditoría de todas las decisiones.

---

## Épica J: Experiencia móvil y offline

### HU-024: Funcionalidad offline básica

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-024 |
| **Nombre** | Funcionalidad offline básica |
| **Descripción** | Como **estudiante** quiero **consultar mi horario sin conexión** para **acceder a información básica en cualquier momento** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. La app guarda mi horario actual en caché.
2. Muestra información básica sin internet.
3. Se sincroniza automáticamente al reconectar.

---

### HU-025: Notificaciones push móviles

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU-025 |
| **Nombre** | Notificaciones push móviles |
| **Descripción** | Como **estudiante** quiero **recibir notificaciones push en mi móvil** para **estar al tanto de cambios importantes inmediatamente** |
| **Wireframe** | 🔲 PENDIENTE |

#### Criterios de Aceptación

1. Recibo alertas de cupos liberados, cambios de horario.
2. Puedo configurar tipos de notificaciones que deseo.
3. Las notificaciones incluyen acciones rápidas cuando aplique.

---
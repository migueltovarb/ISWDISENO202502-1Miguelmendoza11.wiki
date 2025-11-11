# Escenarios de Calidad (EC) - Sistema de Inscripción Académica


## EC-01: Autenticación requerida para acceder

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-01 |
| **Atributo de Calidad** | Seguridad (RNF01) |
| **Escenario** | Un usuario intenta usar el sistema sin haber iniciado sesión |
| **Estímulo** | El usuario intenta acceder a cualquier funcionalidad del sistema sin credenciales |
| **Fuente del Estímulo** | Usuario no autenticado |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de autenticación y sistema de seguridad |
| **Respuesta** | El sistema bloquea el acceso y solicita que inicie sesión |
| **Medida de Respuesta** | • El usuario no puede realizar ninguna acción sin iniciar sesión<br>• El sistema muestra mensaje: "Debe iniciar sesión para continuar"<br>• El bloqueo ocurre inmediatamente<br>• Se registra el intento en el historial del sistema |

---

## EC-02: Tiempo de respuesta en búsqueda de cursos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-02 |
| **Atributo de Calidad** | Desempeño (RNF02) |
| **Escenario** | Un estudiante busca cursos disponibles usando filtros múltiples |
| **Estímulo** | El estudiante ingresa términos de búsqueda y aplica filtros (horario, créditos, modalidad) |
| **Fuente del Estímulo** | Estudiante autenticado |
| **Entorno** | Sistema operando con carga normal (100 usuarios concurrentes) |
| **Artefacto** | Motor de búsqueda y base de datos de cursos |
| **Respuesta** | El sistema retorna resultados filtrados y ordenados |
| **Medida de Respuesta** | • Los resultados se muestran en menos de 2 segundos<br>• Se despliegan todos los cursos que cumplen los criterios<br>• El conteo de resultados es preciso<br>• La interfaz permanece responsiva durante la búsqueda |

---

## EC-03: Disponibilidad del sistema durante inscripciones

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-03 |
| **Atributo de Calidad** | Disponibilidad (RNF03) |
| **Escenario** | Período de inscripciones con alta demanda simultánea |
| **Estímulo** | 1000+ estudiantes intentan acceder e inscribirse simultáneamente |
| **Fuente del Estímulo** | Múltiples estudiantes en horario pico de inscripción |
| **Entorno** | Primer día de inscripciones, carga máxima esperada |
| **Artefacto** | Infraestructura completa del sistema (servidores, balanceadores, BD) |
| **Respuesta** | El sistema mantiene servicio continuo sin interrupciones |
| **Medida de Respuesta** | • Disponibilidad del 99.9% durante el período crítico<br>• Tiempo máximo de inactividad: 5 minutos por mes<br>• No hay pérdida de datos de inscripciones<br>• Los usuarios reciben confirmación de todas las operaciones |

---

## EC-04: Integridad en validación de prerrequisitos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-04 |
| **Atributo de Calidad** | Integridad (RNF04) |
| **Escenario** | Un estudiante intenta inscribirse a un curso sin cumplir prerrequisitos |
| **Estímulo** | El estudiante selecciona un curso para el cual no ha aprobado los prerrequisitos |
| **Fuente del Estímulo** | Estudiante autenticado |
| **Entorno** | Sistema operando normalmente con historial académico cargado |
| **Artefacto** | Motor de validación de reglas académicas y base de datos de historial |
| **Respuesta** | El sistema impide la inscripción y muestra los prerrequisitos faltantes |
| **Medida de Respuesta** | • La validación ocurre en tiempo real (< 1 segundo)<br>• Se muestra lista exacta de prerrequisitos no cumplidos<br>• No se permite inscripción sin aprobación de coordinador<br>• El mensaje indica el proceso de solicitud de excepción |

---

## EC-05: Seguridad en transacciones de pago

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-05 |
| **Atributo de Calidad** | Seguridad (RNF01) |
| **Escenario** | Un estudiante realiza el pago de matrícula en línea |
| **Estímulo** | El estudiante confirma el pago y es redirigido a la pasarela de pagos |
| **Fuente del Estímulo** | Estudiante autenticado con inscripción pendiente de pago |
| **Entorno** | Sistema en operación normal con conexión a pasarela externa |
| **Artefacto** | Módulo de pagos, pasarela de pago externa y sistema de encriptación |
| **Respuesta** | El sistema procesa el pago de forma segura y actualiza el estado |
| **Medida de Respuesta** | • Todos los datos sensibles viajan encriptados (TLS 1.3)<br>• No se almacenan datos de tarjeta en el sistema<br>• Se registra auditoría completa de la transacción<br>• Confirmación enviada por correo en menos de 30 segundos |

---

## EC-06: Consistencia en asignación de cupos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-06 |
| **Atributo de Calidad** | Integridad/Consistencia (RNF04) |
| **Escenario** | Múltiples estudiantes intentan inscribirse al último cupo disponible simultáneamente |
| **Estímulo** | 10 estudiantes hacen clic en "inscribir" al mismo tiempo para un curso con 1 cupo |
| **Fuente del Estímulo** | Múltiples estudiantes autenticados |
| **Entorno** | Sistema con alta concurrencia en inscripciones |
| **Artefacto** | Motor de inscripción, control de concurrencia y base de datos |
| **Respuesta** | Solo un estudiante obtiene el cupo, los demás reciben opción de lista de espera |
| **Medida de Respuesta** | • Solo 1 inscripción exitosa, sin sobrecupo<br>• Los otros 9 reciben mensaje instantáneo de cupo agotado<br>• Se ofrece automáticamente unirse a lista de espera<br>• No hay inconsistencias en el conteo de cupos |

---

## EC-07: Accesibilidad para usuarios con discapacidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-07 |
| **Atributo de Calidad** | Accesibilidad (RNF05) |
| **Escenario** | Un usuario con lector de pantalla navega por el sistema |
| **Estímulo** | El usuario intenta buscar cursos, ver detalles e inscribirse usando solo teclado y lector |
| **Fuente del Estímulo** | Usuario con discapacidad visual |
| **Entorno** | Sistema en operación normal, usuario con tecnología asistiva |
| **Artefacto** | Interfaz de usuario completa y componentes interactivos |
| **Respuesta** | El sistema permite navegación completa y operación de todas las funciones |
| **Medida de Respuesta** | • Cumplimiento WCAG 2.1 nivel AA al 100%<br>• Todos los elementos tienen etiquetas ARIA apropiadas<br>• Navegación por teclado funciona en toda la aplicación<br>• Contraste de colores cumple ratio mínimo 4.5:1 |

---

## EC-08: Escalabilidad en períodos pico

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-08 |
| **Atributo de Calidad** | Escalabilidad (RNF06) |
| **Escenario** | Incremento súbito de usuarios durante apertura de inscripciones |
| **Estímulo** | El número de usuarios concurrentes pasa de 100 a 2000 en 5 minutos |
| **Fuente del Estímulo** | Estudiantes accediendo masivamente al inicio del período |
| **Entorno** | Primer minuto de apertura oficial de inscripciones |
| **Artefacto** | Infraestructura de servidores, balanceadores y bases de datos |
| **Respuesta** | El sistema escala automáticamente para manejar la carga adicional |
| **Medida de Respuesta** | • Los tiempos de respuesta aumentan máximo 50% (de 2 a 3 segundos)<br>• No hay errores por timeout o sobrecarga<br>• El auto-escalado se activa en menos de 2 minutos<br>• Todos los usuarios pueden completar sus inscripciones |

---

## EC-09: Recuperabilidad ante fallos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-09 |
| **Atributo de Calidad** | Confiabilidad/Recuperabilidad (RNF07) |
| **Escenario** | Fallo del servidor principal durante proceso de inscripción |
| **Estímulo** | El servidor principal de aplicación se cae inesperadamente |
| **Fuente del Estímulo** | Fallo de hardware o software en servidor |
| **Entorno** | Sistema en operación con múltiples usuarios activos |
| **Artefacto** | Sistema completo, servidor de respaldo y mecanismos de failover |
| **Respuesta** | El sistema se recupera automáticamente y preserva datos en proceso |
| **Medida de Respuesta** | • El failover ocurre en menos de 30 segundos<br>• No hay pérdida de inscripciones confirmadas<br>• Las transacciones en proceso se revierten o completan correctamente<br>• Los usuarios son notificados del estado de sus operaciones |

---

## EC-10: Usabilidad en dispositivos móviles

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-10 |
| **Atributo de Calidad** | Usabilidad (RNF08) |
| **Escenario** | Un estudiante utiliza la aplicación móvil para inscribirse |
| **Estímulo** | El estudiante accede desde smartphone con pantalla de 5 pulgadas |
| **Fuente del Estímulo** | Estudiante autenticado en dispositivo móvil |
| **Entorno** | Conexión móvil (4G) con ancho de banda variable |
| **Artefacto** | Aplicación móvil y diseño responsivo |
| **Respuesta** | La interfaz se adapta y todas las funciones son accesibles |
| **Medida de Respuesta** | • Todas las funciones disponibles en versión móvil<br>• Elementos táctiles tienen tamaño mínimo 44x44px<br>• El contenido es legible sin hacer zoom<br>• La navegación es intuitiva con menos de 3 toques para funciones clave |

---

## EC-11: Modificabilidad del sistema

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-11 |
| **Atributo de Calidad** | Modificabilidad (RNF09) |
| **Escenario** | Se requiere agregar un nuevo tipo de filtro de búsqueda |
| **Estímulo** | El departamento académico solicita filtrar por "tipo de evaluación" |
| **Fuente del Estímulo** | Solicitud de cambio del área académica |
| **Entorno** | Sistema en producción con usuarios activos |
| **Artefacto** | Módulo de búsqueda y filtros |
| **Respuesta** | El cambio se implementa sin afectar funcionalidad existente |
| **Medida de Respuesta** | • La modificación se completa en menos de 8 horas de desarrollo<br>• No requiere cambios en más de 3 componentes<br>• Las pruebas de regresión pasan al 100%<br>• El despliegue se realiza sin downtime |

---

## EC-12: Integridad de datos en lista de espera

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-12 |
| **Atributo de Calidad** | Integridad (RNF04) |
| **Escenario** | Se libera un cupo y debe asignarse según orden de lista de espera |
| **Estímulo** | Un estudiante cancela su inscripción liberando un cupo |
| **Fuente del Estímulo** | Estudiante inscrito realizando cancelación |
| **Entorno** | Sistema con lista de espera activa de 15 estudiantes |
| **Artefacto** | Motor de lista de espera y sistema de notificaciones |
| **Respuesta** | El sistema asigna el cupo al siguiente estudiante elegible automáticamente |
| **Medida de Respuesta** | • La asignación ocurre en menos de 5 segundos<br>• Se respeta estrictamente el orden de la lista<br>• Se validan prerrequisitos y conflictos antes de asignar<br>• El estudiante asignado recibe notificación inmediata |

---

## EC-13: Privacidad de datos personales

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-13 |
| **Atributo de Calidad** | Seguridad/Privacidad (RNF01) |
| **Escenario** | Un usuario intenta acceder a información de otro estudiante |
| **Estímulo** | Un estudiante intenta ver el horario o datos de inscripción de otro |
| **Fuente del Estímulo** | Estudiante autenticado intentando acceso no autorizado |
| **Entorno** | Sistema en operación normal |
| **Artefacto** | Sistema de control de acceso y autorización |
| **Respuesta** | El sistema bloquea el acceso y registra el intento |
| **Medida de Respuesta** | • Acceso denegado inmediatamente<br>• Se registra el intento en log de seguridad<br>• Mensaje: "No tiene permisos para acceder a esta información"<br>• Solo datos propios o públicos autorizados son visibles |

---

## EC-14: Portabilidad de datos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-14 |
| **Atributo de Calidad** | Portabilidad (RNF10) |
| **Escenario** | Un estudiante desea exportar su horario a calendario externo |
| **Estímulo** | El estudiante solicita exportar a Google Calendar o Outlook |
| **Fuente del Estímulo** | Estudiante autenticado con cursos inscritos |
| **Entorno** | Sistema en operación normal |
| **Artefacto** | Módulo de exportación y generación de archivos |
| **Respuesta** | El sistema genera archivo .ics compatible con calendarios externos |
| **Medida de Respuesta** | • El archivo se genera en menos de 3 segundos<br>• Incluye todos los cursos con horarios, ubicaciones y docentes<br>• El formato es compatible con Google Calendar, Outlook e iCal<br>• La descarga es exitosa en el primer intento |

---

## EC-15: Auditabilidad de operaciones críticas

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC-15 |
| **Atributo de Calidad** | Auditabilidad (RNF11) |
| **Escenario** | Se requiere auditar todas las inscripciones de un período |
| **Estímulo** | El administrador solicita reporte de auditoría de inscripciones |
| **Fuente del Estímulo** | Administrador académico |
| **Entorno** | Sistema después de finalizado período de inscripciones |
| **Artefacto** | Sistema de logs y módulo de auditoría |
| **Respuesta** | El sistema genera reporte completo con trazabilidad de todas las operaciones |
| **Medida de Respuesta** | • El reporte incluye: usuario, fecha/hora, acción, resultado<br>• Se pueden filtrar por estudiante, curso, fecha o tipo de operación<br>• Los logs son inmutables y firmados digitalmente<br>• El reporte se genera en menos de 30 segundos |

---

## Matriz de Atributos de Calidad

| ID | Atributo de Calidad | Prioridad | Historia(s) Relacionada(s) |
|----|---------------------|-----------|----------------------------|
| EC-01 | Seguridad | Alta | HU-015 |
| EC-02 | Desempeño | Alta | HU-001, HU-002 |
| EC-03 | Disponibilidad | Crítica | HU-005, HU-006 |
| EC-04 | Integridad | Crítica | HU-007 |
| EC-05 | Seguridad | Crítica | HU-009 |
| EC-06 | Consistencia | Crítica | HU-005, HU-006 |
| EC-07 | Accesibilidad | Alta | HU-014 |
| EC-08 | Escalabilidad | Alta | HU-005, HU-006 |
| EC-09 | Recuperabilidad | Alta | Todas |
| EC-10 | Usabilidad | Media | HU-024, HU-025 |
| EC-11 | Modificabilidad | Media | HU-013 |
| EC-12 | Integridad | Alta | HU-006 |
| EC-13 | Privacidad | Alta | HU-015 |
| EC-14 | Portabilidad | Baja | HU-020 |
| EC-15 | Auditabilidad | Media | HU-013 |

---
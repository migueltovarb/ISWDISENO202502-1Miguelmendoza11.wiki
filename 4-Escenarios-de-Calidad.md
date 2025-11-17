# Escenarios de Calidad

## EC-01: Autenticación requerida para acceder

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-01 |
| **Atributo de Calidad** | Seguridad (RNF06) |
| **Escenario** | Un usuario intenta usar el sistema sin haber iniciado sesión |
| **Estímulo** | El usuario intenta acceder a cualquier funcionalidad del sistema sin credenciales |
| **Fuente del Estímulo** | Usuario no autenticado |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de autenticación y sistema de seguridad |
| **Respuesta** | El sistema bloquea el acceso y solicita que inicie sesión |
| **Medida de Respuesta** | • El usuario no puede realizar ninguna acción sin iniciar sesión<br>• El sistema muestra mensaje: "Debe iniciar sesión para continuar"<br>• El bloqueo ocurre inmediatamente<br>• Se registra el intento en el historial del sistema |

---

## EC-02: Tiempo de respuesta en búsqueda de cursos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-02 |
| **Atributo de Calidad** | Rendimiento (RNF01) |
| **Escenario** | Un estudiante busca cursos usando filtros bajo condiciones normales |
| **Estímulo** | Estudiante realiza búsqueda con múltiples criterios (nombre, facultad, créditos) |
| **Fuente del Estímulo** | Estudiante autenticado |
| **Entorno** | Sistema con carga normal (menos de 500 usuarios concurrentes) |
| **Artefacto** | Módulo de búsqueda de cursos y base de datos |
| **Respuesta** | El sistema procesa la búsqueda y devuelve resultados paginados |
| **Medida de Respuesta** | • 95% de las búsquedas responden en ≤ 3 segundos<br>• Resultados mostrados con paginación de 20 cursos<br>• Mensaje de "cargando" visible durante procesamiento<br>• Timeout después de 10 segundos con mensaje de error |

---

## EC-03: Concurrencia durante inscripciones masivas

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-03 |
| **Atributo de Calidad** | Rendimiento (RNF02) |
| **Escenario** | Múltiples estudiantes intentan inscribirse simultáneamente durante apertura de inscripciones |
| **Estímulo** | 1000 estudiantes acceden al sistema simultáneamente para inscribirse |
| **Fuente del Estímulo** | Estudiantes durante período de alta demanda |
| **Entorno** | Apertura oficial del período de inscripciones |
| **Artefacto** | Sistema completo incluyendo servidores web y base de datos |
| **Respuesta** | El sistema mantiene funcionalidad completa para todos los usuarios |
| **Medida de Respuesta** | • Soporta 1000 usuarios concurrentes sin degradación<br>• 95% de inscripciones procesadas exitosamente<br>• Cola de espera automática si se excede capacidad<br>• Tiempos de respuesta ≤ 5 segundos durante picos |

---

## EC-04: Escalabilidad ante crecimiento de usuarios

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-04 |
| **Atributo de Calidad** | Escalabilidad (RNF03) |
| **Escenario** | La universidad aumenta su matrícula en 50% para el próximo semestre |
| **Estímulo** | Incremento del 50% en número de usuarios activos del sistema |
| **Fuente del Estímulo** | Crecimiento institucional de la universidad |
| **Entorno** | Operación normal con mayor carga de usuarios |
| **Artefacto** | Infraestructura completa del sistema |
| **Respuesta** | El sistema escala automáticamente para manejar la carga adicional |
| **Medida de Respuesta** | • Maneja aumento del 50% sin modificaciones arquitectónicas<br>• Tiempos de respuesta se mantienen dentro de límites establecidos<br>• Escalamiento automático de recursos en menos de 5 minutos<br>• Disponibilidad del sistema se mantiene ≥ 99.5% |

---

## EC-05: Transmisión segura de datos personales

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-05 |
| **Atributo de Calidad** | Seguridad (RNF04) |
| **Escenario** | Un estudiante envía datos personales durante el proceso de registro |
| **Estímulo** | Estudiante completa formulario de registro con información personal y académica |
| **Fuente del Estímulo** | Estudiante nuevo registrándose en el sistema |
| **Entorno** | Transmisión de datos a través de internet público |
| **Artefacto** | Sistema de comunicaciones y módulo de registro |
| **Respuesta** | Los datos son transmitidos usando protocolos de cifrado seguros |
| **Medida de Respuesta** | • 100% de transmisiones usan HTTPS/TLS 1.3<br>• Certificados SSL válidos y actualizados<br>• Datos encriptados en tránsito con AES-256<br>• Verificación de integridad de datos al recibir |

---

## EC-06: Cumplimiento de derecho al olvido

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-06 |
| **Atributo de Calidad** | Seguridad (RNF05) |
| **Escenario** | Un ex-estudiante solicita la eliminación completa de sus datos personales |
| **Estímulo** | Ex-estudiante envía solicitud formal de eliminación de datos según GDPR |
| **Fuente del Estímulo** | Ex-estudiante ejerciendo derecho al olvido |
| **Entorno** | Sistema en operación normal con solicitud de eliminación |
| **Artefacto** | Sistema de gestión de datos personales y base de datos |
| **Respuesta** | El sistema elimina todos los datos personales según normativas |
| **Medida de Respuesta** | • Datos personales eliminados completamente en ≤ 30 días<br>• Confirmación por escrito enviada al solicitante<br>• Logs de eliminación generados para auditoría<br>• Solo se conservan datos requeridos por ley |

---

## EC-07: Bloqueo por intentos de acceso fallidos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-07 |
| **Atributo de Calidad** | Seguridad (RNF06) |
| **Escenario** | Un usuario intenta acceder múltiples veces con credenciales incorrectas |
| **Estímulo** | Usuario ingresa contraseña incorrecta 5 veces consecutivas |
| **Fuente del Estímulo** | Usuario con credenciales incorrectas o atacante |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de autenticación y sistema de seguridad |
| **Respuesta** | El sistema bloquea temporalmente la cuenta |
| **Medida de Respuesta** | • Cuenta bloqueada automáticamente por 15 minutos<br>• Notificación por email al propietario de la cuenta<br>• Registro del incidente en logs de seguridad<br>• Mensaje claro sobre el tiempo de bloqueo |

---

## EC-08: Recuperación ante falla de servidor

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-08 |
| **Atributo de Calidad** | Disponibilidad (RNF07) |
| **Escenario** | El servidor principal falla durante horario académico |
| **Estímulo** | Falla completa de hardware del servidor principal |
| **Fuente del Estímulo** | Falla de hardware no programada |
| **Entorno** | Horario académico pico (6AM-10PM) con usuarios activos |
| **Artefacto** | Sistema completo y infraestructura de respaldo |
| **Respuesta** | El sistema se recupera usando mecanismos de tolerancia a fallos |
| **Medida de Respuesta** | • Disponibilidad del 99.5% mantenida durante horarios académicos<br>• Tiempo de recuperación ≤ 5 minutos usando servidor de respaldo<br>• Notificación automática al equipo técnico<br>• Sin pérdida de datos durante la transición |

---

## EC-09: Recuperación de datos desde respaldos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-09 |
| **Atributo de Calidad** | Disponibilidad (RNF08) |
| **Escenario** | Pérdida completa de datos por falla catastrófica del servidor |
| **Estímulo** | Falla del disco duro principal con corrupción total de datos |
| **Fuente del Estímulo** | Falla crítica de hardware en servidor de base de datos |
| **Entorno** | Emergencia con pérdida total de datos primarios |
| **Artefacto** | Base de datos principal y sistema de respaldos |
| **Respuesta** | El sistema se recupera completamente usando respaldos automáticos |
| **Medida de Respuesta** | • Recuperación completa en ≤ 4 horas usando respaldos diarios<br>• Pérdida máxima de 24 horas de datos<br>• Integridad de datos verificada tras recuperación<br>• Sistema operativo completamente funcional post-recuperación |

---

## EC-10: Facilidad de uso para usuario nuevo

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-10 |
| **Atributo de Calidad** | Usabilidad (RNF09) |
| **Escenario** | Un estudiante de primer semestre usa el sistema por primera vez |
| **Estímulo** | Estudiante intenta inscribirse en cursos sin experiencia previa con el sistema |
| **Fuente del Estímulo** | Estudiante nuevo sin entrenamiento previo |
| **Entorno** | Primera vez usando el sistema durante período de inscripciones |
| **Artefacto** | Interfaz de usuario completa del estudiante |
| **Respuesta** | El usuario completa la inscripción exitosamente sin ayuda externa |
| **Medida de Respuesta** | • Inscripción completada en máximo 3 clics principales<br>• 90% de usuarios nuevos completan proceso en ≤ 10 minutos<br>• Elementos de navegación intuitivos y claramente etiquetados<br>• Mensajes de ayuda contextual disponibles |

---

## EC-11: Accesibilidad para usuarios con discapacidad

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-11 |
| **Atributo de Calidad** | Usabilidad (RNF10) |
| **Escenario** | Un estudiante con discapacidad visual navega el sistema usando lector de pantalla |
| **Estímulo** | Estudiante utiliza software lector de pantalla para consultar horarios de cursos |
| **Fuente del Estímulo** | Estudiante con discapacidad visual usando tecnología asistiva |
| **Entorno** | Uso normal del sistema con herramientas de accesibilidad |
| **Artefacto** | Interfaz web completa y elementos de accesibilidad |
| **Respuesta** | El sistema es completamente navegable y funcional con lector de pantalla |
| **Medida de Respuesta** | • 100% cumplimiento con estándares WCAG 2.1 nivel AA<br>• Navegación completa por teclado sin necesidad de mouse<br>• Etiquetas alt descriptivas en todas las imágenes<br>• Contraste de colores con ratio mínimo 4.5:1 |

---

## EC-12: Compatibilidad cross-browser

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-12 |
| **Atributo de Calidad** | Usabilidad (RNF11) |
| **Escenario** | Usuarios acceden al sistema desde diferentes navegadores web |
| **Estímulo** | Estudiantes y administradores usan Chrome, Firefox, Safari y Edge para acceder |
| **Fuente del Estímulo** | Usuarios con preferencias diversas de navegador |
| **Entorno** | Navegadores en versiones actuales y 2 versiones anteriores |
| **Artefacto** | Aplicación web completa |
| **Respuesta** | El sistema funciona consistentemente en todos los navegadores soportados |
| **Medida de Respuesta** | • 100% de funcionalidades disponibles en todos los navegadores soportados<br>• Interfaz visual consistente entre navegadores<br>• Tiempos de carga similares independiente del navegador<br>• Pruebas automatizadas ejecutadas en todos los navegadores |

---

## EC-13: Adaptabilidad a dispositivos móviles

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-13 |
| **Atributo de Calidad** | Usabilidad (RNF12) |
| **Escenario** | Un estudiante consulta horarios desde su teléfono móvil |
| **Estímulo** | Estudiante accede al sistema desde dispositivo móvil con pantalla de 375px |
| **Fuente del Estímulo** | Estudiante usando dispositivo móvil |
| **Entorno** | Acceso móvil en condiciones normales de uso |
| **Artefacto** | Interfaz web responsiva |
| **Respuesta** | El sistema se adapta automáticamente al tamaño de pantalla |
| **Medida de Respuesta** | • Funcionalidad completa en dispositivos desde 320px hasta 4K<br>• Elementos táctiles de mínimo 44px para fácil interacción<br>• Menús y navegación optimizados para pantalla táctil<br>• Carga optimizada para conexiones móviles |

---

## EC-14: Comprensión de arquitectura por nuevo desarrollador

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-14 |
| **Atributo de Calidad** | Mantenibilidad (RNF13) |
| **Escenario** | Un desarrollador nuevo se incorpora al equipo de desarrollo |
| **Estímulo** | Desarrollador necesita entender la arquitectura para implementar nueva funcionalidad |
| **Fuente del Estímulo** | Nuevo miembro del equipo de desarrollo |
| **Entorno** | Ambiente de desarrollo con documentación disponible |
| **Artefacto** | Código fuente, documentación técnica y diagramas de arquitectura |
| **Respuesta** | El desarrollador comprende la arquitectura usando solo la documentación |
| **Medida de Respuesta** | • Implementa funcionalidad simple en 2 días usando solo documentación<br>• Documentación técnica completa y actualizada disponible<br>• Diagramas de arquitectura claros y comprensibles<br>• Comentarios en código para funciones complejas |

---

## EC-15: Actualización modular sin impacto

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-15 |
| **Atributo de Calidad** | Mantenibilidad (RNF14) |
| **Escenario** | Se requiere actualizar la integración con nueva pasarela de pagos |
| **Estímulo** | Equipo de desarrollo actualiza módulo de pagos con nueva funcionalidad |
| **Fuente del Estímulo** | Requerimiento de actualización de integración externa |
| **Entorno** | Sistema en producción con usuarios activos |
| **Artefacto** | Módulo de pagos y arquitectura modular del sistema |
| **Respuesta** | El módulo se actualiza sin afectar el funcionamiento de otros componentes |
| **Medida de Respuesta** | • Actualización completada sin impacto en otros módulos<br>• Deployment sin tiempo de inactividad<br>• Rollback disponible en caso de problemas<br>• Pruebas unitarias de módulo pasan al 100% |

---

## EC-16: Diagnóstico rápido usando logs

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | EC-16 |
| **Atributo de Calidad** | Mantenibilidad (RNF15) |
| **Escenario** | Un estudiante reporta error durante proceso de inscripción |
| **Estímulo** | Administrador del sistema necesita investigar la causa de un error reportado |
| **Fuente del Estímulo** | Administrador de sistemas investigando incidente |
| **Entorno** | Post-incidente con necesidad de diagnóstico rápido |
| **Artefacto** | Sistema de logging y herramientas de monitoreo |
| **Respuesta** | Los logs permiten identificar la causa exacta del problema |
| **Medida de Respuesta** | • Error identificado y diagnosticado en ≤ 15 minutos<br>• Logs estructurados con niveles apropiados (ERROR, WARN, INFO)<br>• Información de contexto suficiente para reproducir el problema<br>• Búsqueda eficiente en logs centralizados |
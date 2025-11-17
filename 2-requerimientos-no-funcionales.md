## Requerimientos No Funcionales

### RNF-01: Tiempo de respuesta

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-01 |
| **Nombre** | Tiempo de respuesta |
| **Categoría** | Rendimiento |
| **Descripción** | El sistema debe responder a consultas de usuarios en máximo 3 segundos bajo condiciones normales de operación, incluyendo búsquedas, consultas de horarios y operaciones de inscripción. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • 95% de las consultas responden en ≤ 3 segundos<br>• Búsquedas complejas no exceden 5 segundos<br>• Operaciones críticas (inscripción) responden en ≤ 2 segundos<br>• Tiempo de carga inicial de página ≤ 4 segundos<br>• Medición continua con alertas automáticas |

---

### RNF-02: Concurrencia

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-02 |
| **Nombre** | Concurrencia |
| **Categoría** | Rendimiento |
| **Descripción** | El sistema debe soportar al menos 1000 usuarios simultáneos durante períodos de alta demanda como apertura de inscripciones, manteniendo funcionalidad completa y tiempos de respuesta aceptables. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Soporte garantizado para 1000 usuarios concurrentes<br>• Degradación controlada con más de 1500 usuarios<br>• Cola de espera automática durante picos de 2000+ usuarios<br>• Monitoreo en tiempo real de carga del sistema<br>• Pruebas de carga regulares documentadas |

---

### RNF-03: Escalabilidad

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-03 |
| **Nombre** | Escalabilidad |
| **Categoría** | Rendimiento |
| **Descripción** | La plataforma debe poder escalar horizontalmente para manejar aumentos del 50% en la carga de usuarios y datos sin requerir modificaciones arquitectónicas significativas. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Arquitectura que soporte escalamiento horizontal<br>• Balanceadores de carga configurados<br>• Base de datos con capacidad de réplicas<br>• Contenedores o microservicios para fácil escalamiento<br>• Plan de escalamiento documentado y probado |

---

### RNF-04: Cifrado de datos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-04 |
| **Nombre** | Cifrado de datos |
| **Categoría** | Seguridad |
| **Descripción** | Toda información sensible debe transmitirse usando protocolos seguros (HTTPS/TLS 1.3) y almacenarse encriptada en base de datos, especialmente datos personales, académicos y de pago. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • HTTPS obligatorio en todas las comunicaciones<br>• TLS 1.3 como estándar mínimo<br>• Cifrado AES-256 para datos en reposo<br>• Certificados SSL válidos y renovación automática<br>• Auditorías de seguridad regulares documentadas |

---

### RNF-05: Protección de datos personales

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-05 |
| **Nombre** | Protección de datos personales |
| **Categoría** | Seguridad |
| **Descripción** | El sistema debe cumplir con normativas de protección de datos (GDPR, LOPD) implementando consentimientos explícitos, derecho al olvido y políticas de retención de datos. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Consentimientos explícitos para tratamiento de datos<br>• Funcionalidad de exportación y eliminación de datos personales<br>• Políticas de retención configurables por tipo de dato<br>• Logs de acceso y modificación de datos personales<br>• Cumplimiento verificable con auditorías externas |

---

### RNF-06: Autenticación segura

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-06 |
| **Nombre** | Autenticación segura |
| **Categoría** | Seguridad |
| **Descripción** | Implementación de políticas de contraseñas seguras, autenticación de dos factores opcional, y medidas contra ataques de fuerza bruta y suplantación de identidad. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Políticas de contraseña: mínimo 8 caracteres, mayúsculas, números<br>• 2FA opcional via SMS o aplicación autenticadora<br>• Bloqueo tras 5 intentos fallidos por 15 minutos<br>• Detección de patrones de ataques automatizados<br>• Notificación de accesos desde nuevos dispositivos |

---

### RNF-07: Disponibilidad del sistema

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-07 |
| **Nombre** | Disponibilidad del sistema |
| **Categoría** | Disponibilidad |
| **Descripción** | El sistema debe mantener 99.5% de disponibilidad durante horarios académicos (6AM-10PM), con tolerancia a fallos y recuperación automática ante interrupciones menores. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • 99.5% uptime medido mensualmente<br>• Tiempo máximo de downtime: 4 horas por mes<br>• Recuperación automática ante fallos menores<br>• Mantenimientos programados fuera de horario académico<br>• Monitoreo 24/7 con alertas automáticas |

---

### RNF-08: Respaldos

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-08 |
| **Nombre** | Respaldos |
| **Categoría** | Disponibilidad |
| **Descripción** | Se deben realizar respaldos automáticos diarios de la base de datos con retención de 30 días, respaldos semanales con retención de 6 meses, y procedimientos de recuperación probados regularmente. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Respaldos automáticos diarios a las 2AM<br>• Respaldos incrementales cada 6 horas durante horarios críticos<br>• Almacenamiento en ubicación geográfica diferente<br>• Pruebas de recuperación mensuales documentadas<br>• RTO (Recovery Time Objective) ≤ 4 horas |

---

### RNF-09: Interfaz intuitiva

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-09 |
| **Nombre** | Interfaz intuitiva |
| **Categoría** | Usabilidad |
| **Descripción** | La interfaz debe ser fácil de usar para usuarios con conocimientos básicos de informática, siguiendo principios de UX y permitiendo completar tareas principales en máximo 3 clics. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Tareas principales completables en ≤ 3 clics<br>• Navegación consistente en todas las secciones<br>• Mensajes de error claros y orientación para solucionarlos<br>• Pruebas de usabilidad con usuarios reales<br>• Tiempo promedio de aprendizaje ≤ 30 minutos |

---

### RNF-10: Accesibilidad

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-10 |
| **Nombre** | Accesibilidad |
| **Categoría** | Usabilidad |
| **Descripción** | El sistema debe cumplir estándares de accesibilidad web WCAG 2.1 nivel AA para garantizar usabilidad por personas con discapacidades, incluyendo navegación por teclado y compatibilidad con lectores de pantalla. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Cumplimiento verificable con WCAG 2.1 AA<br>• Navegación completa mediante teclado<br>• Compatibilidad con lectores de pantalla principales<br>• Contraste de colores adecuado (ratio 4.5:1 mínimo)<br>• Pruebas con usuarios con discapacidades documentadas |

---

### RNF-11: Compatibilidad

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-11 |
| **Nombre** | Compatibilidad |
| **Categoría** | Usabilidad |
| **Descripción** | La plataforma debe funcionar correctamente en los navegadores web principales (Chrome, Firefox, Safari, Edge) en sus versiones más recientes y al menos 2 versiones anteriores. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Funcionalidad completa en Chrome, Firefox, Safari, Edge<br>• Soporte para versiones actuales y 2 anteriores<br>• Graceful degradation en navegadores no soportados<br>• Pruebas automatizadas cross-browser<br>• Advertencias claras sobre navegadores no compatibles |

---

### RNF-12: Responsividad

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-12 |
| **Nombre** | Responsividad |
| **Categoría** | Usabilidad |
| **Descripción** | El sistema debe ser completamente funcional en dispositivos móviles y tablets, adaptando la interfaz automáticamente a diferentes tamaños de pantalla manteniendo usabilidad óptima. |
| **Prioridad** | Alta |
| **Criterios de Aceptación** | • Diseño responsive para pantallas 320px-4K<br>• Funcionalidad completa en dispositivos móviles y tablets<br>• Elementos tactiles de tamaño adecuado (mín 44px)<br>• Carga optimizada para conexiones móviles<br>• Pruebas en dispositivos físicos representativos |

---

### RNF-13: Documentación

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-13 |
| **Nombre** | Documentación |
| **Categoría** | Mantenibilidad |
| **Descripción** | El código, arquitectura del sistema y procedimientos operativos deben estar completamente documentados para facilitar mantenimiento, actualizaciones y transferencia de conocimiento entre equipos. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Documentación técnica completa y actualizada<br>• Comentarios en código para funciones complejas<br>• Diagramas de arquitectura y flujos de datos<br>• Manuales de usuario y administración<br>• Documentación de APIs con ejemplos |

---

### RNF-14: Modularidad

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-14 |
| **Nombre** | Modularidad |
| **Categoría** | Mantenibilidad |
| **Descripción** | El sistema debe tener una arquitectura modular que permita actualizaciones, mantenimiento y extensiones de funcionalidad sin afectar otros componentes del sistema. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Arquitectura basada en módulos o microservicios<br>• Acoplamiento bajo entre componentes<br>• APIs bien definidas entre módulos<br>• Posibilidad de actualizar módulos independientemente<br>• Pruebas unitarias por módulo ≥ 80% cobertura |

---

### RNF-15: Logs del sistema

| **Atributo** | **Descripción** |
|--------------|-----------------|
| **Identificador** | RNF-15 |
| **Nombre** | Logs del sistema |
| **Categoría** | Mantenibilidad |
| **Descripción** | El sistema debe generar logs detallados de todas las operaciones importantes para monitoreo, auditoría y resolución de problemas, con diferentes niveles de logging y rotación automática. |
| **Prioridad** | Media |
| **Criterios de Aceptación** | • Logs estructurados con niveles: ERROR, WARN, INFO, DEBUG<br>• Registro de todas las operaciones de inscripción y cambios<br>• Rotación automática de logs por tamaño y fecha<br>• Centralización de logs para análisis<br>• Retención configurable según criticidad |
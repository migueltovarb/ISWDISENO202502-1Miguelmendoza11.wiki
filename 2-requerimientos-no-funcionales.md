

## RNF-1: Rendimiento del sistema

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-1 |
| **Nombre** | Rendimiento del sistema |
| **Categoría** | Rendimiento |
| **Descripción** | El sistema debe responder a consultas de búsqueda y filtrado de cursos en menos de 2 segundos para el 95% de las peticiones, y soportar al menos 5,000 usuarios concurrentes durante períodos pico de inscripción sin degradación significativa del servicio. |
| **Prioridad** | Crítica |
| **Métricas** | • Latencia p95 de búsqueda ≤ 2s<br>• Latencia p99 de búsqueda ≤ 4s<br>• Throughput mínimo: 5,000 usuarios concurrentes<br>• Degradación de rendimiento < 20% bajo carga pico<br>• Tiempo de respuesta promedio ≤ 1s |
| **Criterios de Verificación** | • Pruebas de carga con JMeter o Gatling<br>• Monitoreo de latencias con APM (Application Performance Monitoring)<br>• Simulación de 5,000+ usuarios concurrentes<br>• Medición de percentiles p95 y p99 |
| **Escenarios Relacionados** | EC02, EC03 |

---

## RNF-2: Disponibilidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-2 |
| **Nombre** | Disponibilidad |
| **Categoría** | Disponibilidad |
| **Descripción** | El sistema debe mantener una disponibilidad del 99.5% durante períodos de inscripción activa y 99% durante el resto del año académico, con ventanas de mantenimiento programadas fuera de horarios críticos. |
| **Prioridad** | Crítica |
| **Métricas** | • Uptime durante inscripción: ≥ 99.5% (máximo 3.6 horas downtime/mes)<br>• Uptime resto del año: ≥ 99% (máximo 7.2 horas downtime/mes)<br>• MTBF (Mean Time Between Failures) ≥ 720 horas<br>• MTTR (Mean Time To Repair) ≤ 2 horas<br>• Ventanas de mantenimiento: solo fuera de 6am-11pm |
| **Criterios de Verificación** | • Monitoreo 24/7 con herramientas de uptime<br>• Alertas automáticas ante caídas<br>• Registro de incidentes y tiempos de resolución<br>• Reportes mensuales de disponibilidad |
| **Escenarios Relacionados** | EC05 |

---

## RNF-3: Escalabilidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-3 |
| **Nombre** | Escalabilidad |
| **Categoría** | Escalabilidad |
| **Descripción** | El sistema debe ser capaz de escalar horizontalmente para manejar aumentos de carga durante períodos de inscripción masiva, soportando hasta 10,000 usuarios concurrentes sin necesidad de rediseño arquitectónico. |
| **Prioridad** | Alta |
| **Métricas** | • Capacidad máxima: 10,000 usuarios concurrentes<br>• Tiempo de escalado automático: ≤ 5 minutos<br>• Eficiencia de escalado: lineal hasta 10x carga base<br>• Tasa de error durante escalado: < 2%<br>• Arquitectura stateless para escalado horizontal |
| **Criterios de Verificación** | • Pruebas de escalabilidad progresiva<br>• Validación de auto-scaling en cloud<br>• Medición de degradación durante escalado<br>• Verificación de arquitectura stateless |
| **Escenarios Relacionados** | EC04 |

---

## RNF-4: Seguridad de datos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-4 |
| **Nombre** | Seguridad de datos |
| **Categoría** | Seguridad |
| **Descripción** | El sistema debe implementar encriptación TLS 1.3 para datos en tránsito, encriptación AES-256 para datos sensibles en reposo, y cumplir con estándares de protección de datos personales según normativa local vigente. |
| **Prioridad** | Crítica |
| **Métricas** | • Encriptación en tránsito: TLS 1.3<br>• Encriptación en reposo: AES-256<br>• Cumplimiento: GDPR, LOPD o normativa local<br>• Rotación de claves: cada 90 días<br>• Auditorías de seguridad: trimestrales<br>• Vulnerabilidades críticas: 0 |
| **Criterios de Verificación** | • Escaneo de vulnerabilidades con OWASP ZAP<br>• Auditorías de seguridad externas<br>• Verificación de certificados SSL/TLS<br>• Pruebas de penetración anuales<br>• Cumplimiento de checklist de seguridad |
| **Escenarios Relacionados** | EC01, EC07, EC08 |

---

## RNF-5: Usabilidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-5 |
| **Nombre** | Usabilidad |
| **Categoría** | Usabilidad |
| **Descripción** | El sistema debe ser intuitivo para usuarios sin capacitación previa, con un tiempo máximo de 5 minutos para que un estudiante nuevo complete su primera inscripción, y proporcionar retroalimentación clara en menos de 1 segundo para cada acción del usuario. |
| **Prioridad** | Alta |
| **Métricas** | • Tiempo de primera inscripción: ≤ 5 minutos<br>• Tiempo de respuesta UI: ≤ 1s<br>• Tasa de éxito en primera inscripción: ≥ 95%<br>• Tasa de abandono: ≤ 10%<br>• SUS (System Usability Scale): ≥ 80<br>• Clics promedio para inscripción: ≤ 10 |
| **Criterios de Verificación** | • Pruebas de usabilidad con usuarios reales<br>• Encuestas SUS post-uso<br>• Análisis de flujos de usuario (analytics)<br>• Medición de tasas de abandono<br>• Pruebas A/B de interfaces |
| **Escenarios Relacionados** | EC10 |

---

## RNF-6: Compatibilidad multiplataforma

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-6 |
| **Nombre** | Compatibilidad multiplataforma |
| **Categoría** | Compatibilidad |
| **Descripción** | El sistema debe funcionar correctamente en navegadores modernos (Chrome, Firefox, Safari, Edge - últimas 2 versiones), dispositivos móviles iOS 14+ y Android 10+, y adaptarse responsivamente a resoluciones desde 320px hasta 4K. |
| **Prioridad** | Alta |
| **Métricas** | • Navegadores soportados: Chrome, Firefox, Safari, Edge (últimas 2 versiones)<br>• Móviles: iOS 14+, Android 10+<br>• Resoluciones: 320px - 3840px (4K)<br>• Tasa de compatibilidad: 100% en navegadores soportados<br>• Tiempo de carga móvil: ≤ 3s en 4G |
| **Criterios de Verificación** | • Pruebas en BrowserStack o similar<br>• Validación responsive en múltiples dispositivos<br>• Pruebas de rendimiento móvil con Lighthouse<br>• Verificación de funcionalidad en cada plataforma |
| **Escenarios Relacionados** | — |

---

## RNF-7: Mantenibilidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-7 |
| **Nombre** | Mantenibilidad |
| **Categoría** | Mantenibilidad |
| **Descripción** | El código del sistema debe seguir estándares de desarrollo establecidos (Clean Code, SOLID), mantener cobertura de pruebas unitarias superior al 80%, y estar documentado con comentarios y documentación técnica actualizada. |
| **Prioridad** | Media |
| **Métricas** | • Cobertura de pruebas unitarias: ≥ 80%<br>• Cobertura de pruebas de integración: ≥ 60%<br>• Complejidad ciclomática: ≤ 10 por función<br>• Deuda técnica: ≤ 5% del tiempo de desarrollo<br>• Documentación: 100% de APIs públicas<br>• Code smells críticos: 0 |
| **Criterios de Verificación** | • Análisis estático con SonarQube<br>• Revisiones de código (code reviews)<br>• Medición de cobertura con herramientas CI/CD<br>• Auditorías de documentación<br>• Métricas de complejidad |
| **Escenarios Relacionados** | — |

---

## RNF-8: Integridad de datos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-8 |
| **Nombre** | Integridad de datos |
| **Categoría** | Integridad |
| **Descripción** | El sistema debe garantizar consistencia transaccional en operaciones críticas (inscripciones, pagos), implementar respaldos automáticos diarios con retención de 30 días, y mantener auditoría completa de todas las transacciones académicas y financieras. |
| **Prioridad** | Crítica |
| **Métricas** | • Tasa de overbooking: 0%<br>• Consistencia transaccional: 100% (ACID)<br>• Frecuencia de backups: diaria<br>• Retención de backups: 30 días<br>• RPO (Recovery Point Objective): 1 hora<br>• Auditoría: 100% de transacciones críticas<br>• Retención de auditoría: 12 meses |
| **Criterios de Verificación** | • Pruebas de concurrencia y race conditions<br>• Validación de backups con restauraciones de prueba<br>• Auditorías de integridad referencial<br>• Verificación de logs de auditoría<br>• Pruebas de rollback transaccional |
| **Escenarios Relacionados** | EC06, EC13 |

---

## RNF-9: Interoperabilidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-9 |
| **Nombre** | Interoperabilidad |
| **Categoría** | Interoperabilidad |
| **Descripción** | El sistema debe exponer APIs RESTful documentadas con OpenAPI/Swagger para integración con sistemas institucionales existentes (ERP académico, sistema financiero, directorio de usuarios), y soportar formatos estándar de intercambio (JSON, XML, CSV, iCalendar). |
| **Prioridad** | Alta |
| **Métricas** | • APIs documentadas: 100% con OpenAPI 3.0<br>• Formatos soportados: JSON, XML, CSV, iCalendar (RFC 5545)<br>• Versionado de API: semántico (semver)<br>• Tiempo de respuesta API: p95 ≤ 500ms<br>• Tasa de error API: < 1%<br>• Integraciones activas: ERP, financiero, IdP |
| **Criterios de Verificación** | • Validación de documentación OpenAPI<br>• Pruebas de integración con sistemas externos<br>• Verificación de formatos de salida<br>• Pruebas de compatibilidad de versiones<br>• Monitoreo de uso de APIs |
| **Escenarios Relacionados** | — |

---

## RNF-10: Recuperación ante desastres

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | RNF-10 |
| **Nombre** | Recuperación ante desastres |
| **Categoría** | Recuperación |
| **Descripción** | El sistema debe contar con plan de recuperación ante desastres (DRP) con RTO (Recovery Time Objective) de 4 horas y RPO (Recovery Point Objective) de 1 hora, incluyendo réplicas geográficamente distribuidas y procedimientos documentados de restauración. |
| **Prioridad** | Alta |
| **Métricas** | • RTO (Recovery Time Objective): ≤ 4 horas<br>• RPO (Recovery Point Objective): ≤ 1 hora<br>• Réplicas geográficas: mínimo 2 regiones<br>• Frecuencia de pruebas DRP: semestral<br>• Tiempo de failover: ≤ 15 minutos<br>• Documentación DRP: actualizada trimestralmente |
| **Criterios de Verificación** | • Simulacros de desastre semestrales<br>• Pruebas de failover automático<br>• Validación de réplicas geográficas<br>• Auditoría de procedimientos DRP<br>• Medición de tiempos de recuperación |
| **Escenarios Relacionados** | — |

---

## Resumen por Categoría

| Categoría | Cantidad de RNF | Prioridad Dominante |
|-----------|-----------------|---------------------|
| Rendimiento | 1 | Crítica |
| Disponibilidad | 1 | Crítica |
| Escalabilidad | 1 | Alta |
| Seguridad | 1 | Crítica |
| Usabilidad | 1 | Alta |
| Compatibilidad | 1 | Alta |
| Mantenibilidad | 1 | Media |
| Integridad | 1 | Crítica |
| Interoperabilidad | 1 | Alta |
| Recuperación | 1 | Alta |
| **Total** | **10** | — |

---

## Métricas Clave

| Métrica | Valor Objetivo | RNF Relacionado |
|---------|----------------|-----------------|
| Latencia p95 | ≤ 2s | RNF-1 |
| Uptime (inscripción) | ≥ 99.5% | RNF-2 |
| Usuarios concurrentes | 10,000 | RNF-3 |
| Encriptación | TLS 1.3 + AES-256 | RNF-4 |
| Tiempo primera inscripción | ≤ 5 min | RNF-5 |
| Cobertura de pruebas | ≥ 80% | RNF-7 |
| Tasa de overbooking | 0% | RNF-8 |
| RTO | ≤ 4 horas | RNF-10 |
| RPO | ≤ 1 hora | RNF-10 |

---


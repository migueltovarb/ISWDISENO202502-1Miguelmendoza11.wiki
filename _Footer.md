# Proyecto Final - Diseño de Software

## Tabla de Contenidos
- [Escenarios de Calidad (EC)](#escenarios-de-calidad-ec)
- [Historias de Usuario (HU)](#historias-de-usuario-hu)
- [Requisitos No Funcionales](#requisitos-no-funcionales)
- [Diagrama de Arquitectura](#diagrama-de-arquitectura)

---

## Escenarios de Calidad (EC)

### EC01: Autenticación requerida para acceder

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC01 |
| **Atributo de Calidad** | Seguridad (RNF01) |
| **Escenario** | El usuario intenta usar el sistema sin haber iniciado sesión |
| **Estímulo** | El usuario intenta acceder a cualquier funcionalidad del sistema sin credenciales |
| **Fuente del Estímulo** | Usuario no autenticado |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de autenticación y sistema de seguridad |
| **Respuesta** | El sistema bloquea el acceso y solicita que inicie sesión |
| **Medida de Respuesta** | • El usuario no puede realizar ninguna acción sin iniciar sesión<br>• El sistema muestra mensaje: "Debe iniciar sesión para continuar"<br>• El bloqueo ocurre inmediatamente<br>• Se registra el intento en el historial del sistema |

---

## Historias de Usuario (HU)

### HU001: Registrar datos básicos del visitante

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU001 |
| **Nombre** | Registrar datos básicos del visitante |
| **Descripción** | Como recepcionista quiero **registrar los datos personales de un visitante** (nombre, identificación, foto, empresa, motivo de visita) para identificarlo correctamente y mantener un registro completo de quién ingresa al edificio. |
| **Wireframe** | *(Incluir imagen o enlace al wireframe)* |
| **Criterios de Aceptación** | 1. El campo de Nombre Completo no puede estar vacío.<br>2. El número de Número de Identificación no puede estar vacío y debe ser único.<br>3. El sistema debe permitir capturar foto con cámara o cargar desde archivo.<br>4. El campo de Empresa puede ser opcional.<br>5. El campo de Motivo de Visita no puede estar vacío.<br>6. El sistema debe validar formato de identificación (solo números o alfanumérico según configuración).<br>7. Tras guardar exitosamente, el sistema debe mostrar mensaje de confirmación.<br>8. Los datos deben almacenarse en la base de datos MongoDB. |

---

### HU002: [Título de la Historia de Usuario]

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU002 |
| **Nombre** | [Nombre de la historia] |
| **Descripción** | Como [rol] quiero [funcionalidad] para [beneficio]. |
| **Wireframe** | *(Incluir imagen o enlace al wireframe)* |
| **Criterios de Aceptación** | 1. [Criterio 1]<br>2. [Criterio 2]<br>3. [Criterio 3] |

---

### HU003: [Título de la Historia de Usuario]

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU003 |
| **Nombre** | [Nombre de la historia] |
| **Descripción** | Como [rol] quiero [funcionalidad] para [beneficio]. |
| **Wireframe** | *(Incluir imagen o enlace al wireframe)* |
| **Criterios de Aceptación** | 1. [Criterio 1]<br>2. [Criterio 2]<br>3. [Criterio 3] |

---

## Requisitos No Funcionales

### RNF01: Seguridad

| Campo | Descripción |
|-------|-------------|
| **Identificador** | RNF01 |
| **Nombre** | Seguridad y autenticación |
| **Descripción** | El sistema debe garantizar que solo usuarios autenticados puedan acceder a las funcionalidades del sistema. |
| **Criterios de Cumplimiento** | • Implementación de sistema de autenticación<br>• Bloqueo de acceso sin credenciales<br>• Registro de intentos de acceso<br>• Encriptación de contraseñas |

---

### RNF02: [Nombre del Requisito]

| Campo | Descripción |
|-------|-------------|
| **Identificador** | RNF02 |
| **Nombre** | [Nombre del requisito] |
| **Descripción** | [Descripción detallada del requisito no funcional] |
| **Criterios de Cumplimiento** | • [Criterio 1]<br>• [Criterio 2]<br>• [Criterio 3] |

---

## Diagrama de Arquitectura

### Arquitectura del Sistema
```
[Aquí puedes agregar el diagrama de arquitectura]
```

#### Componentes Principales

1. **Capa de Presentación**
   - Interfaz de usuario web/móvil
   - Componentes de autenticación

2. **Capa de Lógica de Negocio**
   - Servicios de registro de visitantes
   - Módulo de autenticación
   - Gestión de permisos

3. **Capa de Datos**
   - Base de datos MongoDB
   - Almacenamiento de imágenes
   - Logs del sistema

---

## Tecnologías Utilizadas

| Componente | Tecnología |
|------------|------------|
| **Frontend** | [React/Angular/Vue] |
| **Backend** | [Node.js/Python/Java] |
| **Base de Datos** | MongoDB |
| **Autenticación** | [JWT/OAuth] |
| **Almacenamiento** | [AWS S3/Local Storage] |

---

## Instalación y Configuración

### Requisitos Previos
- Node.js v14+
- MongoDB v4.4+
- npm o yarn

### Pasos de Instalación
```bash
# Clonar el repositorio
git clone [url-del-repositorio]

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env

# Iniciar el servidor
npm start
```

---

## Contribución

Para contribuir a este proyecto:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## Licencia

[Especificar la licencia del proyecto]

---

## Contacto

[Información de contacto del equipo]

---

## Notas Adicionales

### Convenciones de Nomenclatura
- **EC**: Escenarios de Calidad
- **HU**: Historias de Usuario
- **RNF**: Requisitos No Funcionales

### Estado del Proyecto
- ✅ Completado
- 🚧 En progreso
- ⏳ Pendiente
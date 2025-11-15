# 2. Descripción General

## 2.1 Perspectiva del Producto

El Sistema de Reserva de Salas de Estudio (SRS) se concibe como un módulo web autónomo que se integra con los sistemas institucionales existentes, formando parte del ecosistema digital del campus.  

El SRS se integra principalmente con:  

- IdP institucional (LDAP/SSO) para autenticación y autorización de usuarios.  
- Calendario académico institucional para sincronización y/o exportación de eventos relevantes.  
- Canal de correo institucional para el envío de notificaciones transaccionales.  
- Futuras integraciones con sistemas de control de acceso físico (torniquetes, lectores de tarjeta, etc.), previstas para versiones posteriores.  

## 2.2 Funciones del Producto

Las funciones principales del SRS incluyen, pero no se limitan a:  

- Autenticación institucional con roles diferenciados (Estudiante, Profesor, Administrador, entre otros).  
- Control de acceso basado en roles (RBAC) para acciones y tipos de sala restringidos.  
- Creación, consulta, modificación y cancelación de reservas, con validaciones de políticas de tiempo, capacidad y equipamiento.  
- Visualización de la disponibilidad de salas en tiempo real mediante un calendario interactivo con filtros avanzados.  
- Gestión completa de salas (CRUD), incluyendo atributos como capacidad, equipamiento, tipo y estado (incluye mantenimiento).  
- Envío de notificaciones automáticas de confirmación, recordatorio, modificación y cancelación de reservas.  
- Generación de reportes y exportación de datos a formatos `.xlsx` y PDF.  
- Dashboard administrativo con métricas y gráficos en tiempo casi real.  
- Configuración escalable de salas, edificios y restricciones sin necesidad de cambios de código.  
- Aplicación de penalizaciones por inasistencias y cancelaciones tardías.  
- Soporte de reservas múltiples y privilegios ampliados para profesores.  

## 2.3 Clases de Usuario y Características

| Clase de Usuario | Características principales                           | Permisos principales                                      |
|------------------|--------------------------------------------------------|----------------------------------------------------------|
| Estudiante       | Realiza reservas simples con límites estándar         | Crear/consultar reservas individuales, sin gestión de salas |
| Profesor         | Requiere reservas múltiples y períodos ampliados      | Reservas múltiples, acceso a salas restringidas          |
| Administrador    | Responsable de la gestión global del sistema          | CRUD de salas, usuarios, políticas, reportes             |
| Operaciones TI   | Encargado de configuración técnica y mantenimiento    | Configuración de integraciones, monitoreo, backups       |
| Soporte          | Atiende incidencias de usuarios finales               | Acceso controlado a logs y herramientas de diagnóstico   |

Estas clases de usuario determinan los flujos de trabajo y las restricciones que se aplican a cada tipo de acción dentro del sistema.  

## 2.4 Entorno Operativo

- **Frontend:**  
  - Aplicación web tipo SPA (Single Page Application).  
  - Navegadores soportados: Chrome, Firefox, Safari (últimas versiones estables).  

- **Backend:**  
  - Despliegue en nube institucional (ej. Azure/AWS) con balanceo de carga.  
  - Exposición de APIs REST para consumo interno y futuras integraciones.  

- **Seguridad:**  
  - Uso obligatorio de HTTPS con TLS 1.2 o superior.  

- **Almacenamiento:**  
  - Base de datos relacional con cifrado en reposo para datos sensibles.  

- **Concurrencia y disponibilidad:**  
  - Soporte inicial para 200–300 usuarios concurrentes.  
  - Disponibilidad 24/7, con ventanas de mantenimiento programadas.  

## 2.5 Restricciones de Diseño

- Uso obligatorio del IdP institucional (LDAP/SSO) para autenticación, sin credenciales locales.  
- Respeto estricto de la ventana operativa del campus: 06:00–22:00 para inicio y fin de reservas.  
- Tiempo de respuesta objetivo ≤ 2 segundos para operaciones críticas (disponibilidad y creación de reservas).  
- Formato de exportación obligatorio a `.xlsx` en la versión inicial; PDF se considera obligatorio en esta versión según los requisitos.  
- Solo se permiten reservas individuales (no recurrentes) en la versión inicial del sistema.  
- Configuración inicial prevista para 25 salas distribuidas en 3 edificios, con capacidad de expansión por configuración.  

## 2.6 Documentación

Se prevé la elaboración de la siguiente documentación asociada al sistema:  

- Guía de usuario para estudiantes y docentes, enfocada en la creación y gestión de reservas y uso de filtros.  
- Guía de administrador para la gestión de salas, políticas, reportes y dashboard.  
- Manual de operación TI que cubra configuración del IdP, monitoreo, copias de seguridad y recuperación.  
- Documentación de la API (OpenAPI/Swagger) para integraciones con otros sistemas institucionales.  

## 2.7 Supuestos y Dependencias

- Todos los usuarios del sistema disponen de un correo institucional válido y activo.  
- El calendario académico institucional se encuentra disponible a través de una API o mecanismo de integración definido.  
- El servicio de correo institucional está operativo para el envío de notificaciones.  
- La infraestructura de autenticación (LDAP/SSO) se mantiene disponible y correctamente configurada.  
- Las futuras integraciones con control de acceso físico requerirán hardware específico y coordinación con otros proyectos de infraestructura.  

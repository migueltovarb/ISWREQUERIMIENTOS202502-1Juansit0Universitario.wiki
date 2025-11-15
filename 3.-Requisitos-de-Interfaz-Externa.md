# 3. Requisitos de Interfaz Externa

## 3.1 Interfaces de Usuario

Las interfaces de usuario deberán ser web, responsivas y accesibles, enfocadas en la facilidad de uso para estudiantes, profesores y administradores.  

Elementos principales de la interfaz:  

- **Calendario interactivo:**  
  - Vista semanal y mensual.  
  - Codificación por colores (ejemplo):  
    - Verde: disponible.  
    - Rojo: reservada.  
    - Amarillo: mantenimiento.  

- **Filtros dinámicos:**  
  - Por edificio, tipo de sala, capacidad mínima, equipamiento disponible, entre otros.  

- **Dashboard administrativo:**  
  - Métricas de ocupación, reservas futuras, alertas de mantenimiento y conflictos.  

- **Formulario de reserva:**  
  - Campos obligatorios con validaciones en tiempo real (fecha, hora inicio/fin, sala, propósito, número de personas, recursos).  

- **Panel de gestión:**  
  - CRUD de salas, usuarios (según permisos) y ventanas de mantenimiento.  

## 3.2 Interfaces de Hardware

- **Versión 1 (actual):**  
  - No se contempla integración directa con hardware específico de control de acceso.  

- **Versiones futuras (v2+):**  
  - Integración con sistemas de control de acceso físico (lectores de tarjeta, torniquetes, cerraduras electrónicas, etc.), detallada en documentos posteriores cuando el alcance de hardware esté definido.  

## 3.3 Interfaces de Software

- **IdP institucional (LDAP/SSO):**  
  - Autenticación centralizada y federada.  
  - Soporte para MFA/2FA gestionado desde el IdP.  

- **Servicio de correo institucional:**  
  - Uso de SMTP o API propietaria para el envío de correos de confirmación, recordatorios y alertas.  

- **Calendario académico:**  
  - Integración mediante API REST/WebCal para sincronización o exportación de reservas relevantes.  

- **Sistema de reporting/BI institucional:**  
  - Exportación o integración para explotación analítica avanzada en herramientas corporativas.  

## 3.4 Interfaces de Comunicación

- Todas las comunicaciones entre cliente y servidor se realizarán mediante **HTTPS** con **TLS 1.2+**.  
- Uso de **SSE/WebSockets** para actualizar en tiempo casi real el estado del calendario y notificaciones in-app.  
- Uso de **SMTP/API** para el envío de correos de notificación.  
- Exposición de **API REST** para integraciones externas con otros sistemas de la universidad.  
- Como mecanismo de respaldo en la versión inicial, se podrá usar **polling** con intervalos entre 15 y 30 segundos para actualizaciones del calendario cuando WebSockets no estén disponibles.  

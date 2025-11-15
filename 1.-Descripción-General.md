# 1. Introducción

## 1.1 Propósito

El propósito de este documento es especificar con precisión los requisitos del Sistema de Reserva de Salas de Estudio (SRS) para el campus universitario, estableciendo de forma clara las funcionalidades, restricciones y criterios de aceptación que servirán como base para el diseño, desarrollo, pruebas y posterior mantenimiento del sistema.  

El documento cubre los aspectos de autenticación institucional, gestión de usuarios y salas, políticas de reserva, disponibilidad en tiempo real, notificaciones, reportes, atributos de calidad y lineamientos de integración con la infraestructura tecnológica de la universidad.  

## 1.2 Convenciones del Documento

- **Identificadores:**
  - Requisitos funcionales: `REQ-F-###`
  - Reglas de negocio: `BR-##`
  - Interfaces: `API-##`
  - Historias de Usuario: `HU-##`

- **Priorización:**  
  - Alta  
  - Media  
  - Baja  

- **Estados clave de reserva y sala:**  
  - `Disponible`  
  - `Reservada`  
  - `Mantenimiento`  
  - `Confirmada`  
  - `Cancelada`  
  - `NoAsistida`  
  - `Conflicto`  

- **Fechas y tiempos:**  
  - Formato: estándar ISO 8601  
  - Zona horaria: UTC con ajuste a la zona local del campus  

## 1.3 Audiencia Objetivo

Este documento está dirigido a:  

- Dirección y jefatura de TI de la institución.  
- Responsables de la gestión de salas y recursos físicos del campus.  
- Docentes y estudiantes que harán uso del sistema de reservas.  
- Equipo de desarrollo (analistas, diseñadores, programadores).  
- Equipo de aseguramiento de calidad (QA).  
- Personal de seguridad de la información y operaciones de infraestructura.  

## 1.4 Alcance del Producto

**Objetivo general:**  
Proveer una solución web segura, confiable y centralizada que permita gestionar reservas de salas de estudio en el campus, con control de acceso por rol, políticas operativas claramente definidas y visibilidad de la disponibilidad en tiempo real.  

**Beneficios esperados:**  

- Optimización en el uso de las salas de estudio del campus.  
- Reducción de conflictos y doble asignación de espacios.  
- Trazabilidad de reservas, inasistencias y penalizaciones.  
- Cumplimiento de políticas internas de operación y seguridad.  
- Obtención de métricas operativas para la toma de decisiones (ocupación, horas pico, demanda por tipo de sala, etc.).  

## 1.5 Referencias

- Estándares internos de TI y seguridad de la Universidad Cooperativa de Colombia (TBD según política institucional).  
- Proveedor de identidad institucional (LDAP/SSO) y su documentación técnica.  
- Calendario académico institucional vigente.  
- Políticas de operación del campus (incluye horario de funcionamiento 06:00–22:00).
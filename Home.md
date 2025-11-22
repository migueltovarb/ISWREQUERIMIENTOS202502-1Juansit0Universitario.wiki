# Sistema de Reserva de Salas

Este repositorio corresponde al desarrollo del Sistema de Reserva de Salas, realizado para la asignatura de Ingeniería de Requisitos del segundo semestre del programa de Ingeniería de Software en la Universidad Cooperativa de Colombia.

## Descripción general del proyecto
- El sistema de Reserva de Salas busca optimizar la gestión de espacios y recursos institucionales (salas, laboratorios, auditorios y equipos asociados).
- Permite centralizar solicitudes, evitar conflictos de horarios y ofrecer visibilidad sobre disponibilidad en tiempo real.
- Orienta la interacción entre administración, docentes, estudiantes y personal de apoyo mediante flujos claros, trazables y auditables.

## Objetivo general
- Diseñar y documentar un sistema de información que gestione reservas de salas y recursos, garantizando seguridad de datos, trazabilidad de las operaciones y una usabilidad adecuada para sus diferentes tipos de usuarios.

## Objetivos específicos
- Analizar requisitos funcionales y no funcionales del sistema.
- Modelar procesos, casos de uso y estructuras de datos relacionadas con la reserva de recursos.
- Diseñar interfaces centradas en claridad, eficiencia y prevención de errores.
- Definir políticas de seguridad, control de accesos y auditoría de cambios.
- Establecer lineamientos arquitectónicos para escalabilidad y mantenibilidad.
- Validar el comportamiento esperado mediante prototipos y evidencias de uso.

## Alcance funcional del sistema
- Registrar salas, recursos y características (capacidad, ubicación, equipamiento, restricciones).
- Consultar disponibilidad y realizar búsquedas con filtros por fecha, rango horario y tipo de recurso.
- Crear, modificar y cancelar reservas con verificación de conflictos.
- Gestionar roles y permisos (administrador, coordinador, docente/estudiante) con flujos de aprobación cuando aplique.
- Notificar por correo sobre confirmaciones, cambios y recordatorios.
- Generar reportes de uso, ocupación y tendencias para la toma de decisiones.

## Características principales
- Usabilidad: flujos simples, formularios guiados y feedback claro para tareas frecuentes.
- Seguridad: autenticación, autorización por perfiles y manejo responsable de información.
- Trazabilidad: registro histórico de acciones y modificaciones en reservas y recursos.
- Eficiencia: reducción de gestiones manuales repetitivas mediante automatización y validaciones.
- Escalabilidad: posibilidad de sumar módulos futuros (mantenimiento, inventarios, integración con calendario institucional).
- Disponibilidad: consulta de horarios en tiempo real y prevención de doble reserva.

## Contenido de la documentación
- Justificación del proyecto y análisis del problema.
- Objetivos generales y específicos.
- Análisis y modelado de requerimientos.
- Requisitos de interfaces e interfaz externa.
- Historias de usuario, casos de uso y diagramas representativos.
- Manuales de usuario y administrador.
- Especificaciones técnicas y decisiones arquitectónicas.
- Prototipos, evidencias del desarrollo y resultados.
- Conclusiones, aprendizajes y referencias utilizadas.

## Índice
- [1. Descripción General](1.-Descripción-General.md)
- [2. Requerimientos de Interfaces](2.-Requerimientos-de-interfaces.md)
- [3. Requisitos de Interfaz Externa](3.-Requisitos-de-Interfaz-Externa.md)
- [4. Características del sistema](4.-Caracteristicas-del-sistema.md)
- [5. Requisitos No Funcionales (RNF)](5.-Requisitos-No-Funcionales.md)
  - [5.1 Requisitos de Rendimiento](5.1-Requisitos-de-Rendimiento.md)
  - [5.2 Requisitos de Seguridad](5.2-Requisitos-de-Seguridad.md)
  - [5.3 Atributos de Calidad](5.3-Atributos-de-Calidad.md)
  - [5.4 Reglas de Negocio](5.4-Reglas-de-Negocio.md)

## Sobre el autor
- Proyecto desarrollado por Juan Camilo López Díaz, estudiante de Ingeniería de Software.
- Rol: análisis y documentación de requisitos, modelado de procesos e interfaces.

## Contacto
- Correo: juanc.lopezd@campusucc.edu.co

## Estado y exploración del proyecto
- La documentación y prototipos se encuentran disponibles en esta wiki.
- Se invita a revisar el índice y los recursos visuales para explorar el alcance y las decisiones del sistema.

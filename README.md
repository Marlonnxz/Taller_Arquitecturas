# Proyecto SIRU (Sistema de Información de Registro Universitario)

## Contexto del Proyecto
El SIRU es un sistema diseñado para resolver los problemas de colapso durante las épocas de matrícula, la resistencia al cambio por parte de los docentes y el acceso de estudiantes desde dispositivos móviles con baja conectividad. 

Debido a restricciones del equipo (3 personas sin experiencia en nube), el tiempo límite (7 meses) y los requisitos legales (alojamiento on-premise en servidores físicos), la arquitectura y el stack han sido cuidadosamente seleccionados.

## Arquitectura Definida
**Monolito Modular (Arquitectura por Capas)**
Se ha optado por un monolito modular en lugar de microservicios para mitigar el riesgo asociado a la falta de experiencia del equipo y el límite de tiempo estricto. Esta arquitectura nos permite:
- Desplegar una única unidad de software (Monolito).
- Mantener una alta cohesión y bajo acoplamiento lógico separando el código por dominios (`apps/` modulares).
- Escalar el equipo en diferentes módulos sin pisarse, preparándonos para una eventual separación en servicios en el futuro si la demanda y los recursos lo permiten.

## Stack Tecnológico
- **Frontend:** Angular configurado como PWA (Progressive Web App) para permitir acceso confiable a estudiantes con conectividad intermitente.
- **Backend:** Django, que albergará la lógica de negocio estructurada modularmente en `backend_siru/apps/`.
- **Base de Datos:** PostgreSQL. Contará con una base de datos principal para transacciones y una réplica de lectura para desahogar las consultas pesadas del módulo de reportes.
- **Infraestructura:** Nginx, que funcionará como balanceador de carga, proxy inverso y servidor de archivos estáticos.

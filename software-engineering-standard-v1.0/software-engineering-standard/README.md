# Software Engineering Standard (SES)

**Version:** 1.0.0  
**Language:** Spanish  
**Purpose:** estándar reutilizable para diseñar, construir, verificar, proteger y mantener software con desarrollo humano y agentes de IA.

## Qué incluye

- `01-ENGINEERING-STANDARD.md`: reglas normativas y quality gates.
- `02-NEW-PROJECT-PLAYBOOK.md`: procedimiento paso a paso para iniciar proyectos.
- `03-TECHNOLOGY-REFERENCE.md`: criterios de selección tecnológica y stacks de referencia.
- `04-AI-HARNESS-ENGINEERING.md`: cómo gobernar agentes de programación, herramientas, evaluaciones y automatizaciones.
- `05-DELIVERY-AND-OPERATIONS.md`: CI/CD, releases, observabilidad, incidentes y mantenimiento.
- `templates/`: documentos iniciales reutilizables.
- `.github/`: plantillas iniciales para Pull Requests e Issues.

## Cómo adoptarlo

1. Copiar este directorio al repositorio nuevo, o mantenerlo en un repositorio central de estándares.
2. Leer el estándar y definir excepciones justificadas en `docs/engineering/standards-exceptions.md`.
3. Completar `PROJECT_BRIEF.md`, `ARCHITECTURE.md` y `QUALITY_PLAN.md` desde las plantillas.
4. Adaptar los workflows de CI a las tecnologías reales del proyecto.
5. Configurar protección de `main`, permisos mínimos y secretos.
6. Ejecutar el checklist de lanzamiento antes de producción.

## Jerarquía

1. Requisitos legales, contractuales y de seguridad aplicables.
2. Este estándar y las políticas específicas del proyecto.
3. Decisiones arquitectónicas registradas (ADR).
4. Convenciones de lenguaje/framework.
5. Preferencias personales.

Una excepción no debe quedar implícita: documentar alcance, motivo, riesgo, mitigación, responsable y fecha de revisión.

## Principio central

**No declarar una tarea terminada por haber escrito código.** Está terminada cuando el resultado cumple criterios de aceptación, las verificaciones relevantes pasaron, los riesgos están documentados y la evidencia puede ser revisada.

Este estándar reduce riesgo; no certifica ni garantiza por sí solo seguridad, escalabilidad o ausencia de defectos.

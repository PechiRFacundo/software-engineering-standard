# 02 — Guía paso a paso para crear un proyecto nuevo

Esta guía es un procedimiento replicable. No elijas tecnologías por moda: primero definí el producto y sus restricciones.

## Fase 0 — Enmarcar el problema

1. Escribí una descripción de una página: usuario, problema, solución, valor y contexto.
2. Identificá quién usa, administra y mantiene el sistema.
3. Definí el MVP: el menor producto que valida la hipótesis principal.
4. Separá must-have, should-have y later.
5. Definí qué significa éxito con 2–5 métricas observables.
6. Identificá datos personales, pagos, información confidencial y obligaciones legales.
7. Clasificá el impacto de una falla.

**Entregable:** `docs/PROJECT_BRIEF.md`.

No arranques por el framework, el diseño visual o la base de datos.

## Fase 1 — Requisitos y riesgos

1. Convertí objetivos en historias/casos de uso.
2. Escribí criterios de aceptación verificables.
3. Definí requisitos no funcionales: rendimiento, disponibilidad, accesibilidad, seguridad, compatibilidad, escalabilidad y costo.
4. Registrá supuestos y preguntas abiertas.
5. Dibujá flujos principales y estados de error.
6. Realizá un threat model ligero: activos, actores, límites de confianza, amenazas y mitigaciones.
7. Priorizá riesgos por probabilidad e impacto.

**Entregables:** `requirements/`, `RISK_REGISTER.md`, `THREAT_MODEL.md` si aplica.

## Fase 2 — Elegir arquitectura y stack

1. Determiná tipo de producto: web, API, móvil, desktop, CLI, data/ML, automatización, embedded.
2. Definí restricciones: equipo, experiencia, presupuesto, hosting, offline, latencia, plataforma, compliance.
3. Compará máximo 2–3 opciones viables.
4. Evaluá madurez, soporte, seguridad, ecosistema, costo operativo, lock-in, rendimiento y facilidad de testing.
5. Elegí la arquitectura más simple que satisfaga requisitos.
6. Registrá decisiones costosas de revertir como ADR.
7. Definí límites de módulos, contratos, persistencia y estrategia de migraciones.
8. Definí estrategia de configuración por ambiente.

**Entregables:** `ARCHITECTURE.md`, `adr/0001-...md`, `TECH_STACK.md`.

## Fase 3 — Crear repositorio y guardrails

1. Crear repositorio privado/público según necesidad.
2. Agregar README, licencia apropiada, `.gitignore`, `.editorconfig`.
3. Configurar runtime y package manager con versiones fijadas.
4. Configurar formatter, linter, type checker y test runner.
5. Crear estructura mínima, no una arquitectura vacía enorme.
6. Configurar `.env.example` sin secretos reales.
7. Crear `CLAUDE.md` o instrucciones equivalentes para otros agentes.
8. Configurar permisos de agentes y herramientas.
9. Crear ramas y proteger `main`.
10. Agregar plantillas de Issue y PR.

**Regla:** el primer commit debe ser un esqueleto ejecutable y verificable, no una aplicación sobrediseñada.

## Fase 4 — CI desde el principio

Configurar GitHub Actions o CI equivalente antes de desarrollar features:
- instalación reproducible;
- lint/format check;
- typecheck;
- tests;
- build;
- secret/dependency scanning;
- artefactos/logs de fallo.

Ejecutar el pipeline con un PR inicial. No esperar al final del proyecto.

## Fase 5 — Construir vertical slices

Desarrollar de extremo a extremo una capacidad pequeña:
1. flujo visible/entrada;
2. lógica de aplicación;
3. persistencia o integración;
4. manejo de errores;
5. autorización/validación;
6. tests;
7. telemetría/documentación.

Cada slice debe entregar valor verificable. Evitá construir primero toda la base de datos, luego todo el backend y finalmente toda la interfaz si eso retrasa la validación.

## Fase 6 — Flujo de trabajo por tarea

1. Abrir Issue con objetivo, alcance y aceptación.
2. Clasificar riesgo.
3. Crear branch desde `main` actualizado.
4. Pedir al agente investigación sin modificar.
5. Revisar el plan y aprobarlo.
6. Implementar una tarea por vez.
7. Ejecutar pruebas relevantes durante el trabajo.
8. Inspeccionar `git diff` y archivos nuevos.
9. Abrir PR con pruebas y riesgos.
10. Esperar CI y revisión humana.
11. Merge solo cuando cumpla gates.
12. Eliminar rama y actualizar documentación.

## Fase 7 — Preparar producción

- revisar autenticación/autorización;
- revisar configuración, secretos y CORS/orígenes;
- validar backups y restauración;
- probar migraciones;
- definir logs, métricas, alertas y health checks;
- ejecutar pruebas de carga si son necesarias;
- validar accesibilidad y compatibilidad;
- configurar rollback;
- preparar release notes;
- ejecutar smoke tests post-deploy.

## Fase 8 — Mejorar continuamente

Cada ciclo o release:
- revisar defectos y causas raíz;
- revisar dependencias y vulnerabilidades;
- analizar errores, latencia y uso;
- medir tiempo de entrega y retrabajo;
- eliminar complejidad que no aporta;
- actualizar ADR y documentación;
- convertir incidentes en pruebas de regresión.

## Cadencia recomendada

- Cada PR: lint, tipos, tests relevantes, seguridad automatizada.
- Diariamente/por sesión: revisar estado, diff y riesgos.
- Semanalmente: dependencias, deuda técnica, errores y prioridades.
- Por release: checklist de producción y rollback.
- Mensualmente/trimestralmente según riesgo: revisión de accesos, amenazas, backups y arquitectura.

## Qué NO hacer

- No seleccionar 15 tecnologías antes de validar el problema.
- No empezar con microservicios por aspiración de escala.
- No aceptar código generado sin inspeccionar el diff.
- No pedir a un agente que implemente, revise y certifique su propio trabajo como única evidencia.
- No hacer deploy directo desde una rama de trabajo.
- No añadir tests que solo repiten la implementación.
- No medir productividad por líneas de código o cantidad de commits.

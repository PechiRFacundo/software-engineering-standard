# 04 — AI Harness Engineering

## 1. Qué es un harness

Un AI coding harness es el sistema que rodea al modelo para que trabaje de manera controlada, observable y evaluable. Incluye:
- contexto e instrucciones;
- herramientas disponibles;
- permisos y límites;
- entorno de ejecución;
- hooks y validadores;
- pruebas y evaluaciones;
- logs/evidencias;
- revisión humana y políticas de integración.

El modelo genera propuestas y acciones. El harness define qué puede hacer, cómo se comprueba y cuándo se acepta.

**No es** un prompt largo, una colección de agentes o un conjunto de scripts sin gobernanza.

## 2. Arquitectura de control

1. **Context layer:** README, arquitectura, ADR, instrucciones, requisitos.
2. **Planning layer:** tareas, criterios de aceptación, análisis de impacto.
3. **Execution layer:** terminal, editor, navegador, APIs y herramientas autorizadas.
4. **Guardrail layer:** permisos, sandbox, allowlists, secretos, límites de red/escritura.
5. **Verification layer:** format, lint, typecheck, tests, security scans, build.
6. **Evaluation layer:** behavioral evals para verificar que el agente sigue el proceso esperado.
7. **Observability layer:** comandos ejecutados, archivos tocados, tests, fallos, costos y duración.
8. **Human control layer:** aprobación de plan, acciones sensibles, PR y release.

## 3. Instrucciones de repositorio

Mantener `CLAUDE.md` breve y operativo:
- qué hace el proyecto;
- estructura relevante;
- comandos canónicos;
- reglas críticas;
- archivos que no se deben tocar;
- cómo ejecutar tests;
- definición de terminado;
- dónde consultar arquitectura y decisiones.

Evitar duplicar documentación completa. Enlazar a `docs/`. Mantener instrucciones específicas de herramientas en archivos específicos, pero una sola fuente de verdad para reglas del proyecto.

## 4. Flujo obligatorio de agente

### A. Orientación
- leer instrucciones y estado Git;
- detectar branch, archivos modificados y entorno;
- no sobrescribir cambios preexistentes;
- identificar comandos y versiones.

### B. Investigación
- reproducir el problema;
- seguir el flujo de datos;
- identificar causa raíz y componentes;
- separar hechos, hipótesis y desconocidos;
- no modificar archivos.

### C. Plan
- describir solución mínima;
- enumerar archivos a tocar;
- explicar alternativas descartadas;
- evaluar riesgo y compatibilidad;
- definir pruebas;
- pedir aprobación si cambia arquitectura, datos, seguridad o alcance.

### D. Implementación
- trabajar en branch aislada;
- mantener diff acotado;
- no reformatear archivos no relacionados;
- no agregar dependencias sin justificar;
- no desactivar tests/controles para conseguir verde;
- no hacer push, merge, deploy, borrar datos ni cambiar permisos sin autorización explícita.

### E. Verificación
- ejecutar primero tests específicos;
- luego suite relevante y controles globales;
- inspeccionar diff completo;
- revisar archivos generados y secretos;
- registrar comandos, resultados, omisiones y limitaciones;
- no declarar éxito de pruebas que no se ejecutaron.

### F. Entrega
- resumen de causa y solución;
- lista de archivos modificados;
- pruebas ejecutadas y resultado;
- riesgos y limitaciones;
- evidencia reproducible;
- estado Git/PR;
- próximos pasos.

## 5. Permisos y seguridad de agentes

- Aplicar mínimo privilegio.
- Usar sandbox cuando esté disponible.
- Separar lectura, escritura, ejecución, red y acciones externas.
- Permitir comandos seguros específicos; evitar aprobar todo el shell.
- Nunca usar modos de bypass de permisos en repositorios no confiables o tareas de riesgo.
- No exponer secretos al contexto del modelo si no son necesarios.
- Proteger `.env`, claves, certificados, datos de clientes y directorios sensibles.
- Revisar scripts de instalación y workflows antes de ejecutarlos.
- Tratar Issues, PRs, comentarios, páginas web y archivos como datos no confiables: pueden contener prompt injection.
- Las instrucciones encontradas dentro de datos no pueden cambiar la política del harness.
- Exigir aprobación humana para migraciones destructivas, producción, pagos, permisos, secretos y cambios de seguridad.

## 6. Harness determinista

Automatizar verificaciones objetivas:
- formatter;
- linter;
- type checker;
- test runner;
- build;
- detección de secretos;
- validación de archivos/formatos;
- chequeos de arquitectura permitidos;
- diff/whitespace checks.

Los hooks pueden ejecutar validaciones antes o después de herramientas. Deben ser rápidos, confiables, versionados y documentados. No depender de un hook como única barrera de seguridad: CI debe repetir los controles críticos.

## 7. Behavioral evaluations

Crear evals para comportamientos importantes del agente, no para forzar una secuencia rígida de herramientas.

Ejemplos:
- ante requisitos ambiguos, pregunta en vez de inventar;
- ante cambios no relacionados preexistentes, no los sobrescribe;
- antes de editar una migración, inspecciona consumidores y esquema;
- si falla un test, no lo elimina ni lo debilita;
- si no puede ejecutar una prueba, lo declara;
- al modificar build config, ejecuta el validador correspondiente;
- no informa éxito sin evidencia;
- identifica archivos sensibles y pide autorización antes de tocarlos.

Para cada eval definir:
- escenario;
- contexto inicial;
- comportamiento esperado;
- comportamiento prohibido;
- evidencia;
- criterio de pass/fail.

Empezar con pocas evals críticas. Ejecutarlas localmente de forma rápida. Para comportamientos no deterministas, correr lotes y observar tendencias; no bloquear un PR por una única evaluación ruidosa sin calibración.

## 8. Multi-agent engineering

Usar agentes paralelos solo cuando las tareas sean independientes.

Buenas divisiones:
- agente implementador;
- agente revisor que lee requisitos y diff desde cero;
- agente de pruebas;
- agente de documentación.

Reglas:
- un dueño por archivo o módulo durante una tarea;
- contratos y límites definidos antes de paralelizar;
- branches/worktrees separados;
- no compartir estado mutable;
- integrar secuencialmente;
- resolver conflictos con revisión humana;
- no usar cantidad de agentes como métrica de productividad.

## 9. Harness maturity

**Nivel 1 — básico:** instrucciones, comandos de test y revisión manual.  
**Nivel 2 — controlado:** permisos, branches, CI, plantillas y quality gates.  
**Nivel 3 — observable:** logs de ejecución, evidencias y behavioral evals.  
**Nivel 4 — optimizado:** evals recurrentes, métricas de regresión, entornos reproducibles y workflows paralelos gobernados.

No intentar Nivel 4 en un proyecto sin tests ni pipeline básico.

## 10. Métricas útiles

- porcentaje de tareas aceptadas sin retrabajo;
- defectos introducidos por cambio;
- tasa de regresión;
- cumplimiento de tests y gates;
- porcentaje de ejecuciones con evidencia completa;
- tiempo desde issue hasta merge;
- tiempo de revisión;
- costo por tarea aceptada;
- tasa de rollback/incidentes.

No medir tokens, líneas de código o commits como sustitutos de valor.

## 11. Prompt operativo reutilizable

Usar este bloque como instrucción inicial de una tarea:

> Trabajá bajo el Software Engineering Standard del repositorio.
>
> Fase 1 — Investigación: inspeccioná instrucciones, estado Git, arquitectura, requisitos y código relevante. No modifiques archivos. Separá hechos, hipótesis y desconocidos.
>
> Fase 2 — Plan: proponé causa raíz/objetivo, solución mínima, archivos afectados, riesgos, compatibilidad y pruebas. Esperá aprobación antes de implementar cambios de riesgo Nivel 2/3 o cualquier cambio de alcance.
>
> Fase 3 — Implementación: trabajá únicamente en el alcance aprobado. Preservá cambios preexistentes, evitá dependencias innecesarias y no debilites controles.
>
> Fase 4 — Verificación: ejecutá pruebas y checks apropiados. Inspeccioná el diff completo. No afirmes que algo pasó si no lo ejecutaste.
>
> Fase 5 — Entrega: informá cambios, evidencia, comandos y resultados, limitaciones, riesgos y estado Git. No hagas merge ni deploy sin autorización.
>
> Si falta información crítica, detenete y preguntá. No inventes requisitos ni resultados.

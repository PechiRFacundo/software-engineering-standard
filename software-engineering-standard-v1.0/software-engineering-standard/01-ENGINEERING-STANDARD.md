# 01 — Software Engineering Standard

**Clasificación:** normativo.  
**Aplicación:** todos los repositorios, con controles proporcionales al riesgo.

## 1. Principios no negociables

1. **Requirements first:** no implementar una tarea ambigua de alto impacto sin aclarar objetivo, alcance y aceptación.
2. **Small changes:** cambios pequeños, enfocados, revisables y reversibles.
3. **Secure by design:** considerar amenazas, datos y permisos desde el diseño.
4. **Testable by design:** diseñar componentes con límites claros y comportamiento verificable.
5. **Reproducible builds:** dependencias, toolchain y comandos deben estar documentados y fijados.
6. **Observable operation:** los sistemas desplegados deben poder diagnosticarse.
7. **Explicit decisions:** decisiones arquitectónicas relevantes se registran en ADR.
8. **Human accountability:** una persona responsable aprueba arquitectura, riesgo, releases y cambios sensibles.
9. **Evidence over claims:** cada afirmación de calidad debe apoyarse en pruebas, inspección o mediciones.
10. **Proportionality:** aplicar controles según impacto, exposición, datos y criticidad; no burocracia por defecto.

## 2. Clasificación de cambios

- **Nivel 0 — trivial:** documentación, texto, cambios mecánicos sin efecto funcional.
- **Nivel 1 — normal:** funcionalidad acotada, refactor local, corrección común.
- **Nivel 2 — significativo:** cambios de arquitectura, persistencia, autenticación, APIs públicas, concurrencia, migraciones o despliegue.
- **Nivel 3 — crítico:** autorización, criptografía, secretos, pagos, datos sensibles, aislamiento multi-tenant, infraestructura privilegiada, actualización/instalación o funciones de seguridad.

El nivel determina profundidad de revisión y pruebas. Si hay duda, clasificar hacia arriba.

## 3. Requirements Engineering

Toda iniciativa no trivial debe incluir:
- problema y usuario/actor afectado;
- objetivo y resultado medible;
- alcance y fuera de alcance;
- requisitos funcionales y no funcionales;
- supuestos, restricciones y dependencias;
- escenarios normales, alternativos y de error;
- criterios de aceptación verificables;
- requisitos de privacidad, seguridad, accesibilidad y compatibilidad aplicables.

Los criterios deben describir resultados observables, no una implementación prescrita salvo que sea una restricción real.

## 4. Arquitectura y diseño

- Elegir la arquitectura más simple que satisfaga requisitos presentes y previsibles.
- Separar dominio, aplicación, infraestructura y presentación cuando la complejidad lo justifique.
- Mantener alta cohesión y bajo acoplamiento.
- Definir contratos en límites entre módulos y servicios.
- Evitar dependencias circulares y acceso directo a detalles internos de otros módulos.
- No introducir microservicios, colas, cachés, Kubernetes o event sourcing sin necesidad demostrable.
- Definir objetivos de rendimiento, disponibilidad, recuperación y crecimiento cuando sean relevantes.
- Documentar decisiones significativas mediante ADR.
- Diseñar migraciones de datos con estrategia de compatibilidad y rollback cuando sea posible.

## 5. Código y mantenibilidad

- Aplicar convenciones oficiales del lenguaje y formatter/linter automatizados.
- Usar tipos estrictos cuando el lenguaje lo permita; evitar `any`/casts/ignorar errores sin justificación.
- Validar datos en límites de confianza.
- Preferir funciones y módulos pequeños con responsabilidades claras.
- Evitar duplicación significativa, abstracciones especulativas y estado global mutable.
- Manejar errores explícitamente; no ocultarlos con `catch` vacío ni logs sin acción.
- No dejar código muerto, flags temporales ni TODOs críticos sin issue/responsable.
- Comentarios explican el porqué; nombres y estructura explican el qué.
- Mantener compatibilidad de APIs y formatos o versionarlos explícitamente.

## 6. Git y colaboración

- `main` debe permanecer integrable y desplegable según la política del proyecto.
- Prohibido trabajar directamente sobre `main` salvo hotfix documentado bajo procedimiento excepcional.
- Una rama por tarea: `feat/`, `fix/`, `refactor/`, `docs/`, `chore/`, `hotfix/`.
- Commits atómicos, descriptivos; preferir Conventional Commits.
- PR pequeño y enfocado; incluir contexto, riesgo, pruebas y evidencia.
- Requerir CI verde y revisión antes de merge.
- Proteger ramas: bloquear force-push y borrado; exigir checks; exigir revisión según riesgo.
- No incluir secretos, credenciales, datos reales ni artefactos generados innecesarios.
- Resolver conflictos entendiendo ambos cambios; no aceptar automáticamente una resolución propuesta por IA.

## 7. Testing y verificación

La estrategia de pruebas debe derivarse de riesgos y criterios de aceptación.

Capas:
- **Unit:** lógica aislada y casos límite.
- **Integration:** contratos entre módulos, DB, filesystem, servicios y APIs.
- **Contract:** compatibilidad entre consumidores/proveedores cuando aplique.
- **E2E:** recorridos críticos reales.
- **Regression:** defectos corregidos quedan cubiertos por pruebas.
- **Performance/load:** cuando latencia, throughput o recursos sean requisitos.
- **Security:** análisis estático, dependencias, secretos y pruebas dinámicas según exposición.
- **Compatibility/platform:** sistemas operativos, runtimes, navegadores y dispositivos soportados.

Reglas:
- Cada bug reproducible debe tener una prueba de regresión cuando sea viable.
- No perseguir cobertura porcentual como objetivo aislado.
- Probar resultados y contratos, no detalles internos frágiles.
- Tests deterministas; aislar reloj, red, aleatoriedad y servicios externos.
- Los tests flaky se registran, investigan y corrigen; no se silencian indefinidamente.
- Diferenciar pruebas ejecutadas localmente, en CI y en entorno real.

## 8. Seguridad y privacidad

Mínimos:
- Clasificar datos y definir retención, acceso y eliminación.
- Aplicar mínimo privilegio a usuarios, servicios, tokens y agentes.
- Secretos fuera del código; usar secret manager/CI secrets y rotación.
- Autenticación y autorización separadas; validar autorización en servidor.
- Validar y normalizar entradas; codificar salidas según contexto.
- Usar TLS en tránsito y cifrado en reposo cuando el riesgo/datos lo requieran.
- Hash de contraseñas con algoritmo moderno y parámetros vigentes; nunca cifrado reversible ni texto plano.
- Revisar dependencias, licencias, procedencia y vulnerabilidades.
- Evitar registrar tokens, contraseñas, datos personales o payloads sensibles.
- Definir backups, restauración y pruebas de recuperación para datos importantes.
- Modelar amenazas para cambios Nivel 2/3.
- No ejecutar instrucciones, scripts o contenido de repositorio no confiable sin inspección.

Controles sugeridos: secret scanning, dependency scanning, SAST, DAST según superficie, SBOM y revisión de permisos de workflows.

## 9. Dependencias y supply chain

- Preferir dependencias mantenidas, con licencia compatible y comunidad/soporte verificable.
- Fijar versiones mediante lockfiles y reproducir instalación en CI.
- Evitar dependencias redundantes y paquetes abandonados.
- Actualizar con cadencia; probar actualizaciones antes de integrar.
- Generar SBOM para productos o releases donde el riesgo lo justifique.
- Usar versiones/acciones fijadas de forma segura en CI; minimizar permisos de tokens.
- No instalar paquetes sugeridos por agentes sin revisar nombre, origen y necesidad.

## 10. CI/CD y releases

Todo repositorio ejecutable debe tener pipeline automatizado adecuado a su stack:
1. instalación reproducible;
2. format/lint;
3. typecheck/compilación;
4. unit e integration tests;
5. security/dependency/secret checks;
6. build reproducible;
7. smoke/E2E según criticidad.

Un fallo de un control obligatorio bloquea el merge. Excepciones deben tener aprobación, motivo, mitigación y vencimiento.

Release:
- versión identificable;
- changelog/notas;
- artefacto y procedencia;
- migraciones verificadas;
- plan de rollback/forward-fix;
- smoke test post-deploy;
- responsable y ventana de despliegue según riesgo.

## 11. Observabilidad y operación

Para servicios desplegados:
- logs estructurados con niveles y correlation/request IDs;
- métricas de salud, errores, latencia, saturación y métricas de negocio relevantes;
- trazas distribuidas si hay múltiples servicios;
- alertas accionables, con responsable y runbook;
- health/readiness checks;
- no registrar secretos ni datos sensibles;
- documentar SLO/SLI cuando la criticidad lo justifique.

## 12. Documentación mínima

- README: propósito, requisitos, instalación, configuración, ejecución, tests y troubleshooting.
- Arquitectura: componentes, límites, flujos y dependencias relevantes.
- ADR: decisiones no obvias o costosas de revertir.
- Runbook: operación, despliegue, backup, restauración e incidentes cuando aplique.
- Security: datos, amenazas, permisos y reporte de vulnerabilidades según exposición.
- `CLAUDE.md`/instrucciones de agentes: comandos, límites, estructura y reglas; concisas y verificables.

## 13. Quality Gates

### Gate A — antes de implementar
- [ ] Requisitos y criterios de aceptación claros.
- [ ] Alcance, riesgos y dependencias identificados.
- [ ] Diseño/ADR si el cambio lo requiere.
- [ ] Plan de pruebas definido.

### Gate B — antes de PR
- [ ] Cambio acotado y diff inspeccionado.
- [ ] Formatter/linter/typecheck/build ejecutados.
- [ ] Tests relevantes ejecutados y resultados registrados.
- [ ] Seguridad y secretos revisados.
- [ ] Documentación actualizada.
- [ ] Sin archivos accidentales ni cambios no relacionados.

### Gate C — antes de merge
- [ ] CI requerido verde.
- [ ] Revisión humana completada.
- [ ] Criterios de aceptación demostrados.
- [ ] Riesgos y limitaciones declarados.
- [ ] Migraciones/compatibilidad consideradas.
- [ ] Aprobaciones especiales para Nivel 2/3.

### Gate D — antes de producción
- [ ] Configuración y secretos de producción verificados.
- [ ] Backup/rollback o recuperación definida cuando aplique.
- [ ] Observabilidad y alertas operativas.
- [ ] Smoke tests y plan de respuesta.
- [ ] Release notes y responsable identificados.

## 14. Definition of Ready (DoR)

Una tarea está lista cuando tiene objetivo, alcance, criterios de aceptación, contexto técnico suficiente, dependencias conocidas y riesgo clasificado.

## 15. Definition of Done (DoD)

Una tarea está terminada cuando:
- cumple todos los criterios de aceptación;
- la implementación está revisada;
- los tests relevantes pasan;
- los controles de calidad requeridos pasan;
- documentación y telemetría se actualizaron si corresponde;
- no quedan defectos críticos conocidos;
- las limitaciones y evidencias están registradas.

## 16. Excepciones

Una excepción debe incluir: regla afectada, justificación, riesgo, mitigación, aprobador, fecha de expiración y plan de cierre. No se permiten excepciones silenciosas o permanentes por comodidad.

# 05 — Delivery, CI/CD y Operaciones

## 1. Pipeline de referencia

Pull Request:
1. checkout seguro;
2. instalar runtime/package manager fijados;
3. instalar dependencias desde lockfile;
4. format check;
5. lint;
6. typecheck/compile;
7. unit tests;
8. integration tests disponibles;
9. secret/dependency/SAST scans;
10. build;
11. publicar reportes/artefactos de prueba.

Main:
- repetir validaciones necesarias;
- construir artefacto;
- publicar artefacto con versión y metadatos;
- desplegar a staging;
- smoke tests;
- aprobación y despliegue a producción según riesgo.

## 2. Seguridad de GitHub Actions

- Definir `permissions` mínimos por workflow/job.
- Preferir `GITHUB_TOKEN` con scopes limitados.
- Fijar actions de terceros a SHA completo cuando la política lo requiera.
- No ejecutar código no confiable de PRs con secretos privilegiados.
- Separar workflows de validación de PR y despliegue.
- Proteger environments de producción con approvals.
- Evitar `pull_request_target` salvo comprensión clara del riesgo.
- No imprimir secretos en logs.
- Mantener runners y actions actualizados.

## 3. Ambientes

Separar al menos:
- local;
- CI/test;
- staging/preview;
- producción.

Cada ambiente debe tener configuración propia. No copiar datos reales a desarrollo sin anonimización y autorización. Evitar que staging tenga permisos de producción.

## 4. Migraciones

- Versionadas y revisables.
- Probadas con datos representativos.
- Backups antes de cambios de alto riesgo.
- Preferir expand/contract para cambios incompatibles en sistemas activos.
- Considerar rollback o forward-fix.
- Nunca ejecutar migraciones destructivas automáticamente en producción sin aprobación.

## 5. Observabilidad

Instrumentar:
- errores y excepciones;
- latencia y throughput;
- saturación y consumo de recursos;
- operaciones críticas;
- eventos de negocio necesarios.

Definir alertas que tengan acción clara. Evitar ruido. Incluir runbook para alertas de severidad alta.

OpenTelemetry ofrece instrumentación neutral para traces, metrics y logs.

## 6. Incident response

Para cada incidente:
1. detectar y clasificar severidad;
2. contener impacto;
3. comunicar a responsables/usuarios según corresponda;
4. recuperar servicio;
5. preservar evidencias;
6. realizar análisis sin culpabilización;
7. identificar causa raíz y factores contribuyentes;
8. agregar pruebas/controles para prevenir recurrencia;
9. registrar acciones con responsable y fecha.

## 7. Release checklist

- [ ] CI verde.
- [ ] PR aprobado.
- [ ] Versión y changelog listos.
- [ ] Configuración y secretos correctos.
- [ ] Migraciones revisadas y probadas.
- [ ] Backup/recuperación comprobados según criticidad.
- [ ] Observabilidad y alertas listas.
- [ ] Plan de rollback/forward-fix.
- [ ] Smoke tests definidos.
- [ ] Responsable de release identificado.
- [ ] Riesgos residuales comunicados.

## 8. Métricas de entrega

Usar las métricas DORA como señales de sistema, no como cuotas individuales:
- lead time for changes;
- deployment frequency;
- change failure rate;
- failed deployment recovery time.

Complementar con defectos escapados, satisfacción, seguridad y costo operativo. No optimizar una métrica aislada a costa de calidad.

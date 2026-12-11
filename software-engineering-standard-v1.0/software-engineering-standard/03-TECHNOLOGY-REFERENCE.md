# 03 — Referencia para seleccionar tecnologías

No existe un stack universalmente mejor. La elección depende del producto, restricciones y capacidad de operación. Esta guía propone defaults razonables, no mandatos.

## 1. Matriz de decisión

Puntuar cada alternativa de 1 a 5:
- ajuste funcional;
- madurez y mantenimiento;
- seguridad y soporte;
- experiencia del equipo;
- facilidad de testing;
- rendimiento;
- costo total (desarrollo + hosting + operación);
- disponibilidad de talento;
- interoperabilidad y portabilidad;
- riesgo de lock-in.

Elegir por evidencia y costo total, no por popularidad.

## 2. Stack de referencia para una aplicación web moderna

| Capa | Default razonable | Cuándo cambiar |
|---|---|---|
| Lenguaje | TypeScript | Python para data/IA/backend especializado; Go/Rust para requisitos concretos |
| UI/web | React + Next.js | Vite/React para SPA; otro framework si el equipo/producto lo justifica |
| Estilos | CSS Modules o Tailwind | Design system existente o requerimientos específicos |
| Validación | Zod o validación equivalente | Librería del ecosistema/contratos compartidos |
| API | Next.js Route Handlers para backend acotado; servicio separado si crece | Backend dedicado cuando haya dominios, carga o despliegue independiente |
| Base de datos | PostgreSQL | SQLite para local/single-user; otras DB solo con razón |
| ORM/query | Prisma o Drizzle | SQL directo para control/performance; elegir uno, no acumular |
| Auth | Proveedor gestionado o librería madura | Implementación propia solo con expertise y requisitos justificados |
| Tests | Vitest/Jest + Playwright | Herramientas nativas del stack |
| CI | GitHub Actions | CI de la organización |
| Hosting | Vercel para Next.js gestionado; contenedor/Node en otros proveedores | Según costo, compliance, región y portabilidad |
| Observabilidad | OpenTelemetry + plataforma compatible | SDK/stack nativo si es suficiente |
| Errores | Sentry o alternativa | Plataforma de observabilidad existente |

### Reglas para aplicaciones web

- Usar TypeScript strict.
- Validar en servidor, no confiar en validación del cliente.
- Separar autorización de autenticación.
- Mantener secretos exclusivamente en servidor.
- Usar PostgreSQL para datos relacionales con integridad transaccional.
- Definir índices a partir de consultas y mediciones.
- Implementar paginación, límites y timeouts.
- No introducir caché hasta medir necesidad y definir invalidación.
- Seguir checklist de producción del framework.

## 3. APIs y backend

Defaults posibles:
- TypeScript: Fastify/NestJS según complejidad y convenciones.
- Python: FastAPI para APIs tipadas y servicios Python.
- Go: servicios de infraestructura o concurrencia cuando se justifique.

Prácticas:
- OpenAPI para contratos HTTP cuando aplique.
- Versionado y política de compatibilidad.
- Validación de request y response.
- Idempotencia en operaciones que puedan repetirse.
- Timeouts, retries con backoff y límites; no reintentar operaciones no idempotentes a ciegas.
- Rate limiting según riesgo.
- Migraciones versionadas.
- Colas solo cuando haya procesamiento asíncrono real.

## 4. Desktop y herramientas locales

Elegir según necesidad:
- Tauri: desktop con UI web y backend Rust, si el modelo de seguridad y plugins cubre los requisitos.
- Electron: ecosistema web maduro y amplia compatibilidad; asumir mayor consumo.
- .NET: aplicaciones Windows empresariales.
- Qt: aplicaciones multiplataforma con UI nativa/Qt.
- Python: automatización y herramientas internas, empaquetado y runtime deben planificarse.

Validar en los sistemas operativos reales. CI en otro OS no sustituye pruebas en el destino.

## 5. Mobile

- React Native/Expo si se busca compartir TypeScript y velocidad de desarrollo.
- Flutter si Dart/UI consistente multiplataforma es adecuado.
- Nativo (Swift/Kotlin) cuando APIs, rendimiento, UX o integración lo requieran.

No elegir multiplataforma sin probar las funciones de hardware y APIs críticas.

## 6. Data, IA y automatización

- Python suele ser buen default para datos, ML y automatización.
- Usar entornos reproducibles y lockfiles.
- Separar pipeline de datos, lógica de negocio y serving.
- Versionar datasets/modelos cuando sea relevante.
- Evaluar calidad con datasets de referencia y métricas apropiadas.
- Para sistemas LLM: evals, trazabilidad, límites de costo/latencia, protección contra prompt injection, control de herramientas y revisión humana en acciones de impacto.
- No enviar datos sensibles a proveedores sin autorización y evaluación contractual.

## 7. Herramientas transversales recomendadas

- Git + GitHub: versionado y colaboración.
- GitHub Actions: CI/CD.
- Dependabot/Renovate: actualizaciones controladas.
- CodeQL o SAST equivalente: análisis estático.
- Secret scanning: detección de credenciales.
- Playwright: browser E2E.
- Docker: reproducibilidad/entornos cuando aporte valor.
- OpenTelemetry: instrumentación portable.
- Sentry: errores en aplicaciones, si hace falta.
- Renovate/Dependabot: automatización de updates.
- `mise`, `asdf` o herramientas equivalentes: fijar versiones de runtimes.
- `pre-commit`/lefthook: checks rápidos antes del commit.

No instales todo por defecto. Cada herramienta debe tener un dueño, configuración, señal útil y costo aceptable.

## 8. Selección por etapa

**Prototipo:** pocas dependencias, despliegue simple, validación rápida.  
**MVP con usuarios:** auth gestionada, backups, observabilidad básica, CI y tests de flujos críticos.  
**Producto en crecimiento:** SLO, performance tests, seguridad más profunda, migraciones robustas, revisión de costos.  
**Sistema crítico:** threat modeling formal, segregación de funciones, auditoría, recuperación probada, compliance y controles reforzados.

## 9. Fuentes de referencia

- Next.js Production Checklist: https://nextjs.org/docs/app/guides/production-checklist
- Next.js deployment: https://nextjs.org/docs/app/getting-started/deploying
- NIST SSDF: https://csrc.nist.gov/pubs/sp/800/218/final
- OWASP SAMM: https://owaspsamm.org/
- OpenTelemetry: https://opentelemetry.io/docs/

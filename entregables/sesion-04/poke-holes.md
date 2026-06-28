##Supuestos implícitos: 
 Existe infraestructura de reintentos. “Reintenta más tarde” asume cola de jobs, worker, cron o equivalente; el PRD no lo define y el stack listado no lo menciona.
 Todos los errores de Google merecen reintento. El AC3 no diferencia 5xx/timeout (reintentable) de 4xx permanentes (evento inválido, permisos revocados, cuota agotada de forma definitiva).
##Edge cases no cubiertos
 Varios cambios rápidos mientras la sync está pendiente (usuario edita fecha o estado dos veces antes de que termine el primer reintento). No hay criterio de orden, deduplicación ni “último estado gana”.
##Escenarios faltantes
 Qué pasa cuando los reintentos se agotan (fallo “no recuperable” del criterio de éxito del PRD: <5%). Sin límite de reintentos, intervalo ni acción final (alerta persistente, botón “reintentar ahora”, soporte).
##Riesgos no mencionados en la story
Duplicación de eventos por reintentos no idempotentes (el riesgo técnico más citado en integraciones con Calendar).
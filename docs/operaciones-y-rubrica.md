# Operacion y evidencias de Turi-Mar

Este documento describe los controles operativos disponibles y lo que aun debe
verificarse en Render, Supabase y GitHub antes de presentar la rubrica. No
reemplaza las capturas ni afirma que se hayan ejecutado tareas externas.

## 1. Observaciones APF3 y version final

- Incorporar el informe APF3 y registrar cada observacion, responsable, cambio
  asociado y evidencia de cierre. Ese informe no esta disponible en este
  repositorio, asi que no se pueden identificar ni declarar levantadas sus
  observaciones desde aqui.
- Desplegar la version final del frontend y del backend y probar el flujo
  principal de usuario en ambos. El backend se encuentra desplegado en Render
  segun las notas del proyecto; este cambio de codigo requiere un nuevo
  despliegue para quedar activo.
- Adjuntar la URL de cada despliegue, fecha/commit, resultado de pruebas y
  capturas sin credenciales ni datos personales.

## 2. Monitoreo y eventos

### Controles implementados en el backend

- `GET /api/live`: confirma que el proceso responde, sin depender de la base de
  datos.
- `GET /api/health`: comprueba PostgreSQL con `SELECT 1` y un limite de 3
  segundos. Devuelve HTTP 503 si la base de datos falla o excede el limite.
- `GET /api/metrics`: expone tiempo activo, solicitudes observadas, respuestas
  HTTP 5xx, solicitudes lentas y los umbrales vigentes. Los contadores son
  locales al proceso y se reinician al reiniciar o desplegar el servicio.
- Cada solicitud produce una linea JSON en stdout, visible en los logs de
  Render, con metodo, ruta, codigo HTTP y duracion. No registra query strings.

### Clasificacion y umbrales

| Nivel | Condicion | Accion |
| --- | --- | --- |
| `info` | Solicitud normal, menor de 1 s y respuesta no 5xx | Seguimiento en logs |
| `warning` | Solicitud de 1 s o mas y menor de 5 s | Revisar tendencia y dependencia afectada |
| `error` | Respuesta HTTP 5xx, o solicitud de 5 s o mas | Abrir/actualizar incidente y priorizar diagnostico |
| `error` | Fallo o timeout del chequeo PostgreSQL | Verificar estado de Supabase, conectividad y variables del servicio |

Despues del despliegue, consultar las tres rutas publicas y guardar capturas de
sus respuestas y de los logs de Render. `/api/metrics` es un contador en memoria,
no un historial ni un sistema de alertas; conservar evidencia periodica en el
dashboard de Render o en la herramienta de monitoreo que se configure.

## 3. Gestion de incidentes

Registrar cada incidente como GitHub Issue usando la plantilla
`/.github/ISSUE_TEMPLATE/incidente.yml` de este repositorio. Mantener el Issue
abierto hasta validar la solucion y cerrarlo con evidencia.

### Prioridad por impacto y urgencia

Impacto y urgencia se califican de 1 (bajo) a 3 (alto). Priorizar por el
producto impacto x urgencia:

| Puntaje | Prioridad | Respuesta inicial |
| --- | --- | --- |
| 6-9 | P1 - critica | Atender inmediatamente; avisar al responsable y actualizar el Issue |
| 3-5 | P2 - alta | Atender en el mismo dia y comunicar el estado |
| 1-2 | P3 - normal | Registrar, planificar y revisar en el siguiente ciclo |

### Flujo

1. Detectar y registrar hora, entorno, sintomas, alcance y evidencia sin secretos.
2. Evaluar impacto y urgencia; asignar prioridad y responsable.
3. Mitigar con el cambio minimo seguro y comunicar actualizaciones en el Issue.
4. Verificar salud, flujo afectado y ausencia de regresiones.
5. Documentar causa, resolucion, commit/despliegue y evidencia; cerrar solo tras
   validar la recuperacion.
6. Si se repite, crear acciones preventivas y enlazarlas al incidente.

La plantilla y el proceso quedan preparados en el repositorio. Para acreditar
incidentes registrados y resueltos se necesitan Issues reales con su historial;
no se crearon Issues de ejemplo para evitar presentar evidencia ficticia.

## 4. Continuidad, backups y alta disponibilidad

### Estado verificable desde el repositorio

- El servicio HTTP esta desplegado en Render segun `comentarios.txt`; la
  disponibilidad depende tambien de PostgreSQL/Supabase y de las plataformas.
- El repositorio no contiene configuracion ni evidencia que confirme backups
  automatizados de la base de datos, politica de retencion, restauracion probada,
  redundancia entre instancias o un RTO/RPO acordado.
- No se automatizan copias a GitHub Actions ni a otro tercero desde este
  repositorio: hacerlo podria exponer una copia de la base de datos y requiere
  autorizacion, destino seguro, cifrado, retencion y credenciales configuradas
  por el propietario.

### Acciones necesarias antes de afirmar cumplimiento

1. Confirmar en Supabase el mecanismo de backup disponible para el plan y
   proyecto, su frecuencia, retencion y responsable. Guardar evidencia de la
   configuracion, ocultando identificadores sensibles.
2. Definir RPO (perdida maxima de datos aceptable), RTO (tiempo objetivo de
   recuperacion), responsables y canal de comunicacion.
3. Ejecutar una restauracion en un entorno aislado, nunca sobre produccion;
   verificar tablas, relaciones y flujo de lectura/escritura.
4. Registrar fecha, entorno, pasos, resultado y evidencia de restauracion.
5. Acordar una medida de disponibilidad adicional (por ejemplo, redundancia y
   comprobacion externa) y demostrarla con evidencia del proveedor.
6. Repetir y documentar la prueba periodicamente y despues de cambios relevantes.

## Lista de evidencias para la entrega

- [ ] Informe APF3 con todas las observaciones y su evidencia de cierre.
- [ ] URLs y commit de las versiones finales desplegadas; prueba funcional sin
      errores visibles.
- [ ] Capturas de `/api/live`, `/api/health`, `/api/metrics` y logs de Render
      posteriores al despliegue.
- [ ] Issues reales con impacto, urgencia, prioridad, seguimiento y resolucion.
- [ ] Configuracion y ejecuciones reales de backups, con prueba de restauracion.
- [ ] Evidencia de RTO/RPO y de la medida de alta disponibilidad elegida.

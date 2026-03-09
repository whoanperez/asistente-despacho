# Registro General de Compromisos
## {{DEPENDENCIA}} — {{NOMBRE_ENTIDAD}}

> **FUENTE DE VERDAD.** Todos los compromisos de la dependencia se registran aquí. Los archivos por persona, por proyecto y el dashboard se derivan de esta tabla.

**Último ID asignado:** {{SIGLA}}-2026-000
**Total activos:** 0
**Última actualización:** {{FECHA_ACTIVACION}}

---

## Compromisos activos

| ID | Fecha registro | Origen | Área/Proceso | Descripción | Tipo | Responsable | Equipo apoyo | Dependencia rel. | Fecha límite | Urgente | Importante | Prioridad | Estado | % Avance | Observaciones | Reunión origen | Fecha cierre |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | *Sin compromisos registrados aún* | — | — | — | — | — | — | — | — | — | — | — | — | — |

---

## Instrucciones para Claude

### Al registrar un nuevo compromiso:
1. Incrementar el último ID asignado ({{SIGLA}}-2026-001, -002, etc.)
2. Actualizar el contador "Último ID asignado" arriba
3. Actualizar el contador "Total activos"
4. Calcular la prioridad automáticamente:
   - Urgente=Sí + Importante=Sí → 🔴 HACER YA
   - Urgente=No + Importante=Sí → 🟠 PLANIFICAR
   - Urgente=Sí + Importante=No → 🟡 DELEGAR
   - Urgente=No + Importante=No → 🟢 NORMAL
   - Si faltan ≤3 días para fecha límite → elevar a urgente automáticamente
5. Si el directivo no proporciona un campo obligatorio → PREGUNTAR antes de registrar

### Al actualizar un compromiso:
1. Modificar la fila correspondiente
2. Actualizar estado, avance, observaciones
3. Si pasa a "Completado" → registrar fecha de cierre
4. Actualizar el contador "Total activos" (restar completados/cancelados)

### Al archivar:
- Al cierre trimestral: mover completados/cancelados a `archivo/YYYY-QX.md`
- Nunca borrar compromisos — solo archivar

# Guía de Usuario — AsistenteDespacho
## Para la asistente de despacho

**¿Qué es esto?** AsistenteDespacho es tu asistente virtual de gestión. Le hablas como le hablarías a una persona y él registra, organiza y te recuerda todo lo que tiene pendiente el despacho.

**¿Dónde funciona?** En Claude (la aplicación de escritorio "Cowork" o en claude.ai desde el navegador).

**¿Necesito saber de tecnología?** No. Solo necesitas saber escribir.

---

## Tus 3 momentos del día

### ☀️ MAÑANA — "¿Qué hay para hoy?"

Abre Claude y escribe cualquiera de estas frases:

```
"¿Qué vence hoy?"
"¿Qué tiene pendiente el doctor Rincón esta semana?"
"Dashboard"
"¿Qué hay urgente?"
```

Claude te responde con un resumen: cuántos compromisos hay activos, cuáles están en rojo, cuáles vencen pronto, y quién tiene la carga más pesada.

**Ejemplo de conversación:**

> **Tú:** ¿Qué vence esta semana?
>
> **Claude:** Esta semana vencen 3 compromisos:
> - 🔴 SDM-JUR-2026-002 — Contestación demanda cicloruta (10 mar) — María Isabel, 40%
> - 🔴 SDM-JUR-2026-001 — Estudios previos semaforización (12 mar) — María Ximena, 60%
> - 🟠 SDM-JUR-2026-004 — Recurso de reposición cobro (14 mar) — Hernán, 30%

---

### 📋 DURANTE EL DÍA — Registrar en tiempo real

Cada vez que salga un compromiso nuevo (de una reunión, una llamada, una instrucción del Subsecretario, un correo), simplemente escríbelo como se lo contarías a alguien:

```
"Registra: el doctor Rincón necesita que María Ximena tenga listos los estudios
previos del contrato de cámaras para el 15 de abril, es importante pero no urgente"
```

```
"De la reunión con IDU salieron dos compromisos: uno para María Isabel, revisar
el convenio interadministrativo antes del viernes, y otro para Natalia, emitir
concepto sobre la cláusula de reversión antes del 20 de marzo"
```

```
"Actualiza el compromiso de la contestación de demanda — ya está en 80%,
María Isabel recibió las pruebas de Infraestructura"
```

```
"El compromiso SDM-JUR-2026-003 del concepto de peaje urbano se canceló,
la Subsecretaría de Política cambió de enfoque"
```

**No necesitas acordarte del código del compromiso.** Claude entiende si le dices "el de la demanda de la cicloruta" o "el tema de Contraloría".

---

### 🌙 CIERRE DEL DÍA — Revisar y reportar

Al final del día (o cuando el Subsecretario pregunte "¿cómo vamos?"):

```
"Actualiza el dashboard"
"Dame el reporte de hoy"
"¿Qué quedó pendiente de la reunión de esta mañana?"
"Genera el reporte semanal"
```

Si el Subsecretario necesita un Excel para una reunión o para presentar en comité:

```
"Exporta la matriz de compromisos a Excel"
"Dame el Excel solo de lo que tiene María Ximena pendiente"
```

---

## Frases que Claude entiende

No tienes que memorizar comandos exactos. Claude entiende lenguaje natural. Aquí van ejemplos de lo que puedes decir para cada acción:

### Registrar compromisos
- "Registra que..."
- "Anota que el doctor necesita..."
- "De la reunión salió un compromiso para..."
- "Nuevo pendiente: ..."
- "Agrega a la lista que..."

### Consultar estado
- "¿Qué tiene pendiente [nombre]?"
- "¿Cómo va lo de [tema]?"
- "¿Qué vence esta semana?"
- "¿Cuántos compromisos hay con Contraloría?"
- "Dashboard"
- "¿Qué hay en rojo?"

### Actualizar compromisos
- "Actualiza: [tema] ya va en 70%"
- "El compromiso de [tema] se completó"
- "María Isabel terminó lo de la demanda"
- "El tema de [X] está bloqueado porque..."
- "Cambia la fecha límite de [tema] al [fecha]"

### Reuniones
- "Registra la reunión de hoy con [entidad]"
- "De la reunión del comité salieron estos compromisos: ..."
- "¿Qué compromisos salieron de la última reunión con IDU?"

### Reportes
- "Reporte semanal"
- "Exporta a Excel"
- "¿Cómo vamos este mes?"
- "Resumen para el doctor Rincón"

---

## Las prioridades — cómo funcionan

Claude clasifica todo automáticamente con colores:

| Color | Significado | ¿Qué hacer? |
|---|---|---|
| 🔴 **HACER YA** | Urgente + Importante | Atender hoy o mañana |
| 🟠 **PLANIFICAR** | No urgente + Importante | Programar esta semana/mes |
| 🟡 **DELEGAR** | Urgente + No importante | Verificar que alguien lo esté haciendo |
| 🟢 **NORMAL** | Ni urgente ni importante | Hacer cuando haya tiempo |

**Regla automática:** Si algo vence en 3 días o menos, Claude lo sube a 🔴 automáticamente, así no lo hayas marcado como urgente.

Cuando registres un compromiso, Claude te va a preguntar:
1. ¿Es urgente? (¿hay presión de tiempo?)
2. ¿Es importante? (¿tiene impacto alto si no se hace?)

Si no le dices, Claude lo infiere del contexto. Si te equivocas, puedes corregirlo después: *"Cambia el de Contraloría a urgente"*.

---

## Datos que Claude siempre te va a pedir

Para registrar un compromiso, Claude necesita mínimo 4 cosas:

1. **¿Qué hay que hacer?** (descripción clara)
2. **¿Quién lo hace?** (responsable)
3. **¿Para cuándo?** (fecha límite)
4. **¿Es urgente/importante?** (o Claude lo infiere)

Si no le das alguno, te lo pregunta antes de registrar. Nunca asume.

---

## Preguntas frecuentes

**¿Puedo borrar un compromiso?**
No se borran, se cancelan. Dile: *"Cancela el compromiso SDM-JUR-2026-005"* y Claude lo marca como cancelado con la razón.

**¿Qué pasa si me equivoco en algo?**
Dile: *"Corrige el compromiso [X]: el responsable no es María Isabel sino Natalia"* y Claude lo actualiza.

**¿Puedo registrar muchos compromisos a la vez?**
Sí. Dile: *"De la reunión salieron 5 compromisos: 1) ... 2) ... 3) ..."* y Claude registra todos.

**¿Claude se acuerda de todo entre sesiones?**
Sí, mientras la carpeta del sistema esté seleccionada en Cowork. Todo queda guardado en los archivos .md.

**¿Qué hago si Claude no entiende lo que le digo?**
Reescríbelo más simple. Claude funciona mejor con frases directas: *"Registra que María Ximena tiene que entregar los estudios previos antes del viernes"*.

**¿Puedo pedirle que me escriba un memorando o un oficio?**
Eso no es parte de AsistenteDespacho (es un sistema de seguimiento, no de redacción). Pero Claude puede hacerlo si se lo pides — solo no quedará registrado como compromiso.

---

## Resumen en una frase

**En la mañana** le preguntas qué hay pendiente. **Durante el día** le dictas lo que sale de reuniones, llamadas e instrucciones. **En la noche** le pides el resumen. Eso es todo.

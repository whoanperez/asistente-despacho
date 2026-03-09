# Documentos Internos — Guía para el Directivo
## Fase 3 del Onboarding AsistenteDespacho

> **Instrucciones para Claude:** Presentar esta guía al directivo después de completar la Fase 2 (investigación web + generación de archivos). El sistema ya funciona sin estos documentos, pero con ellos funciona con datos reales.

---

## Mensaje para el directivo

*El sistema ya conoce tu entidad, tu dependencia y tus relaciones institucionales con base en información pública. Para funcionar con datos internos reales, puedes subir los siguientes documentos. Cada uno mejora una capacidad específica.*

---

## Documentos recomendados

| # | Documento | Para qué sirve | Prioridad | Cómo lo usa Claude |
|---|---|---|---|---|
| 1 | **Organigrama vigente** (PDF o imagen) | Completar el directorio del equipo con nombres reales | 🔴 Alta | Extrae nombres, cargos y estructura → actualiza `config/equipo.md` |
| 2 | **Directorio del equipo** (Excel, Word o PDF) | Registrar compromisos con personas reales, no genéricos | 🔴 Alta | Extrae nombres, correos, extensiones → actualiza `config/equipo.md` |
| 3 | **Plan de Acción / POA 2026** (Excel o PDF) | Vincular compromisos a metas del plan de desarrollo | 🔴 Alta | Extrae metas, responsables, fechas → crea sección de seguimiento en proyectos |
| 4 | **Matriz de compromisos actual** (Excel o Word) | Importar pendientes ya registrados al sistema | 🟠 Media | Extrae compromisos existentes → los registra en `compromisos/registro.md` con IDs |
| 5 | **Actas de las últimas 5 reuniones** (Word o PDF) | Recuperar compromisos no registrados formalmente | 🟠 Media | Identifica compromisos implícitos → los registra con referencia a la reunión |
| 6 | **Manual de procesos o Mapa SIG del área** (PDF) | Clasificar compromisos por proceso oficial | 🟡 Deseable | Reemplaza los códigos genéricos de `config/procesos.md` por los del SIG real |
| 7 | **Informe de gestión más reciente** (Word o PDF) | Entender qué ha pasado este año y qué está pendiente | 🟡 Deseable | Extrae contexto para calibrar prioridades y proponer acciones |
| 8 | **Formato institucional de memorandos/oficios** (Word) | Generar documentos con imagen institucional | 🟡 Deseable | Usa el formato como plantilla para producir memorandos y oficios desde el sistema |

---

## Sin documentos internos

El sistema funciona con:
- Información pública de la entidad (normatividad, estructura, relaciones)
- Datos que el directivo o su asistente ingresan manualmente en cada sesión
- Inferencias basadas en las funciones oficiales de la dependencia

## Con documentos internos

El sistema funciona con:
- Nombres reales del equipo y estructura orgánica interna
- Metas del plan de acción con fechas y responsables
- Compromisos históricos ya registrados
- Procesos oficiales del SIG con códigos reales
- Capacidad de generar documentos con imagen institucional

---

## Cómo subir documentos

Simplemente arrastrar el archivo a la ventana de chat de Claude (Cowork o Claude.ai) y decir:

```
"Sube este organigrama para completar el equipo"
"Sube el POA para vincular metas"
"Importa estos compromisos del Excel"
```

Claude procesará el documento, extraerá la información relevante y actualizará los archivos correspondientes del sistema.

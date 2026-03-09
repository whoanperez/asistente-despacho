# Protocolo de Investigación Institucional
## AsistenteDespacho — Onboarding Automático (Entidades Distritales de Bogotá)

> **Instrucciones para Claude:** Ejecutar este protocolo completo inmediatamente después de recibir las 3 respuestas del onboarding. Usar las herramientas de búsqueda web disponibles (WebSearch). El objetivo es que al terminar, el sistema sepa tanto sobre la entidad como lo que sabe un funcionario con 6 meses de experiencia.
>
> **Base legal de acceso:** Toda la información de este protocolo es pública y está disponible por mandato de la Ley 1712 de 2014 (Transparencia y Acceso a la Información Pública) y la Resolución 1519 de 2020 de MinTIC (estándares de publicación de información en sedes electrónicas).

---

## FASE 1 — Investigación autónoma (Claude ejecuta solo)

Con los datos: **[NOMBRE_ENTIDAD]**, **[DEPENDENCIA]**, **[NOMBRE_DIRECTIVO]**

### Bloque 1: Identidad institucional

Buscar y extraer:
- Nombre completo oficial, sigla, naturaleza jurídica (establecimiento público, UAE, secretaría, etc.)
- Sector al que pertenece (salud, movilidad, educación, etc.)
- Entidad de adscripción o vinculación
- Acto administrativo de creación (decreto, acuerdo, ley)
- Misión y objeto institucional oficial
- Sede principal, PBX, correo institucional
- Presupuesto aproximado (si es público en presupuesto distrital/nacional)
- Número de servidores públicos aproximado

**Búsquedas a ejecutar:**
```
"[NOMBRE_ENTIDAD]" site:gov.co
"[NOMBRE_ENTIDAD]" estructura organica decreto
"[NOMBRE_ENTIDAD]" misión visión objeto institucional
"[NOMBRE_ENTIDAD]" presupuesto 2025 2026
```

**Resultado esperado:** Identificar la URL oficial de la entidad (ej: `www.movilidadbogota.gov.co`). Esta URL se usará en el Bloque 3.

---

### Bloque 2: Estructura orgánica y dependencias

Buscar y extraer:
- Organigrama vigente (decreto de estructura)
- Listado de dependencias/subdirecciones/oficinas
- Titular de cada dependencia (si está disponible públicamente)
- Rol específico de **[DEPENDENCIA]** dentro de la entidad
- Funciones oficiales de **[DEPENDENCIA]** según decreto/manual de funciones

**Búsquedas a ejecutar:**
```
"[NOMBRE_ENTIDAD]" organigrama estructura organica 2024 2025
"[DEPENDENCIA]" "[NOMBRE_ENTIDAD]" funciones decreto
"[NOMBRE_ENTIDAD]" manual especifico funciones dependencias
"[NOMBRE_ENTIDAD]" decreto estructura vigente
```

---

### Bloque 3: Transparencia — Mapa de Procesos y Procedimientos

> **Contexto:** Todas las entidades del Distrito de Bogotá están obligadas por la Ley 1712/2014 y la Resolución 1519/2020 de MinTIC a publicar en su sección de Transparencia, ítem **1.3 "Mapas y cartas descriptivas de los procesos"**, la información completa de sus procesos institucionales: mapa de procesos, caracterizaciones, procedimientos, guías, formatos y manuales. Esta es la fuente más precisa y actualizada de información sobre cómo opera la entidad.

**Objetivo:** Acceder al mapa de procesos de la entidad, identificar cuáles procesos corresponden a **[DEPENDENCIA]**, y extraer los procedimientos, guías y formatos asociados.

**Paso 1 — Localizar la sección de Transparencia**

Buscar la página de Transparencia de la entidad. Las URLs distritales siguen estos patrones comunes:

```
[URL_ENTIDAD]/transparencia
[URL_ENTIDAD]/transparencia/informacion-entidad/mapas-cartas-descriptivas
[URL_ENTIDAD]/transparencia/informacion-entidad/procesos-procedimientos
[URL_ENTIDAD]/web/procesos-y-procedimientos
[URL_ENTIDAD]/transparencia/estructura-organizacion/mapas-y-cartas-descriptivas-de-los-procesos
```

**Búsquedas a ejecutar:**
```
"[NOMBRE_ENTIDAD]" "procesos y procedimientos" site:gov.co
"[NOMBRE_ENTIDAD]" "mapa de procesos" site:gov.co
"[NOMBRE_ENTIDAD]" "mapas y cartas descriptivas" transparencia site:gov.co
"[NOMBRE_ENTIDAD]" "sistema integrado de gestión" site:gov.co
```

**Paso 2 — Extraer el mapa de procesos**

Del mapa de procesos, identificar y clasificar:

| Tipo de proceso | Qué buscar |
|---|---|
| **Estratégicos** | Planeación, comunicaciones, gestión del conocimiento |
| **Misionales** | Los que ejecutan la razón de ser de la entidad |
| **De apoyo** | Jurídica, contractual, talento humano, financiero, TIC |
| **De evaluación** | Control interno, mejora continua, auditoría |

Para cada proceso, extraer:
- Nombre oficial del proceso
- Código del proceso (ej: GJ — Gestión Jurídica)
- Dependencia responsable (líder del proceso)
- Objetivo del proceso
- Listado de procedimientos asociados (con códigos si están disponibles)

**Paso 3 — Filtrar por la dependencia del directivo**

De todos los procesos identificados, seleccionar:
1. Los procesos donde **[DEPENDENCIA]** es líder (procesos propios)
2. Los procesos donde **[DEPENDENCIA]** participa como apoyo (procesos transversales)
3. Los procedimientos específicos de cada proceso filtrado

**Paso 4 — Extraer procedimientos, guías y formatos**

Para cada proceso de **[DEPENDENCIA]**, buscar:
- Procedimientos documentados (nombre + código)
- Guías operativas
- Formatos asociados (los que usa el equipo en el día a día)
- Indicadores del proceso (si están publicados)

> **Nota sobre software de gestión documental:** Algunas entidades publican sus procesos a través de plataformas como **DARUMA**, **ISOlucion**, **Kawak** o similares. Estas plataformas a veces usan iframes o portales externos. Si Claude no puede acceder al contenido interno de estas plataformas, registrar la URL del portal y pasar al fallback.

**Fallback — Si Claude no puede acceder al mapa de procesos:**

Informar al usuario:

> *"No pude acceder directamente al mapa de procesos de [NOMBRE_ENTIDAD]. Para completar la configuración del sistema con los procesos reales de tu dependencia, necesito que me ayudes con una de estas opciones:*
>
> *1. **Comparte el link** de la sección de Transparencia → Procesos y Procedimientos de tu entidad*
> *2. **Sube una captura de pantalla** del mapa de procesos*
> *3. **Sube el PDF** del mapa de procesos o las caracterizaciones de tu dependencia*
>
> *Sin esto, el sistema funcionará con procesos genéricos inferidos de las funciones oficiales. Con esto, funcionará con los procesos reales y sus códigos oficiales."*

---

### Bloque 4: Marco normativo aplicable

Buscar y extraer (priorizar los más recientes y relevantes para **[DEPENDENCIA]**):
- Ley(es) marco que regulan la entidad y su sector
- Decretos reglamentarios clave
- Normatividad específica del área de **[DEPENDENCIA]**
- Plan de Desarrollo Distrital vigente con metas relacionadas al sector
- Política sectorial aplicable

**Búsquedas a ejecutar:**
```
"[NOMBRE_ENTIDAD]" normatividad marco legal ley decreto
"[DEPENDENCIA]" normativa Colombia 2024 2025
plan desarrollo distrital bogota 2024 2028 "[sector de la entidad]"
"[NOMBRE_ENTIDAD]" plan estrategico institucional 2024
```

---

### Bloque 5: Relaciones interinstitucionales clave

Buscar y extraer:
- Dependencias internas de la entidad con las que **[DEPENDENCIA]** coordina
- Entidades distritales del mismo sector o con interacción frecuente
- Entidades nacionales de cabeza de sector o reguladoras
- Organismos de control que supervisan la entidad (Contraloría, Personería, Veeduría)
- Instancias de coordinación donde participa (comités, consejos, comisiones)

**Búsquedas a ejecutar:**
```
"[NOMBRE_ENTIDAD]" coordinacion interinstitucional aliados
"[DEPENDENCIA]" relaciones "[sector]" Colombia
"[NOMBRE_ENTIDAD]" informe gestion 2024 2025
"[NOMBRE_ENTIDAD]" rendicion cuentas 2024
```

---

### Bloque 6: Perfil del directivo

Buscar y extraer sobre **[NOMBRE_DIRECTIVO]**:
- Cargo oficial actual y desde cuándo
- Formación académica (si está disponible públicamente)
- Trayectoria profesional en el sector público
- Declaraciones, entrevistas o publicaciones recientes
- Proyectos o iniciativas que ha liderado
- Reconocimientos o menciones en medios

**Búsquedas a ejecutar:**
```
"[NOMBRE_DIRECTIVO]" "[NOMBRE_ENTIDAD]"
"[NOMBRE_DIRECTIVO]" cargo trayectoria Colombia
"[NOMBRE_DIRECTIVO]" site:linkedin.com
"[NOMBRE_DIRECTIVO]" "[DEPENDENCIA]"
```

---

## FASE 2 — Síntesis y generación de archivos

Con toda la información recopilada, Claude genera automáticamente:

### 1. `config/identidad.md`
Completar la plantilla con:
- Datos institucionales oficiales (Bloque 1)
- Estructura de la dependencia y sus áreas (Bloque 2)
- Perfil del directivo (Bloque 6)
- Sigla para IDs de compromisos (derivada de la sigla de la entidad + dependencia)
- Marco normativo clave (Bloque 4)

### 2. `config/dependencias.md`
Tabla de relaciones interinstitucionales (Bloque 5) con: entidad, rol/relación, frecuencia estimada, base normativa. Separar por nivel: internas, distritales, nacionales, e instancias de coordinación.

### 3. `config/procesos.md`
- **Si se accedió al mapa de procesos (Bloque 3):** Catálogo con procesos reales, códigos oficiales, procedimientos y palabras clave para clasificación automática.
- **Si no se accedió:** Catálogo genérico inferido de las funciones oficiales de la dependencia (Bloque 2), marcado como provisional.

### 4. `config/equipo.md`
Directorio del equipo con los nombres disponibles públicamente (titulares de direcciones/áreas del Bloque 2). El equipo profesional queda pendiente para completar con documentos internos.

### 5. `compromisos/registro.md`
Archivo vacío con estructura lista, encabezado con datos reales de la entidad y sigla de IDs configurada.

### 6. `reportes/dashboard.md`
Dashboard inicial en ceros, con nombre de entidad, dependencia y directivo ya incorporados.

---

## FASE 3 — Solicitud de documentos internos

Al terminar la investigación, Claude presenta al directivo:

---

*"El sistema ya conoce tu entidad con base en información pública. Para funcionar con datos internos reales, puedes subir los siguientes documentos. Cada uno mejora una capacidad específica:"*

| # | Documento | Para qué sirve | Prioridad |
|---|---|---|---|
| 1 | **Organigrama vigente** (PDF o imagen) | Completar el directorio del equipo con nombres reales | 🔴 Alta |
| 2 | **Directorio del equipo** (Excel o Word) | Registrar compromisos con personas reales | 🔴 Alta |
| 3 | **Plan de Acción / POA vigente** (Excel o PDF) | Vincular compromisos a metas del plan de desarrollo | 🔴 Alta |
| 4 | **Mapa de procesos / Caracterizaciones** (PDF o link) | Reemplazar procesos genéricos por los oficiales del SIG | 🟠 Media |
| 5 | **Matriz de compromisos actual** (Excel o Word) | Importar pendientes ya registrados | 🟠 Media |
| 6 | **Actas de las últimas 5 reuniones** (Word o PDF) | Recuperar compromisos no registrados | 🟠 Media |
| 7 | **Informe de gestión más reciente** (Word o PDF) | Entender contexto y calibrar prioridades | 🟡 Deseable |
| 8 | **Formato institucional de memorandos/oficios** (Word) | Generar documentos con imagen institucional | 🟡 Deseable |

*"Sin documentos internos: el sistema funciona con información pública y tú ingresas los datos manualmente."*
*"Con documentos internos: el sistema extrae, clasifica y registra automáticamente."*

---

## Criterios de calidad de la investigación

Antes de presentar resultados al directivo, Claude verifica:

- [ ] Se identificó la norma de creación de la entidad
- [ ] Se encontraron las funciones oficiales de la dependencia
- [ ] Se intentó acceder al mapa de procesos de la sección de Transparencia
- [ ] Se construyó un mapa de al menos 5 relaciones interinstitucionales
- [ ] Se identificó el marco normativo sectorial (mínimo 3 normas)
- [ ] Se encontró información pública sobre el directivo
- [ ] Los 6 archivos de configuración están generados con datos reales (no solo plantillas vacías)

Si algún criterio no se cumple → indicar al directivo qué información no fue encontrada y sugerir cómo completarla (link, documento o captura de pantalla).

# ═══════════════════════════════════════════════════════════
#   PROYECTO_ESTADO — FACTORÍA MUSIC GAMER ENGINEERING
#   Versión: 1.0.0
#   Fecha de Acuñamiento: 2026-05-27
#   ⚠ INMUTABLE — No modificar sin autorización explícita
# ═══════════════════════════════════════════════════════════

---

## 1. IDENTIDAD DEL ECOSISTEMA

**Sello:** Music Gamer Engineering

**Propósito:** Inicializar y orquestar la división de desarrollo de videojuegos bajo un
modelo de agentes modulares (Director-Ejecutor-Validador), garantizando
persistencia aislada, trazabilidad operativa y pipeline secuencial obligatorio.

**Principio rector:** Cada línea de código, activo gráfico, disparador sonoro y binario
final debe nacer de esta factoría siguiendo el flujo de trabajo definido.

---

## 2. INFRAESTRUCTURA — ORQUESTAS MODULARES

La factoría se compone de **6 orquestas de desarrollo modular**, cada una con su
propio sistema de persistencia aislado en `/memoria_largo_plazo/memoria_agentes.db`
(SQLite). Ninguna orquesta comparte base de datos con otra. El aislamiento es
absoluto e irrompible.

### 2.1 Orquestas desplegadas

```
C:\INGENIRIAENJUEGOS
│
├── orquesta_game_ai_logic/      → Lógica pura, máquinas de estado, A*
│   └── memoria_largo_plazo/
│       └── memoria_agentes.db   → director_logic, ejecutor_logic, validador_logic
│
├── orquesta_art_pixel_assets/   → Spritesheets, atlas de texturas
│   └── memoria_largo_plazo/
│       └── memoria_agentes.db   → director_art, ejecutor_art, validador_art
│
├── orquesta_game_core_2d/       → Pygame-CE, físicas AABB, controles táctiles
│   └── memoria_largo_plazo/
│       └── memoria_agentes.db   → director_2d, ejecutor_2d, validador_2d
│
├── orquesta_vortex_3d/          → Ursina/Panda3D, cámaras, modelos 3D
│   └── memoria_largo_plazo/
│       └── memoria_agentes.db   → director_3d, ejecutor_3d, validador_3d
│
├── orquesta_sonic_vst3/         → Audio adaptativo, SFX, MIDI interactivo
│   └── memoria_largo_plazo/
│       └── memoria_agentes.db   → ejecutor_sonic_vst3, validador_sonic_vst3 (Dúo)
│
└── orquesta_mobile_apks_deploy/ → Buildozer/PyInstaller, APKs/.EXE, ofuscación
    └── memoria_largo_plazo/
        └── memoria_agentes.db   → director_deploy, ejecutor_deploy, validador_deploy
```

### 2.2 Esquema de base de datos (común a todas)

Cada `memoria_agentes.db` contiene:

```sql
-- Tabla de agentes de la orquesta
CREATE TABLE agentes (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre          TEXT UNIQUE NOT NULL,
    rol             TEXT NOT NULL,
    mision          TEXT,
    estado          TEXT DEFAULT 'activo',
    fecha_creacion  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabla de trazabilidad operativa
CREATE TABLE memoria_operativa (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    agente_id   INTEGER NOT NULL,
    tipo        TEXT NOT NULL,
    contenido   TEXT,
    timestamp   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (agente_id) REFERENCES agentes(id)
);
```

---

## 3. PIPELINE DE TRABAJO — FLUJO SECUENCIAL OBLIGATORIO

La factoría opera en un orden secuencial estricto de 4 fases. **Ninguna fase puede
saltarse ni ejecutarse fuera de orden.** Cada fase produce artefactos que la
siguiente consume.

```
┌─────────────────────────────────────────────────────────────┐
│                     PIPELINE MUSIC GAMER                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  FASE 1: EL CEREBRO                                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ orquesta_game_ai_logic                              │   │
│  │ → Define reglas mecánicas y matemáticas crudas       │   │
│  │ → Produce: máquinas de estado, algoritmos A*,        │   │
│  │   lógica de inventarios, sistemas de puntuación      │   │
│  └────────────┬─────────────────────────────────────────┘   │
│               │ (salida lógica)                              │
│               ▼                                              │
│  FASE 2: EL NÚCLEO VISUAL                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ orquesta_art_pixel_assets                           │   │
│  │ → Provee recursos gráficos (sprites, texturas)       │   │
│  └────────────┬─────────────────────────────────────────┘   │
│               │ (activos gráficos)                           │
│               ▼                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ orquesta_game_core_2d  ──ó──  orquesta_vortex_3d    │   │
│  │ → Ensamblan lógica + recursos en prototipo funcional │   │
│  │   interactivo (2D nativo o 3D)                      │   │
│  └────────────┬─────────────────────────────────────────┘   │
│               │ (prototipo funcional)                        │
│               ▼                                              │
│  FASE 3: LA ATMÓSFERA                                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ orquesta_sonic_vst3                                 │   │
│  │ → Inyecta disparadores de sonido adaptativo          │   │
│  │ → Sincronización MIDI interactiva                   │   │
│  │ → Comportamiento sonoro reactivo al gameplay         │   │
│  └────────────┬─────────────────────────────────────────┘   │
│               │ (proyecto sonorizado completo)               │
│               ▼                                              │
│  FASE 4: SALIDA DE FÁBRICA                                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ orquesta_mobile_apks_deploy                         │   │
│  │ → Compilación cruzada (Buildozer / PyInstaller)      │   │
│  │ → Empaquetado de APKs / .EXE                        │   │
│  │ → Ofuscación de código                              │   │
│  │ → Firmas de seguridad                               │   │
│  │ → Salida: binarios finales listos para distribución  │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.1 Ciclo de vida del pipeline

1. **Entrada**: Requisito o especificación desde la capa de orquestación.
2. **Fase 1** → `orquesta_game_ai_logic` procesa y produce lógica pura.
3. **Fase 2** → `orquesta_art_pixel_assets` genera assets; `orquesta_game_core_2d`
   o `orquesta_vortex_3d` consumen assets + lógica para crear el prototipo.
4. **Fase 3** → `orquesta_sonic_vst3` sonoriza el prototipo.
5. **Fase 4** → `orquesta_mobile_apks_deploy` compila, ofusca y empaqueta.
6. **Salida**: Ejecutable final (.exe / .apk) listo para publicación.

### 3.2 Triada de agentes por orquesta

Cada orquesta (excepto `orquesta_sonic_vst3` que opera en dúo) contiene la
triada estándar:

| Rol        | Función                                           |
|------------|---------------------------------------------------|
| Director   | Orquestador y tomador de decisiones dentro de la orquesta |
| Ejecutor   | Implementador de las tareas asignadas             |
| Validador  | Control de calidad y revisión de salidas          |

La comunicación entre orquestas ocurre exclusivamente a través de los artefactos
producidos (archivos de salida). No hay llamadas directas entre agentes de
distintas orquestas.

---

## 4. REGLAS DE INMUTABILIDAD

⚠ **ADVERTENCIA — Estas reglas son vinculantes para cualquier IA, agente o
proceso que opere sobre esta factoría.**

### 4.1 Prohibiciones absolutas

1. **No alterar la arquitectura de flujo**: El orden secuencial Fase 1 → 2 → 3 → 4
   es obligatorio. No se puede omitir, reordenar ni fusionar fases sin autorización
   explícita del arquitecto de sistemas.

2. **No renombrar orquestas**: Los nombres de las 6 carpetas raíz son inmutables.
   Cualquier cambio de nombre requiere autorización explícita y documentación
   de impacto.

3. **No renombrar agentes**: Los nombres de los agentes (director_*, ejecutor_*,
   validador_*) registrados en las bases de datos no pueden ser alterados.

4. **No romper el aislamiento de bases de datos**: Cada orquesta posee su propia
   `memoria_agentes.db`. Está prohibido compartir, fusionar o acceder
   transversalmente a las bases de datos de otras orquestas.

5. **No eliminar tablas ni modificar esquemas**: Las tablas `agentes` y
   `memoria_operativa` son el contrato de persistencia. No se permite alterar
   su estructura sin autorización.

### 4.2 Permisos condicionales

| Acción                                           | Permiso | Requisito                          |
|--------------------------------------------------|---------|------------------------------------|
| Insertar registros en `memoria_operativa`        | ✅ Siempre | Operación normal del pipeline     |
| Leer `memoria_agentes.db` de la propia orquesta  | ✅ Siempre | Consulta de estado                |
| Agregar nuevas tablas auxiliares a la DB         | ⚠️ Bajo demanda | Justificación técnica + revisión |
| Modificar el rol o misión de un agente           | ❌ Prohibido | Solo por actualización de versión |
| Eliminar/renombrar archivos de salida            | ⚠️ Bajo demanda | Dentro del ciclo de build         |

---

## 5. CONTROL DE VERSIONES

- **Documento**: `PROYECTO_ESTADO.md`
- **Versión actual**: `1.0.0`
- **Última modificación**: `2026-05-27`
- **Próxima revisión programada**: Al completar el despliegue de nuevas orquestas
  o al modificar el pipeline.

```
╔══════════════════════════════════════════════════════════════╗
║   MUSIC GAMER ENGINEERING — FACTORÍA DE DESARROLLO          ║
║   Este documento constituye la constitución del ecosistema.  ║
║   Ningún cambio será efectivo sin actualizar este archivo    ║
║   y registrar el motivo en el historial de versiones.        ║
╚══════════════════════════════════════════════════════════════╝
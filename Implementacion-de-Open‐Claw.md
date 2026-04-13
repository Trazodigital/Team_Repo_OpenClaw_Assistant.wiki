# Wiki de Arquitectura — OpenClaw Medical Assistant


> **Última actualización:** 2026-04-13

---

## Tabla de Contenido

1. [La Filosofía del Monorepo](#1-la-filosofía-del-monorepo)
2. [El Mapa del Tesoro (Directory Trees)](#2-el-mapa-del-tesoro)
3. [¿Qué copiamos del Baseline?](#3-qué-copiamos-del-baseline)
4. [El Motor — `apps/api`](#4-el-motor--appsapi)
5. [El Cerebro — `packages/openclaw-context`](#5-el-cerebro--packagesopenclaw-context)
6. [Ejemplo Práctico — Skills](#6-ejemplo-práctico--skills)

---

## 1. La Filosofía del Monorepo


### ¿Por qué no usar el repo viejo de OpenClaw directo?

| Problema del repo viejo | Solución en el monorepo |
|---|---|
| Todo estaba en una sola carpeta gigante | Separamos **Motor** (`apps/api`) del **Cerebro** (`packages/openclaw-context`) |
| Las configuraciones de Docker y deploy estaban mezcladas con la lógica médica | El contexto médico vive aislado y es reutilizable por cualquier app |
| No había tipado estricto — los datos médicos eran objetos genéricos (`any`) | Interfaces TypeScript estrictas para cada estructura clínica |
| Skills genéricos (clima, calendario) contaminaban el dominio médico | Solo portamos lo médicamente relevante |
| Un solo `package.json` con 200 dependencias | Cada paquete declara solo lo que necesita |

### El principio fundamental: **Separación de Responsabilidades**

```
┌─────────────────────────────────────────────────────┐
│                    MONOREPO                          │
│                                                     │
│  ┌──────────────┐         ┌───────────────────────┐ │
│  │  apps/api     │ ──usa──▶ packages/openclaw-     │ │
│  │  (El Motor)   │         │ context (El Cerebro)  │ │
│  │               │         │                       │ │
│  │ "Yo sé CÓMO   │         │ "Yo sé QUÉ extraer   │ │
│  │  llamar al    │         │  y CÓMO pedirlo al    │ │
│  │  LLM"         │         │  LLM"                 │ │
│  └──────────────┘         └───────────────────────┘ │
│                                                     │
│  ┌──────────────┐         ┌───────────────────────┐ │
│  │  apps/web     │         │ packages/config       │ │
│  │  (Frontend)   │         │ (Configuración)       │ │
│  └──────────────┘         └───────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

¿Por qué importa? Porque mañana podrías tener una `apps/mobile` o una `apps/webhook` que **también necesite el Cerebro médico**. Con el monorepo, solo importas `@team/openclaw-context` y listo — sin copiar-pegar código, sin repositorios duplicados, sin versiones desincronizadas.

---

## 2. El Mapa del Tesoro

### El Motor — `apps/api/`

```
apps/api/
├── package.json                  # Dependencias: @anthropic-ai/sdk, @team/openclaw-context
└── src/
    ├── HelloWorldTest.ts         # Placeholder (se va eventualmente)
    └── agent/
        ├── OpenClawEngine.ts     # La clase que orquesta todo el procesamiento
        └── local-test.ts         # Script para probar localmente con un transcript hardcoded
```

**Responsabilidad:** Este es el brazo mecánico del hospital. No sabe medicina — solo sabe cómo operar la máquina (el LLM). Recibe una orden ("analiza este transcript"), la ejecuta, y devuelve el resultado.

### El Cerebro — `packages/openclaw-context/`

```
packages/openclaw-context/
├── package.json                  # Sin dependencias externas — puro conocimiento
└── src/
    ├── index.ts                  # Barrel export — la puerta de entrada al paquete
    ├── models.ts                 # Interfaces TypeScript: PatientRecord, Symptom, Diagnosis, etc.
    └── prompts.ts                # MEDICAL_SYSTEM_PROMPT + buildUserMessage()
```

**Responsabilidad:** Este es el **libro de texto de medicina** del hospital. Contiene el conocimiento: qué datos extraer, cómo pedirlos, y en qué formato devolverlos. Nunca ejecuta nada — solo define.

### La Raíz — Configuración compartida

```
/ (raíz del monorepo)
├── package.json                  # Scripts globales: lint, format, test, build
├── tsconfig.json                 # TypeScript compartido: ES2022, NodeNext, strict
├── pnpm-workspace.yaml           # Define los workspaces: apps/*, packages/*
├── vitest.config.ts              # Testing: corre tests de TODOS los paquetes
├── tsdown.config.ts              # Bundler: genera ESM + CJS + declaraciones .d.ts
├── .env.example                  # Template de variables de entorno
└── .github/workflows/ci.yml     # Pipeline: lint → format → test → secret scan
```

---

## 3. ¿Qué copiamos del Baseline?

Piensa en esto como una mudanza. No te llevas TODO del departamento viejo al nuevo — solo lo que sirve.

### Lo que SÍ trajimos (las cosas que sirven)

| Componente original | Dónde vive ahora | Por qué lo trajimos |
|---|---|---|
| Motor de orquestación LLM | `apps/api/src/agent/OpenClawEngine.ts` | Es el corazón del sistema — la lógica que llama al LLM y parsea la respuesta |
| Interfaces de datos médicos | `packages/openclaw-context/src/models.ts` | Definen la estructura de salida; las expandimos con campos clínicos reales |
| System prompt médico | `packages/openclaw-context/src/prompts.ts` | El "guión" que le dice al LLM cómo comportarse; lo reescribimos de cero con schema JSON |
| Patrón de configuración inyectable | `EngineConfig` en `OpenClawEngine.ts` | Permite cambiar modelo, API key y tokens sin tocar código |

### Lo que TIRAMOS a la basura (y por qué)

| Componente original | Razón del descarte |
|---|---|
| Dockerfile + docker-compose | Nuestro deploy será diferente — no necesitamos la infra vieja |
| Skills genéricos (clima, calendario, trivia) | No tienen nada que ver con medicina. Contaminaban el dominio |
| Configuración de base de datos embebida | Usaremos nuestra propia capa de persistencia |
| CLI interactivo del agente | El nuevo sistema es una API, no un chatbot de terminal |
| Tests del repo viejo | No aplican — la estructura de datos cambió completamente |
| Archivo `.env` con secrets hardcodeados | Seguridad básica: nunca portes secrets, solo el `.env.example` |
| Wrapper genérico multi-proveedor (OpenAI, Cohere, etc.) | Decisión de arquitectura: usamos Anthropic SDK directamente, sin abstracción innecesaria |

### La regla de oro de la migración

> **"Si no es médicamente relevante o estructuralmente necesario, no entra al monorepo."**

Cada línea de código que portamos es una línea que debemos mantener. Menos código = menos bugs = equipo más feliz.

---

## 4. El Motor — `apps/api`

### La analogía: La máquina de resonancia magnética

`OpenClawEngine` es como una **máquina de resonancia magnética** en un hospital:

1. **No sabe medicina.** La máquina no diagnostica — solo genera imágenes.
2. **Necesita un operador.** Alguien (el código que la invoca) le dice "escanea esta zona".
3. **Necesita un protocolo.** El radiólogo (el system prompt) le dice cómo tomar las imágenes.
4. **Devuelve datos crudos estructurados.** El resultado es un objeto tipado, no una opinión.

### Cómo funciona `OpenClawEngine.ts`

```typescript
import Anthropic from "@anthropic-ai/sdk";
import {
  type MedicalConsultationResult,
  type PatientRecord,
  MEDICAL_SYSTEM_PROMPT,
  buildUserMessage,
} from "@team/openclaw-context";

export interface EngineConfig {
  apiKey?: string;                        // Cae a ANTHROPIC_API_KEY si no se da
  model?: string;                         // Default: claude-sonnet-4-20250514
  maxTokens?: number;                     // Default: 4096
}

export class OpenClawEngine {
  private client: Anthropic;
  private model: string;
  private maxTokens: number;

  constructor(config: EngineConfig = {}) {
    this.client = new Anthropic({ apiKey: config.apiKey });
    this.model = config.model ?? "claude-sonnet-4-20250514";
    this.maxTokens = config.maxTokens ?? 4096;
  }

  async process(record: PatientRecord): Promise<MedicalConsultationResult> {
    // 1. Envía el transcript al LLM con el prompt médico
    const response = await this.client.messages.create({
      model: this.model,
      max_tokens: this.maxTokens,
      system: MEDICAL_SYSTEM_PROMPT,       // ← Viene del Cerebro
      messages: [{
        role: "user",
        content: buildUserMessage(record.transcript),  // ← También del Cerebro
      }],
    });

    // 2. Extrae el texto de la respuesta
    const text = response.content
      .filter((block) => block.type === "text")
      .map((block) => block.text)
      .join("");

    // 3. Parsea el JSON y devuelve el resultado tipado
    return JSON.parse(text) as MedicalConsultationResult;
  }
}
```

### El flujo paso a paso

```
PatientRecord { id, transcript }
         │
         ▼
┌─────────────────────────┐
│   OpenClawEngine        │
│                         │
│  1. Toma el transcript  │
│  2. Lo envuelve con     │
│     buildUserMessage()  │
│  3. Lo manda al LLM    │
│     con el SYSTEM       │
│     PROMPT médico       │
│  4. Recibe JSON         │
│  5. Lo parsea           │
│  6. Devuelve tipado     │
└────────┬────────────────┘
         │
         ▼
MedicalConsultationResult {
  patient, symptoms, diagnoses,
  prescriptions, followUp,
  rawNotesForDoctor
}
```

### El patrón Dynamic Skill Registry

Actualmente el engine ejecuta un solo skill fijo (extracción de consulta médica). Pero la arquitectura está pensada para escalar con un **registro dinámico de skills**:

```typescript
/**
 * Cada skill es un módulo que sabe hacer UNA cosa.
 * El engine no necesita saber qué skills existen en tiempo de compilación.
 */
export interface Skill<TInput, TOutput> {
  /** Identificador único del skill. */
  name: string;
  /** Descripción para logs y documentación. */
  description: string;
  /** El system prompt específico de este skill. */
  systemPrompt: string;
  /** Transforma el input crudo en el mensaje que el LLM recibe. */
  buildPrompt(input: TInput): string;
  /** Valida y parsea la respuesta del LLM. */
  parseResponse(raw: string): TOutput;
}

/**
 * El registry es un Map simple. Los skills se auto-registran al importarse.
 * Esto permite agregar skills nuevos sin modificar el engine.
 */
export class SkillRegistry {
  private skills = new Map<string, Skill<unknown, unknown>>();

  register(skill: Skill<unknown, unknown>): void {
    if (this.skills.has(skill.name)) {
      throw new Error(`Skill "${skill.name}" ya está registrado.`);
    }
    this.skills.set(skill.name, skill);
  }

  get(name: string): Skill<unknown, unknown> {
    const skill = this.skills.get(name);
    if (!skill) {
      throw new Error(`Skill "${name}" no encontrado en el registry.`);
    }
    return skill;
  }

  list(): string[] {
    return [...this.skills.keys()];
  }
}
```

La idea es que el engine se convierte en un **despachador genérico**:

```
"Oye engine, ejecuta el skill 'medical-triage' con este input"
         │
         ▼
Engine busca el skill en el registry
         │
         ▼
Usa el systemPrompt y buildPrompt() del skill
         │
         ▼
Manda al LLM → recibe respuesta
         │
         ▼
Usa parseResponse() del skill → devuelve resultado tipado
```

Es como un hospital donde **cualquier departamento puede registrar un nuevo tipo de estudio** (radiografía, análisis de sangre, electrocardiograma) sin que la recepción necesite ser reprogramada. La recepción solo sabe: "busca el departamento, manda al paciente, recibe el resultado".

---

## 5. El Cerebro — `packages/openclaw-context`

### La analogía: La biblioteca del hospital

Si el Motor es la máquina que ejecuta, el Cerebro es la **biblioteca médica** del hospital. Contiene tres estantes:

### Estante 1: Modelos (`models.ts`) — "¿Qué forma tienen los datos?"

Aquí definimos **qué información existe** en el dominio médico. Cada interface es como un formulario vacío del hospital:

```
┌──────────────────────────────────────────────────────────────┐
│ models.ts                                                     │
│                                                               │
│ ENTRADA:                                                      │
│   PatientRecord ─────── { id, transcript }                    │
│   "El papel donde está apuntada la consulta en bruto"         │
│                                                               │
│ SALIDA:                                                       │
│   MedicalConsultationResult ── El expediente completo:        │
│   ├── PatientInfo ──────── nombre, edad, sexo, alergias      │
│   ├── Symptom[] ────────── qué siente, dónde, hace cuánto    │
│   ├── Diagnosis[] ──────── condición, código ICD-10           │
│   ├── Prescription[] ───── medicamento, dosis, frecuencia     │
│   ├── FollowUp[] ──────── acciones de seguimiento             │
│   └── rawNotesForDoctor ── notas libres para el médico        │
└──────────────────────────────────────────────────────────────┘
```

Detalle clave: campos como `severitySelfRated` usan **union types** (`"mild" | "moderate" | "severe" | "unknown"`) en lugar de strings libres. Esto previene que el LLM invente valores como `"kinda bad"` — si no es uno de los cuatro valores permitidos, TypeScript truena en compilación.

### Estante 2: Prompts (`prompts.ts`) — "¿Cómo le hablamos al LLM?"

Dos cosas viven aquí:

1. **`MEDICAL_SYSTEM_PROMPT`** — El guión completo que le dice al LLM quién es, qué hacer, y qué formato usar. Incluye el schema JSON completo y las reglas clínicas (nunca inventar datos, usar null si no hay info, etc.).

2. **`buildUserMessage(transcript)`** — Una función simple que envuelve el transcript crudo en un formato limpio. ¿Por qué una función en vez de concatenar directamente? Porque así centralizamos el formato — si mañana queremos agregar metadata (fecha, ID de paciente, idioma), lo hacemos en un solo lugar.

### Estante 3: Skills (futuro) — "¿Qué sabe hacer el sistema?"

Aquí vivirán los skills médicos especializados. Cada skill es un módulo autocontenido con:
- Su propio system prompt
- Sus propios tipos de entrada/salida
- Su propia lógica de parseo

Los skills **no ejecutan nada** — solo definen *qué* hacer y *cómo* pedirlo. El Motor es quien realmente ejecuta.

### ¿Por qué separar todo esto en un paquete aparte?

1. **Reutilización:** `apps/web` puede importar los mismos tipos sin depender de `apps/api`.
2. **Testing independiente:** Puedes validar que los prompts y modelos son correctos sin levantar un servidor.
3. **Evolución separada:** El equipo médico puede modificar prompts sin tocar la infraestructura.
4. **Onboarding claro:** Un dev nuevo abre `packages/openclaw-context` y entiende todo el dominio médico en 3 archivos.

---

## 6. Ejemplo Práctico — Skills

### Caso real: `MedicalTriageSkill.ts`

Imagina que queremos un skill que, en vez de analizar una consulta completa, haga un **triage rápido**: lee el transcript y determina qué tan urgente es el caso.

Primero, definimos los tipos de este skill en el paquete de contexto:

#### `packages/openclaw-context/src/skills/triage.types.ts`

```typescript
/** Entrada: el mismo transcript que ya tenemos. */
export interface TriageInput {
  patientId: string;
  transcript: string;
}

/** Salida: nivel de urgencia + razonamiento. */
export interface TriageResult {
  urgencyLevel: "immediate" | "urgent" | "semi-urgent" | "non-urgent";
  estimatedESI: 1 | 2 | 3 | 4 | 5;        // Emergency Severity Index
  reasoning: string;
  redFlags: string[];                        // Síntomas de alarma detectados
  suggestedSpecialty: string | null;
}
```

#### `packages/openclaw-context/src/skills/triage.prompt.ts`

```typescript
export const TRIAGE_SYSTEM_PROMPT = `You are an emergency triage assistant.
Analyze the transcript and determine urgency using the Emergency Severity Index (ESI).

Return a JSON object:
{
  "urgencyLevel": "immediate | urgent | semi-urgent | non-urgent",
  "estimatedESI": 1-5,
  "reasoning": "brief clinical reasoning",
  "redFlags": ["list of alarming symptoms detected"],
  "suggestedSpecialty": "string | null"
}

## ESI Scale
- 1 (Immediate): Life-threatening. Resuscitation needed.
- 2 (Urgent): High risk, confused, severe pain, or lethargy.
- 3 (Semi-urgent): Stable but needs multiple resources.
- 4 (Non-urgent): Stable, needs one resource.
- 5 (Non-urgent): Stable, needs no resources.

Rules: Never overestimate urgency to be "safe". Be clinically accurate.
Return ONLY valid JSON.`;
```

#### `packages/openclaw-context/src/skills/MedicalTriageSkill.ts`

```typescript
import type { Skill } from "../skill.interface.js";
import type { TriageInput, TriageResult } from "./triage.types.js";
import { TRIAGE_SYSTEM_PROMPT } from "./triage.prompt.js";

/**
 * MedicalTriageSkill — evalúa urgencia clínica de un transcript.
 *
 * Analogía: Es el enfermero de la sala de emergencias que mira
 * al paciente y decide si pasa primero o espera en la sala.
 */
export const MedicalTriageSkill: Skill<TriageInput, TriageResult> = {
  name: "medical-triage",
  description: "Evaluates clinical urgency from a consultation transcript",
  systemPrompt: TRIAGE_SYSTEM_PROMPT,

  buildPrompt(input: TriageInput): string {
    return [
      `## Triage Request — Patient ${input.patientId}`,
      "",
      "### Raw Transcript",
      "",
      input.transcript,
    ].join("\n");
  },

  parseResponse(raw: string): TriageResult {
    const result: TriageResult = JSON.parse(raw);

    // Validación mínima de campos críticos
    const validLevels = ["immediate", "urgent", "semi-urgent", "non-urgent"];
    if (!validLevels.includes(result.urgencyLevel)) {
      throw new Error(
        `Triage: urgencyLevel inválido "${result.urgencyLevel}"`
      );
    }

    if (result.estimatedESI < 1 || result.estimatedESI > 5) {
      throw new Error(
        `Triage: ESI fuera de rango: ${result.estimatedESI}`
      );
    }

    return result;
  },
};
```

#### La interface `Skill` que necesitaría vivir en el contexto

```typescript
// packages/openclaw-context/src/skill.interface.ts

/**
 * Contrato que todo skill debe cumplir para ser registrado en el engine.
 *
 * Analogía: Es el "formato de solicitud" que todo departamento del hospital
 * debe llenar para que la recepción sepa cómo procesarlo.
 *
 * @typeParam TInput  — Lo que el skill recibe (transcript, imagen, etc.)
 * @typeParam TOutput — Lo que el skill devuelve (triage, diagnóstico, etc.)
 */
export interface Skill<TInput, TOutput> {
  /** Identificador único. Se usa como key en el SkillRegistry. */
  name: string;

  /** Descripción corta para logs y documentación. */
  description: string;

  /** El system prompt que configura al LLM para esta tarea específica. */
  systemPrompt: string;

  /** Convierte el input del skill al mensaje de texto que el LLM recibe. */
  buildPrompt(input: TInput): string;

  /** Parsea y valida la respuesta del LLM al tipo de salida. */
  parseResponse(raw: string): TOutput;
}
```

### Cómo se conecta al Engine con el Dynamic Skill Registry

```typescript
// apps/api/src/agent/setup.ts — Donde se arma todo

import { SkillRegistry } from "@team/openclaw-context";
import { MedicalTriageSkill } from "@team/openclaw-context/skills";
// Futuros skills se importan aquí:
// import { MedicalSummarySkill } from "@team/openclaw-context/skills";
// import { DrugInteractionSkill } from "@team/openclaw-context/skills";

// 1. Crear el registry
const registry = new SkillRegistry();

// 2. Registrar skills disponibles
registry.register(MedicalTriageSkill);

// 3. Usarlo en el engine
const skill = registry.get("medical-triage");

const response = await engine.executeSkill(skill, {
  patientId: "P-001",
  transcript: "Doctor: What brings you in today?..."
});

console.log(response.urgencyLevel);  // → "semi-urgent"
console.log(response.redFlags);      // → ["persistent headache for 3 weeks"]
```

### El diagrama completo

```
                        packages/openclaw-context/
                    ┌──────────────────────────────────┐
                    │                                  │
                    │  skill.interface.ts ◄──────────┐ │
                    │    define Skill<TInput,TOutput> │ │
                    │                                │ │
                    │  skills/                        │ │
                    │    ├── triage.types.ts          │ │
                    │    ├── triage.prompt.ts         │ │
                    │    └── MedicalTriageSkill.ts ───┘ │
                    │          implementa Skill          │
                    └──────────────┬───────────────────┘
                                   │ import
                                   ▼
                          apps/api/src/agent/
                    ┌──────────────────────────────────┐
                    │                                  │
                    │  setup.ts                        │
                    │    ├── crea SkillRegistry        │
                    │    ├── registra skills           │
                    │    └── expone al engine          │
                    │                                  │
                    │  OpenClawEngine.ts               │
                    │    ├── recibe skill + input      │
                    │    ├── usa skill.systemPrompt    │
                    │    ├── usa skill.buildPrompt()   │
                    │    ├── llama al LLM              │
                    │    └── usa skill.parseResponse() │
                    └──────────────────────────────────┘
```

---

## Glosario Rápido

| Término | Qué es | Analogía hospitalaria |
|---|---|---|
| **Monorepo** | Un solo repositorio con múltiples paquetes | Un hospital con múltiples departamentos |
| **Engine** | La clase que orquesta llamadas al LLM | La máquina de resonancia magnética |
| **Skill** | Un módulo que define una tarea específica | Un tipo de estudio médico (rayos X, sangre, etc.) |
| **SkillRegistry** | El mapa de skills disponibles | El directorio de departamentos del hospital |
| **System Prompt** | Las instrucciones que configuran al LLM | El protocolo que sigue el radiólogo |
| **PatientRecord** | Los datos crudos de entrada | El papel de la consulta manuscrita |
| **MedicalConsultationResult** | Los datos estructurados de salida | El expediente digital limpio |
| **Workspace** (`pnpm`) | Un paquete dentro del monorepo | Un piso del hospital |
| **Barrel Export** (`index.ts`) | Un archivo que re-exporta todo | La recepción del departamento |

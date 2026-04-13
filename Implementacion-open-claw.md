# Wiki Plug & Play — OpenClaw como Caja Negra


> **Este documento reemplaza la estrategia anterior** .
---

## Tabla de Contenido

1. [El Cambio de Estrategia (Plug & Play)](#1-el-cambio-de-estrategia)
2. [El Empaquetado (El Escritorio del Empleado)](#2-el-empaquetado)
3. [El Enchufe en la API](#3-el-enchufe-en-la-api)
4. [Ejemplo Práctico de Uso](#4-ejemplo-práctico-de-uso)

---

## 1. El Cambio de Estrategia


Eso es lo que hacíamos antes — portar el motor interno de OpenClaw pieza por pieza a `apps/api/src/agent/`. Reescribíamos `OpenClawEngine.ts`, copiábamos prompts, redefiníamos interfaces.

**El problema:**

| Riesgo del enfoque anterior | Consecuencia real |
|---|---|
| Reescribes lógica que ya funciona | Introduces bugs nuevos en código que estaba estable |
| El motor interno de OpenClaw tiene decisiones de diseño no documentadas | Cada "¿por qué hace esto?" te frena días |
| Si OpenClaw se actualiza upstream, tu copia diverge | Doble mantenimiento permanente |
| Tiempo de entrega se multiplica | En vez de semanas, toma meses |

**El nuevo enfoque — Plug & Play:**

> "Dale un escritorio al chef, una cocina, y dile: 'necesito un platillo de triage médico para la mesa 5'. Él ya sabe cómo hacerlo. Tú solo le pasas la orden."

```
ANTES (Cirugía):                    AHORA (Plug & Play):
                                    
Abrir OpenClaw ──►                  OpenClaw es una caja sellada.
Copiar lógica   ──►                 Le mandas un comando.
Reescribir      ──►                 Te devuelve un resultado.
Testear todo    ──►                 Fin.
Rezar           ──►                 
```

### ¿Por qué es mejor?

1. **Velocidad.** No reescribes nada. Importas y usas. Funciona hoy, no en tres meses.
2. **Estabilidad.** El motor interno lleva meses o años funcionando. No lo tocas, no lo rompes.
3. **Actualizaciones.** Si OpenClaw se actualiza, jalas la nueva versión y listo — tu código wrapper no cambia.
4. **Responsabilidad clara.** Si algo falla *dentro* de OpenClaw, es problema de OpenClaw. Si falla *fuera*, es tu código. No hay zona gris.
5. **Onboarding.** Un dev nuevo no necesita entender las entrañas de OpenClaw. Solo necesita saber: "le mando un prompt, me devuelve datos".

### ¿Qué pasa con lo que ya teníamos en `apps/api/src/agent/`?

El `OpenClawEngine.ts` y `local-test.ts` que escribimos antes **se deprecan**. Eran la implementación "cirugía" — una reescritura manual del motor. Ahora `apps/api` será un **wrapper delgado** que importa OpenClaw como dependencia y le delega el trabajo pesado.

---

## 2. El Empaquetado (El Escritorio del Empleado)

### La analogía: Darle escritorio al empleado nuevo

Cuando contratas a alguien, no redesañas las oficinas. Le das:
- Un escritorio (directorio en el monorepo)
- Una placa con su nombre (package.json)
- Acceso al edificio (pnpm-workspace.yaml)

Eso es exactamente lo que hacemos con el código legacy de OpenClaw.

### Paso 1 — Colocar el código en el monorepo

```
packages/
├── openclaw-context/        # Lo que YA tenemos (tipos, prompts)
├── openclaw-core/           # ← NUEVO: el código legacy completo
│   ├── package.json         # ← Lo único que nosotros creamos
│   └── ... (todo el código de 01_OpenClawBaseline tal cual)
└── config/
```

Lo crítico: **no modificas ningún archivo dentro de `openclaw-core/` excepto `package.json`**. El código entra tal como está. Si OpenClaw internamente usa CommonJS, ESM, Python llamado desde Node, lo que sea — no nos importa. Eso es problema del chef, no nuestro.

### Paso 2 — Crear el `package.json` mínimo

```jsonc
// packages/openclaw-core/package.json
{
  "name": "@team/openclaw-core",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "main": "./src/index.ts",        // Apunta al entry point real del baseline
  "types": "./src/index.ts",
  "exports": {
    ".": {
      "import": "./src/index.ts",
      "types": "./src/index.ts"
    }
  }
}
```

> **Nota para el equipo:** El campo `"main"` debe apuntar al archivo que OpenClaw exporta como su interfaz pública. Si el baseline usa un `index.js`, un `main.py` con un wrapper Node, o un `cli.ts` — ajusta aquí. El punto es que **este package.json es el adaptador**, no el código interno.

### Paso 3 — Registrar en el workspace

El `pnpm-workspace.yaml` de la raíz ya incluye `packages/*`:

```yaml
packages:
  - "apps/*"
  - "packages/*"     # ← openclaw-core ya queda incluido automáticamente
```

No hay que tocar nada. PNPM lo descubre solo.

### Paso 4 — Declarar la dependencia en `apps/api`

```jsonc
// apps/api/package.json
{
  "name": "@team/api",
  "dependencies": {
    "@team/openclaw-core": "workspace:*",     // ← El chef
    "@team/openclaw-context": "workspace:*"   // ← El libro de recetas (tipos, prompts)
  }
}
```

Después corres `pnpm install` desde la raíz y listo — PNPM crea los symlinks internos. `apps/api` ahora puede hacer `import { ... } from "@team/openclaw-core"`.

### Diagrama de dependencias

```
apps/api  (@team/api)
  │
  ├──depends──► packages/openclaw-core  (@team/openclaw-core)
  │               │
  │               └── Código legacy de OpenClaw, intocable
  │                   Solo exponemos su interfaz pública
  │
  └──depends──► packages/openclaw-context  (@team/openclaw-context)
                  │
                  └── Nuestros tipos médicos, prompts, interfaces de skill
                      Esto SÍ es nuestro y lo modificamos libremente
```

### ¿Qué pasa si OpenClaw tiene sus propias dependencias?

Si el baseline tiene su propio `package.json` con dependencias (axios, langchain, etc.), PNPM las instala automáticamente dentro del workspace. No necesitas hacer nada especial. Esa es la magia del monorepo — cada paquete maneja sus propias dependencias sin contaminar a los demás.

---

## 3. El Enchufe en la API

### La analogía: La recepcionista que le pasa las órdenes al chef

`apps/api/src/agentService.ts` es como la **recepcionista** del restaurante:

- Ella no cocina.
- Ella no sabe la receta.
- Solo toma la orden del cliente, la escribe en un papelito, y se la pasa al chef.
- Cuando el chef termina, ella le lleva el plato al cliente.

### `apps/api/src/agentService.ts`

```typescript
/**
 * agentService.ts — Wrapper delgado sobre OpenClaw.
 *
 * Este archivo es el ÚNICO punto de contacto entre nuestra API
 * y el motor legacy. Si mañana reemplazamos OpenClaw por otro motor,
 * solo se modifica este archivo.
 */

import { createAgent } from "@team/openclaw-core";
import type { MedicalConsultationResult } from "@team/openclaw-context";

// ── Inicialización ────────────────────────────────────
//
// createAgent() es la función pública que OpenClaw expone.
// Le pasamos solo configuración de alto nivel. No tocamos nada interno.
//
const agent = createAgent({
  apiKey: process.env.ANTHROPIC_API_KEY,
  model: process.env.OPENCLAW_MODEL ?? "claude-sonnet-4-20250514",
});

// ── Interfaz pública de nuestro servicio ──────────────

export interface AgentTaskResult<T = unknown> {
  success: boolean;
  data: T | null;
  error: string | null;
  durationMs: number;
}

/**
 * Ejecuta una tarea de alto nivel contra el agente OpenClaw.
 *
 * Ejemplos de prompts:
 *   - "Extrae los síntomas de esta consulta médica: ..."
 *   - "Clasifica la urgencia del siguiente transcript: ..."
 *   - "Resume este expediente en 3 oraciones: ..."
 *
 * La función no sabe (ni le importa) cómo OpenClaw resuelve la tarea.
 * Solo mide el tiempo, atrapa errores, y devuelve un resultado uniforme.
 */
export async function runAgentTask<T = MedicalConsultationResult>(
  prompt: string,
): Promise<AgentTaskResult<T>> {
  const start = performance.now();

  try {
    const result = await agent.run(prompt);

    return {
      success: true,
      data: result as T,
      error: null,
      durationMs: Math.round(performance.now() - start),
    };
  } catch (err) {
    return {
      success: false,
      data: null,
      error: err instanceof Error ? err.message : String(err),
      durationMs: Math.round(performance.now() - start),
    };
  }
}
```

### ¿Qué hace cada parte?

```
┌─────────────────────────────────────────────────────────┐
│ agentService.ts                                         │
│                                                         │
│  ┌──────────────────────┐                               │
│  │ createAgent(config)  │ ← Se ejecuta UNA vez al       │
│  │                      │   iniciar el servidor.         │
│  │ Devuelve un "agent"  │   Es como encender la cocina   │
│  │ listo para trabajar  │   del chef por la mañana.      │
│  └──────────┬───────────┘                               │
│             │                                           │
│             ▼                                           │
│  ┌──────────────────────┐                               │
│  │ runAgentTask(prompt)  │ ← Se ejecuta POR CADA pedido. │
│  │                       │   Es como cada orden nueva     │
│  │ 1. Mide el reloj      │   que llega al restaurante.   │
│  │ 2. Manda el prompt    │                               │
│  │ 3. Espera respuesta   │                               │
│  │ 4. Envuelve en        │                               │
│  │    AgentTaskResult    │                               │
│  │ 5. Si truena, atrapa  │                               │
│  │    el error limpio    │                               │
│  └──────────────────────┘                               │
└─────────────────────────────────────────────────────────┘
```

### ¿Por qué el wrapper genérico `AgentTaskResult<T>`?

Porque **desacoplamos el formato de respuesta de la API del formato interno de OpenClaw**. Si mañana OpenClaw cambia su interfaz de respuesta, solo tocamos `agentService.ts`. El resto de la API (`routes`, `controllers`, `handlers`) solo sabe que recibe un `AgentTaskResult` con `success`, `data`, y `error`. Nunca tocan OpenClaw directamente.

Es el mismo principio que en un hospital: los doctores no llaman al laboratorio directamente. Llenan una orden, se la dan a la recepción del laboratorio, y reciben un sobre sellado con el resultado. Si el laboratorio cambia de proveedor de reactivos, al doctor no le importa — el sobre sigue llegando igual.

---

## 4. Ejemplo Práctico de Uso

### Caso 1: Script local para probar (como el `local-test.ts` que teníamos)

```typescript
// apps/api/src/scripts/smoke-test.ts
//
// Ejecutar: npx tsx src/scripts/smoke-test.ts

import { runAgentTask } from "../agentService.js";

const messyTranscript = `
Doctor: Buenos días, pase y tome asiento. ¿Qué lo trae por aquí?

Paciente: Pues mire doc, traigo un dolor aquí en el pecho, del lado izquierdo,
ya tiene como unos cinco días. Se me va y regresa. Ayer en la noche me dio
bien fuerte y me asusté porque sentí como que me faltaba el aire.

Doctor: ¿Tiene antecedentes de problemas cardíacos en su familia?

Paciente: Sí, mi papá le dio un infarto a los 52. Y yo fumo como una cajetilla
diaria desde hace quince años. Ah, y soy alérgico a la aspirina.

Doctor: ¿Está tomando algún medicamento?

Paciente: Nomás losartán de 50 para la presión. Me lo recetaron el año pasado.

Doctor: Con lo que me describe — dolor torácico izquierdo intermitente, disnea,
tabaquismo activo, antecedente familiar de infarto temprano — necesitamos
descartar una angina inestable. Le voy a pedir un electrocardiograma ahorita
y una troponina. Si sale normal, complementamos con una prueba de esfuerzo.
Le receto nitroglicerina sublingual 0.4 mg en caso de dolor agudo. Pero si
el dolor regresa con la misma intensidad de anoche, vaya directo a urgencias.

Paciente: Sale doc. ¿Y mi nombre quedó bien? Roberto Mendoza, 48 años.

Doctor: Correcto. Lo veo en una semana con los resultados.
`;

async function main() {
  const result = await runAgentTask(
    `Extrae los datos clínicos estructurados de esta consulta médica:\n\n${messyTranscript}`,
  );

  if (result.success) {
    console.log(`Completado en ${result.durationMs}ms\n`);
    console.log(JSON.stringify(result.data, null, 2));
  } else {
    console.error(`Fallo (${result.durationMs}ms): ${result.error}`);
    process.exitCode = 1;
  }
}

main();
```

### Salida esperada

```json
{
  "patient": {
    "fullName": "Roberto Mendoza",
    "age": 48,
    "sex": "male",
    "knownAllergies": ["aspirina"]
  },
  "chiefComplaint": "Dolor torácico izquierdo intermitente de 5 días con disnea nocturna",
  "symptoms": [
    {
      "description": "Dolor en pecho del lado izquierdo, intermitente, con episodio severo nocturno",
      "bodyArea": "tórax izquierdo",
      "durationReported": "5 días",
      "severitySelfRated": "severe"
    },
    {
      "description": "Falta de aire acompañando el dolor torácico",
      "bodyArea": "sistema respiratorio",
      "durationReported": null,
      "severitySelfRated": "moderate"
    }
  ],
  "diagnoses": [
    {
      "condition": "Angina inestable (por descartar)",
      "icdCode": "I20.0",
      "confidence": "medium"
    }
  ],
  "prescriptions": [
    {
      "medication": "Nitroglicerina sublingual",
      "dosage": "0.4 mg",
      "frequency": "En caso de dolor agudo",
      "durationDays": null
    }
  ],
  "followUp": [
    {
      "action": "Electrocardiograma inmediato",
      "timeframe": "hoy"
    },
    {
      "action": "Troponina sérica",
      "timeframe": "hoy"
    },
    {
      "action": "Prueba de esfuerzo si resultados normales",
      "timeframe": null
    },
    {
      "action": "Consulta de seguimiento con resultados",
      "timeframe": "1 semana"
    }
  ],
  "rawNotesForDoctor": "Paciente fumador activo (1 cajetilla/día x 15 años). Antecedente paterno de IAM a los 52 años. Toma losartán 50mg para hipertensión. Alergia a aspirina limita opciones antiagregantes. Se indicó acudir a urgencias si recurre dolor severo."
}
```

### Caso 2: Uso desde una ruta HTTP (Express / Hono / Fastify)

```typescript
// apps/api/src/routes/consultation.ts

import { Hono } from "hono";
import { runAgentTask } from "../agentService.js";
import type { MedicalConsultationResult } from "@team/openclaw-context";

const app = new Hono();

app.post("/api/consultation/extract", async (c) => {
  const { transcript } = await c.req.json<{ transcript: string }>();

  if (!transcript?.trim()) {
    return c.json({ error: "transcript es requerido" }, 400);
  }

  const result = await runAgentTask<MedicalConsultationResult>(
    `Extrae los datos clínicos estructurados de esta consulta médica:\n\n${transcript}`,
  );

  if (!result.success) {
    return c.json({ error: result.error }, 502);
  }

  return c.json({
    data: result.data,
    meta: { processingTimeMs: result.durationMs },
  });
});

export default app;
```

```
POST /api/consultation/extract
Content-Type: application/json

{
  "transcript": "Doctor: ¿Qué lo trae?  Paciente: Me duele la rodilla..."
}
```

```
HTTP/1.1 200 OK

{
  "data": { "patient": { ... }, "symptoms": [ ... ], ... },
  "meta": { "processingTimeMs": 2341 }
}
```

### El flujo completo en un diagrama

```
                    Tu código                              La caja negra
              ┌────────────────────┐                 ┌────────────────────┐
              │                    │                 │                    │
  HTTP POST ──►  routes/           │                 │   @team/           │
  con          │  consultation.ts  │                 │   openclaw-core    │
  transcript   │       │           │                 │                    │
              │       ▼           │    prompt       │   ┌────────────┐  │
              │  agentService.ts  ──────────────────►   │ Motor LLM  │  │
              │  runAgentTask()   │                 │   │ Prompts    │  │
              │       │           │    JSON tipado   │   │ Skills     │  │
              │       ▼           ◄──────────────────   │ Parseo     │  │
              │  AgentTaskResult  │                 │   └────────────┘  │
              │  { success, data }│                 │                    │
              │       │           │                 │  NO TOCAR NADA    │
  HTTP 200 ◄──  JSON response    │                 │  AQUÍ DENTRO       │
              │                    │                 │                    │
              └────────────────────┘                 └────────────────────┘
              
              Esto lo mantenemos                    Esto lo actualizamos
              nosotros.                             jalando la nueva versión.
```

---

## Resumen ejecutivo para el equipo

| Pregunta | Respuesta |
|---|---|
| ¿Tocamos el código interno de OpenClaw? | **No. Nunca.** |
| ¿Dónde vive el código legacy? | `packages/openclaw-core/` |
| ¿Cómo lo importamos? | `import { createAgent } from "@team/openclaw-core"` |
| ¿Dónde vive el wrapper? | `apps/api/src/agentService.ts` |
| ¿Cómo se usa? | `runAgentTask("tu prompt aquí")` |
| ¿Qué devuelve? | `AgentTaskResult<T>` con `success`, `data`, `error`, `durationMs` |
| ¿Cómo actualizamos OpenClaw? | Reemplazamos el contenido de `packages/openclaw-core/` con la nueva versión |
| ¿Y si OpenClaw cambia su API pública? | Solo modificamos `agentService.ts` |
| ¿Nuestros tipos médicos propios? | Siguen en `packages/openclaw-context/` — eso es nuestro |

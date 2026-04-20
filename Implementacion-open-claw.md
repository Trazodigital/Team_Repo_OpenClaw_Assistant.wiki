<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">Wiki Plug &amp; Play — OpenClaw como Caja Negra</h1>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Última actualización:</strong> 20 de abril de 2026
<strong>Reemplaza:</strong> la versión anterior que proponía importar OpenClaw como módulo.
<strong>Corrección clave:</strong> OpenClaw no es una librería que se importa — es un gateway HTTP que ya corre como servicio. El wrapper es aún más simple de lo que pensábamos.</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Tabla de Contenido</h2>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#1-el-cambio-de-estrategia">El Cambio de Estrategia (Plug &amp; Play)</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#2-la-arquitectura-real">La Arquitectura Real</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#3-el-enchufe-en-la-api">El Enchufe en la API</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#4-ejemplo-pr%C3%A1ctico-de-uso">Ejemplo Práctico de Uso</a></li>
</ol>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">1. El Cambio de Estrategia</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Antes portábamos el motor interno de OpenClaw pieza por pieza a <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">apps/api/src/agent/</code>. Reescribíamos <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">OpenClawEngine.ts</code>, copiábamos prompts, redefiníamos interfaces.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>El problema:</strong></p>
<div class="overflow-x-auto w-full px-2 mb-6">
Riesgo del enfoque anterior | Consecuencia real
-- | --
Reescribes lógica que ya funciona | Introduces bugs nuevos en código que estaba estable
El motor interno de OpenClaw tiene decisiones de diseño no documentadas | Cada "¿por qué hace esto?" te frena días
Si OpenClaw se actualiza upstream, tu copia diverge | Doble mantenimiento permanente
Tiempo de entrega se multiplica | En vez de semanas, toma meses

</div><!--EndFragment-->
</body>
</html>Wiki Plug & Play — OpenClaw como Caja Negra

Última actualización: 20 de abril de 2026
Reemplaza: la versión anterior que proponía importar OpenClaw como módulo.
Corrección clave: OpenClaw no es una librería que se importa — es un gateway HTTP que ya corre como servicio. El wrapper es aún más simple de lo que pensábamos.


Tabla de Contenido

[El Cambio de Estrategia (Plug & Play)](https://github.com/Trazodigital/Team_Repo_OpenClaw_Assistant/wiki/Implementacion-open-claw/_edit#1-el-cambio-de-estrategia)
[La Arquitectura Real](https://github.com/Trazodigital/Team_Repo_OpenClaw_Assistant/wiki/Implementacion-open-claw/_edit#2-la-arquitectura-real)
[El Enchufe en la API](https://github.com/Trazodigital/Team_Repo_OpenClaw_Assistant/wiki/Implementacion-open-claw/_edit#3-el-enchufe-en-la-api)
[Ejemplo Práctico de Uso](https://github.com/Trazodigital/Team_Repo_OpenClaw_Assistant/wiki/Implementacion-open-claw/_edit#4-ejemplo-pr%C3%A1ctico-de-uso)


1. El Cambio de Estrategia
Antes portábamos el motor interno de OpenClaw pieza por pieza a apps/api/src/agent/. Reescribíamos OpenClawEngine.ts, copiábamos prompts, redefiníamos interfaces.
El problema:
Riesgo del enfoque anteriorConsecuencia realReescribes lógica que ya funcionaIntroduces bugs nuevos en código que estaba estableEl motor interno de OpenClaw tiene decisiones de diseño no documentadasCada "¿por qué hace esto?" te frena díasSi OpenClaw se actualiza upstream, tu copia divergeDoble mantenimiento permanenteTiempo de entrega se multiplicaEn vez de semanas, toma meses
El nuevo enfoque — Plug & Play:

"Dale un escritorio al chef, una cocina, y dile: 'necesito un platillo de triage médico para la mesa 5'. Él ya sabe cómo hacerlo. Tú solo le pasas la orden."

ANTES (Cirugía):                    AHORA (Plug & Play):

Abrir OpenClaw ──►                  OpenClaw es una caja sellada.
Copiar lógica   ──►                 Le mandas un HTTP request.
Reescribir      ──►                 Te devuelve un JSON.
Testear todo    ──►                 Fin.
Rezar           ──►
¿Por qué es mejor?

Velocidad. No reescribes nada. Le pegas al gateway con fetch(). Funciona hoy.
Estabilidad. El motor interno lleva meses funcionando. No lo tocas, no lo rompes.
Actualizaciones. npm update -g openclaw@latest y listo — tu código wrapper no cambia.
Responsabilidad clara. Si algo falla dentro de OpenClaw, es problema de OpenClaw. Si falla fuera, es tu código. No hay zona gris.
Onboarding. Un dev nuevo no necesita entender las entrañas de OpenClaw. Solo necesita saber: "le mando un prompt por HTTP, me devuelve JSON".

¿Qué pasa con lo que ya teníamos en apps/api/src/agent/?
El OpenClawEngine.ts y local-test.ts que escribimos antes se deprecan. Eran la implementación "cirugía". Ahora apps/api será un wrapper delgado que le hace HTTP requests al gateway de OpenClaw.

2. La Arquitectura Real
Corrección importante: OpenClaw es un servicio, no una librería
La versión anterior de este documento proponía meter el código fuente de OpenClaw en packages/openclaw-core/ e importar un createAgent(). Eso estaba mal. OpenClaw no exporta funciones — es un proceso independiente que expone una API compatible con OpenAI.
❌ LO QUE ASUMÍAMOS:                  ✅ LO QUE REALMENTE ES:

import { createAgent }                 OpenClaw corre como gateway HTTP
  from "@team/openclaw-core"           en http://127.0.0.1:18789
                                       con API compatible OpenAI (/v1/chat/completions)

packages/openclaw-core/ con            No existe ese paquete.
  código fuente copiado                OpenClaw se instala global con npm.

Meter 9000 archivos en el repo         Solo nuestro wrapper delgado vive en el repo.
¿Por qué esto es aún más simple?
Meter el código fuente de OpenClaw en el monorepo era repetir el error del submódulo de Gemini — copiar algo que no necesitamos tocar. OpenClaw ya está corriendo. Solo le hablamos por HTTP.
Estructura real del monorepo
Team_Repo_OpenClaw_Assistant/
├── apps/
│   ├── api/                          # Nuestra API (Hono/Express/Fastify)
│   │   ├── src/
│   │   │   ├── agentService.ts       # ← Wrapper delgado: fetch() al gateway
│   │   │   ├── routes/
│   │   │   │   └── consultation.ts   # ← Rutas HTTP que usan agentService
│   │   │   └── scripts/
│   │   │       └── smoke-test.ts     # ← Script de prueba local
│   │   └── package.json
│   └── web/
├── packages/
│   ├── openclaw-context/             # Nuestros tipos médicos, prompts, interfaces
│   │   ├── src/
│   │   │   └── types.ts              # MedicalConsultationResult, etc.
│   │   └── skills/
│   │       └── hello-world/
│   │           └── SKILL.md
│   └── config/
└── docs/
    ├── OPENCLAW-SETUP.md             # Guía de instalación para el equipo
    └── TECHNICAL-LOG.md              # Registro técnico del proceso

Nota: packages/openclaw-core/ ya no existe en esta arquitectura. No lo necesitamos.

Diagrama de dependencias
                         INFRAESTRUCTURA (externo al repo)
                    ┌────────────────────────────────────────┐
                    │  openclaw gateway --force               │
                    │  http://127.0.0.1:18789                 │
                    │                                         │
                    │  Instalado con: npm i -g openclaw@latest│
                    │  Modelo: OpenRouter → Gemini 2.5 Flash  │
                    │  Skills: via TOOLS.md (workaround)      │
                    └──────────────▲──────────────────────────┘
                                   │ HTTP (fetch)
                                   │
              ┌────────────────────┴───────────────────────┐
              │  apps/api  (@team/api)                     │
              │                                            │
              │  agentService.ts → fetch() al gateway      │
              │  routes/ → endpoints HTTP públicos         │
              │                                            │
              │  Depende de:                               │
              │    @team/openclaw-context (tipos, prompts)  │
              └────────────────────┬───────────────────────┘
                                   │ workspace:*
                                   ▼
              ┌────────────────────────────────────────────┐
              │  packages/openclaw-context                  │
              │  (@team/openclaw-context)                   │
              │                                            │
              │  Nuestros tipos médicos, prompts,          │
              │  interfaces de skill.                      │
              │  Esto SÍ es nuestro y lo modificamos.      │
              └────────────────────────────────────────────┘
¿Qué pasa cuando OpenClaw se actualiza?
bashnpm update -g openclaw@latest
openclaw gateway --force    # reiniciar el gateway
Tu código no cambia. Tu repo no cambia. Solo el servicio externo se actualiza.

3. El Enchufe en la API
La analogía: La recepcionista que le pasa las órdenes al chef
apps/api/src/agentService.ts es como la recepcionista del restaurante:

Ella no cocina.
Ella no sabe la receta.
Solo toma la orden del cliente, la escribe en un papelito, y se la pasa al chef.
Cuando el chef termina, ella le lleva el plato al cliente.

apps/api/src/agentService.ts
typescript/**
 * agentService.ts — Wrapper delgado sobre el gateway HTTP de OpenClaw.
 *
 * Este archivo es el ÚNICO punto de contacto entre nuestra API
 * y OpenClaw. Si mañana reemplazamos OpenClaw por otro servicio,
 * solo se modifica este archivo.
 *
 * OpenClaw expone una API compatible con OpenAI en:
 *   http://127.0.0.1:18789/v1/chat/completions
 */

import type { MedicalConsultationResult } from "@team/openclaw-context";

// ── Configuración ─────────────────────────────────────
const OPENCLAW_URL = process.env.OPENCLAW_URL ?? "http://127.0.0.1:18789";
const OPENCLAW_MODEL = process.env.OPENCLAW_MODEL ?? "google/gemini-2.5-flash";
const OPENCLAW_TOKEN = process.env.OPENCLAW_TOKEN ?? "";

// ── Interfaz pública de nuestro servicio ──────────────

export interface AgentTaskResult<T = unknown> {
  success: boolean;
  data: T | null;
  error: string | null;
  durationMs: number;
}

/**
 * Ejecuta una tarea de alto nivel contra el gateway de OpenClaw.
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
    const res = await fetch(`${OPENCLAW_URL}/v1/chat/completions`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...(OPENCLAW_TOKEN && { Authorization: `Bearer ${OPENCLAW_TOKEN}` }),
      },
      body: JSON.stringify({
        model: OPENCLAW_MODEL,
        messages: [{ role: "user", content: prompt }],
        response_format: { type: "json_object" },
      }),
    });

    if (!res.ok) {
      const errBody = await res.text();
      throw new Error(`Gateway responded ${res.status}: ${errBody}`);
    }

    const json = await res.json();
    const content = json.choices?.[0]?.message?.content;

    // Intentar parsear como JSON si el modelo devolvió JSON
    let parsed: T;
    try {
      parsed = JSON.parse(content) as T;
    } catch {
      parsed = content as T;
    }

    return {
      success: true,
      data: parsed,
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
¿Qué hace cada parte?
┌─────────────────────────────────────────────────────────────┐
│ agentService.ts                                             │
│                                                             │
│  ┌──────────────────────────┐                               │
│  │ OPENCLAW_URL              │ ← Configuración por env vars │
│  │ OPENCLAW_MODEL            │   Se define UNA vez.          │
│  │ OPENCLAW_TOKEN            │   No hay "instancia" ni       │
│  │                           │   "createAgent". Solo la URL. │
│  └───────────┬───────────────┘                               │
│              │                                               │
│              ▼                                               │
│  ┌──────────────────────────┐                               │
│  │ runAgentTask(prompt)      │ ← Se ejecuta POR CADA pedido │
│  │                           │                               │
│  │ 1. Mide el reloj          │   Es como cada orden nueva    │
│  │ 2. fetch() al gateway     │   que llega al restaurante.   │
│  │ 3. Espera respuesta HTTP  │                               │
│  │ 4. Parsea JSON            │                               │
│  │ 5. Envuelve en            │                               │
│  │    AgentTaskResult        │                               │
│  │ 6. Si truena, atrapa     │                               │
│  │    el error limpio        │                               │
│  └──────────────────────────┘                               │
└─────────────────────────────────────────────────────────────┘
¿Por qué el wrapper genérico AgentTaskResult<T>?
Porque desacoplamos el formato de respuesta de la API del formato de OpenClaw. Si mañana OpenClaw cambia su API, o si reemplazamos OpenClaw por otro servicio, solo tocamos agentService.ts. El resto de la API (routes, controllers, handlers) solo sabe que recibe un AgentTaskResult con success, data, y error. Nunca tocan OpenClaw directamente.
Es el mismo principio que en un hospital: los doctores no llaman al laboratorio directamente. Llenan una orden, se la dan a la recepción del laboratorio, y reciben un sobre sellado con el resultado. Si el laboratorio cambia de proveedor de reactivos, al doctor no le importa — el sobre sigue llegando igual.

4. Ejemplo Práctico de Uso
Caso 1: Script local para probar
typescript// apps/api/src/scripts/smoke-test.ts
//
// Prerequisito: openclaw gateway --force (corriendo en otra terminal)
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
  console.log("Conectando al gateway de OpenClaw...\n");

  const result = await runAgentTask(
    `Extrae los datos clínicos estructurados de esta consulta médica.
Responde SOLO con JSON válido, sin texto adicional.\n\n${messyTranscript}`,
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
Caso 2: Uso desde una ruta HTTP (Hono)
typescript// apps/api/src/routes/consultation.ts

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
    `Extrae los datos clínicos estructurados de esta consulta médica.
Responde SOLO con JSON válido.\n\n${transcript}`,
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
El flujo completo
                    Tu código (en el repo)                 Infraestructura (externo)
              ┌────────────────────────────┐         ┌──────────────────────────┐
              │                            │         │                          │
  HTTP POST ──►  routes/consultation.ts    │         │  OpenClaw Gateway        │
  con          │       │                   │         │  http://127.0.0.1:18789  │
  transcript   │       ▼                   │         │                          │
              │  agentService.ts           │ fetch() │  ┌────────────────────┐  │
              │  runAgentTask(prompt)  ─────┼────────►  │ OpenRouter API     │  │
              │       │                    │         │  │ → Gemini 2.5 Flash │  │
              │       ▼                    │  JSON   │  │ → Skills (TOOLS.md)│  │
              │  AgentTaskResult<T>    ◄────┼────────│  │ → Parseo           │  │
              │  { success, data }         │         │  └────────────────────┘  │
              │       │                    │         │                          │
  HTTP 200 ◄──  JSON response             │         │  npm i -g openclaw@latest│
              │                            │         │  openclaw gateway --force│
              └────────────────────────────┘         └──────────────────────────┘

              Esto vive en el repo.                  Esto corre en la máquina.
              Lo commiteas y lo mantienes.           Lo actualizas con npm update.

Resumen ejecutivo para el equipo
PreguntaRespuesta¿Tocamos el código interno de OpenClaw?No. Nunca. Ni siquiera vive en el repo.¿Dónde vive OpenClaw?Instalado globalmente (npm i -g openclaw@latest), corre como gateway HTTP.¿Existe packages/openclaw-core/?No. Se eliminó. No es necesario.¿Dónde vive el wrapper?apps/api/src/agentService.ts¿Cómo se conecta?fetch("http://127.0.0.1:18789/v1/chat/completions")¿Cómo se usa?runAgentTask("tu prompt aquí")¿Qué devuelve?AgentTaskResult<T> con success, data, error, durationMs¿Cómo actualizamos OpenClaw?npm update -g openclaw@latest + reiniciar gateway¿Y si OpenClaw cambia su API?Solo modificamos agentService.ts¿Nuestros tipos médicos propios?Siguen en packages/openclaw-context/ — eso sí es nuestro¿Prerequisito para desarrollo?
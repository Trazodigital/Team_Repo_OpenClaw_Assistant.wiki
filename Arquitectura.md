<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitectura y Estructura de Directorios</h1>
<h2>Introducción</h2>
<p><strong>OpenClaw Assistant</strong> es un proyecto de agente de IA enfocado en automatización médica y procesamiento de voz a texto. El código fuente está organizado como un <strong>Monorepo con PNPM</strong> (pnpm@10.32.1), con espacios de trabajo para aplicaciones y paquetes compartidos, una canalización de trazabilidad de requisitos basada en StrictDoc, y un flujo de trabajo de CI completamente automatizado.</p>
<p>Se requiere Node.js <strong>≥ 22</strong>. TypeScript es el lenguaje principal en todos los paquetes.</p>
<hr>
<h2>Árbol de Directorios</h2>
<pre><code>Team_Repo_OpenClaw_Assistant/
├── .github/
│   ├── dependabot.yml              # Config de Dependabot (npm + GitHub Actions, semanal)
│   └── workflows/
│       └── ci.yml                  # Pipeline de CI: lint, formato, pruebas y escaneo de secretos
├── apps/
│   ├── api/                        # Aplicación back-end (@team/api)
│   │   ├── src/
│   │   │   └── HelloWorldTest.ts
│   │   └── package.json
│   └── web/                        # Aplicación web front-end (@team/web)
│       ├── src/                    # (esqueleto — en progreso)
│       └── package.json
├── packages/
│   ├── config/                     # Paquete de configuración compartida (@team/config)
│   │   ├── .gitkeep
│   │   └── package.json
│   └── openclaw-context/           # Paquete de contexto de dominio OpenClaw (@team/openclaw-context)
│       ├── src/
│       └── package.json
├── requirements/                   # Documentos de requisitos StrictDoc (.sdoc)
│   ├── index.sdoc                  # Documento raíz — secciones e índice de requisitos
│   ├── requirements.sdoc           # Requisitos funcionales y no funcionales detallados
│   └── HelloWorldTest.sdoc         # Stub de trazabilidad vinculado a HelloWorldTest
├── tests/                          # Pruebas de integración y transversales a nivel raíz
│   ├── HelloWorldTest.test.ts
│   └── sample.test.ts
├── .env.example                    # Plantilla para variables de entorno locales
├── .gitignore
├── package.json                    # Paquete raíz — scripts, devDependencies, engines
├── pnpm-lock.yaml
├── pnpm-workspace.yaml             # Definición del workspace (apps/* , packages/*)
├── requirements-strictdoc.txt      # Dependencia de Python para StrictDoc (&gt;=0.19.0)
├── strictdoc_config.py             # Configuración del proyecto StrictDoc
├── tsconfig.json                   # Config raíz de TypeScript (ES2022, NodeNext)
├── tsdown.config.ts                # Config de bundle (ESM + CJS, declaraciones)
├── vitest.config.ts                # Config del ejecutor de pruebas (entorno Node, cobertura V8)
├── README.md
├── REQUIREMENTS_SPEC.md            # Especificación completa del pipeline de trazabilidad
└── SECURITY.md                     # Política de seguridad y reporte de vulnerabilidades
</code></pre>
<hr>
<h2>Desglose de Directorios</h2>
<h3><code>apps/</code> — Aplicaciones Desplegables</h3>
<p>Cada subdirectorio es un paquete independiente del workspace de PNPM.</p>

Paquete | Nombre | Propósito
-- | -- | --
apps/api/ | @team/api | Servicio de API back-end. Contiene el punto de entrada del servidor y la lógica de negocio. Actualmente inicializado con un marcador de posición HelloWorldTest.ts. Compilado con tsdown y ejecutable mediante node --watch.
apps/web/ | @team/web | Aplicación web front-end. El esqueleto está en su lugar; la implementación está pendiente.

</body></html><!--EndFragment-->
</body>
</html>
# Fase 1:

## Comunicación del equipo
- Reunión semanal: lunes 2:00 PM, 30 minutos
- Canal principal: por definir (WhatsApp, email o Google Meet)
- Protocolo para dudas urgentes fuera de reunión: por definir
- Herramienta para minutas: por definir

## Asignación de tareas
- Sprints de una semana por el nivel de dedicación al 20%
- Product Backlog inicial: por definir 
- Criterios de tarea lista para trabajarse: por definir
- Criterios de tarea terminada: por definir

## Herramientas

| Área | Herramienta | 
|------|-------------|
| Gestión del backlog | GitHub Projects |  
| Control de versiones | GitHub | 
| Comunicación | WhatsApp/Gmail | 
| CI/CD | GitHub Actions | 
| Reuniones | Teams | 

# Fase 2 Iniciación -  Selección de Herramientas

Investigación y análisis técnico para definir el stack del proyecto.
Elaborado por: Octavio Becerril Olivares

## Conclusión general
Se decide trabajar todo el stack con GitHub y sus herramientas nativas para garantizar compatibilidad y trazabilidad completa entre todas las herramientas.

---

## 1. Gestión del backlog — GitHub Projects 

| Criterios a favor | Limitaciones |
|-------------------|--------------|
| Issues y PRs vinculados directamente al backlog | Sin sprints nativos |
| Automatizaciones nativas al cerrar issues o hacer merge | Sin burndown chart ni velocity automáticos |
| Campos personalizados: story points, sprint, prioridad | Reportes ágiles limitados vs Jira |
| Ya integrado en GitHub, sin configuración adicional | |

**Notion** se descarta por falta de integración con herramientas técnicas y trazabilidad de código imposible.

**Jira** se descarta por curva de aprendizaje y exceso de configuración para un equipo de dos personas.

---

## 2. Control de versiones — GitHub 

| Criterios a favor | Limitaciones |
|-------------------|--------------|
| GitHub Actions integrado | Integración con Jira requiere app adicional (no aplica) |
| GitHub Projects para backlog en la misma plataforma | |
| Dependabot para actualizaciones automáticas | |
| Unificación del stack en una sola plataforma | |

**Bitbucket** se descarta por ecosistema más pequeño y menor compatibilidad con el stack de IA.

---

## 3. CI/CD — GitHub Actions 

| Criterios a favor | Limitaciones |
|-------------------|--------------|
| Integración directa con GitHub | Puede ser lento en algunos pipelines |
| Se activa con eventos del repositorio | |
| Soporte self-hosted | |
| Caché de dependencias y Matrix Builds | |

**Bitbucket Pipelines** se descarta por solo soportar Linux y ser incompatible con GitHub.

---

## 4. Gestión de requerimientos — Archivos Markdown 

Los requerimientos se manejan utilizando StrictDoc

---

## Stack técnico definido

| Área | Herramienta | Estado |
|------|-------------|--------|
| Lenguaje | TypeScript | Instalado |
| Runtime | Node.js 22+ | Confirmado |
| Package manager | PNPM + Workspace | Instalado |
| Bundler | Tsdown | Instalado|
| Linter | Oxlint | Instalado |
| Formatter | Prettier | Instalado -> se cambio pq oxfmt no esta dipsponible en pnpm|
| Test runner | Vitest | Instalado |
| CI/CD | GitHub Actions | Falta Configurar|
| Control de versiones | GitHub |Confirmado |
| Gestión de tareas | GitHub Issues + Projects | Instalado |
| Documentación | Github Repository Wiki | Configurado |
| Ingenieria de requerimientos| StrictDoc | Pendiente de Configurar |

## Sesión de configuración 
- Repositorio inicializado en la organización Trazodigital
- Stack técnico instalado y funcionando
- Tests corriendo correctamente con Vitest
- .gitignore configurado
- Wiki migrada al repositorio principal
- Issues y tablero de Projects configurados para el siguiente sprint
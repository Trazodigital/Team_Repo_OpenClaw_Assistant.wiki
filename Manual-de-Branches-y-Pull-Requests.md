# Manual de Flujo de Trabajo con Git

Este manual es un tutorial paso a paso para el flujo de trabajo con Git que usará el equipo. Cada integrante puede actualizarlo con notas o cambios que encuentre útiles.

> **Nota importante:** Nunca trabajar directo en `main`. Siempre crear una branch para cada tarea.

## ¿Por qué usamos branches?

En el proyecto solo hay una rama principal llamada `main`, ahí vive el código oficial. Si los dos trabajan directo en `main` y uno sube algo con error, afecta al otro inmediatamente.

Con branches, cada quien trabaja en su propio espacio sin afectar al compañero. Cuando termina y está listo, se abre un Pull Request para revisión antes de unirlo a `main`.

```text
main (código oficial)
  │
  ├── feature/modulo-transcripcion  ← Octavio trabaja aquí
  │
  └── feature/modulo-pdf            ← Alejandro trabaja aquí
```

---

## Flujo completo paso a paso

### Paso 1: Asegúrate de tener lo último de `main`
Antes de crear tu branch, baja los cambios más recientes:

```bash
git checkout main
git pull
```

### Paso 2: Crea tu branch y muévete a ella
Nombra la branch según la tarea del issue. Usa el formato `feature/nombre-de-la-tarea`:

```bash
git checkout -b feature/nombre-de-la-tarea
```

**Ejemplos reales del proyecto:**
* `git checkout -b feature/configurar-github-actions`
* `git checkout -b feature/modulo-transcripcion-voz`
* `git checkout -b fix/corregir-formatter`

**Prefijos recomendados:**
* **`feature/`** para funcionalidades nuevas.
* **`fix/`** para correcciones de errores.
* **`docs/`** para documentación.

### Paso 3: Trabaja en tus archivos normalmente
Haz tus cambios, crea archivos, edita código. Todo lo que hagas está solo en tu branch, no afecta a nadie.

### Paso 4: Guarda y sube tus cambios
```bash
git add .
git commit -m "feat: descripción corta de lo que hiciste"
git push origin feature/nombre-de-la-tarea
```

**Convención para mensajes de commit:**
* **`feat:`** nueva funcionalidad.
* **`fix:`** corrección de bug.
* **`docs:`** cambio en documentación.
* **`test:`** cambio en tests.

### Paso 5: Abre un Pull Request en GitHub
1. Ve a [github.com/Trazodigital/Team_Repo_OpenClaw_Assistant](https://github.com/Trazodigital/Team_Repo_OpenClaw_Assistant).
2. GitHub te mostrará un botón amarillo que dice **Compare & pull request**, haz clic.
3. Ponle un título descriptivo.
4. En la descripción escribe qué hiciste y por qué.
5. Asigna al compañero como **Reviewer** (revisor).
6. Haz clic en **Create pull request**.

### Paso 6: El compañero revisa el Pull Request
El revisor entra al Pull Request, ve los cambios en la pestaña **Files changed** y puede:
* Dejar comentarios en líneas específicas del código.
* Pedir cambios con **Request changes**.
* Aprobar con **Approve**.

### Paso 7: Se mergea a `main`
Una vez aprobado, el autor hace clic en **Merge pull request** y los cambios entran a `main`.

### Paso 8: Limpiar la branch usada
Después del merge, elimina la branch para mantener el repositorio limpio:

```bash
git checkout main
git pull
git branch -d feature/nombre-de-la-tarea
```

---

## Comandos de referencia rápida

## Comandos de referencia rápida

| Acción | Comando |
|---|---|
| Ver en qué branch estás | `git branch` |
| Crear y moverte a branch nueva | `git checkout -b feature/nombre` |
| Moverte a una branch existente | `git checkout nombre-branch` |
| Bajar cambios de main | `git pull` |
| Subir tu branch a GitHub | `git push origin feature/nombre` |
| Eliminar branch local | `git branch -d feature/nombre` |
| Ver estado de tus archivos | `git status` |

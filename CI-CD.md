

# Disección técnica del archivo .yml paso a paso:

## 1. Los Gatillos (on)
Esto le dice a los servidores de GitHub cuándo encender una computadora en blanco.

**YAML**  
  on:  
  push:  
    branches: [main, develop]  
  pull_request:  
    branches: [main]  

GitHub tiene un "escucha" (webhook) conectado a tu repositorio. Si detecta un evento tipo push hacia las ramas especificadas, o la creación de un pull_request, manda la señal de encendido.

## 2. Los Trabajos y la Computadora (jobs y runs-on)  
Aquí es donde se configuran las máquinas. Cada "job" es una computadora totalmente independiente.

YAML  
jobs:  
  quality:  
    runs-on: ubuntu-latest  
Técnicamente: Le decimos a GitHub: "Para el trabajo llamado 'quality', ve a tus servidores de Microsoft Azure, crea una Máquina Virtual nueva desde cero y ponle el sistema operativo Ubuntu Linux (la versión más reciente)".  

Como son independientes, el Job de quality y el de secret-scan no comparten archivos. Si uno falla, el otro puede seguir corriendo.

## 3. Los Pasos (steps)
Una vez que la computadora con Ubuntu encendió, GitHub abre la terminal de esa máquina y empieza a ejecutar los steps uno por uno, de arriba hacia abajo.  

Hay dos formas de ejecutar pasos: con uses o con run.

### A) El Comando uses (Usar plugins de la comunidad)
La máquina de Ubuntu viene completamente vacía. No tiene tu código, no tiene Node, no tiene nada.

YAML
steps:  
  - name: Bajar el código    
    uses: actions/checkout@v4    
Técnicamente: uses invoca un mini-programa que alguien más ya programó. actions/checkout@v4 es un programa oficial de GitHub que ejecuta un git clone dentro de esa máquina virtual para descargar tu repositorio. Sin esto, la máquina de Ubuntu no tendría los archivos para revisar.

YAML   
  - name: Instalar PNPM  
    uses: pnpm/action-setup@v4  
    with:  
      version: 10.32.1  
Técnicamente: Descarga el binario de PNPM específico que usamos en el proyecto y lo inyecta en las variables de entorno (el PATH) de ese Ubuntu para que podamos usar el comando pnpm más adelante.

### B) El Comando run (Escribir en la terminal)
Una vez que la máquina ya tiene el código y las herramientas instaladas, usamos run para teclear comandos bash, exactamente como lo haríamos  en la terminal de Windsurf.

YAML
  - name: Instalar dependencias  
    run: pnpm install --frozen-lockfile  
Técnicamente: Lee el archivo pnpm-lock.yaml e instala en la carpeta node_modules de esa máquina virtual las librerías exactas. El flag --frozen-lockfile es una medida de seguridad: si el archivo lock no cuadra con el package.json, lanza un error y detiene todo, asegurando que nadie metió una dependencia fantasma.

YAML
  - name: Revisar calidad  
    run: |  
      pnpm lint  
      pnpm format:check  
      pnpm test  
Técnicamente: Ejecuta los scripts que definimos en nuestro package.json. Al ejecutar Vite, Oxlint y Oxfmt, la terminal arroja un "Exit Code". Si todo sale bien, arroja un 0 (éxito) y GitHub pinta la palomita verde ✅. Si hay un solo error (un test roto o un espacio mal puesto), arroja un 1 (error), el proceso se aborta inmediatamente y GitHub pinta la tachita roja ❌.

El caso especial: TruffleHog (secret-scan)
Este trabajo tiene una configuración técnica muy particular:

YAML  
secret-scan:  
  runs-on: ubuntu-latest  
  steps:  
    - uses: actions/checkout@v4  
      with:  
        fetch-depth: 0   
    - uses: trufflesecurity/trufflehog@main  
¿Qué hace el fetch-depth: 0? Normalmente, el checkout solo descarga el último commit para ahorrar tiempo y ancho de banda. Pero TruffleHog es un perro sabueso. Para buscar contraseñas, necesita leer todo el historial del proyecto desde que lo creamos. El fetch-depth: 0 le dice a GitHub: "Descarga absolutamente toda la carpeta .git con todo el historial de commits".

El escaner: Luego usa el plugin de TruffleHog, el cual analiza cada línea de código de ese historial buscando patrones (regex) que parezcan llaves de AWS, tokens de GitHub o contraseñas de bases de datos.

¡Y listo! Al terminar, GitHub simplemente destruye esas dos máquinas de Ubuntu y borra todo.
# Flujo del Producto

Cómo opera el sistema internamente.

| Fase | Proceso | Herramienta |
|------|---------|-------------|
| 1. Captura de voz | Dictado médico de forma natural | Whisper |
| 2. Transcripción | Se procesa el audio a texto en tiempo real | Whisper |
| 3. Procesamiento con IA | El LLM estructura diagnóstico, receta e indicaciones | Ollama |
| 4. Generación de documentos | Se genera la receta y el expediente en PDF | Por definir |
| 5. Seguimiento al paciente | Se envían recordatorios automatizados al paciente | WhatsApp API (por definir) |

## Notas de arquitectura
El sistema se diseña desde el inicio de forma modular y adaptable.
Si una tecnología puede reemplazarse por una mejor opción, el sistema podrá actualizarse sin reconstruirse desde cero.
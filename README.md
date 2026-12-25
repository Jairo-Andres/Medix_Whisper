# Medix · prototipo con Whisper

![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-13%2B-3DDC84?logo=android&logoColor=white)
![Estado](https://img.shields.io/badge/estado-archivo%20del%20proceso-6E7781)

**Segundo prototipo de la app de voz de Medix. La idea: grabar la voz en el celular y transcribirla con Whisper en un servidor propio.**

> **El proyecto siguió en otro lugar.** La versión actual es [medix-app](https://github.com/G11-Medix/medix-app), junto con su [backend de IA](https://github.com/G11-Medix/medix-ai-api). Este repositorio se conserva como registro del proceso.

## Qué hay aquí

- **Rama `main`:** solo la plantilla inicial de Android Studio con Jetpack Compose.
- **[Pull request #1](https://github.com/Jairo-Andres/Medix_Whisper/pull/1), sin fusionar:** el prototipo. Graba audio WAV, lo envía a una API de FastAPI, sigue la conversación y lee la respuesta en voz alta.

```mermaid
flowchart LR
    V[Voz] --> W[Grabación WAV<br/>16 kHz] --> A[API FastAPI<br/>Whisper] --> D[Diálogo] --> T[Respuesta<br/>en voz alta]
```

El primer prototipo, que usa el reconocimiento de voz de Android, está en [MedixMVP](https://github.com/Jairo-Andres/MedixMVP).

## English

Second prototype of the Medix voice app: record speech on the phone and transcribe it with Whisper on a self-hosted server. `main` only holds the initial Android template; the prototype is in [pull request #1](https://github.com/Jairo-Andres/Medix_Whisper/pull/1). Current work lives in [medix-app](https://github.com/G11-Medix/medix-app).

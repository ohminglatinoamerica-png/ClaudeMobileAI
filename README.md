# Claude Mobile AI — starter project

Proyecto propio de ejemplo: Android (Kotlin + Jetpack Compose) y backend FastAPI que llama a la API oficial de Anthropic.

## Seguridad
- La clave `ANTHROPIC_API_KEY` se configura **solo en el servidor**.
- Nunca la incluyas en `local.properties`, `BuildConfig`, recursos Android ni el APK.
- Este starter NO incluye Firebase ya configurado, cuentas de usuario ni despliegue. Son pasos pendientes.
- La API de Anthropic se factura aparte de una suscripción Claude.

## Requisitos
- Android Studio reciente, JDK 17 y Android SDK.
- Android mínimo API 26 (Android 8.0).
- Python 3.11+ para el backend.

## Backend local
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edita .env y coloca tu clave en ANTHROPIC_API_KEY
uvicorn app:app --host 0.0.0.0 --port 8000
```
Para probar en emulador Android, el host del backend suele ser `http://10.0.2.2:8000/`.
En un teléfono físico, usa la IP LAN del equipo que ejecuta el backend. Para producción, configura HTTPS y un dominio.

## Android
Abre la carpeta `android` en Android Studio. Cambia `BuildConfig.API_BASE_URL` en `app/build.gradle.kts` por la URL HTTPS del backend de producción antes de distribuir.

La pantalla de ejemplo permite enviar mensajes al backend. No contiene todavía autenticación de usuarios ni sincronización de historial. Antes de publicarla, integra Firebase Authentication/Firestore o un proveedor equivalente y valida cada usuario en el backend.

## Crear APK
En Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
La compilación requiere Android SDK/Gradle y debe probarse en dispositivos reales. Este paquete es código fuente, no un APK ya compilado.

## Límites funcionales
El backend usa Messages API y un modelo configurable por variable `ANTHROPIC_MODEL`. Los nombres/modelos disponibles dependen de tu cuenta y de Anthropic. Archivos, imágenes, herramientas, streaming, historial y límites por usuario son ampliaciones planificadas; no se anuncian como implementadas en este starter.

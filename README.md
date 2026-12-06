# mi-bot

Bot de Telegram con Gemini, descarga de YouTube/Spotify y generación de documentos.

## Variables de entorno requeridas

| Variable | Descripción |
|----------|-------------|
| `TELEGRAM_TOKEN` | Token del bot de @BotFather |
| `GEMINI_API_KEY` | API Key de Google Gemini |

### Opcionales

| Variable | Descripción |
|----------|-------------|
| `ALLOWED_USERS` | IDs de Telegram separados por coma (ej: `123456,789012`) |
| `GEMINI_MODEL` | Modelo a usar (default: `gemini-2.5-flash`) |
| `PORT` | Puerto del health check (Render lo asigna automáticamente) |

## Despliegue en Render

1. Conecta este repositorio en Render como **Web Service**.
2. Runtime: **Docker**.
3. Agrega las variables de entorno anteriores.
4. Deploy.

El bot incluye un endpoint de salud (`/`) para que servicios como UptimeRobot lo mantengan despierto.

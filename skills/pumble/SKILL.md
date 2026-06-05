---
name: pumble
description: Enviar y gestionar mensajes en Pumble — DMs, posts en canales, respuestas, reacciones, listar canales/usuarios/mensajes, borrar. Usar cuando se pida mandar un mensaje/DM por Pumble, avisar a alguien, postear en un canal, o revisar Pumble.
---

# Pumble CLI

Para CUALQUIER operación de Pumble, usa el CLI `pumble` con **un solo comando Bash**. NO uses curl ni explores la API: el CLI ya envuelve todo (ahorra tokens). La API key se lee sola de `$PUMBLE_API_KEY` o de `~/.pumble.env`.

## Comandos

```
pumble dm <email|userId> <texto...>      # DM directo a una persona (abre el DM solo)
pumble send <canal> <texto...>           # postear en un canal por nombre (ej: general)
pumble reply <channelId> <msgId> <texto> # responder en hilo
pumble channels                          # id | tipo | nombre
pumble users                             # id | email | nombre
pumble messages <canal> [-n N]           # últimos N mensajes (default 10)
pumble delete <channelId> <msgId>        # borrar un mensaje
pumble react <channelId> <msgId> <emoji> # reaccionar
pumble whoami                            # info de la cuenta de la key
```

Flags: `--json` (salida cruda completa) · `--id` (tratar el arg de canal como channelId en `send`/`messages`).

## Cómo trabajar

- **DM a una persona:** `pumble dm <email> "texto"`. Si no sabes el email, primero `pumble users`.
- **Postear en canal:** `pumble send general "texto"` (usa el NOMBRE del canal).
- Para responder/borrar/reaccionar necesitas `channelId` y `messageId` → sácalos con `pumble messages <canal>`.
- Envuelve el texto en comillas dobles; el CLI une todo lo que va después como el mensaje.
- Confirma el destinatario antes de mandar si hay ambigüedad; enviar un mensaje es una acción de cara al exterior.

> Si `pumble` no está en el PATH, invócalo por ruta (ej. `~/bin/pumble`). Ver el README para instalación.

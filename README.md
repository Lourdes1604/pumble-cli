# pumble-cli

CLI mínimo (Python 3, sin dependencias) para la **API REST de [Pumble](https://pumble.com)**, el chat de equipo de CAKE.com. Pensado para automatizar mensajes y para usarse como **skill de Claude Code / agentes** sin gastar tokens explorando la API.

Incluye además una **skill de Claude Code** (`skills/pumble/SKILL.md`) que enseña al agente a usar el CLI con un solo comando.

## Instalación

```bash
git clone https://github.com/<tu-usuario>/pumble-cli.git
cp pumble-cli/pumble ~/bin/pumble        # o cualquier dir en tu PATH
chmod +x ~/bin/pumble
```

Requiere Python 3 (viene en macOS/Linux). Sin `pip install` ni dependencias.

## Configuración de la API key

1. En Pumble, genera una key con el comando `/api-keys generate` (addon "API Keys").
2. Guárdala como variable de entorno o en `~/.pumble.env`:

```bash
echo 'export PUMBLE_API_KEY="TU_API_KEY"' > ~/.pumble.env
chmod 600 ~/.pumble.env
```

El CLI la lee sola de `$PUMBLE_API_KEY` o de `~/.pumble.env`. **Nunca subas tu key al repo** (ya está en `.gitignore`).

## Uso

```bash
pumble dm correo@ejemplo.com "Hola, mensaje directo"   # DM a una persona
pumble send general "Hola equipo"                       # postear en un canal
pumble reply <channelId> <msgId> "respuesta en hilo"
pumble channels                                         # listar canales
pumble users                                            # listar usuarios
pumble messages general -n 10                           # últimos mensajes
pumble delete <channelId> <msgId>                       # borrar
pumble react <channelId> <msgId> :thumbsup:             # reaccionar
pumble whoami                                           # info de la cuenta de la key
```

Flags: `--json` (salida cruda) · `--id` (tratar el arg de canal como `channelId`).

## Uso como skill de Claude Code

Copia la skill a tu config:

```bash
cp -r skills/pumble ~/.claude/skills/pumble
```

A partir de ahí, al pedirle a Claude "mándale un mensaje a X por Pumble" usará el CLI automáticamente.

## API que envuelve

Base URL `https://pumble-api-keys.addons.marketplace.cake.com`, header `ApiKey: <key>`. Endpoints usados: `dmUser`, `sendMessage`, `sendReply`, `listChannels`, `listUsers`, `listMessages`, `deleteMessage`, `addReaction`, `myInfo`. Spec completa: la documentación del addon "API Keys" de Pumble.

## Licencia

MIT — ver [LICENSE](LICENSE).

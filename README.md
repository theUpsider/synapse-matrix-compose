# Synapse + Element Call Stack

This compose project wires the Synapse homeserver, Element Call, LiveKit, and helper services together. Configuration files are generated on-the-fly by the `synapse-config-init` container that runs once before all other services start.

## Quick start

1. Copy `stack.env` to `.env` and fill in the secrets for your deployment.
   1.1 If using portainer, just fill in the env variables in your stack configuration.
2. Ensure the external Traefik network referenced in `docker-compose.yml` already exists (`docker network create traefik_default`).
3. Run `docker compose up -d` from this directory.

## Services

| Service        | Description                                                                        |
| -------------- | ---------------------------------------------------------------------------------- |
| `config-init`  | Renders Synapse, Element Call, LiveKit, and well-known configs using the env vars. |
| `synapse`      | Matrix homeserver using the generated `/data/homeserver.yaml`.                     |
| `element-call` | WebRTC calling experience pointing at your homeserver + LiveKit.                   |
| `livekit`      | LiveKit SFU configured from the generated `/livekit/config.yaml`.                  |
| `livekit-jwt`  | Issues LiveKit JWT tokens for clients using the provided key/secret.               |
| `wellknown`    | Serves `.well-known/matrix/{server,client}` via nginx for client discovery.        |
| `synapse-db`   | Postgres backing database for Synapse.                                             |

Add or adjust Traefik labels per your routing conventions (`docker-compose.yml` includes placeholders where they belong).

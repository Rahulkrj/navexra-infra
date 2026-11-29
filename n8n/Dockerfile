# Stock n8n + extra npm modules for Code nodes (used by the AR Outstanding Report workflow).
# Modules land in /usr/local/lib/node_modules so the task runner can require() them;
# they must also be listed in NODE_FUNCTION_ALLOW_EXTERNAL (docker-compose.n8n.yml).
ARG N8N_VERSION=2.29.10

FROM node:22-alpine AS mods
WORKDIR /opt/mods
RUN npm init -y >/dev/null && npm install --omit=dev exceljs@4.4.0 jszip@3.10.1

FROM n8nio/n8n:${N8N_VERSION}
COPY --from=mods /opt/mods/node_modules /usr/local/lib/node_modules

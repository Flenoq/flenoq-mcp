# Flenoq MCP

El transporte remoto se integra en `flenoq-server` para reutilizar identidad,
permisos y ciclo de vida de la plataforma. Su URL pública es `/mcp`, con OAuth
interactivo y sin API keys para usuarios. Véase la guía de conexión de
`flenoq-docs/docs/mcp.md` y el ADR 0009.

El ejecutable stdio técnico se mantiene en `flenoq-server/cmd/flenoq-mcp`.

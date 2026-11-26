# Skills de FactuSmart para Claude y otras IA

Instrucciones gratuitas para que tu asistente de IA (Claude, ChatGPT u otro)
trabaje en tu FactuSmart: consultar el negocio, emitir boletas y facturas,
registrar compras de SUNAT, emitir guías y rastrear envíos.

**La IA trabaja directamente con el sistema, no con la web.** Se conecta al
servidor MCP de tu empresa y llama sus herramientas. No abre el navegador, no
hace clics y nunca te pide tu contraseña.

## Qué puede hacer

| Skill | Qué hace | ¿Pide tu «sí»? |
|---|---|---|
| [`vender-emitir`](vender-emitir/) | Registra una venta al contado y emite su boleta o factura | Sí |
| [`registrar-compra`](registrar-compra/) | Registra las compras que SUNAT (SIRE) ya conoce y aún no están en FactuSmart | Sí |
| [`emitir-guia`](emitir-guia/) | Emite la guía de remisión de una venta o de un traslado | Sí |
| [`rastrear-envio`](rastrear-envio/) | Te dice en qué estado está un envío por agencia | No, solo consulta |
| [`consultar-negocio`](consultar-negocio/) | Ventas, ganancia, caja, cobros, pagos, stock, comprobantes y suscripción | No, solo consulta |

Las reglas comunes están en [`compartido/reglas.md`](compartido/reglas.md) y
van copiadas dentro de cada skill (`reglas.md`), para que cada carpeta funcione
sola. Si cambias las reglas, cámbialas en `compartido/` y vuelve a copiarlas.

## Cómo trabajan

- **Leen antes de preguntar.** Lo que FactuSmart ya sabe (productos, precios,
  clientes, series, medios de pago) se lee del sistema.
- **Preguntan todo lo que falta en un solo mensaje.**
- **FactuSmart es la memoria.** Las skills no guardan datos de tu negocio ni
  de tus clientes en ningún otro lugar.
- **Antes de registrar o emitir, te muestran un resumen fijo** que arma el
  sistema y terminan con «¿Emito? Responde **sí** o dime el cambio.».

## 1. Conecta tu FactuSmart

Solo un administrador de la empresa puede conectar.

### Claude (claude.ai) o ChatGPT

En FactuSmart, entra a Integraciones ▸ Webhooks ▸ **API para IA** y pulsa
**«Conectar con Claude / ChatGPT»**: te da la dirección MCP de tu empresa
lista para copiar y los pasos de cada app. En resumen:

1. Agrega un conector personalizado con la dirección MCP de tu empresa
   (`https://<tu-empresa>/api/v1/negocio/mcp`):
   - **claude.ai:** Customize ▸ Connectors ▸ **+ Add** ▸ **Add custom
     connector**. En planes de equipo lo agrega primero un propietario en
     Organization settings ▸ Connectors.
     ([guía de Anthropic](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp))
   - **ChatGPT (web):** Plugins ▸ **+** ▸ **Add custom MCP server**, con
     autenticación OAuth.
     ([guía de OpenAI](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta))
2. Se abre FactuSmart con la pantalla **«Aprobar conexión»**. Inicia sesión si
   te lo pide.
3. Deja marcada la casilla **«Permitir que la IA registre y emita por mí
   (siempre te pedirá confirmación antes)»**. Si la desmarcas, la IA solo
   podrá consultar.
4. Pulsa **«Aprobar conexión»**.

Puedes desconectarla cuando quieras en Integraciones ▸ Webhooks ▸ API para IA.

### Claude Code, Claude Desktop y otros agentes (con llave)

1. En FactuSmart, entra a Integraciones ▸ Webhooks ▸ **API para IA** y pulsa
   **«Crear llave»**. Deja marcada la misma casilla. Copia la llave (empieza
   con `fsn_`): se muestra una sola vez.
2. Configura tu agente con la dirección MCP y la cabecera
   `Authorization: Bearer fsn_...`.

Claude Code:

```bash
claude mcp add --transport http factusmart https://<tu-empresa>/api/v1/negocio/mcp --header "Authorization: Bearer fsn_..."
```

Claude Desktop (`claude_desktop_config.json`, con `mcp-remote`):

```json
{
  "mcpServers": {
    "factusmart": {
      "command": "npx",
      "args": ["mcp-remote", "https://<tu-empresa>/api/v1/negocio/mcp", "--header", "Authorization: Bearer fsn_..."]
    }
  }
}
```

La pantalla «API para IA» muestra tu dirección MCP exacta y estos mismos
ejemplos. Trata la llave como una contraseña: no la publiques.

## 2. Instala las skills

### En Claude (skills)

- **claude.ai:** comprime **la carpeta** de cada skill (por ejemplo
  `vender-emitir/`, con su `SKILL.md` y `reglas.md` dentro) en un `.zip` y
  súbela en **Customize ▸ Skills** ([claude.ai/customize/skills](https://claude.ai/customize/skills))
  ▸ **+** ▸ **+ Create skill** ▸ **Upload a skill**. Necesita tener activada
  la ejecución de código. Fuente:
  [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
  y [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
  (consultadas el 26/11/2026).
- **Claude Code:** copia cada carpeta de skill dentro de `~/.claude/skills/`
  (queda `~/.claude/skills/vender-emitir/SKILL.md`) y abre una conversación
  nueva.

Cada carpeta funciona sola: no hace falta subir `compartido/`.

### En otras IA (ChatGPT, Gemini, agentes propios)

Pega como instrucciones del asistente el contenido de
`compartido/reglas.md` y, debajo, el `SKILL.md` de la tarea que quieras.

## 3. Úsalas

Escríbele a tu IA como le escribirías a una persona:

> Véndele 2 gorras negras a clientes varios, paga en efectivo, boleta.

> ¿Qué compras de SUNAT tengo sin registrar este mes?

> ¿Cuánto vendí esta semana y quién me debe?

## Seguridad

- **Nada se registra ni se emite sin tu «sí».** Las herramientas de escritura
  solo preparan la operación; se ejecuta con tu confirmación.
- **El resumen lo arma el sistema**, no la IA: la IA no puede mostrarte otro
  total.
- **Una sola ejecución por confirmación.** Si se confirma dos veces, el
  sistema devuelve el mismo resultado sin crear otro documento. La propuesta
  vence a los 30 minutos.
- **Registro de auditoría:** cada operación queda guardada con usuario,
  conexión o llave, resumen mostrado, quién confirmó, hora y resultado.
- **Solo administradores** pueden registrar o emitir. Las consultas respetan
  los permisos del usuario en el menú.
- La IA nunca te pide tu contraseña ni la clave SOL.
- Claude y ChatGPT pueden pedirte además su propio permiso antes de usar una
  herramienta que escribe. Es normal.

## Límites de esta versión

- Ventas solo al contado y a precio de catálogo. Crédito, descuentos, notas de
  crédito y anulaciones se hacen desde la pantalla.
- La IA aplica la configuración tributaria de tu negocio; no da asesoría
  tributaria.

## Licencia

MIT. Ver [LICENSE](LICENSE). Puedes usar, copiar y adaptar estas skills.

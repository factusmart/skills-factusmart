---
name: rastrear-envio
description: "Consulta por MCP el estado de un envío por agencia (Shalom u otra) registrado en FactuSmart. Solo lectura. Usar cuando pregunten dónde está un pedido o un envío."
---

# Rastrear un envío

Todo se hace con las herramientas del MCP de FactuSmart. **Nunca clics en la
web** ni en la página de la agencia. Reglas comunes completas:
[reglas.md](reglas.md).

## Cuándo usarla

- El usuario quiere saber dónde está un envío que despachó por agencia.
- **Solo consulta.** No crea guías, no cambia nada y no pide confirmación.

## Antes de preguntar (leer)

- `rastrear_envio` busca con un solo dato (`buscar`): código del envío
  (ENV-…), número de seguimiento u orden de la agencia, comprobante asociado,
  o nombre o DNI del destinatario. Si el usuario ya dio uno, consulta directo.
- Si dio un número de guía, ubícala primero con `buscar_documento`
  (`tipo` = `guia`, el número **sin la serie**: `96776`, no `T001-96776`)
  para saber el cliente.

## Qué preguntar (un solo mensaje)

Solo si no dio ningún dato:

> ¿De qué envío? Dame el código de envío, el número de seguimiento, el
> comprobante o el nombre del cliente.

## Pasos con las herramientas

1. `rastrear_envio` con `buscar` = el dato que dio el usuario.
2. Responde el estado, la agencia y sus fechas tal como los devuelve el
   servidor, en una o dos líneas. Agrega el enlace de rastreo si lo trae. En
   Shalom con cuenta conectada llegan también los hitos del rastreo en vivo.
3. Si hay varios envíos del mismo cliente, muéstralos en lista corta (agencia,
   código, estado, fecha) y pregunta si quiere el detalle de alguno.

## Cómo responder

- El estado es el que devuelve el sistema. **No lo interpretes ni lo
  inventes.** Si el sistema no tiene el dato, dilo.
- No repitas nombre ni DNI de quien recogió salvo que el usuario lo pida.
- La **clave de recojo** y el código de envío dan acceso al paquete:
  muéstralos solo si el usuario los pide y no los publiques en otros lugares.

## Errores frecuentes y qué decir

| Error | Qué decir |
|---|---|
| No encontró el envío | «No encontré ese envío. ¿Me confirmas el código o el cliente?» |
| La agencia no respondió | «La agencia no respondió ahora. Vuelve a preguntarme en unos minutos.» |
| Agencia sin rastreo en vivo | Da el estado guardado en FactuSmart y el enlace de rastreo |

## Nunca hagas

- Abrir la página de la agencia ni hacer clics en la web.
- Pedir o guardar contraseñas, la clave SOL o llaves de acceso.
- Inventar un estado, una fecha o una ubicación.
- Consultar cientos de envíos seguidos: uno a la vez, cuando se pregunta.

## Ejemplo

> **Usuario:** ¿Ya llegó el envío de María Quispe?
>
> **IA:** *(rastrear_envio, buscar = «María Quispe»)* El envío por Shalom de
> MARÍA QUISPE está **En destino** desde el 2026-11-24. Aún no figura como
> entregado.

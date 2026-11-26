---
name: vender-emitir
description: "Registra una venta al contado y emite su boleta o factura en FactuSmart por MCP, con confirmación. Usar cuando pidan emitir una boleta, facturar a un RUC o registrar una venta."
---

# Vender y emitir boleta o factura

Todo se hace con las herramientas del MCP de FactuSmart. **Nunca clics en la
web.** Reglas comunes completas: [reglas.md](reglas.md).

## Cuándo usarla

- El usuario quiere vender y entregar boleta o factura.
- No sirve para: venta a crédito, precio distinto al de catálogo, descuentos,
  notas de crédito o anulaciones. Para eso, indícale que lo haga desde la
  pantalla de venta de FactuSmart.

## Antes de preguntar (leer)

1. `buscar_producto` con cada producto que nombró. Necesitas el `item_id` y el
   nombre tal cual. Si hay varios parecidos, muéstralos con precio y pregunta
   cuál. Si no existe, ofrece crearlo con `crear_producto` (ver abajo).
2. Si nombró al cliente o dio RUC/DNI: `buscar_cliente`. Necesitas el
   `cliente_id` y el nombre tal cual. Si salen varios, pregunta cuál.
3. **Clientes varios** (sin nombre ni documento): no lo busques. Llama
   `emitir_comprobante` **sin** `cliente_id` ni `cliente_nombre`. Solo vale
   para boleta.

## Qué preguntar (un solo mensaje)

Lo que el pedido no diga, todo junto:

- **Boleta o factura.** Siempre se pregunta; no hay comprobante «habitual».
- **A quién**: RUC, DNI o clientes varios (solo boleta hasta S/ 700).
- **Medio de pago** al contado: efectivo, Yape, Plin, tarjeta, transferencia.
- **WhatsApp del cliente** para la entrega (opcional).

Ejemplo:

> Encontré «Gorra negra» a S/ 39.90. Para emitir dime: ¿boleta o factura?,
> ¿a nombre de quién (DNI o RUC) o clientes varios?, ¿cómo paga?, y si quieres,
> el WhatsApp del cliente.

## Pasos con las herramientas

1. `emitir_comprobante` con `tipo`, `items` (`item_id`, `producto_nombre`,
   `cantidad`), `medio_pago`, y si aplica `cliente_id`, `cliente_nombre`,
   `whatsapp_cliente`, `serie`. Esto **no emite**: devuelve `token` y
   `resumen_texto`.
2. Muestra `resumen_texto` tal cual y espera.
3. Con «sí»: `confirmar_accion` con el `token`, una vez.
4. Informa el número del comprobante (`resultado.numero`), el total (el del
   resumen que confirmó: `confirmar_accion` no lo repite) y el enlace al PDF
   (`resultado.pdf`). Para decir si SUNAT lo aceptó, consúltalo antes con
   `buscar_comprobante` (`estado_sunat`); no lo afirmes sin consultarlo.

## Resumen y confirmación

- El resumen lo arma el servidor: comprobante y cliente, ítems con Impuestos y
  Total, Pago, Opciones, Entrega y ⚠️ Observaciones. **Nunca lo reescribas ni
  cambies montos.**
- Termina con: «¿Emito? Responde **sí** o dime el cambio.»
- Un cambio («es factura», «son 3») → vuelve a llamar `emitir_comprobante`
  con el cambio y muestra el resumen nuevo completo.
- «No» → `cancelar_accion`.
- Lee las ⚠️ Observaciones (por ejemplo, stock insuficiente) y no las ocultes.

## Reglas SUNAT que trae la skill

- Factura exige cliente con RUC.
- Boleta por más de S/ 700 exige DNI o RUC del cliente.
- Precio de catálogo; impuestos según la configuración del negocio.
- Solo al contado en esta versión.
- Un comprobante emitido no se borra: se corrige con nota de crédito, que
  decide el usuario desde la pantalla.

## Si falta el producto

Pide nombre y precio de venta (no los inventes). Llama `crear_producto`
(`nombre`, `precio_venta`, y si los dio: `impuesto`, `es_servicio`, `unidad`,
`codigo_interno`, `precio_compra`), muestra el resumen, espera el «sí» y
`confirmar_accion`. Después sigue con la venta.

## Errores frecuentes y qué decir

| Error | Qué decir |
|---|---|
| Factura sin RUC | «La factura exige RUC. ¿Me das el RUC o emito boleta?» |
| Boleta > S/ 700 sin documento | «Por más de S/ 700 necesito el DNI o RUC del cliente.» |
| Medio de pago no existe | Repite la lista de medios que devolvió el servidor |
| Venta a crédito o con descuento | «Por ahora eso se hace desde la pantalla de venta.» |
| Empresa en producción no habilitada | Repite el mensaje del servidor y sugiere la pantalla |
| Stock insuficiente | Muestra la observación; si falla al confirmar, informa el motivo |
| No tienes `emitir_comprobante` entre tus herramientas | La conexión es de solo consulta: que un administrador active la casilla en Integraciones ▸ Webhooks ▸ API para IA |
| `confirmar_accion` falla o no responde | No reintentes: busca con `buscar_comprobante` si se emitió |

## Nunca hagas

- Confirmar sin el «sí» del usuario, o confirmar dos veces.
- Reintentar a ciegas.
- Clics en la web, o pedir o guardar contraseñas, la clave SOL o llaves de acceso.
- Inventar ids, precios o clientes; elegir un producto «parecido».
- Recalcular o redondear el total del resumen.

## Ejemplo

> **Usuario:** Véndele 2 gorras negras a clientes varios, paga en efectivo, boleta.
>
> **IA:** *(buscar_producto «gorra negra» → emitir_comprobante)* *(muestra
> `resumen_texto` tal cual)* … ¿Emito? Responde **sí** o dime el cambio.
>
> **Usuario:** sí
>
> **IA:** *(confirmar_accion)* Listo: boleta B001-285 por S/ 79.80. PDF: <enlace>.

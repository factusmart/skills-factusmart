---
name: registrar-compra
description: "Registra en FactuSmart por MCP las compras que SUNAT (SIRE) ya tiene y faltan en el sistema, con confirmación. Usar cuando pidan registrar o poner al día sus compras."
---

# Registrar compras desde SUNAT (SIRE)

Todo se hace con las herramientas del MCP de FactuSmart. **Nunca clics en la
web.** Reglas comunes completas: [reglas.md](reglas.md).

## Cuándo usarla

- El usuario quiere traer a FactuSmart facturas o boletas de compra que su
  proveedor ya emitió a su RUC y que SUNAT ya tiene.
- No sirve para compras sin comprobante electrónico, fotos de facturas ni para
  corregir una compra ya registrada.
- Ritmo recomendado: las compras del día o de la semana. Un mes atrasado se
  parte por proveedor o por fecha.

## Antes de preguntar (leer)

1. `compras_sunat_por_registrar` con `periodo` en formato `AAAAMM` (por
   defecto, el mes en curso). Devuelve, agrupados por proveedor, los
   comprobantes que SUNAT conoce y no están en FactuSmart. De ahí salen la
   serie, el número y el periodo.
2. Si el usuario nombró un proveedor: `buscar_cliente` (también encuentra
   proveedores) para confirmar a quién se refiere.

## Qué preguntar (un solo mensaje)

Muestra la lista corta de pendientes (proveedor, serie-número, fecha, total) y
pregunta todo junto lo que el usuario no haya dicho:

- **Cuál** comprobante registrar.
- **Cómo quedó el pago**: ya se pagó en efectivo con la caja abierta (`caja`)
  o queda por pagar (`pendiente`).

Ejemplo:

> En 202611 tienes 3 compras de SUNAT sin registrar:
> 1. DISTRIBUIDORA ANDINA S.A.C. · F001-4521 · 2026-11-20 · S/ 1,180.00
> 2. …
> ¿Cuál registro? ¿Ya la pagaste con la caja o queda por pagar?

## Pasos con las herramientas

1. `compras_sunat_por_registrar` → lista de pendientes.
2. El usuario elige.
3. `registrar_compra_sire` con `periodo`, `serie`, `numero` y `pago`
   (`pendiente` o `caja`). Agrega `ruc_proveedor` si dos proveedores tienen la
   misma serie y número. **No registra**: devuelve `token` y `resumen_texto`.
4. Muestra `resumen_texto` tal cual y espera.
5. Con «sí»: `confirmar_accion` con el `token`, una vez. Entra el stock, queda
   el kárdex y la cuenta por pagar o el pago con caja.
6. Informa qué quedó registrado. Sigue con la siguiente compra, una por una.

## Si una línea no tiene producto

- El sistema asocia cada línea del proveedor a un producto cuando está seguro.
  Si responde que no sabe a cuál corresponde una línea, búscalo con
  `buscar_producto`, pregúntale al usuario cuál es y vuelve a llamar
  `registrar_compra_sire` con `productos` (`linea` desde 1, `item_id`,
  `producto_nombre`).
- Si el producto no existe, pide el precio de venta (no lo inventes) y créalo
  con `crear_producto`, con su propio resumen y su propia confirmación.
- Si SUNAT no entregó el detalle, pide las líneas al usuario (descripción,
  cantidad y precio unitario con IGV) y pásalas en `lineas`.
- Nunca asocies una línea a un producto «parecido» sin preguntar.

## Resumen y confirmación

- El resumen lo arma el servidor. **Nunca lo reescribas ni cambies montos.**
- Registrar una compra mueve el negocio: sube el stock y baja la caja o crea
  una deuda con el proveedor. Por eso siempre se confirma.
- Un cambio → vuelve a llamar `registrar_compra_sire` y muestra el resumen
  nuevo completo. «No» → `cancelar_accion`.

## Errores frecuentes y qué decir

| Error | Qué decir |
|---|---|
| No hay pendientes en el periodo | «SUNAT no tiene compras sin registrar en <periodo>.» Ofrece otro mes |
| SIRE no configurado o sin acceso | Repite el motivo del servidor; se configura en FactuSmart |
| La compra ya estaba registrada | Informa el dato del servidor; no la dupliques |
| Pago con caja sin caja abierta | Repite el motivo; ofrece dejarla `pendiente` |
| No tienes `registrar_compra_sire` entre tus herramientas | La conexión es de solo consulta: que un administrador active la casilla en Integraciones ▸ Webhooks ▸ API para IA |
| `confirmar_accion` falla o no responde | No reintentes: vuelve a listar pendientes y mira si sigue ahí |

## Nunca hagas

- Confirmar sin el «sí», o confirmar dos veces.
- Reintentar a ciegas.
- Clics en la web o descargar de SUNAT por tu cuenta.
- Pedir o guardar contraseñas, la clave SOL o llaves de acceso: el sistema ya
  tiene su propio acceso a SIRE.
- Inventar ids, montos, proveedores o productos.
- Registrar varias compras con un solo «sí»: cada una lleva su resumen.

## Ejemplo

> **Usuario:** ¿Qué compras tengo sin registrar este mes?
>
> **IA:** *(compras_sunat_por_registrar 202611)* Tienes 3… ¿Cuál registro? ¿Ya
> la pagaste con la caja o queda por pagar?
>
> **Usuario:** La de Distribuidora Andina, queda por pagar.
>
> **IA:** *(registrar_compra_sire)* *(muestra `resumen_texto` tal cual)*
>
> **Usuario:** sí
>
> **IA:** *(confirmar_accion)* Registrada la compra F001-4521 de DISTRIBUIDORA
> ANDINA S.A.C. Queda por pagar.

---
name: emitir-guia
description: "Emite por MCP la guía de remisión de una venta o de un traslado ya creado en FactuSmart, con confirmación. Usar cuando pidan sacar o emitir una guía de remisión."
---

# Emitir guía de remisión

Todo se hace con las herramientas del MCP de FactuSmart. **Nunca clics en la
web.** Reglas comunes completas: [reglas.md](reglas.md).

## Cuándo usarla

- Hay que trasladar mercadería de una venta ya emitida (boleta, factura o
  nota de venta) o de un traslado entre locales **ya creado** en FactuSmart
  (por ejemplo NTA1-13).
- La guía se emite **antes** de que la carga salga. La factura no reemplaza a
  la guía.
- Una guía emitida no se edita: si sale mal, se emite otra y la anterior se da
  de baja.

## Antes de preguntar (leer)

1. **Desde una venta:** `buscar_comprobante` (boleta o factura) o
   `buscar_documento` con `tipo` = `nota_venta` para ubicar el documento de
   origen, su cliente y sus productos. Un pedido o una cotización no sirven de
   origen: primero se convierten en venta.
2. **Traslado entre locales:** el traslado se crea en la pantalla de
   FactuSmart; la skill no lo crea. Ninguna herramienta lista los traslados:
   si dice «el último traslado» o no da el número, pídele el número (NTA…)
   en el mismo mensaje de las preguntas de abajo y úsalo tal cual. Si ese
   traslado ya tiene guía, el servidor lo dice al preparar.
3. Para ver guías anteriores (por ejemplo, el transportista habitual):
   `buscar_documento` con `tipo` = `guia` y el nombre del cliente o el número
   de la guía **sin la serie**. Úsalo solo para proponer, nunca para asumir.

## Qué preguntar (un solo mensaje)

Lo que solo sabe el usuario, todo junto:

- **Peso total en kg** y **número de bultos**.
- **Transporte**, una de tres:
  - **Privado** (vehículo propio): placa y DNI del conductor.
  - **Vehículo M1 o L** (auto, moto): solo la placa.
  - **Público** (empresa de transporte o agencia): RUC del transportista.
  - Placa, conductor y transportista deben estar **ya registrados** en
    FactuSmart; si no, el servidor lo dice y se registran en la pantalla.
- **Fecha de salida**, si no es hoy.

Ejemplo:

> Tengo la factura F001-120 de COMERCIAL ANDINA S.A.C. con 3 productos. Para la
> guía dime: peso total en kg, número de bultos y quién lo lleva: ¿vehículo
> propio (placa y DNI del conductor), auto o moto (solo placa) o una empresa
> de transporte (su RUC)?

Datos de `emitir_guia`: `origen` (`venta` o `traslado`), `numero` (tal como lo
dijo el usuario), `peso_kg`, `bultos`, `transporte` (`privado`, `m1l` o
`publico`), `placa`, `conductor_dni`, `transportista_ruc` y `fecha_traslado`
(AAAA-MM-DD, por defecto hoy).

## Pasos con las herramientas

1. Ubica el origen (venta o traslado) con las consultas de arriba.
2. `emitir_guia` con esos datos. **No emite**:
   devuelve `token` y `resumen_texto`.
3. Muestra `resumen_texto` tal cual y espera.
4. Con «sí»: `confirmar_accion` con el `token`, una vez.
5. Informa el número de la guía y el enlace al PDF que devuelva el servidor.
   No digas que SUNAT la aceptó: `confirmar_accion` no trae ese estado.

## Resumen y confirmación

- El resumen lo arma el servidor. **Nunca lo reescribas ni cambies datos.**
- Revisa con el usuario las ⚠️ Observaciones (por ejemplo, un dato que el
  servidor completó).
- Un cambio («son 4 bultos») → vuelve a llamar `emitir_guia` y muestra el
  resumen nuevo completo. «No» → `cancelar_accion`.

## Errores frecuentes y qué decir

| Error | Qué decir |
|---|---|
| Falta placa, DNI o RUC del transportista | Pídelo según el tipo de transporte elegido |
| El documento de origen no existe | «No encontré <número>. ¿Me confirmas el número?» |
| Guías no activadas en la empresa | Repite el motivo del servidor; se activa en FactuSmart |
| El traslado o la venta ya tiene guía | Repite el motivo del servidor (trae el número de la guía). No emitas otra |
| No tienes `emitir_guia` entre tus herramientas | La conexión es de solo consulta: que un administrador active la casilla en Integraciones ▸ Webhooks ▸ API para IA |
| `confirmar_accion` falla o no responde | No reintentes: busca con `buscar_documento` (`tipo` = `guia`, número sin la serie) si se emitió |

## Nunca hagas

- Confirmar sin el «sí», o confirmar dos veces.
- Reintentar a ciegas.
- Clics en la web, o pedir o guardar contraseñas, la clave SOL o llaves de acceso.
- Inventar placas, DNI, RUC, pesos o ids.
- Dar asesoría tributaria sobre el motivo del traslado: si hay duda, pregunta.

## Ejemplo

> **Usuario:** Saca la guía de la factura F001-120.
>
> **IA:** *(buscar_comprobante F001-120)* Para la guía dime peso, bultos y
> quién lo lleva…
>
> **Usuario:** 35 kg, 2 bultos, va con Transportes Sur, RUC 20123456789.
>
> **IA:** *(emitir_guia)* *(muestra `resumen_texto` tal cual)*
>
> **Usuario:** sí
>
> **IA:** *(confirmar_accion)* Guía emitida: <número>. PDF: <enlace>.

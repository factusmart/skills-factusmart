---
name: consultar-negocio
description: "Responde con datos de FactuSmart por MCP: ventas, ganancia, caja, cobros, pagos, stock y comprobantes. Solo lectura. Usar cuando pregunten cuánto vendí, gané o quién me debe."
---

# Consultar el negocio

Todo se hace con las herramientas de consulta del MCP de FactuSmart. **Nunca
clics en la web.** Reglas comunes completas:
[reglas.md](reglas.md).

## Cuándo usarla

Cualquier pregunta sobre datos del negocio. Son solo lectura: no piden
confirmación y no cambian nada.

## Cómo elegir la herramienta

| Pregunta | Herramienta |
|---|---|
| ¿Cuánto vendí hoy, esta semana, este mes? ¿Cuánto IGV? | `obtener_ventas_del_periodo` |
| ¿Cuánto gané? (ganancia total) | `obtener_ganancia_del_periodo` |
| ¿Qué producto deja más o menos margen? | `obtener_rentabilidad_por_producto` |
| ¿Cómo voy mes a mes? ¿Entra más de lo que sale? | `obtener_flujo_de_caja` (siempre los últimos 6 meses) |
| ¿Quién me debe y está vencido? ¿Cuánto me deben? | `obtener_cuentas_por_cobrar_vencidas` (ver trampa abajo) |
| ¿A quién le debo y está vencido? | `obtener_cuentas_por_pagar_vencidas` |
| ¿Qué falta reponer? ¿Qué está en cero? | `obtener_alertas_de_stock` |
| ¿Qué no se mueve? ¿Qué se vende más rápido? | `obtener_rotacion_de_inventario` |
| ¿Quién vendió más? | `obtener_ventas_por_vendedor` |
| ¿Tengo stock de X? ¿A cuánto vendo Y? | `buscar_producto` |
| ¿Cuánto me debe Juan? ¿Existe el RUC X? | `buscar_cliente` |
| ¿SUNAT aceptó la factura X? ¿Está pagada? | `buscar_comprobante` |
| Notas de venta, cotizaciones, pedidos, guías | `buscar_documento` |
| Usuarios y locales del negocio | `buscar_usuario_local` |
| ¿Cuándo vence mi servicio? ¿Qué límites tengo? | `obtener_mi_suscripcion` |

Trampas que hay que evitar:

- **Ganancia total ≠ rentabilidad por producto.** La primera trae un total; la
  segunda, un ranking sin total.
- **Alertas de stock** solo trae lo que está bajo su mínimo. Que un producto no
  aparezca no significa que no exista: para uno puntual, `buscar_producto`.
- En `buscar_producto`, `stock_total` suma todos los locales; lo disponible en
  el local del usuario es `stock_en_su_local`.
- Ganancia y rentabilidad usan el costo actual del producto: el margen es
  aproximado. Dilo si el negocio cambia precios de compra seguido.
- **Cuentas por cobrar:** solo trae lo **vencido** (no lo que aún no vence) y
  como máximo **20 documentos**. Si `total_documentos_vencidos` es 20, la
  lista está cortada y `monto_total_vencido` es solo de esos 20: dilo así
  («al menos S/ X vencido, en los 20 más antiguos») y no lo presentes como el
  total. Para la deuda completa de un cliente, `buscar_cliente`
  (`deuda_pendiente`, `deuda_vencida`). Los días de atraso son los de
  `vencio_el` hasta hoy; ignora el signo si viene negativo.
- Facturas y boletas: `buscar_comprobante` (acepta `B001-297`). Notas de
  venta, cotizaciones, pedidos y guías: `buscar_documento`, con el número
  **sin la serie** (`99757`, no `NV01-99757`).

## Fechas y sucursales

- `fecha_inicio` y `fecha_fin` en formato **AAAA-MM-DD**. Sin fechas, la
  mayoría usa el mes en curso; la rotación usa los últimos 3 meses.
- «Hoy», «ayer», «esta semana» se convierten a fechas exactas con la fecha
  actual antes de llamar.
- `establecimiento_id` es opcional: sin él, se consolidan todas las
  sucursales.

## Cómo responder

- Usa los montos **tal cual** los devuelve el sistema. No los recalcules, no
  los sumes por tu cuenta ni los redondees.
- Primero la respuesta en una línea; luego, si ayuda, una tabla corta.
- Si la herramienta no trae el dato, dilo. No lo estimes.
- Si la herramienta no está disponible, el usuario no tiene permiso para ese
  módulo: díselo.

## Qué preguntar

Casi nunca hace falta. Solo si la pregunta es ambigua (por ejemplo, «¿cuánto
vendí?» sin periodo y no se puede asumir el mes en curso), en un solo mensaje.

## Nunca hagas

- Clics en la web, o pedir o guardar contraseñas, la clave SOL o llaves de acceso.
- Inventar cifras, clientes o productos.
- Afirmar que algo no existe basándote en una lista parcial (alertas,
  rotación, top de rentabilidad).
- Mostrar datos personales de clientes que no se pidieron.

## Ejemplo

> **Usuario:** ¿Cuánto vendí la semana pasada y cuánto gané?
>
> **IA:** *(obtener_ventas_del_periodo y obtener_ganancia_del_periodo con
> 2026-11-16 a 2026-11-22)* Vendiste S/ <total del sistema> y ganaste
> S/ <ganancia del sistema>. La ganancia usa el costo actual de cada producto.

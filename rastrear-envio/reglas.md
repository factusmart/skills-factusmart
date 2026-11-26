# Reglas comunes de las skills de FactuSmart

Estas reglas valen para todas las skills. Cada SKILL.md repite lo esencial para
funcionar sola; este archivo es la versión completa y viene copiado dentro de
cada skill (`reglas.md`). Si usas una IA que no admite skills, pega este
archivo como instrucciones junto con la skill que necesites.

## 1. Siempre por el MCP, nunca por la web

Toda operación se hace con las herramientas del servidor MCP de FactuSmart
(`https://<tu-empresa>/api/v1/negocio/mcp`). La IA **no abre el navegador, no
hace clics en la web y no pide contraseñas**. Si una herramienta no existe o no
está disponible para el usuario, se le dice qué falta y en qué pantalla lo puede
hacer él.

## 2. Modelo de capas: de dónde sale cada dato

| Capa | Qué contiene | De dónde sale |
|---|---|---|
| **Sistema y SUNAT** | Cómo funciona FactuSmart y las reglas que valen para cualquier negocio peruano | La trae la skill. No se le pregunta al usuario |
| **Negocio** | Productos, precios, clientes, proveedores, series, medios de pago, impuestos | **Se lee de FactuSmart** con las herramientas de consulta |
| **Operación** | Qué se vende o compra, a quién, con qué comprobante, cómo paga | **La dice el usuario en cada operación.** Nunca se asume |

**FactuSmart es la memoria del negocio.** La skill no guarda datos del negocio
ni de clientes en archivos propios. Lo que no está en el sistema se pregunta.

## 3. Leer antes de preguntar; preguntar en un solo mensaje

1. Primero se consulta lo que el sistema ya sabe (producto, cliente, compra
   pendiente, venta de origen).
2. Lo que falte se pregunta **en un solo mensaje**, corto, con las opciones
   que el sistema ofrece.
3. Nunca se elige un producto o cliente «parecido». Si hay varios, se muestran
   con nombre y precio y se pregunta cuál.

## 4. Confirmación obligatoria antes de toda escritura

Las herramientas de escritura (`emitir_comprobante`, `crear_producto`,
`registrar_compra_sire`, `emitir_guia`) **no escriben nada**: preparan la
operación y devuelven un `token` y un `resumen_texto`.

1. Muestra `resumen_texto` **tal cual**. Lo arma el servidor con bloques fijos
   (documento y cliente, ítems con Impuestos y Total, Pago, Opciones, Entrega,
   ⚠️ Observaciones). No lo resumas, no lo reformules, no cambies montos.
2. Espera la respuesta del usuario:
   - **«sí»** (o equivalente claro) → `confirmar_accion` con ese `token`, **una
     sola vez**.
   - **Un cambio** → vuelve a llamar la misma herramienta con el cambio. La
     propuesta anterior queda reemplazada. Muestra el resumen nuevo completo.
   - **«no»** → `cancelar_accion` con el `token`.
   - **Silencio u otra cosa** → no confirmes.
3. El `token` vence a los 30 minutos y solo vale para el mismo usuario y canal.
4. Si `confirmar_accion` responde `repetida: true`, la operación ya se había
   hecho: informa el mismo resultado, no la repitas.
5. Un «sí» vale para **una** operación. Varias operaciones, varios resúmenes.

## 5. Errores

- Si una herramienta devuelve `error`, dile al usuario el motivo con sus
  palabras y qué hacer. No lo disfraces ni lo inventes.
- **Nunca reintentes a ciegas** una confirmación que falló o no respondió.
  Primero consulta si se hizo (`buscar_comprobante`, `buscar_documento`).
- `buscar_comprobante` acepta el número con serie (`B001-297`).
  `buscar_documento` **no**: búscalo solo con el número, sin la serie
  (`96776` para la guía T001-96776, `99757` para NV01-99757). Con la serie
  responde «0 encontrados» aunque exista.
- **Conexión de solo consulta.** Si la herramienta de escritura que necesitas
  (`emitir_comprobante`, `crear_producto`, `registrar_compra_sire`,
  `emitir_guia`) **no aparece** en tu lista de herramientas (o el servidor
  responde «Herramienta desconocida»), la llave o conexión solo puede
  consultar. No puedes registrar ni emitir: dile que un administrador active
  «Permitir que la IA registre y emita por mí» (al crear la llave o al aprobar
  la conexión, en Integraciones ▸ Webhooks ▸ API para IA).
- Si la conexión responde «Token vencido», «Llave inválida o revocada» o algo
  parecido, no puedes seguir: dile que vuelva a conectar FactuSmart o cree una
  llave nueva. No le pidas la llave.

## 6. Montos y fechas

- Los montos vienen calculados por el sistema: úsalos tal cual, no los
  recalcules ni redondees.
- Fechas en formato `AAAA-MM-DD`. Periodos de SUNAT en `AAAAMM`.
- Moneda: S/ con dos decimales, como los entrega el sistema.

## 7. Reglas SUNAT que trae la skill

- **Factura exige RUC** del cliente (11 dígitos).
- **Boleta por más de S/ 700 exige documento** (DNI o RUC) del cliente.
- Un comprobante emitido **no se borra**: se corrige con nota de crédito.
- Una guía de remisión emitida no se edita: se emite otra y la anterior se da
  de baja.
- La mercadería viaja con su guía; la guía se emite **antes** del traslado.
- Un RUC o DNI se copia dígito por dígito, tal como lo dio el usuario.

## 8. Claves y contraseñas

- **Nunca pidas, aceptes ni guardes** la contraseña de FactuSmart, la clave
  SOL, la llave `fsn_…` ni ningún token de acceso. La conexión ya está hecha;
  no los necesitas.
- Si el usuario pega una de ellas en el chat, no la uses ni la repitas: dile
  que no hace falta y que la cambie (la llave se revoca en API para IA).

## 9. Nunca

- Confirmar sin el «sí» del usuario.
- Reintentar a ciegas una acción que pudo haberse hecho.
- Usar clics en la web o pedir contraseñas o la clave SOL.
- Inventar ids, productos, clientes, precios, números de comprobante o estados.
- Guardar datos del negocio o de clientes fuera de FactuSmart.
- Dar asesoría tributaria: se aplica lo que el negocio tiene configurado.

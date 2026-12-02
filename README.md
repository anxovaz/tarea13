# Tarea 13

## Asignatura

- SXE

## Alumno

- Anxo Vázquez Lorenzo

## Preparativos

### Correcciones

Antes de empezar correguí los errores de las facturas de la tarea 11 que me dejaste en la retroalimentación:

- La `F2026-0101` da 3.486,86 € y debe dar 3.644,16 €: faltan 2 unidades de `SV-002` (son 3)

- La `F2026-0102` y la `F2026-0106` tienen fecha 30 nov: deben ser el 06/10 y el 28/10

### Backup de la base de datos

Una vez hechas las correcciones hice una copia de seguridad de la base de datos y un duplicado para que, en caso de cometer algún error fatal, poder restablecerla.

### Activar las opciones de inventario

Con el modo desarrollador activo:

- Ubicaciones de almacenamiento

- Números de serie y lote

- Variantes

Y le doy a guardar.

![opciones-inventario](./imgs/opciones-inventario.png)

## Ejercicio 1 - Estructura y existencias

### Almacenes

Cambio el nombre del almacén:

![almacén-central](./imgs/almacén-central.png)

En el contacto de `ParguelaPlus` añado la dirección de entrega:

![dir-entrega](./imgs/dir-tienda-entraga.png)

Creo un nuevo almacén para la tienda de vigo indicando que se reabastezca desde el almacén central:

![tienda-vigo](./imgs/almacénnuevo.png)

### Portátiles

Cambio en las fichas de los portátiles la trazabilidad a `Por número de serie único` y la política de facturación en `Cantidades entregadas`.

![ficha-lap](./imgs/ficha-portatiles.png)

### Existencias iniciales

Creo el siguiente inventario y cuando le doy a `Aplicar todo` pongo en `Motivo de inventario` Inventario inicial 31/10/2026.

![inventario](./imgs/inventario.png)

## Ejercicio 2 - Cobros y pagos

### Cobros de octubre

Para marcar como pagada una factura entro en la factura y le doy a pagar, me fijo que el banco sea el de `BBVA`, que la fecha sea correcta y la cuantía.

![pago](./imgs/pagocliente.png)

Una vez pagadas se verían así:

![pagadas](./imgs/facturas-clientes.png)

### Cobro parcial

En la `Ferretería O Castro` creo un cobro parcial con la cantidad de 150€.

![parcial](./imgs/parcial.png)

![resultado](./imgs/resultados-clientes.png)

### Pagos a proveedores

Le pago a todos los proveedores menos a `Marta Gómez`:

![proveedores](./imgs/pagos-proveedores.png)

## Ejercicio 3 - Compra

### Pedido de compra

Creo una solicitud de presupuesto para `3 portátiles PRO` a `Infodistribución Galicia S.A.` indicando que lo entregen en el almacén central.

![solicitud](./imgs/solpresupuesto.png)

Le doy a `Enviar Sdp` con un correo falso y me deja ver el presupuesto, le doy a enviar y confirmar pedido para confirmarlo.

### Recepción

Le doy a recibir y en el albarán de entrada pongo los números de serie.

![recepción](./imgs/recepción.png)

Le doy a `Validar` al terminar.

### Factura del proveedor y pago

Añado la factura del proveedor y le doy a `Pagar`:

![factu-provedor](./imgs/factura-proveedor.png)

El resultado:

![res-ej3](./imgs/resultadoej3.png)

## Ejercicio 4 - Venta y Rastreabilidad

### Presupuesto de pedido

Creo un nuevo presupuesto de 3 unidades de `HW-001` a `Distribuciones Atlántico S.L.`y le doy a `Enviar` y `Confirmar`, y me fijo en el botón `Entrega` y que las columnas `Entregado` y `Facturado` están a 0.

![pres](./imgs/presupuesto-pedido.png)

### Entrega de sólo 2

En la sección de operación detallada borro el tercer portátil y sólo dejo los dos primeros y le doy a guardar:

![detallada](./imgs/operaciondetallada.png)

Compruebo que el campo demanda está a 3 y Cantidad a 2 y le doy a `Validar`, al darle me avisa de la `Entrega Parcial`:

![parcial](./imgs/aviso-entregaparcial.png)

Al continuar y volver al pedido me sale en la parte superior 2 entregas:

![resultado](./imgs/resultadoentregaparcial.png)

### Facturar lo entregado

Vuelvo al pedido y le doy a `Crear Factura` y dejo la opción de `Factura Normal`, al abrirse el borrador compruebo que es de sólo dos unidades y que, al confirmarlo, el número asignado es `F2026-0107`, para terminar le doy a `Pagar`.

![pago-parcial](./imgs/pagoparcial.png)

### Completar el pedido

Para completar el pedido abro la entrega pendiente y la valido con el número de serie `HW001-0003` y creo la factura de la unidad que falta:

![restante](./imgs/factu-restante.png)

Al terminar confirmo y pago y compruebo que quedó completamente facturado:

![completa](./imgs/factura-completa.png)

### Rastreabilidad

Compruebo la trazabilidad del lote entero:

![lote](./imgs/trazabilidad-lote.png)

Y la de `HW001-0001`:

![hw001-0001](./imgs/trazhw001-0001.png)

En `Inventario->Informes->Stock` filtro por `HW-001`

![informe](./imgs/informestock.png)

## Ejercicio 5 - Traslados

### Crear el traslado

Creo un nuevo traslado interno para `TIE/Stock` con los teclados y ratones inalámbricos y lo marco como `Pendiente`:

![traslado](./imgs/trasinterno.png)

### Traslado de sólo 5

En donde pone `Cantidad` pongo 5 y le doy a validar y me aparece `Entrega parcial`:

![parcial](./imgs/entrega_parcial.png)

Después valido el traslado de las 3 restantes.

![restante](./imgs/trasladorestante.png)

### Comprobar existencias

En `Inventario->Informes->Stock` compruebo las existencias del kit de teclado y ratón inalámbricos agrupando por `Ubicaciones`:

![existencias](./imgs/existencias.png)

## Ejercicio 6 - Variantes

### Atributo

Creo un atributo `Tamaño`:

![tamaño](./imgs/atributo-tamanho.png)

### El Producto

Creo un producto con estas características:

https://github.com/user-attachments/assets/cd55d1ab-d3e5-4ba7-a8d9-8f8931604581

### Prueba

Pruebo a crear un presupuesto sin confirmarlo para `Academia Castelao` y veo los precios:

![presupuesto](./imgs/preciosfundaspresupuesto.png)

## Copia Final

Nombre archivo: `123456_odoo_2026-12-02_21-57-06.zip`

Contraseña: 123456

Base de datos: odoo

sha256sum: 4352114e33a532a10980f9783a84a5ecefa46402757f39d2603c6321462e8f0a   123456_odoo_2026-12-02_21-57-06.zip

## Incidencias 

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| 02/12/26 | Stock insuficiente en un traslado | Me equivoqué al poner el almacén de origen, por lo cual no detectaba los teclados y ratones inalámbricos | Corregir el almacen de origen |
| 02/12/26 | Existencias incorrectas al trasladarlas | Se me olvidó marcar como validada la segunda entrega parcial (ejercicio 5) | Marcarla como Validada y volver a comprobar |

## Bibliografía y Uso de IA

- Gemini - Rastrear Inventario

    Prompt: ¿Dónde puedo encontrar, en odoo community 19, la opción de rastrear inventario de un producto?

    Uso: lo utilicé para ajustar la trazabilidad de los productos.



# Tarea 13

## Asignatura

- SXE

## Alumno

- Anxo Vázquez Lorenzo

## Preparativos

### Correciones

Antes de empezar correguí los errores de las facturas de la tarea 11 que me dejaste en la retroalimentación:

- La `F2026-0101` da 3.486,86 € y debe dar 3.644,16 €: faltan 2 unidades de `SV-002` (son 3)

- La `F2026-0102` y la `F2026-0106` tienen fecha 30 nov: deben ser el 06/10 y el 28/10

### Backup de la base de datos

Una vez hechas las correcciones hice una copia de seguridad de la base de datos y un duplicado para que, en caso de cometer algún error fatal, poder restablecerla.

### Activar las opciones de inventario

Con el modo desarrollador activo activo:

- Ubicacciones de almacenamiento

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

Creo un nuevo almacén para la tienda de vigo indicando que se reabastezca desde el almaccén central:

![tienda-vigo](./imgs/almacénnuevo.png)

### Portátiles

Cambio en las fichas de los portátiles la trazavilidad a `Por número de serie único` y la política de facturación en `Cantidades entregadas`.

![ficha-lap](./imgs/ficha-portatiles.png)

### Existencias iniciales

Creo el siguiente inventario y cuando le doy a `Aplicar todo` pongo en `Motivo de inventario` Inventario inicial 31/10/2026.

![inventario](./imgs/inventario.png)

## Ejercicio 2 - Cobros y pagos

### Cobros de octubre

Para marcar como pagada una factura entro en la factura y le doy a pagar, me fijo que el banco sea el de `BBVA`, que la feccha sea correcta y la cuantía.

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

Le doy a recivir y en el albarán de entrada pongo los números de serie.

![recepción](./imgs/recepción.png)

Le doy a `Validar` al terminar.

### Factura del proveedor y pago

Añado la factura del proveedor y le doy a `Pagar`:

![factu-provedor](./imgs/factura-proveedor.png)

El resultado:

![res-ej3](./imgs/resultadoej3.png)



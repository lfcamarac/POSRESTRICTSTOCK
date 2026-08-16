# POSRESTRICTSTOCK

[![Odoo Version](https://img.shields.io/badge/Odoo-18.0-7C4DFF)](https://www.odoo.com/)
[![License](https://img.shields.io/badge/License-AGPL--3-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen)](#)

Bloquea el botón **Pagar** del Punto de Venta cuando alguna línea del pedido tiene cantidad cero. Evita confirmaciones accidentales de órdenes vacías.

---

## ¿Qué resuelve?

En el POS de Odoo 18, si el cajero elimina líneas del carrito o un producto entra con cantidad 0 por un bug de UI, **pay()** igualmente procesa el pago. Esto genera órdenes con totales en cero, problemas contables y tickets sin líneas. Este módulo agrega una validación previa que muestra un diálogo de error en lugar de continuar al pago.

## Características

- Patch OWL sobre `PosStore.prototype.pay`.
- Comprueba `currentOrder.lines[].qty` antes de invocar el `super`.
- Muestra `AlertDialog` con título "Zero quantity is not allowed" y mensaje localizable.
- Sin cambios en backend; sólo JS de frontend.

## Arquitectura

```
POSRESTRICTSTOCK/
└── pos_zero_quantity_restrict/
    ├── __manifest__.py
    ├── static/
    │   └── src/js/ProductScreen.js   # patch PosStore.prototype.pay
    └── static/description/           # Banner + capturas (Cybrosys store layout)
```

El módulo se reduce a **un solo archivo JS** (~26 líneas) que importa `patch`, `PosStore`, `_t` y `AlertDialog` desde los paquetes `@web/core` y `@point_of_sale`.

### Patch aplicado

```js
patch(PosStore.prototype, {
    async pay() {
        const currentOrder = this.get_order();
        let quantity = currentOrder.lines.map(line => line.qty);
        if (quantity.includes(0)) {
            this.dialog.add(AlertDialog, {
                title: _t("Zero quantity is not allowed"),
                body: _t("Only a positive quantity is allowed for confirming the order."),
            });
        } else {
            return super.pay(...arguments);
        }
    },
});
```

### Dependencias

| Módulo | Razón |
|---|---|
| `base` | ORM |
| `point_of_sale` | `PosStore` y registro de assets `_assets_pos` |

## Instalación

1. Copiar el repositorio al `addons` path.
2. Reiniciar Odoo: `-u pos_zero_quantity_restrict -d <db>`.
3. Activar el módulo desde **Aplicaciones**.
4. Refrescar el navegador del POS (Ctrl+F5) para que cargue el bundle actualizado.

## Uso

No requiere configuración. Desde el momento en que el módulo está instalado:

1. Abrir una sesión POS.
2. Agregar productos, ajustar cantidades o eliminar líneas.
3. Si alguna línea queda con cantidad 0 y se pulsa **Pagar**, aparece el diálogo "Zero quantity is not allowed".
4. Corregir la línea (sumar cantidad o eliminarla) y volver a pulsar **Pagar**.

## Tests

No incluye tests automatizados. Para validar manualmente:

1. Crear una orden con un producto.
2. Editar la cantidad de la línea a `0.00`.
3. Pulsar **Pagar** → debe aparecer el diálogo de error.
4. Restaurar la cantidad a `1.00` → **Pagar** debe continuar el flujo normal.

## Autor y licencia

Cybrosys Techno Solutions — `https://www.cybrosys.com`. Mantenedor: Adarsh K (`odoo@cybrosys.com`). Licencia AGPL-3.
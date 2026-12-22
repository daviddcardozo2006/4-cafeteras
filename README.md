<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/talon.oscuro.svg">
  <img src="docs/talon.claro.svg" width="100%" alt="01, 4-cafeteras: carta, pedidos y reportes de una cafetería">
</picture>

## Qué es

El sistema de una cafetería: muestra la carta, toma pedidos y calcula cuánto hay que cobrar. También dice cuánto se facturó y qué se vendió más.

Es una API, o sea la parte de atrás, sin pantallas. La hicimos en equipo como trabajo práctico de la UTN.

## Una muestra

Dos expresos de Brasil en pocillo y una porción de torta:

```bash
curl -X POST localhost:3000/pedidos \
  -H 'Content-Type: application/json' \
  -d '{"items":[{"productoId":1,"cantidad":2},{"productoId":20,"cantidad":1}]}'
```

Responde `201` con el total ya calculado:

```json
{
  "id": 1,
  "items": [
    {
      "producto": { "id": 1, "nombre": "Expreso", "variedad": "BRASIL", "precioBase": 2500, "tamaño": "POCILLO", "precioxGramo": 140 },
      "cantidad": 2
    },
    {
      "producto": { "id": 20, "nombre": "PASTELERIA", "variedad": "Porción de torta selva negra", "precioBase": 4200 },
      "cantidad": 1
    }
  ],
  "estado": "pendiente",
  "total": 14240
}
```

La cuenta: cada expreso sale 2500 + 18 gramos × 140 = 5020. Dos son 10040, más 4200 de la torta.

Si el producto no existe, responde `400` y no guarda nada:

```json
{ "mensaje": "El producto 99 no existe." }
```

| Pedido | Qué devuelve |
|---|---|
| `GET /productos` | La carta: 20 productos |
| `GET /productos/:id` | Un producto con su precio final |
| `POST /pedidos` | Crea un pedido |
| `GET /pedidos` | Todos los pedidos, con su total |
| `GET /pedidos/:id` | Un pedido |
| `GET /reportes/facturacion` | Cuánto se facturó |
| `GET /reportes/mas-vendido` | Qué se vendió más |

## Cómo se corre

Hace falta Node.js 22 y pnpm.

```bash
git clone https://github.com/daviddcardozo2006/4-cafeteras.git
cd 4-cafeteras
pnpm install
pnpm start
```

Queda en `http://localhost:3000`.

## Pruebas

```bash
pnpm test
```

Son 62, con Vitest. Las unitarias revisan los precios, los pedidos y los reportes. Las de integración usan Supertest para pedirle cosas a la API como lo haría un cliente, incluidos los errores `400` y `404`.

## Cómo está armado

Cada pedido pasa por tres capas: la ruta elige el controlador, el controlador traduce HTTP y el servicio aplica las reglas. Los precios viven en los modelos:

```mermaid
classDiagram
  class Producto {
    <<abstract>>
    +id
    +nombre
    +variedad
    +precioBase
    +calcularPrecio()* number
  }
  class Cafe {
    <<abstract>>
    +tamaño
    +precioxGramo
  }
  class Expreso {
    +calcularPrecio() number
  }
  class Filtrado {
    +calcularPrecio() number
  }
  class Pasteleria {
    +calcularPrecio() number
  }
  class ItemPedido {
    +cantidad
    +calcularSubtotal() number
  }
  class Pedido {
    +id
    +estado
    +calcularTotal() number
  }
  Producto <|-- Cafe
  Producto <|-- Pasteleria
  Cafe <|-- Expreso
  Cafe <|-- Filtrado
  Pedido *-- ItemPedido
  ItemPedido --> Producto
```

Está hecho con TypeScript y Express 5.

## Decisiones

- **Cada producto calcula su precio.** La alternativa era una sola función con un `if` por tipo. Así, `Pedido` suma sin saber si es un café o una torta, y un producto nuevo es una clase nueva.
- **El total se calcula, no se guarda.** Guardarlo como un campo más obliga a actualizarlo cada vez que cambia un ítem.
- **La app y el servidor están separados.** `app.ts` arma la API y `server.ts` la pone a escuchar. Si estuvieran juntos, las pruebas tendrían que ocupar un puerto.

## Mi parte

Lo hicimos entre tres. Según el historial de commits:

- **David Cardozo (yo):** el armado inicial del proyecto, las clases base `Producto` y `Cafe`, `Filtrado`, `ItemPedido` y `Pedido`, los controladores de productos y pedidos, y la primera versión del servicio de pedidos.
- **Alejo Simos:** `Expreso`, `Pasteleria`, el servicio de productos y las rutas.
- **Naim Neman:** las pruebas, los reportes, las validaciones del servicio de pedidos, la separación entre app y servidor, y ajustes en los controladores.

## Límites

- Los pedidos se guardan en memoria: si se reinicia el servidor, se pierden. Sequelize y SQLite están instalados, pero todavía no se usan.
- El reporte de lo más vendido agrupa por nombre. Todos los expresos cuentan juntos, sin importar el tamaño ni el origen, y toda la pastelería también.
- Un pedido nace `pendiente` y no hay forma de cambiarle el estado.
- No tiene usuarios ni permisos.

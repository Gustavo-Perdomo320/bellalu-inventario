# BellaLu · Tienda e inventario

Aplicaciones web para **BellaLu**, un emprendimiento de velas decorativas artesanales en Neiva. Las dos están en uso.

| App | Para qué sirve | En línea |
|---|---|---|
| **Tienda** (`tienda/`) | El cliente elige sus velas, llena sus datos y envía el pedido por WhatsApp para que el negocio lo confirme. | [bellalu.web.app](https://bellalu.web.app) |
| **Inventario** (`public/`) | Acceso con usuario para controlar el inventario de productos y la caja del negocio. Funciona como app instalable (PWA). | [bellalu-inventario.web.app](https://bellalu-inventario.web.app) |

## Tecnologías
- HTML, CSS y JavaScript sin frameworks
- Firebase Authentication (inicio de sesión del inventario)
- Cloud Firestore (productos, inventario y caja) con reglas de seguridad en `firestore.rules`
- Firebase Hosting (dos sitios en el mismo proyecto)
- Enlaces de WhatsApp para enviar los pedidos

## Publicar
```bash
firebase deploy
```

Autor: Gustavo Andrés Perdomo Ninco

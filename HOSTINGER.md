# DormiNova - Despliegue en Hostinger

## Camino recomendado

Usar dominio temporal primero. Cuando el sitio esté aprobado, conectar `dorminova.com`.

## En hPanel

1. Ir a la pantalla de despliegue de Node.js.
2. Elegir dominio temporal mientras la web actual sigue activa.
3. Elegir `Importar repositorio Git` cuando tengamos el repositorio listo.
4. Configurar:
   - Entry file: `server.js`
   - Start command: `npm start`
   - Install command: `npm install`
   - Node version: 18 o superior

## Variables

Copiar `.env.example` como `.env` y cambiar:

- `ADMIN_USER`
- `ADMIN_PASSWORD`
- `SESSION_SECRET`
- `WHATSAPP_NUMBER`
- `SITE_URL`

## Pruebas antes de conectar dorminova.com

- Inicio carga.
- Tienda carga.
- Producto permite elegir tamaño.
- Carrito abre.
- Checkout exige teléfono y dirección.
- Pedido aparece en `admin.html`.
- Logo, colores, imagen de inicio y productos se editan desde admin.

## Cuando todo esté aprobado

1. Cambiar el dominio principal del sitio temporal a `dorminova.com`.
2. Activar SSL.
3. Probar `https://dorminova.com`.
4. Probar `https://www.dorminova.com`.
5. Revisar formularios y pedidos.

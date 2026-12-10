# FIVE · Digital Experience 2.0 (prueba interactiva no oficial)

Segunda versión, independiente de la v1, para **FIVE Sanduches, Lomos & Ensaladas (FIVE 6 & Up)**,
Cuenca, Ecuador. Incluye una portada editorial con fotografía real, una carta digital con pedidos y
el sistema operativo del local (Mesero, Cocina y Dueño), conectados en tiempo real dentro del navegador.

## Ejecutar

```bash
npm install
npm run dev        # desarrollo  → http://localhost:5173
npm run build      # compilación → dist/
npm run preview    # sirve dist/ → http://localhost:4173
```

`dist/` es 100 % estático, con rutas relativas (`base: './'`) y **HashRouter**, así que funciona en
cualquier hosting y en subcarpetas sin configurar redirecciones. Recargar `#/menu` nunca da 404.

## Rutas

| Ruta | Vista |
|---|---|
| `#/` | Portada: hero, especialidades, historia, capítulos horizontales, destacados, horario y ubicación |
| `#/menu` · `#/menu?mesa=5` · `#/menu?p=lm-plancha` | Carta, búsqueda, filtros, ficha de producto y carrito |
| `/?mesa=5` | URL limpia para imprimir en el QR; redirige a `#/menu?mesa=5` |
| `#/pedido/:id` | Seguimiento del pedido en vivo |
| `#/staff` | Mesero: mesas, pedidos rápidos, cobros, cuenta dividida y QR |
| `#/kitchen` | Cocina (KDS) |
| `#/admin` | Dueño: métricas, pedidos, CSV, menú e inventario, configuración y cierre de caja |
| `#/creditos` | Créditos de fotografía |

La pestaña **“Probar demo”** (borde derecho) cambia de rol, muestra el recorrido guiado y reinicia el
escenario precargado.

## Qué es real y qué es demostrativo

- **Verificable:** nombre comercial (FIVE 6 & Up), especialidades (sánduches, lomos y ensaladas),
  dirección (Av. Paucarbamba 5-75 y Tomillos, Cuenca), teléfono e Instagram @five6andupcuenca.
- **Demostrativo y editable en `#/admin`:** platos, precios, ingredientes, extras, combos,
  horarios (marcados como demostrativos), sectores y tarifas de envío, promociones, mesas,
  inventario y pedidos de ejemplo. La portada no inventa la historia del local: indica que esa
  parte la redactará el dueño.
- **Fotos:** son referenciales, de Pexels, y no muestran platos reales de FIVE. Están marcadas en
  la interfaz y detalladas en [`ASSETS.md`](./ASSETS.md).
- **Sin acciones reales:** no se cobra nada ni se envía ningún mensaje automáticamente. WhatsApp solo
  abre un enlace `wa.me` con el ticket ya escrito, y únicamente si el usuario lo pulsa.

## Arquitectura

- React 18, TypeScript, Vite, Tailwind CSS v4, Motion (interfaz, transiciones compartidas y
  bottom sheets), GSAP + ScrollTrigger (solo la sección horizontal anclada de la portada), Zustand,
  React Router, Lucide, Recharts (panel del dueño, carga diferida) y `qrcode`.
- Imágenes: `<picture>` con AVIF/WebP y `srcset`, carga diferida y dimensiones fijas.
- `src/lib/persistence.ts` define `PersistenceAdapter`.
  - **Modo demo (el actual):** `localStorage` + `BroadcastChannel`. Las pestañas del **mismo
    navegador** se sincronizan al instante, pero **no hay sincronización entre dispositivos**.
  - **Producción:** implementa el adaptador con Supabase (tablas según `src/lib/types.ts`, RLS
    por rol, Realtime para `subscribe` y Auth para `/staff`, `/kitchen` y `/admin`) y elígelo en
    `createAdapter()`, que ya tiene el punto de enganche para `VITE_SUPABASE_URL` /
    `VITE_SUPABASE_ANON_KEY`. El adaptador de Supabase no está implementado y el repositorio no
    incluye credenciales.
- Dinero en centavos enteros (USD). IVA del 15 % incluido y configurable. Horarios evaluados en
  America/Guayaquil.
- Accesibilidad: respeta `prefers-reduced-motion`, permite navegar con teclado (Esc cierra fichas
  y carrito), mantiene el foco y lleva etiquetas ARIA. Gestos táctiles: arrastrar para cerrar la ficha en móvil.

# DL KIDS · Misiones y Premios

App de **DL COMPANY -TECHNOLOGY-** que convierte las tareas y deberes de los niños en un juego: misiones, estrellas, niveles y premios, sin peleas ni gritos.

- **Modo niño:** perfil con avatar y nivel, banco de estrellas, misiones de mañana/tarde/noche con sonido y confeti, tienda de premios.
- **Modo papás (PIN de 4 números):** aprobar misiones, entregar premios, crear misiones y premios (con sugeridas), varios hijos, bonos de estrellas, nuevo día, copia de seguridad.
- **Planes:** Gratis (1 hijo, 3 misiones, 2 premios, 2 avatares) y PRO (pago único de $15.000 COP, todo ilimitado, hasta 3 celulares por código).
- **Guía** que se activa sola y botón 🧭 Guía siempre visible en el encabezado.
- Funciona sin internet e instalable (PWA). Los datos viven en el celular.

## Códigos PRO
Se validan en Supabase (proyecto de DL COMANDA PRO, tablas `kids_*` aparte) con funciones `kids_canjear`, `kids_verificar`, `kids_generar`, `kids_codigos_lista`, `kids_desactivar` y `kids_liberar`.

**Panel DL COMPANY:** toca 5 veces el logo de DL COMPANY en el pie de página y escribe la clave de administrador para generar, enviar, anular o liberar códigos.

## Publicar cambios
Sube la versión de `CACHE` en `sw.js` cada vez que cambies la app.

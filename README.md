# DL KIDS · Misiones y Premios

App de **DL COMPANY -TECHNOLOGY-** que convierte las tareas y deberes de los niños en un juego: misiones, estrellas, niveles y premios, sin peleas ni gritos.

- **Modo niño:** perfil con avatar y nivel, banco de estrellas, misiones de mañana/tarde/noche con sonido y confeti, tienda de premios.
- **Edad del niño:** se pone en su perfil y sube sola cada año. Con ella se eligen los juegos y las misiones sugeridas (ej. "Tender la cama" desde los 6 años).
- **Juegos de aprendizaje (pestaña 🎮 Juegos):** 14 juegos por edad con voz (colores, animales, contar, figuras, vocales, números, abecedario, ¿cuál es más?, sílabas, sumas, restas, tablas, divisiones, ortografía). No dan estrellas, sí logros. Gratis: colores, vocales, sumas, tablas y ortografía; PRO: todos.
- **Rachas y logros:** días seguidos cumpliendo misiones 🔥 y 15 medallas para desbloquear (pestaña 🏅 Logros).
- **Meta de ahorro:** el niño elige un premio como meta 🚩 y ve en su tarjeta cuánto le falta.
- **Modo papás (PIN de 4 números):** aprobar misiones, entregar premios, crear misiones y premios (con sugeridas) y elegir qué días de la semana aplica cada misión, varios hijos, bonos de estrellas, **reporte semanal** (con envío por WhatsApp), nuevo día, copia de seguridad.
- **Planes:** Gratis (1 hijo, 3 misiones, 2 premios, 2 avatares) y PRO (pago único de $15.000 COP, todo ilimitado, hasta 3 celulares por código).
- **Guía** que se activa sola y botón 🧭 Guía siempre visible en el encabezado.
- Funciona sin internet e instalable (PWA). Los datos viven en el celular.

## Códigos PRO
Se validan en Supabase (proyecto de DL COMANDA PRO, tablas `kids_*` aparte) con funciones `kids_canjear`, `kids_verificar`, `kids_generar`, `kids_codigos_lista`, `kids_desactivar` y `kids_liberar`.

**Panel DL COMPANY:** toca 5 veces el logo de DL COMPANY en el pie de página y escribe la clave de administrador para generar, enviar, anular o liberar códigos.

## Publicar cambios
Sube la versión de `CACHE` en `sw.js` cada vez que cambies la app.

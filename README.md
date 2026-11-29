# DL KIDS · Misiones y Premios

App de **DL COMPANY -TECHNOLOGY-** que convierte las tareas y deberes de los niños en un juego: misiones, estrellas, niveles y premios, sin peleas ni gritos.

- **Modo niño:** perfil con avatar y nivel, banco de estrellas, misiones de mañana/tarde/noche con sonido y confeti, tienda de premios.
- **Edad del niño:** se pone en su perfil y sube sola cada año. Con ella se eligen los juegos y las misiones sugeridas (ej. "Tender la cama" desde los 6 años).
- **Juegos de aprendizaje (pestaña 🎮 Juegos):** 23 juegos por edad con voz: colores, animales, mi cuerpo, grande y pequeño, contar, figuras, vocales, números, ¿qué sigue?, memoria, abecedario, ¿cuál es más?, sílabas, sumas, restas, inglés, la hora, el dinero, tablas, divisiones, fracciones, ortografía y Mi Colombia (capitales). No dan estrellas, sí logros. Gratis: colores, vocales, sumas, tablas y ortografía; PRO: todos.
- **Videos (pestaña 📺 Videos):** videos de YouTube de los canales infantiles más vistos, (140 videos en 18 categorías (incluye Dibujos animados, La Granja de Zenón y Plim Plim), revisados uno por uno; si alguno deja de funcionar se oculta solo: canciones, bailar, cuentos, vocales, abecedario, números y matemáticas, colores y figuras, animales, hábitos, emociones y valores, ciencia, Mi Colombia, aprende a dibujar, para dormir e inglés), filtrados por edad, con buscador, favoritos ❤️ y reproductor dentro de la app. Los papás pueden ocultarlos en Ajustes. La lista está en `VIDEOS` dentro de index.html.
- **Modo seguro:** el reproductor tapa el video de YouTube con una capa y usa controles propios (no se puede tocar el logo, el título, "más videos" ni los anuncios); se detiene antes del final para no mostrar videos sugeridos. Todo enlace externo pide el PIN de papás y el botón "atrás" del celular no cierra la app. En Ajustes hay instrucciones para fijar la pantalla (Android) o Acceso guiado (iPhone).
- **Rachas y logros:** días seguidos cumpliendo misiones 🔥 y 15 medallas para desbloquear (pestaña 🏅 Logros).
- **Meta de ahorro:** el niño elige un premio como meta 🚩 y ve en su tarjeta cuánto le falta.
- **Modo papás (PIN de 4 números):** aprobar misiones, entregar premios, crear misiones y premios (con sugeridas) y elegir qué días de la semana aplica cada misión, varios hijos, bonos de estrellas, **reporte semanal** (con envío por WhatsApp), nuevo día, copia de seguridad.
- **Planes:** Gratis (1 hijo, 3 misiones, 2 premios, 2 avatares) y PRO (pago único de $20.000 COP en Colombia o US$6 en el resto de Latinoamérica con tarjeta por Dodo Payments (producto DL KIDS PRO, enlace en `CFG.DODO_LINK`), todo ilimitado, hasta 3 celulares por código).
- **Guía** que se activa sola y botón 🧭 Guía siempre visible en el encabezado.
- Funciona sin internet e instalable (PWA). Los datos viven en el celular.

## Códigos PRO
Se validan en Supabase (proyecto de DL COMANDA PRO, tablas `kids_*` aparte) con funciones `kids_canjear`, `kids_verificar`, `kids_generar`, `kids_codigos_lista`, `kids_desactivar` y `kids_liberar`.

**Panel DL COMPANY:** toca 5 veces el logo de DL COMPANY en el pie de página y escribe la clave de administrador para generar, enviar, anular o liberar códigos.

## Publicar cambios
Sube la versión de `CACHE` en `sw.js` cada vez que cambies la app.

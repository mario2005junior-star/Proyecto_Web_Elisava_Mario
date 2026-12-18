# LOG — Registro del proyecto

Registro de decisiones confirmadas, cambios relevantes, problemas y soluciones. Entradas cronológicas, con la más reciente arriba.

## 2026-12-18 — Mis artistas: cápsulas con estética de calendario
- **Selector de meses de Mis artistas:** usa el mismo estilo que Mes a mes (cabecera con el mes, cifra de horas y la palabra «horas»).

## 2026-12-18 — Mes a mes: la cifra indica horas
- **Cápsulas de Mes a mes:** debajo del número aparece la palabra «horas», para que se entienda sin depender del tooltip.

## 2026-12-18 — Mes a mes: cápsulas con estética de calendario
- **Cápsulas de Mes a mes:** cada mes es una hoja de calendario con la cabecera del mes y el número de horas con una barra. El mes activo va en tinta con texto amarillo y sombra roja. La sección Evolución no cambia.

## 2026-12-18 — Frases de la web con tipografía Archivo
- **Frases (`.frase`):** pasan de IBM Plex Serif a Archivo expandida semi negrita, en línea con el título. Se añade la fuente en `fonts/` y su declaración en `fonts.css`. El resto de la web no cambia.

## 2026-12-16 — Cierre «Cuida tu oído»: texto más pequeño
- **Texto final:** baja de tamaño (de 64–128 px a 36–96 px según el ancho de pantalla) para que la frase completa entre en la pantalla. El resto del cierre no cambia.

## 2026-12-15 — Auriculares: texto más grande y legible
- **Desplegable de auriculares:** usa la tipografía del cuerpo de la web, a más tamaño y sin mayúsculas. Ya no se ve aplastado y entra completo.

## 2026-12-15 — Auriculares: texto ajustado para que entre completo
- **Desplegable de auriculares:** el texto baja de tamaño para que «Intrauriculares» se vea entero. El tamaño del campo no cambia.

## 2026-12-15 — Cierre «Cuida tu oído» con la tipografía de la web
- **Texto final:** usa la misma tipografía de los títulos de la web, sin cursiva. El resto del cierre no cambia.

## 2026-12-15 — Calculadora: campos de horas y auriculares más bonitos
- **Horas de escucha por semana y Auriculares:** cápsulas crema con sombra de color y tipografía de la web. Al enfocarlos, la sombra cambia a amarillo.

## 2026-12-15 — Salud auditiva: bolita con brillo, nombre del artista y color por artista
- **Bolita de volumen y tiempo:** la letra tiene el brillo en bucle, sin movimiento del círculo. Debajo del texto de dB y horas aparece el nombre completo del artista.
- **Color:** la bolita usa el color que cada artista tiene en «Horas al mes». Si dos artistas comparten color, el nombre los diferencia.

## 2026-12-15 — Avatares del top 5: solo brillo
- **Mis 5 artistas:** se quita el movimiento de flotar y el giro de los avatares. Se mantiene únicamente el brillo, para que no parezcan interactivos.

## 2026-12-15 — Dos años: brillo y nombre del artista en cada punto
- **Puntos de la gráfica:** cada inicial tiene el brillo que cruza en bucle continuo, sin moverse. Al pasar el ratón aparece el nombre del artista.
- **Colores:** sin cambios (amarillo en 2026, negro en 2025).

## 2026-12-15 — Avatares del top 5 con movimiento y giro ocasional
- **Mis 5 artistas:** los avatares con inicial tienen la misma animación que los círculos de Horas al mes (flotan y el brillo cruza). Cada pocos segundos dan una vuelta completa y vuelven a la posición inicial.
- **Resto de la web:** sin cambios.

## 2026-12-15 — Círculos con inicial más vivos y bolita con letra
- **Círculos de Horas al mes:** la animación de la inicial es más marcada (flota y crece un poco) y el brillo cruza con más fuerza. El bucle es continuo, sin pausas al volver a empezar.
- **Bolita de volumen y tiempo:** muestra la inicial del artista en vez del logotipo, que estaba vacío. Cambia según la barra de decibelios.
- **Cromos:** sin cambios.

## 2026-12-15 — Arreglo del CSS roto y restauración de pastillas y Escúchalos
- **Error de CSS:** en la versión anterior, una regla de texto oculto quedó dentro de un bloque sin cerrar, y eso dejaba sin estilo las reglas siguientes. Ahora está bien cerrada. Las pastillas de mes y el selector oculto vuelven a verse como antes.
- **Escúchalos:** vuelven los estilos de «Playlist de este mes» y de las tarjetas de «Escúchalos», que se habían perdido. El contenido no cambia.

## 2026-12-15 — Restaurados los cromos publicados y el anillo del final
- **Cromos de Mis artistas por mes:** vuelven al diseño de la versión publicada (portada de color con inicial, pastillas de mes y reproducciones, nombre, canción, minutos, frase y botón de girar). Los datos no cambian.
- **Resto de la web:** el anillo de barras del final, que se había quitado por error, vuelve a su estado anterior. La sección de horas al mes no cambia.

## 2026-12-15 — Cromos al estilo de la web, con movimiento
- **Cromos de Mis artistas por mes:** rediseño de la tarjeta. Portada de color con la inicial grande, pastillas de mes y reproducciones, nombre del artista, canción más escuchada en cursiva, minutos y frase de humor. El símbolo de Spotify enlaza al artista.
- **Portadas sin imágenes de terceros:** no se usan portadas ni fotos de Spotify, porque son imágenes con copyright de artistas reales. La portada es una composición con la paleta de la web.
- **Animaciones (CSS y JS):** las franjas se mueven, un reflejo cruza la portada, la inicial flota, el símbolo de Spotify pulsa, la info entra al cambiar de mes y la portada se inclina con el puntero. Con «reducir movimiento» activado, no se anima nada.

## 2026-12-15 — Final «Cuida tu oído» con borrado de goma
- **Final de la web:** la firma pasa de «Mario» a «Cuida tu oído». El texto cambia de color en bucle y, cuando termina de escribirse, se borra de izquierda a derecha, como si lo borrara una goma.
- **Se quita** la onda de sonido a pantalla completa. El anillo de barras que late alrededor del final se mantiene.

## 2026-12-15 — Botón de girar en el texto y animaciones en bucle
- **Cromos de Mis artistas por mes:**
  - El botón de girar se mueve al bloque de texto, a la derecha, entre las reproducciones y la frase de humor.
  - Tocar la cara de atrás devuelve la carta al frente.
  - El nombre del artista usa el mismo color que la portada.
  - El brillo de la portada gira sin pausa, en bucle continuo. Las franjas quedan fijas para que no den un salto al reiniciarse.
- **Horas al mes:** el brillo de los círculos también gira en bucle continuo.

## 2026-12-15 — Cromos con carrusel plano, cara de atrás y círculos animados
- **Cromos de Mis artistas por mes:**
  - El carrusel deja de girar en 3D y pasa a ser horizontal, para que las tarjetas no se vean aplastadas. La tarjeta en grande queda al frente.
  - Tamaño: 380 px de ancho, con la portada de 340 px y una altura mínima de 502 px.
  - Se quita el símbolo de Spotify.
  - Botón rojo pulsante abajo a la derecha de la portada, que solo aparece con la carta en grande. Al pulsarlo, la carta gira y muestra su fondo con las 5 canciones más escuchadas del artista ese mes, sin nombre ni mes. Tocar la carta girada la devuelve al frente.
  - En la cara de atrás, los minutos van en pastillas negras de ancho fijo, con texto centrado y aire alrededor. Las filas tienen la misma altura y las pastillas quedan alineadas.
- **Horas al mes:** los círculos con la letra del artista flotan y tienen un brillo que cruza el fondo, igual que en los cromos.
- **Carpeta `personajes/`:** sigue borrada del repositorio, como en la entrada anterior.

## 2026-12-15 — Vuelta a las letras en los cromos
- **Cromos de Mis artistas por mes:** se quitan los retratos y la ilustración abstracta añadidos en `519046a` y `77809bf`. El frente vuelve a mostrar la inicial del artista sobre su color.
- **Carpeta `personajes/`:** sigue borrada del repositorio, como en la entrada anterior.

## 2026-12-15 — Cromos sin adornos y Horas al mes con top 1 por mes
- **Cromos de Mis artistas por mes:** se quitan la oreja de fondo, el logotipo de Spotify junto al nombre, la cara trasera y el botón naranja de girar. El cromo solo tiene el frente.
- **Horas al mes:**
  - El círculo de cada mes muestra la inicial del artista de la canción más escuchada ese mes (la número 1 del tooltip).
  - El tooltip de cada barra muestra el top 5 de canciones más escuchadas de ese mes.
- **Error corregido:** la lista de artistas por mes se declaraba después de su primer uso, y la página fallaba al cargar. Ahora se declara antes.

## 2026-12-15 — Horas al mes solo con letras y borrado de personajes
- **Horas al mes:** los círculos muestran solo la inicial del artista de la canción más escuchada del mes. No quedan imágenes en esta sección.
- **Repositorio:** se borra la carpeta `personajes/` (16 dibujos inventados). Ya no los usaba ningún apartado desde que se quitaron de los cromos.

## 2026-12-14 — Mis artistas por mes, Dos años, salud auditiva y carga de la portada
- **Mis artistas por mes:**
  - La gráfica muestra cada día del mes para los 5 artistas que más sonaron ese mes. Las curvas están suavizadas con una media de 5 días, sin picos, y no bajan del eje (commits `bdd6bdf`, `e3bb6f9`).
  - Hay una pastilla por mes, igual que en los cromos.
  - En «Escúchalos» aparecen los 6 artistas del mes, igual que los cromos (commit `a871991`).
  - Cada artista tiene su reproductor de Spotify, con el color del artista como sombra de la tarjeta (commits `adc261c`, `05c5a7e`).
  - Encima de los artistas sale una playlist de Spotify del mes (13 playlists creadas en la cuenta del usuario, con 5 artistas cada una). Las playlists son privadas y generadas por Spotify, no son las canciones de «Me gustas».
- **Dos años:** las cifras de reproducciones y minutos son más pequeñas y van separadas (commit `f3ac246`).
- **Salud auditiva:** la gráfica de dB baja para que la etiqueta de 80 dB no se corte, y la etiqueta de 100 dB se ve entera (commit `0035db6`).
- **Ratón y carga:**
  - Se quita el cursor de notas musicales y se usa el ratón normal (commit `d6362a9`).
  - La web siempre se abre en la portada, sin recordar la posición anterior.
  - Las pastillas de mes ya no mueven la página al cargar. Antes bajaban hasta el apartado de las barras y lo bloqueaban (commit `d14d9fe`).
- **Bloqueo de Horas al mes:** cuando las barras y el botón «Liberar oídos» están enteros en pantalla, y tras haber bajado, la página se bloquea y se alinea sola con el apartado arriba, sin portada asomando. Luego salen los círculos y el botón queda al alcance. Antes se bloqueaba con la mitad del apartado visible y el visitante se quedaba a medias, sin poder llegar al botón.
- **Círculos de artistas en Horas al mes:** se colocan centrados sobre cada barra y justo encima de ella. Antes se medían con el círculo oculto (ancho 0) y con las barras aún creciendo, así que quedaban desplazados y encima de las etiquetas de los meses.
- **Cromos de Mis artistas por mes:** el frente muestra el mes, las reproducciones y los minutos, con un personaje inventado de `personajes/` sin nombre de artista. Cada tarjeta usa un personaje distinto, rotando los 16 dibujos. La frase de humor se mantiene. El dorso sigue con sus canciones más escuchadas.
- **Cromos de Mis artistas por mes (revisión):** el frente muestra el nombre del artista con el logo de Spotify al lado (enlaza a su perfil), la letra inicial, reproducciones, minutos y texto. Los dibujos de `personajes/` salen de la web. Las fotos de artistas se quitan: todos los cromos muestran solo la letra inicial, porque las fotos que había no cuadraban con cada artista. La oreja del proyecto queda como fondo suave detrás del nombre.
- **Decisión:** los personajes inventados de `personajes/` no se asocian a ningún artista real, para no sugerir su parecido. Se quitaron de los cromos a petición del usuario.
- **Decisión:** no se añaden fotos de artistas que no sean del usuario. Las fotos de Spotify son de personas públicas y no se descargan ni se enlazan. Solo se usan las que el usuario sube, o el reproductor de Spotify, que muestra su propia foto.
- **Motivo:** Pedido del usuario, tras la revisión de la sección «Mis artistas» y la portada.
- **Archivos afectados:** `index.html`, `web-spotify/index.html`, `project-definition/LOG.md`.
- **Estado:** completado. Pendiente: el dorso de los cromos (reproductor de Spotify, a la espera de decisión del usuario) y regenerar las playlists de cada mes si se quiere incluir al sexto artista.

## 2026-12-13 — Web de GitHub: cursor musical, bloqueo de Horas al mes y reproductor de fondo
- **Cursor:**
  - Primero fue una aguja de tocadiscos, que baja sobre los elementos pulsables y se apoya al hacer clic (commit `faf87fc`).
  - Se probó una versión de la oreja que generó ChatGPT, pero se descartó: pedía un archivo que no existe en el repositorio (`oreja_vector(1).svg`) y chocaba con el cursor de la aguja.
  - Después se cambió a notas musicales de un color (commit `828abcc`).
  - Por último, las notas son de estilo cómic, con contorno oscuro, sombra desplazada y puntos de semitono. Cambian de forma y de color cada 48 px de recorrido y al pulsar (commit `5f09246`).
  - Solo funciona con ratón (`pointer: fine`). En móvil no aparece.
- **Horas al mes:** el bloqueo de la página ahora es completo (`overflow: hidden` en `html`). Mientras caen los círculos, no se puede hacer scroll con rueda, teclado, barra ni con los enlaces del menú. Se libera al pulsar «Liberar oídos» (commit `90b4204`).
- **Reproductor de fondo:**
  - Se mueve a la derecha, arriba, con 300 px de ancho.
  - Usa el embed compacto de la lista de Spotify con altura de 152 px, porque con 80 px no se veía el botón de pausa (commits `a3bf40d` y `ed900a6`).
  - Se quita el texto «♪ Música de fondo · pulsa play si no suena».
  - Límite: el embed de la lista no muestra el nombre de la canción que suena. Para eso harían falta los identificadores de cada tema.
- **Botón «Pausar música»:** aparece abajo a la derecha cuando empieza la música y alterna entre «Pausar música» y «Reanudar música». El embed de Spotify no permite cambiar el volumen, así que no silencia: pausa (commit `6813315`).
- **Figma (fuera del repositorio):** se creó el archivo «Mi música, mi oído — web GitHub», con la web completa, la paleta, la tipografía, los componentes y las interacciones de cada sección. Enlace: https://www.figma.com/design/PkffaQNroE6WCx8piPEaXU. La oreja no está importada (el marcador es un rectángulo) y la firma usa Plex Serif Italic en lugar de Snell Roundhand.
- **Archivos afectados:** `index.html`, `web-spotify/index.html` (copia idéntica) y `project-definition/LOG.md`.
- **Verificado:** se comprueba la sintaxis de los scripts inline con `node --check` después de cada cambio. No se ha revisado en navegador tras los últimos cambios; la confirmación visual la ha hecho el usuario en capturas.
- **Pendiente:**
  - Revisar el cursor de notas en el navegador.
  - Decidir si se intenta quitar el logotipo de Spotify (está dentro del iframe, así que el CSS no llega).
  - La vista previa del artefacto «Web final» no tiene estos cambios.
  - Solo seis artistas tienen logotipo; el resto sale con inicial.
- **Estado:** cambios de código subidos a `main` (último commit `6813315`). Esta entrada está en local, sin subir a `main`.

## 2026-12-11 — Web de GitHub: cromos, música, anual, final, calculadora y gráfica de dos años
- **Mes a mes:**
  - Los cromos se mueven de uno en uno: el trackpad y la rueda suman el desplazamiento y solo pasan a la siguiente tarjeta tras 250 ms sin movimiento. Las flechas del teclado también mueven la tarjeta.
  - El selector desplegable se sustituye por pastillas con una mini barra por mes.
- **Reproductor de música:**
  - Se coloca arriba a la izquierda, en vertical y más pequeño, con fondo translúcido que se aclara al pasar el ratón.
  - Tiene un botón «ocultar / mostrar». Al ocultarlo se mantienen visibles el texto y el botón, y se oculta el resto.
  - El logotipo de Spotify no se quita: está dentro de un iframe de Spotify, al que el CSS no llega, y taparlo iría contra las normas de marca de Spotify.
- **Comparativa anual (2025 y 2026):**
  - Se quita la palabra «Pendiente». Aparecen primero las cifras de 2025 y luego las de 2026, con separador de miles («5.508», «20.267») y tamaño grande para que se lean bien.
  - Se añade una gráfica comparativa de horas al mes y el texto dice cuánto ha subido o bajado la escucha.
  - El texto va en primera persona.
  - Un ranking de los cinco artistas principales por año, con logotipo o inicial, barra y cifras.
- **Final:**
  - Se quita el fondo naranja y la oreja se ve entera, en color, con las líneas que laten a su alrededor.
  - El nombre «Mario» en cursiva detrás de la oreja, centrado, con animación de escritura. La oreja queda por encima del nombre.
  - Se quitan los textos de despedida y la oreja pequeña del pie.
- **Conclusión:**
  - Totales de 2025 y 2026 juntos: 25.775 reproducciones, 60.285 minutos (1.005 horas). Media de 19,2 h semanales, un 48 % de las 40 h de referencia.
  - La barra indica ese porcentaje en la escala de 0 a 40 h semanales.
- **Mis horas:** la sección se quita por completo (sección, enlace del menú y su script), porque el usuario la ve innecesaria.
- **Señales de alarma:** los avisos se reescriben con humor («Subir el volumen (mala idea)», «Modo submarino»). Se mantiene el consejo médico y se añade una nota sobre cuándo bajar el volumen y consultar.
- **Calculadora «Ahora es tu turno»:**
  - Nuevo título, frase de invitación y nota: mide la exposición al ruido, no la audición, y para saber cómo está el oído conviene una revisión.
  - Se corrige el «NaN %»: el control de volumen y la sección compartían el id `volumen`. El control pasa a `volumenCalc`.
  - Se quita el botón Calcular: el resultado se actualiza al cambiar cualquier control.
  - Fórmula: límite = 40 / 2^((nivel − 80) / 3) horas semanales, y porcentaje = horas / límite.
- **Menú:** el botón hamburguesa se cambia por un icono de oreja pequeño, sin recuadro, que se pone rojo cuando el menú está abierto.
- **Dos años, una curva:**
  - Cada punto de la gráfica de horas lleva un círculo con el artista más escuchado de ese mes (logotipo si lo hay, si no inicial). Al pasar el ratón sale su nombre.
  - Los artistas por mes salen de todo el historial: por ejemplo, CA7RIEL & Paco Amoroso en octubre de 2025, Young Miko en noviembre de 2025 y Eladio Carrion en mayo de 2026.
  - Las cifras son de toda la música, no solo de los seis artistas de la web.
- **Archivos afectados:** `index.html`, `web-spotify/index.html` (copia idéntica), `oreja.svg`, `project-definition/LOG.md`.
- **Verificado:** los totales, medias y artistas por mes se calculan con código a partir de los archivos de historial de Spotify (25.775 filas únicas tras quitar duplicados). Se comprueba la sintaxis de los scripts tras cada cambio. No se ha revisado en un navegador ni en móvil.
- **Pendiente:**
  - Revisar en navegador, en escritorio y móvil, los círculos de la gráfica de dos años, que no deben tapar los números.
  - Solo seis artistas tienen logotipo; el resto sale con inicial.
  - La vista previa del artefacto «Web final» no tiene estos cambios. Solo se han hecho en la web de GitHub.
  - Decidir si se resuelve la petición de quitar el logotipo de Spotify (se puede consultar su política de uso de embeds).
- **Estado:** cambios de código subidos a `main` (último commit `278a071`). Esta entrada está en local, sin subir a `main`.

## 2026-12-09 — Mes a mes: cromos de artistas en carrusel
- **Cambio:** En «Mes a mes» cada artista aparece como un cromo grande (estilo carta) con el logotipo de Spotify, nombre, reproducciones, minutos y la frase de humor. Se navega deslizando a izquierda o derecha, con las flechas ‹ › y con un contador («3 / 6»).
- **Pendiente:** Revisión visual en móvil y escritorio. En la vista previa del artefacto no cargan los logotipos (solo se ve la inicial).

## 2026-12-09 — Web de GitHub: versión con scroll, música, datos y dibujo de fondo
- **Cambio:** La página publicada (`index.html` de la raíz y `web-spotify/index.html`) pasa a ser la versión con scroll de la vista previa «Web final». La versión con pestañas queda en el historial de git. Se añade:
  - **Música:** reproductores de Spotify de los seis artistas en «Mis artistas», y un aviso «¿Con música?» al entrar. Si se elige música, aparece una barra fija abajo con la playlist «Tus canciones más escuchadas en 2026».
  - **Horas al mes:** horas reales de cada mes calculadas del historial de Spotify (sustituyen a los valores de ejemplo). Al pasar por una barra aparecen las 5 canciones más escuchadas de ese mes. Las barras rebotan al crecer y los círculos muestran el logotipo del artista. Mientras los círculos están sobre las barras no se puede bajar hasta pulsar «Liberar oídos».
  - **Mes a mes:** frases de humor según los minutos del artista ese mes (por ejemplo, «Me estoy quedando sordo como Beethoven» a partir de 500 min).
  - **Mis artistas:** gráfica de evolución hecha con p5.js, que se construye al entrar en la sección (`lib/p5.min.js`).
  - **Volumen y tiempo:** bolita arrastrable sobre la curva de dB que muestra el tiempo seguro, y barra de nivel debajo. La bolita muestra la cara del artista que corresponde a cada tramo de 3 dB.
  - **Fondo:** oreja vectorial (`oreja.svg`) a pantalla completa que se revela de arriba abajo con el scroll y cambia de color. Las secciones rojas y amarillas son ahora semitransparentes para que se vea.
  - Se quitan los recuadros blancos de gráficas y datos.
- **Motivo:** Hacer la web más visual, con menos recuadros y con la música, los artistas y los datos integrados en la página.
- **Archivos afectados:** `index.html`, `web-spotify/index.html`, `oreja.svg`, `web-spotify/oreja.svg`, `lib/p5.min.js`, `web-spotify/lib/p5.min.js`, `fonts.css`, `fonts/`, `project-definition/LOG.md`.
- **Verificado:** Los datos se calculan con código a partir de los archivos de historial. No se ha probado en móvil ni con el dibujo de fondo renderizado. Las fotos de los artistas y el reproductor de Spotify solo se ven en la web de GitHub, porque la vista previa de Claude bloquea contenido de otros sitios. El audio de Spotify solo suena tras pulsar play y, sin Premium, solo se escuchan fragmentos.
- **Estado:** completado en `main`. Pendiente de revisión en móvil.

## 2026-12-02 — Decisiones de estilo: referencia y tipografía
- **Referencia:** la web de referencia es mentrerespirem.com. Se toma de ella: textos cortos, una idea por pantalla, información extra en «Más información», datos que aparecen al pasar el ratón o al hacer clic, carrusel de datos con «Anterior» y «Siguiente», y control de sonido.
- **Tipografía:** se quiere una letra parecida a la de «32nd Mondial d’Impro poster series», de Bolid System. Como esa fuente exige licencia de pago para usarla en web, se elige BBH Bartle (licencia OFL, gratuita).
- **Estado:** la referencia de estilo está aplicada parcialmente (textos cortos y pantallas reducidas). Falta aplicar la información en «Más información» y el carrusel de datos.

## 2026-12-02 — Vista previa «Web final»: tipografía, contenido e interacciones
- **Cambio:** La vista previa de la web final (artefacto de claude.ai, no está en el repositorio) recibe estos cambios:
  - **Tipografía:** BBH Bartle para titulares, cifras, logo, menú, botones y nombres de artistas; IBM Plex Serif para el texto. Orbitron queda sin uso. Kola y Rowan no se usan. Las fuentes van en la carpeta `fonts/` de la vista previa, con licencias OFL y FFL.
  - **Contenido:** títulos y textos reducidos a frases de una o dos líneas. Se quitan las pantallas Podcasts y búsquedas, Sound Capsule y publicidad, Evidencia y fuentes oficiales, y la pantalla de la cifra protagonista. La web pasa de 16 a 12 pantallas.
  - **Niveles de sonido:** tabla de 80 a 95 dB con los tiempos de la fórmula de la guía. Cada nivel se liga a un artista por orden de minutos totales, con su color de la paleta. El nombre aparece en una pastilla de ese color.
  - **Horas al mes:** los nombres flotantes se colocan encima de cada barra como círculos, con el artista principal de ese mes. Al pasar el ratón por un círculo aparece el nombre. El botón «Liberar oídos» devuelve los nombres a flotar, y se mueven solos por la pantalla.
  - **Formularios:** el texto de los campos se ve también con el modo oscuro del navegador.
- **Motivo:** Revisión de la web de referencia (mentrerespirem.com): menos información, mejor tipografía, relación entre niveles de sonido y artistas, y más movimiento y lectura sencilla.
- **Verificado:** Los minutos por artista se calculan con código a partir del historial de Spotify. No se ha probado en un navegador.
- **Archivos afectados:** `project-definition/LOG.md`. No hay cambios en `index.html`, `style.css` ni `script.js`.
- **Estado:** pendiente de que el usuario revise la vista previa.
  - Pendiente: poner la información de salud auditiva antes en la web, para que tenga más peso.
  - Pendiente: la música de cada artista. Hay que elegir entre el reproductor oficial de Spotify (con los enlaces de cada artista) o audios propios.
  - Pendiente: el párrafo de la fórmula de la gráfica de dB sigue largo.
  - Pendiente: las tarjetas de Wrapped son provisionales, y las horas mensuales de «Horas al mes» son de ejemplo.

## 2026-11-30 — Vista previa «Web final»: datos al pasar el ratón y movimiento
- **Cambio:** La vista previa de la web final (artefacto de claude.ai, no está en el repositorio) suma información al pasar el ratón y más movimiento:
  - En la gráfica de evolución, al pasar por un mes aparecen una guía vertical y, para cada artista, sus reproducciones y sus minutos de ese mes.
  - En Detalle por mes, cada artista muestra también sus minutos del mes elegido.
  - En la gráfica de dB, al moverse por la curva aparece el tiempo seguro para ese nivel.
  - Las líneas de la evolución y de la curva de dB se dibujan al entrar en la pantalla, y el último punto de cada artista late.
  - Los nombres de artistas del fondo solo aparecen en zonas libres, fuera del texto. Los círculos de fondo se han movido a los márgenes y se ocultan por debajo de 1280 px.
- **Motivo:** Pedido del usuario: la gráfica estaba muy estática y el texto no se leía bien al ir sobre los círculos.
- **Verificado:** Los minutos y las reproducciones de la gráfica salen de los archivos de historial de Spotify. Las reproducciones coinciden con la gráfica. Las interacciones no se han probado en un navegador.
- **Archivos afectados:** `project-definition/LOG.md`. No hay cambios en `index.html`, `style.css` ni `script.js`.
- **Estado:** pendiente de que el usuario revise la vista previa. Pendiente también: calcular las horas reales por mes del historial (ahora son de ejemplo) y decidir cómo mostrar a los artistas, porque no hay acceso a su Spotify ni a sus imágenes.

## 2026-11-30 — Copia de la página de GitHub del repositorio
- **Cambio:** Se guarda en el registro el contenido de la página pública del repositorio `mario2005junior-star/Proyecto_Web_Elisava_Mario` (datos generales, ramas, pull requests, issues, README e historial de commits), tal como estaba el 30 de noviembre de 2026.
- **Motivo:** Pedido del usuario: tener en el LOG todo lo que muestra la página de GitHub.
- **Datos generales:**
  - Descripción: «Proyecto de web de Elisava».
  - Visibilidad: público. Lenguaje principal: HTML. Rama principal: `main`.
  - Creado: 28-10-2026. Último push: 25-11-2026. Última actualización: 24-11-2026.
  - Estrellas: 0. Seguidores/observadores: 0. Forks: 0. Issues abiertas: 0.
  - Licencia: ninguna. Web de proyecto (homepage): ninguna. Temas (topics): ninguno.
  - Wiki e Issues: activadas. GitHub Pages: activado (la API no permite leer su estado desde esta sesión).
- **Ramas:** `main`, `claude/adaptar-docs-ejercicio-ia`, `claude/eliminar-prueba-permisos`, `claude/pregunta-investigacion`, `claude/prueba-permisos`, `claude/registro-normas-log`.
- **Pull requests (todas cerradas):**
  - #7 Registra en LOG la pregunta de investigación, la descripción de la web y la revisión del Figma.
  - #6 Confirma la pregunta de investigación en CONTEXT, INSTRUCTIONS y LOG.
  - #5 Elimina el archivo de prueba de permisos.
  - #4 Registra en LOG las normas de trabajo para Claude.
  - #3 Registra la prueba con ChatGPT y actualiza el estado en LOG.
  - #2 Adapta la documentación de definición al ejercicio Configurar la IA.
  - #1 Prueba de permisos de escritura.
- **Issues:** las mismas siete (#1 a #7), todas cerradas.
- **Releases:** ninguna.
- **README.md:** contiene solo el título «# Projecte-Inicial».
- **Historial de commits (de más reciente a más antiguo):**
  - `b0857b2` 2026-11-25 Claude: Wrapped 2025: las cifras suben desde 0 al entrar en pantalla
  - `e9ab5f5` 2026-11-25 Claude: LOG: indicador comprobado en la web publicada
  - `4a8bc02` 2026-11-25 Claude: LOG: indicador de posición subido a main
  - `6d92f7d` 2026-11-25 Claude: Indicador de posición: apartado, bloque actual y bloques que quedan
  - `2f99f6e` 2026-11-24 Claude: Salud y Conclusión: fuentes oficiales para la regla de 3 dB
  - `a56521c` 2026-11-24 Claude: Quita las cifras del estudio de Kim y Han
  - `2399bf0` 2026-11-24 Claude: CONTEXT: estado actual de la V1
  - `5cc42fd` 2026-11-24 Claude: Ficha 1 del loop: describe todos los bloques de Datos y los números
  - `ea536d1` 2026-11-24 Claude: Fichas del loop: quién decide y quién verifica
  - `9d06370` 2026-11-24 Claude: LOG: nombre completo en el pie
  - `cb24db2` 2026-11-24 Claude: Pone el nombre completo en el pie de la web
  - `6b01b15` 2026-11-24 Claude: LOG: resumen del trabajo del 24 de noviembre y estado de subida
  - `0f4e336` 2026-11-24 Claude: Añade la referencia visual: paleta, tipografía y captura
  - `33c00c1` 2026-11-24 Claude: Quita Trabajo hecho en clase y marca los puntos de cierre
  - `25d9f8e` 2026-11-24 Claude: Conclusión: texto personal sobre salud auditiva
  - `39e075c` 2026-11-24 Claude: Conclusión: datos de escucha y cálculo de dB
  - `0f7fe6b` 2026-11-24 Claude: Define qué cuenta cada punto de la gráfica de evolución
  - `2074ac6` 2026-11-24 Claude: Marca revisión visual y accesibilidad como hecha en INSTRUCTIONS
  - `bd322b6` 2026-11-24 Claude: Datos: barras y números se construyen al entrar en pantalla
  - `db90836` 2026-11-24 Claude: Oculta los textos de Qué me llevo en la web (siguen en el HTML)
  - `1c75ec4` 2026-11-24 Claude: Referentes: lo que me llevo de cada uno, según las notas de Figma
  - `558de2f` 2026-11-24 Claude: Añade capturas de los referentes y quita descripciones no verificadas
  - `593620f` 2026-11-24 Claude: Añade los ocho referentes con enlace y lo que aporta cada uno
  - `788b1b4` 2026-11-24 Claude: Quita el apartado Otros archivos de Datos
  - `596fb57` 2026-11-24 Claude: Añade aviso y enlace H.870 a la sección Salud
  - `04b7948` 2026-11-24 Claude: Añade fuentes con enlaces oficiales a la sección Salud
  - `8012895` 2026-11-24 Claude: Añade el contenido informativo de la sección Salud
  - `77777bb` 2026-11-24 Claude: Mejora el contraste de textos pequeños para cumplir 4,5:1
  - `fb6867a` 2026-11-24 Claude: Pone al día CONTEXT e INSTRUCTIONS y registra una vuelta completa en LOG
  - `4014436` 2026-11-24 Claude: Construye las barras de Detalle por mes al entrar y al cambiar de mes
  - `d218759` 2026-11-24 Claude: Aclara la unidad de la gráfica de evolución: número de reproducciones
  - `befde1d` 2026-11-24 Claude: Añade escala vertical a la gráfica de evolución
  - `3189375` 2026-11-24 Claude: La gráfica de evolución se dibuja sola al entrar en pantalla
  - `b137496` 2026-11-24 Claude: Fuerza la versión nueva de style.css y script.js para evitar la caché
  - `2949bba` 2026-11-24 Claude: Corrige el relleno de las barras: pista y relleno como bloques
  - `1f991ae` 2026-11-24 Claude: Añade las fichas del loop y el proceso para repetirlo
  - `63c0245` 2026-11-23 Claude: Registra en LOG el estado de la web: publicación, loops y pendientes
  - `41234dc` 2026-11-23 Claude: Corrige el umbral del loop de Historial para que las barras crezcan
  - `e404919` 2026-11-23 Claude: Añade dos loops de scroll: barras de Historial y gráfica de evolución
  - `f40a032` 2026-11-23 Claude: Construye la web V1 con las secciones de la memoria y los datos de Spotify
  - `1eaadc4` 2026-11-20 Claude: Registra en LOG la sesión de memoria en Figma (referentes, datos, navegación y secciones)
  - `6345bf4` 2026-11-18 Claude: Sube al principio de LOG la entrada de la adaptación de la web
  - `4e62605` 2026-11-18 Claude: Registra en LOG la adaptación de la web a la plantilla de Figma
  - `41599a2` 2026-11-17 Claude: Registra en LOG la regla de subida: todo a main
  - `fc7ed6e` 2026-11-17 mario2005junior-star: Merge pull request #7 from mario2005junior-star/claude/pregunta-investigacion
  - `2437eac` 2026-11-17 Claude: Registra en LOG la revisión del contenido del Figma de Spotify
  - `023ece7` 2026-11-17 Claude: Registra en LOG la respuesta del asistente sobre el proyecto
  - `32c3ae4` 2026-11-17 Claude: Registra en LOG la prueba de descripción del proyecto
  - `9bc4f82` 2026-11-17 mario2005junior-star: Merge pull request #6 from mario2005junior-star/claude/pregunta-investigacion
  - `25c4e53` 2026-11-17 Claude: Confirma la pregunta de investigación en CONTEXT, INSTRUCTIONS y LOG
  - `d061615` 2026-11-17 mario2005junior-star: Merge pull request #5 from mario2005junior-star/claude/eliminar-prueba-permisos
  - `57c37df` 2026-11-17 Claude: Elimina el archivo de prueba de permisos
  - `cde09f0` 2026-11-17 mario2005junior-star: Merge pull request #4 from mario2005junior-star/claude/registro-normas-log
  - `722591b` 2026-11-17 Claude: Registra en LOG las normas de trabajo para Claude
  - `05894e2` 2026-11-17 mario2005junior-star: Merge pull request #1 from mario2005junior-star/claude/prueba-permisos
  - `481afe1` 2026-11-17 mario2005junior-star: Merge pull request #3 from mario2005junior-star/claude/adaptar-docs-ejercicio-ia
  - `26a0219` 2026-11-17 Claude: Registra la prueba con ChatGPT y actualiza el estado en LOG
  - `6a8131c` 2026-11-17 mario2005junior-star: Merge pull request #2 from mario2005junior-star/claude/adaptar-docs-ejercicio-ia
  - `036f97f` 2026-11-17 Claude: Adapta la documentación de definición al ejercicio Configurar la IA
  - `f0c1246` 2026-11-17 Claude: Prueba de permisos de escritura
  - `714dfe4` 2026-11-10 mario2005junior-star: Update project goals with completed and pending tasks
  - `abd20dd` 2026-11-10 mario2005junior-star: Mark web theme and purpose definition as complete
  - `67145e5` 2026-11-10 mario2005junior-star: Add explanation requirement before code implementation
  - `b7f6424` 2026-11-10 mario2005junior-star: Revise project context with confirmed details
  - `9c602b6` 2026-11-04 mario2005junior-star: Add files via upload
  - `1f65125` 2026-10-28 mario2005junior-star: subir archivos
- **Archivos afectados:** `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-25 — Cifras de Wrapped 2025 animadas
- **Cambio:** Las once cifras de «Wrapped 2025 en cifras» suben desde 0 al entrar en pantalla, igual que el resto de Datos.
- **Verificado:** En Chromium, las cifras pasan de valores intermedios a los finales (571 y 1264 en la primera y segunda tarjeta). Sound Capsule ya animaba sus barras y horas; se comprobó sin cambios.
- **Archivos afectados:** `script.js` (`pintaResto`), `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-25 — Indicador de posición en la web
- **Cambio:** Barra fija abajo que muestra el apartado actual, el bloque en el que está el visitante y cuántos quedan (por ejemplo, «Datos · bloque 2 de 7 · quedan 5 bloques»). En Referentes cuenta referentes, y en Introducción muestra solo el porcentaje leído. La barra amarilla indica el avance dentro del apartado.
- **Verificado:** En Chromium, los textos salen bien al cambiar de apartado y al hacer scroll, sin errores de JavaScript. En la web publicada (GitHub Pages), en Datos al final aparece «Datos · bloque 7 de 7 · último» con la barra completa.
- **Archivos afectados:** `script.js` (`iniciaIndicador`), `style.css` (`.indicador`), `index.html` (versiones de caché `style.css?v=3` y `script.js?v=4`), `project-definition/LOG.md`.
- **Estado:** subido a `main` (`6d92f7d`).

## 2026-11-24 — Fuentes oficiales para el cálculo de dB
- **Cambio:** La sección Salud añade tres fuentes oficiales: OMS (preguntas frecuentes), OMS (nota de 2024 sobre el intercambio de 3 dB) y CDC/NIOSH (límite de 85 dBA). La Conclusión enlaza la regla de 3 dB a la OMS y al NIOSH.
- **Verificado:** La fórmula T = 40 / 2^((L−80)/3) da 20 h a 83 dB, 10 h a 86 dB y unas 4 h a 90 dB, igual que los ejemplos de la OMS. Las fuentes dan la regla; la fórmula es su forma matemática.
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Quitado el estudio de Kim y Han
- **Cambio:** Se quitan de Salud las cifras basadas en Kim y Han (fila del 60 % de volumen, primer paso de riesgo, volumen máximo de seis smartphones, fila 2018 de la línea de tiempo y la fuente). En Conclusión, el cálculo de dB se hace a 63 y 67 dB(A) como niveles de ejemplo, sin atribuirlos a ningún estudio.
- **Motivo:** El usuario decide quitarlo, porque no es importante y no estaba verificado.
- **Estado:** en local, sin subir a `main`.

## 2026-11-24 — CONTEXT al día con la V1
- **Cambio:** `CONTEXT.md` refleja la web tal como está: cinco secciones (sin Trabajo hecho en clase), contenido de Referentes y Conclusión, loops de Datos y gráfica, definición de la gráfica, paleta de referencia y pendientes reales (calculadora y Kim y Han).
- **Archivos afectados:** `project-definition/CONTEXT.md`, `project-definition/LOG.md`.
- **Estado:** en local, sin subir a `main`.

## 2026-11-24 — Ficha 1 del loop al día
- **Cambio:** La ficha 1 de `FICHAS-LOOP.md` describe el loop actual: todos los bloques de Datos, con barras y números que suben al entrar en pantalla. Incluye los commits de la generalización y los campos «Dónde decide el usuario» y «Quién verifica».
- **Archivos afectados:** `project-definition/FICHAS-LOOP.md`, `project-definition/LOG.md`.
- **Estado:** en local, sin subir a `main`.

## 2026-11-24 — Quién decide y quién verifica en las fichas del loop
- **Cambio:** Las dos fichas del loop y la plantilla incluyen «Dónde decide el usuario» y «Quién verifica». En todas, las decisiones y la verificación son de Mario Fernandes: él decide los niveles, colores, duraciones y datos animados, y comprueba el resultado en el navegador antes de dar el visto bueno.
- **Motivo:** Requisito de la entrega: cada ficha debe indicar dónde decide el usuario y quién verifica.
- **Archivos afectados:** `project-definition/FICHAS-LOOP.md`, `project-definition/LOG.md`.
- **Estado:** en local, sin subir a `main`.

## 2026-11-24 — Nombre completo en el pie
- **Cambio:** El pie de la web muestra «Mario Fernandes» en lugar de «MJ».
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Resumen del día: web V1 y datos
- **Qué se hizo:** referentes (ocho capturas, enlaces y lo que se lleva de cada uno, desde las notas de Figma en solo lectura); Datos con barras y números que se construyen al entrar en pantalla; definición de qué cuenta cada punto de la gráfica de evolución; sección Conclusión con datos, cálculo de dB y texto personal; se quitó «Trabajo hecho en clase»; referencia visual de paleta y tipografía en el repositorio; revisión visual y accesibilidad marcada como hecha.
- **Commits subidos a `main` hoy:** `1f991ae`, `2949bba`, `b137496`, `3189375`, `befde1d`, `d218759`, `4014436`, `fb6867a`, `77777bb`, `8012895`, `04b7948`, `596fb57`, `788b1b4`, `593620f`, `558de2f`, `1c75ec4`, `db90836`, `bd322b6`, `2074ac6`, `0f7fe6b`, `39e075c`, `25d9f8e`, `33c00c1`, `0f4e336`.
- **Pendiente para la entrega:** calculadora personal (Salud, la deja el usuario para más adelante); comprobar la cifra de Kim y Han (63–67 dB(A) a 60 % de volumen y 105,7 dB(A)), que aparece en Salud y en Conclusión.
- **Estado:** todo subido a `main`.

## 2026-11-24 — Contraste accesible en textos pequeños
- **Decisión/cambio:** Los textos pequeños (menú, logo, entradilla, enlaces de referentes) usan un rojo más oscuro (#B92E0E, contraste 4,99 sobre crema). El texto «pendiente» usa un gris más oscuro (#6B6259, contraste 4,91). El texto del pie pasa a color tinta. Los titulares grandes mantienen el rojo original.
- **Motivo:** Revisión de accesibilidad: el rojo original daba 3,47 sobre crema y el gris 3,15, por debajo de 4,5 para texto normal.
- **Archivos afectados:** `style.css`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: revisión visual en escritorio.

## 2026-11-24 — Referencia visual en el repositorio
- **Cambio:** Se añade `project-definition/REFERENCIA-VISUAL.md` con la paleta de la referencia (loket.design), su relación con las variables de `style.css`, las fuentes usadas y los dos colores de texto añadidos por contraste. Se guarda también la captura de referencia en `project-definition/referencia-visual/`.
- **Motivo:** Pedido del usuario: que la paleta y la tipografía de referencia estén en GitHub.
- **Estado:** subido a `main`.

## 2026-11-24 — Cierre de la V1 para la entrega
- **Cambio:** Se quita la sección «Trabajo hecho en clase» de la web y su enlace del menú, porque el usuario confirma que no va en este apartado. Se marcan como hechos en INSTRUCTIONS.md la recopilación de requisitos y criterios (rúbrica recibida) y la comprobación final, aprobada por el usuario.
- **Pendiente:** calculadora personal (Salud), que el usuario deja para más adelante. Comprobar el dato de Kim y Han: el estudio existe y el máximo de 113,1 dB(A) coincide, pero no he confirmado el rango de 105,7 dB(A) ni el de 63–67 dB(A) a 60 % de volumen.
- **Archivos afectados:** `index.html`, `project-definition/INSTRUCTIONS.md`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Conclusión personal
- **Cambio:** La sección Conclusión incluye la conclusión personal del usuario: concienciar sobre la salud auditiva y usar los datos para regular las horas y el volumen de escucha.
- **Pendiente:** comprobar la fuente de Kim y Han.
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Conclusión con datos y cálculo de dB
- **Cambio:** La sección Conclusión tiene tres bloques: lo que dicen los datos (artistas, tipos de música según las inferencias de Spotify, canciones más repetidas, mes con más escucha y artista top de cada mes), el cálculo de dB con las fórmulas OMS/ITU y NIOSH al 60 % de volumen, y un bloque pendiente para la conclusión personal.
- **Comprobación:** Cifras calculadas desde `StreamingHistory_music_*.json` (solo música, sin podcasts) y `Inferences.json`. Los tiempos a dB se calcularon con las fórmulas de la propia sección Salud.
- **Pendiente:** conclusión personal con las palabras del usuario; comprobar la fuente de Kim y Han.
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Definición de reproducción en la gráfica
- **Cambio:** El texto de la gráfica de evolución define qué cuenta cada punto: todas las escuchas del historial, también las de menos de 30 segundos. Se aclara que Spotify cuenta como stream solo las de al menos 30 segundos, con enlace a su ayuda para artistas.
- **Motivo:** Los datos de la gráfica ya contaban todas las filas del historial. Se ha elegido mantener los datos y aclarar el texto, para no recalcular la gráfica.
- **Comprobación:** Los valores de la gráfica coinciden con el recuento de todas las filas de cada artista y mes en `StreamingHistory_music_*.json`.
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Revisión visual y accesibilidad
- **Cambio:** Se marca como hecho el punto de revisión visual y accesibilidad en INSTRUCTIONS.md. El usuario ha revisado la web en escritorio y está conforme. El contraste de texto ya se revisó antes. La adaptación a móvil queda fuera de alcance por decisión del usuario.
- **Archivos afectados:** `project-definition/INSTRUCTIONS.md`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Datos se construye al entrar en pantalla
- **Cambio:** Todos los bloques de Datos (historial, detalle por mes, podcasts, búsquedas, publicidad, Sound Capsule) construyen sus barras en cascada y sus números suben desde 0 al entrar en pantalla, y vuelven a 0 al salir. El detalle por mes también cuenta sus cifras al cambiar de mes.
- **Motivo:** Pedido del usuario: que la sección se vaya construyendo mientras se hace scroll.
- **Archivos afectados:** `script.js`, `index.html` (versión `script.js?v=3`), `project-definition/LOG.md`.
- **Estado:** subido a `main`. Las tarjetas de Wrapped no cuentan, porque sus valores son texto y no números.

## 2026-11-24 — Referentes en la web
- **Cambio:** La sección Referentes muestra las ocho capturas de `img/referentes/`, con su enlace y lo que el usuario se lleva de cada uno (texto de las notas «¿Qué me llevo?» del archivo de Figma, solo lectura).
- **Corrección:** Las primeras descripciones que añadí no salían del archivo (solo había leído nombres y enlaces). Se han sustituido por las notas reales.
- **Pendiente:** confirmar la captura 5 (sin asignar con seguridad a DRĄSA STUDIO).
- **Archivos afectados:** `index.html`, `img/referentes/`, `project-definition/LOG.md`.
- **Estado:** subido a `main`.

## 2026-11-24 — Se quita el apartado Otros archivos
- **Decisión/cambio:** Se elimina el apartado «Otros archivos» de la sección Datos, por decisión del usuario. Se actualiza `CONTEXT.md`.
- **Motivo:** El usuario indica que no lo quiere en la web.
- **Archivos afectados:** `index.html`, `project-definition/CONTEXT.md`, `project-definition/LOG.md`.
- **Estado:** completado en `main`.

## 2026-11-24 — Fuentes de la sección Salud
- **Decisión/cambio:** Se añade un bloque de fuentes con enlaces oficiales: OMS («Making listening safe»), norma OMS/UIT para dispositivos de escucha segura, NIOSH 98-126, OSHA 29 CFR 1910.95, Directiva 2003/10/CE (EUR-Lex) y Kim y Han (2018, BMC Public Health).
- **Verificado:** los enlaces se han buscado en fuentes oficiales. Confirmado en la fuente: los 84,1–92,4 dB(A) del primer paso de riesgo y el máximo de 113,1 dB(A), la media OMS de 1.100 millones de jóvenes y la cifra de 85 dB(A) de 8 h de NIOSH y del criterio de la OMS para el trabajo. Los modos de la norma H.870 (80 dB(A) para adultos y 75 dB(A) para niños, 40 h semanales) quedan confirmados en la página de la OMS. No se han verificado en fuente las cifras 105,7 dB(A) y 63–67 dB(A) de Kim y Han. Conviene revisarlas antes de la entrega.
- **Motivo:** Que las cifras de Salud tengan referencia comprobable, como pide el criterio de investigación.
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: revisar las cifras de Kim y Han no verificadas.

## 2026-11-24 — Contenido de la sección Salud
- **Decisión/cambio:** La sección Salud recoge el contenido informativo sobre riesgo auditivo aportado por el usuario: guías de referencia, fórmulas de dosis con ejemplos, volumen del móvil, factores de riesgo, tiempos orientativos, señales de alarma y evidencia en jóvenes. La calculadora personal queda pendiente.
- **Corrección:** el ejemplo NIOSH del documento aportado tenía errores de cálculo. A 96 dB(A), 1 h supone el 158,7 % (no el 100 %), la dosis total es 238,1 % (no 179,4 %) y el TWA es 88,8 dB(A) (no 91,9). Se publican las cifras corregidas. Las demás cuentas del documento se han comprobado y son correctas.
- **Motivo:** Completar la sección Salud de la web V1.
- **Archivos afectados:** `index.html`, `project-definition/CONTEXT.md`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: que el usuario revise la sección en el ordenador y confirme las fuentes que quiere citar.

## 2026-11-24 — Vuelta completa: animación automática de la gráfica de evolución
- **Comprender:** el usuario indica que con el scroll la gráfica de evolución no se ve entera, porque la animación avanza solo mientras se baja y en ese tramo no da tiempo a verla.
- **Proponer:** sustituir la animación ligada al scroll por una animación por tiempo que se dispara al entrar en pantalla (threshold 0,3), y que se repite al volver al apartado. Archivos: `script.js`, `style.css`. Limitación: no se puede comprobar en móvil desde el entorno de trabajo.
- **Implementar:** commit `3189375`. Se añade la clase `dibuja` a la gráfica y una transición de 2,4 s en el trazo de cada artista, con un retraso de 0,2 s entre líneas. Movimiento reducido: se muestra completa.
- **Verificar:** prueba en navegador local (Playwright): al entrar en la sección, el trazo pasa de 0,81 px a 0 px en unos 3 s, sin errores de consola. Pendiente: comprobar en la web publicada y en móvil.
- **Documentar:** entradas de este LOG, ficha 2 de `FICHAS-LOOP.md` actualizada, y `CONTEXT.md` con el comportamiento actual.
- **Comunicar:** se avisa al usuario de que la web publicada tarda uno o dos minutos en actualizarse y se indica cómo recargar con Cmd+Shift+R.

## 2026-11-24 — Barras de Detalle por mes con animación
- **Decisión/cambio:** Las barras de artistas top del mes se construyen desde cero al entrar en el apartado y cada vez que se cambia de mes, con un pequeño retraso entre filas. Se añade como tercer loop en `script.js`.
- **Motivo:** Que el detalle de cada mes se vaya construyendo igual que la gráfica de evolución.
- **Archivos afectados:** `script.js`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: comprobar en la web publicada.

## 2026-11-24 — Unidad de la gráfica de evolución
- **Decisión/cambio:** La gráfica se explica como número de reproducciones (veces que se reprodujo música de cada artista en el mes), no como tiempo. Se cambia el título del eje a «Nº de reproducciones al mes» y se aclara el texto de introducción, indicando que las horas están en Historial.
- **Motivo:** Que quede claro qué mide cada valor del eje. La definición exacta de «reproducción» en el archivo de Spotify está pendiente de confirmar.
- **Archivos afectados:** `index.html`, `script.js`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: confirmar en el archivo de Spotify la definición exacta de «reproducción».

## 2026-11-24 — Escala vertical en la gráfica de evolución
- **Decisión/cambio:** Se añaden líneas de referencia con 0, 250, 500 y 750 reproducciones y el título «Reproducciones al mes» en el eje vertical de la gráfica.
- **Motivo:** La gráfica no permitía saber qué cantidad representaba cada altura.
- **Archivos afectados:** `script.js`, `project-definition/LOG.md`.
- **Estado:** completado en `main`.

## 2026-11-24 — Gráfica de evolución con animación automática
- **Decisión/cambio:** La gráfica ya no depende del scroll. Al entrar en pantalla, las seis líneas se dibujan solas en unos 2,4 s, una tras otra, y se repiten cada vez que se vuelve al apartado. Con movimiento reducido se muestra completa. Se actualiza la ficha 2 de `FICHAS-LOOP.md`.
- **Motivo:** Con el scroll, la gráfica se dibujaba solo mientras se bajaba, y en ese tramo no daba tiempo a verla entera.
- **Archivos afectados:** `script.js`, `style.css`, `project-definition/FICHAS-LOOP.md`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: comprobar en la web publicada.

## 2026-11-24 — Versión de CSS y JS para evitar la caché
- **Decisión/cambio:** Tras el despliegue, la web publicada seguía mostrando las barras vacías. En local la corrección funciona, así que se trata de caché del CSS y del JS. Se añade `?v=2` a los enlaces de `style.css` y `script.js` para forzar la versión nueva.
- **Motivo:** Que la web publicada muestre las barras llenas.
- **Archivos afectados:** `index.html`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: comprobar en la web publicada.

## 2026-11-24 — Corrección del relleno de las barras
- **Decisión/cambio:** Las barras de todos los apartados aparecían vacías porque `.pista` y `.relleno` son elementos en línea, y en línea no admiten altura ni ancho. Se hacen bloques (`display: block`). La corrección del umbral del 23 de noviembre no era la causa real.
- **Motivo:** Que se vea la barra llena según el valor de cada fila.
- **Archivos afectados:** `style.css`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: comprobar en la web publicada.

## 2026-11-24 — Fichas del loop y proceso documentado
- **Decisión/cambio:** Se crea `project-definition/FICHAS-LOOP.md` con una ficha por cada loop de scroll (Barras de Historial y Dibujo de la gráfica de evolución), el código clave, cómo comprobar cada uno, y el proceso paso a paso para repetirlo. Se añade un enlace a ese documento en el pie de la web.
- **Motivo:** La entrega pide compartir el proceso con el que se construye la web, con las fichas del loop de cada scroll, en GitHub y en GitHub Pages, y que el proceso se pueda seguir y repetir.
- **Archivos afectados:** `project-definition/FICHAS-LOOP.md` (nuevo), `index.html`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: confirmar el criterio de «loop» con el profesor y revisar las fichas en móvil.

## 2026-11-23 — Estado de la web: resumen de lo hablado
- **Decisión/cambio:** Se publica la web V1 en GitHub Pages, en https://mario2005junior-star.github.io/Proyecto_Web_Elisava_Mario/ (Settings → Pages, rama `main`, carpeta `/ (root)`). La web tiene seis secciones (Introducción, Referentes, Datos, Salud, Conclusión y Trabajo hecho en clase) con navegación entre ellas, y usa la paleta de la referencia visual. En Datos se muestran los datos de Spotify ya extraídos (historial, detalle por mes, evolución de artistas, podcasts, biblioteca, playlists, búsquedas, Wrapped, publicidad y Sound Capsule). Se añaden dos loops de scroll: las barras de Historial crecen al entrar en pantalla y se vacían al salir, y la gráfica de evolución se dibuja según avanza el scroll. El umbral del loop de Historial se corrige a 0 para que las barras se vean llenas.
- **Motivo:** Cumplir el requisito de la entrega del 25.11.26 (versión V1 publicada y loops de scroll). El criterio de «loop» del curso no estaba claro: la definición encontrada en internet era general, así que se eligieron los dos efectos de scroll con el criterio de «efecto que se repite al hacer scroll».
- **Correcciones:** se quitan de la web referentes, enlaces, textos de «Trabajo hecho en clase» y de «Otros archivos» que no salían del material. Los datos mensuales se verifican contra las tablas de Spotify.
- **Archivos afectados:** `index.html`, `style.css`, `script.js`, `project-definition/CONTEXT.md`, `project-definition/LOG.md`.
- **Estado:** web publicada. Pendiente: (a) confirmar con el profesor el criterio de «loop» y definir las fichas del loop (mínimo dos, una por cada scroll trabajado); (b) añadir los referentes desde la memoria de Figma con su enlace; (c) escribir el contenido de Salud, Conclusión, Trabajo hecho en clase y Otros archivos; (d) actualizar `SOUL.md` e `INSTRUCTIONS.md`; (e) gráfico de horas por hora del día sin incluir.

## 2026-11-23 — Corrección de las barras de Historial
- **Decisión/cambio:** Las barras de Historial aparecían vacías porque el bloque es muy alto y el loop exigía que se viera al menos el 25 % del bloque. Se cambia el umbral a 0: las barras crecen en cuanto cualquier parte del bloque entra en pantalla.
- **Motivo:** Que se vea la barra llena según las horas de cada mes.
- **Archivos afectados:** `script.js`, `project-definition/LOG.md`.
- **Estado:** completado en `main`.

## 2026-11-23 — Dos loops de scroll en la web
- **Decisión/cambio:** Se añaden dos loops, que se repiten al hacer scroll. Loop 1: las barras de Historial crecen al entrar en pantalla y vuelven a 0 al salir. Loop 2: la gráfica de evolución de artistas se dibuja según avanza el scroll y se borra al subir. Con movimiento reducido no se aplica ninguno. La elección de estos dos es del asistente, porque la definición de «loop» del curso no estaba clara.
- **Motivo:** La entrega pide una ficha por cada scroll trabajado, con un mínimo de dos.
- **Archivos afectados:** `script.js`, `style.css`, `project-definition/LOG.md`.
- **Estado:** completado en `main`. Pendiente: confirmar con el profesor el criterio de «loop» y escribir las fichas.

## 2026-11-23 — Web V1 en el repositorio
- **Decisión/cambio:** Se construye la web V1 en el repositorio (`index.html`, `style.css`, `script.js`) con la paleta de la referencia visual (crema, rojos, rosas y amarillo), titulares grandes y condensados, y las seis secciones de la memoria (1 Introducción, 2 Referentes, 3 Datos, 4 Salud, 5 Conclusión, 6 Trabajo hecho en clase) con navegación entre ellas. En Datos se muestran los datos de Spotify ya extraídos: historial (horas por mes, top de artistas y canciones), detalle por mes de 13 meses con selector, evolución de los 6 artistas principales en un gráfico SVG, podcasts, biblioteca, playlists, búsquedas, Wrapped 2025, publicidad, Sound Capsule. Los datos van fijos en `script.js`. `CONTEXT.md` describe la V1.
- **Motivo:** Cumplir el requisito de la entrega del 25.11.26 de tener una versión V1 de la web en GitHub.
- **Archivos afectados:** `index.html`, `style.css`, `script.js`, `project-definition/CONTEXT.md`, `project-definition/LOG.md`.
- **Estado:** completado en `main`, pendiente de activar GitHub Pages (Settings → Páginas, rama `main`) y de anotar la URL. Pendiente: contenido de Referentes (añadir desde la memoria), Salud, Conclusión, Trabajo hecho en clase y «Otros archivos»; gráfico de horas por hora del día no incluido; `SOUL.md` e `INSTRUCTIONS.md` sin actualizar; fichas del loop pendientes de definir.

## 2026-11-19 — Memoria en Figma: referentes, datos, navegación y secciones
- **Decisión/cambio:** Se trabaja en el archivo de Figma de la memoria («Sin título», `cYLAhFe2hnW7C2TEjMswqk`) y se leen en solo lectura el archivo «Mis datos de Spotify» (`spZlbzMHS7TO1hmdAeTiSk`), el archivo de referentes (`YUAGHb3RflqjLZ47A5asiX`) y la web publicada de Spotify. Cambios hechos en la memoria: (1) apartado de referentes como carrusel de 8 pantallas con botones «Anterior» y «Siguiente», con nombre, enlace y texto de cada referente; (2) apartado de datos con una pantalla por cada gráfico del apartado Historial, que cambia solo la imagen (con avance automático de 4 s en las tres primeras), más una pantalla por cada apartado de datos (Detalle por mes con 13 meses, Evolución de artistas, Podcasts y biblioteca, Búsquedas y Wrapped, Publicidad y Sound Capsule); (3) barra superior con seis apartados (Introducción, Referentes, Datos, Salud, Conclusión y Trabajo hecho en clase), con navegación al apartado correspondiente, en todos los marcos; (4) agrupación de la memoria en seis secciones, sin cambiar tamaños ni contenido ni borrar marcos vacíos. Los gráficos de datos son reconstrucciones en gris (no se copiaron los colores ni los trazos del gráfico de líneas). La web publicada no se ha modificado.
- **Motivo:** Que la memoria recoja los referentes y los datos de forma navegable, con la misma estructura que la web y el orden de los apartados del proyecto.
- **Archivos afectados:** archivo de Figma de la memoria (`cYLAhFe2hnW7C2TEjMswqk`). Ningún archivo del repositorio. Los archivos de Figma de datos y referentes no se han modificado.
- **Estado:** completado con pendientes: (a) faltan en la memoria tres pantallas de Historial (imagen 3 y 4) y una de Podcasts (imagen 3), por lo que las flechas de imagen 2 de ambos apartados apuntan a pantallas que no existen; (b) el gráfico de líneas de «Detalle por mes» de la web no se ha reproducido; (c) el apartado «Estadística» no aparece en la web y no se ha añadido; (d) el contenido de salud, conclusiones y trabajo hecho en clase sigue pendiente, según indica el usuario.

## 2026-11-18 — Adaptación de la web a la plantilla de Figma
- **Decisión/cambio:** Se lee en solo lectura la plantilla de Figma «Sin título» (archivo `NsUf02LQ9xSW908aCEPFfy`, página 1). Es un boceto de estructura, sin textos ni colores, con 13 pantallas: inicio, explicación, historial (tres partes), estadística, podcasts y biblioteca, búsquedas y Wrapped, publicidad, Sound Capsule, audición, calculadora, comparativa y una barra de secciones arriba con una barra de pie abajo. El usuario elige aplicar estructura y estilo: se reorganiza la web publicada (versión 15) en ese orden, con barra de secciones y barra de pie. Audición, calculadora y comparativa quedan como pendientes porque aún no tienen contenido. La barra de pie usa «Elisava · Configurar la IA» como texto provisional.
- **Motivo:** Que la web siga la plantilla que el usuario ha diseñado en Figma.
- **Archivos afectados:** la página publicada de Spotify (artefacto `81dca5e1-2758-4584-8f11-e9e10e03afba`). El archivo de Figma no se ha modificado.
- **Estado:** completado en la página publicada. Pendiente: revisar la página en móvil y escritorio, y definir el contenido de audición, calculadora y comparativa.

## 2026-11-17 — Pregunta de investigación confirmada
- **Decisión/cambio:** La pregunta de investigación queda confirmada: «¿Cómo está mi salud auditiva durante un año entero?». Se registra en `CONTEXT.md` y se marca como completada en `INSTRUCTIONS.md`.
- **Motivo:** Es la pregunta que el usuario ha decidido para la web.
- **Archivos afectados:** `project-definition/CONTEXT.md`, `project-definition/INSTRUCTIONS.md`, `project-definition/LOG.md`.
- **Estado:** completado en rama `claude/pregunta-investigacion`, pendiente de fusionar.

## 2026-11-17 — Revisión del contenido del Figma «Mis datos de Spotify»
- **Decisión/cambio:** A petición del usuario, el asistente leyó el archivo de Figma «Mis datos de Spotify» (solo lectura, sin modificarlo) y explicó qué información contiene: horas escuchadas por mes (oct 2025 – oct 2026), escuchas por hora del día, top de artistas y canciones, podcasts, biblioteca y playlists, búsquedas, Wrapped 2025, gustos y segmentos publicitarios de Spotify, Sound Capsule y una sección de otros archivos. Los datos personales (Identity, UserAttributes, UserAddress, Identifiers, Payments) están marcados como excluidos de cualquier gráfico.
- **Motivo:** Que el usuario tenga clara la información que contiene su archivo de Figma antes de usarla en la web.
- **Archivos afectados:** `project-definition/LOG.md`. El archivo de Figma no se ha modificado.
- **Estado:** completado. Pendiente: comprobar las cifras contra los CSV originales antes de usarlas en la web o en una entrega.

## 2026-11-17 — Respuesta del asistente sobre de qué trata la web
- **Decisión/cambio:** Se registra la respuesta dada por el asistente a la pregunta «¿de qué trata mi página web?», según `CONTEXT.md`: es una página personal con tus datos de Spotify, con tres partes: estadísticas musicales (artistas más escuchados, tipos de música, etc.), salud auditiva (cómo afecta la música a los oídos, según los datos recopilados) y calculadora auditiva (el visitante indica su tiempo de escucha semanal y el tipo de auriculares que más usa, y obtiene una estimación de su salud auditiva). Público: jóvenes de 18 a 30 años.
- **Corrección:** la respuesta original decía que la pregunta de investigación no estaba definida. Ya está confirmada: «¿Cómo está mi salud auditiva durante un año entero?». Quedan pendientes el concepto visual y las páginas finales.
- **Motivo:** Dejar constancia de la descripción del proyecto tal como la dio el asistente.
- **Archivos afectados:** `project-definition/LOG.md`.
- **Estado:** completado.

## 2026-11-17 — Prueba: descripción del proyecto
- **Decisión/cambio:** Se hace una prueba para comprobar que el asistente entiende el proyecto. La descripción registrada es: web personal con los datos de Spotify, con tres partes: estadísticas musicales (artistas más escuchados, tipos de música), salud auditiva (cómo afecta la música a los oídos, según los datos recopilados) y calculadora auditiva (el visitante indica su tiempo de escucha semanal y el tipo de auriculares que más usa, y obtiene una estimación de su salud auditiva). Público: jóvenes de 18 a 30 años.
- **Motivo:** Comprobar que el asistente describe el proyecto igual que `CONTEXT.md`.
- **Archivos afectados:** `project-definition/LOG.md`.
- **Estado:** completado. La pregunta de investigación ya está confirmada (ver entrada del mismo día), así que queda pendiente solo el concepto visual y las páginas finales.

## 2026-11-17 — Regla de subida: todo a main, registrado en LOG.md
- **Decisión/cambio:** Todo lo que se suba al repositorio se hace en `main`, y los cambios relevantes se registran en `project-definition/LOG.md` de `main`. No se usan otras ramas para guardar trabajo, salvo cuando el usuario lo pide para revisar algo antes de fusionar.
- **Motivo:** El usuario quiere que todo esté en un único sitio y que no queden ramas sueltas con trabajo.
- **Archivos afectados:** `project-definition/LOG.md`.
- **Estado:** completado.

## 2026-11-17 — Normas de trabajo para Claude y ChatGPT
- **Decisión/cambio:** Claude lee `SOUL.md`, `CONTEXT.md`, `INSTRUCTIONS.md` y `LOG.md` al empezar cada sesión de trabajo en el repositorio, y aplica `INSTRUCTIONS.md` en todo momento. Esto incluye no subir cambios ni tocar `main` sin que el usuario lo pida, explicar antes de implementar código y registrar las decisiones relevantes en `LOG.md`.
- **Motivo:** Que el trabajo con Claude siga las mismas reglas que el asistente de ChatGPT, y que no dependa de recordarlas en cada conversación.
- **Archivos afectados:** `project-definition/LOG.md`.
- **Estado:** completado en rama `claude/registro-normas-log`, pendiente de subida.

## 2026-11-17 — Prueba con ChatGPT (proyecto de ChatGPT)
- **Decisión/cambio:** Se crea un proyecto en ChatGPT con `SOUL.md` en las instrucciones y se suben `CONTEXT.md`, `INSTRUCTIONS.md` y `LOG.md` como archivos. Primero se intentó que leyera los archivos desde GitHub, pero devolvió un error 404 y respondió con la versión antigua (siete archivos). Tras subir los archivos nuevos directamente, ChatGPT resume bien el contexto, sigue el proceso de `INSTRUCTIONS.md` y no inventa el concepto visual ni la pregunta de investigación.
- **Motivo:** Comprobar cómo ajusta y completa ChatGPT los documentos, como pide el ejercicio.
- **Archivos afectados:** ninguno (la prueba se hizo en ChatGPT).
- **Estado:** completado. Aprendizaje: a ChatGPT hay que pasarle los archivos subidos, no el enlace de GitHub.

## 2026-11-17 — Adaptación de la documentación al ejercicio «Configurar la IA»
- **Decisión/cambio:** Se reorganiza `project-definition/` en cuatro documentos: `SOUL.md` (personalidad), `CONTEXT.md` (contexto), `INSTRUCTIONS.md` (instrucciones, flujo y criterios) y `LOG.md` (registro). Se fusionan los antiguos `SKILL`, `WORKFLOW`, `CRITERIA` y `GOALS` en `INSTRUCTIONS.md`.
- **Motivo:** Adaptarse a la estructura pedida en el ejercicio de la asignatura.
- **Archivos afectados:** `project-definition/` (eliminados los archivos antiguos y creados los nuevos).
- **Estado:** subido a la rama `claude/adaptar-docs-ejercicio-ia`. Pendiente de fusionar en `main`.

## 2026-11-04 — Creación de la documentación de definición
- Se acuerda organizar las instrucciones del asistente en documentos Markdown independientes.
- Se documenta el estado inicial conocido de `index.html`, `style.css` y `script.js`.
- **Estado:** completado (la documentación se ha reorganizado el 2026-11-17).

## Plantilla para futuras entradas
### AAAA-MM-DD — Título breve
- **Decisión/cambio:**
- **Motivo:**
- **Archivos afectados:**
- **Estado:** pendiente / en curso / completado

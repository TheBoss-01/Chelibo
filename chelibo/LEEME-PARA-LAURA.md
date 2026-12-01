# Chelibo · Traspaso del proyecto de la web

Este documento recoge todo lo que se ha trabajado en la web del foodtruck **Chelibo**, para que Laura (y su Claude)
puedan seguir con ella. **Si eres el Claude de Laura: lee este archivo entero antes de tocar nada.** Después lee
`CLAUDE.md` (notas técnicas detalladas), que va en el mismo paquete.

---

## 1. Qué hay en el paquete

```
chelibo/
  LEEME-PARA-LAURA.md   ← este documento
  src/pagina.html       ← LA PLANTILLA: aquí se edita todo (HTML, CSS y JavaScript en un solo archivo)
  build.py              ← genera la página final a partir de la plantilla
  index.html            ← página final generada (no se edita a mano)
  assets/
    chelibo-sello.svg   ← logo redondo (sello), sacado del PDF original
    chelibo-firma.svg   ← logo de firma (letras), sacado del PDF original
    favicon.svg         ← lo genera build.py
    iconos/             ← WhatsApp, Facebook, Instagram (Simple Icons, licencia CC0)
  fotos/                ← aquí van las 6 fotos (ahora está vacía)
CLAUDE.md               ← notas técnicas completas del proyecto (léelas)
```

No usa librerías ni npm: es una sola página HTML con todo dentro. Para generarla basta Python 3:

```bash
python3 chelibo/build.py                       # escribe chelibo/index.html y chelibo/assets/favicon.svg
python3 chelibo/build.py --fragmento salida.html --version sello   # genera una versión concreta en otro archivo
```

`--version` puede ser `navidad`, `sello` o `moderna`. Cambia solo ese archivo de salida (y añade la versión al título).

El código también está en GitHub: repositorio `theboss-01/claudecode`, rama `claude/liquid-glass-demo-page-uclu5g`,
carpeta `chelibo/` (el resto del repositorio no tiene que ver con Chelibo).

---

## 2. La marca

- **Nombre:** Chelibo, foodtruck. Instagram: https://www.instagram.com/chelibo_ (@chelibo_)
- **Estilo:** negro y dorado. Fuentes **Anton** (titulares) e **Instrument Sans** (texto), de Google Fonts.
- **Logos:** el sello redondo y la firma, convertidos a SVG desde los PDF originales (`assets/`).
- **Ficha de Google (Maps y reseñas):** https://share.google/hkcUfuEmj74KOj1CO (ficha de empresa "Chelibo").

---

## 3. Las tres versiones de la página

La misma plantilla da tres versiones. Se elige con `version` en el objeto `CHELIBO` (al principio del `<script>`)
o añadiendo `#navidad`, `#sello` o `#moderna` al final del enlace.

| Versión | Entrada (intro) | Tema | Enlace publicado |
|---|---|---|---|
| **navidad** (la principal, la que tiene la plantilla ahora) | Tampón de madera + fuego | Navideño | https://claude.ai/artifact/89VM1wC61e3ty89qG1V5Uq |
| **sello** | Tampón de madera + fuego | Normal | https://claude.ai/artifact/WpA2sCPAfytmnNSv7zURTc |
| **moderna** (la primera que se hizo) | Moneda dorada que gira | Normal | https://claude.ai/artifact/75C588UGjDSmZJ2vLDuWjt |

Los enlaces de claude.ai son de la cuenta de quien los creó: Laura los puede **ver**, pero no actualizar desde su
cuenta. Si su Claude publica la página, se creará un enlace nuevo suyo (o mejor: ver el punto 8, dominio propio).

### Las entradas (intros)
- **Sello:** un tampón de madera de cerezo barnizada llega en arco, estampa el logo en tinta roja sobre papel negro,
  se balancea y se despega rodando por un canto. La cámara pasa de tres cuartos a vista cenital. Un frente de fuego con
  llamas y chispas convierte la tinta en oro, y el sello dorado vuela a la portada, donde pasa a ser el sello
  interactivo. Está hecho en 3D en tiempo real (WebGL, trazado de rayos propio, sin three.js). Si el móvil no puede,
  usa una versión 2D de reserva. Dura unos 5 segundos y se puede saltar tocando.
  Referencia de diseño: un vídeo "Animación Sello" (@FTANIMATIONPLAY). Antes llevaba mano con guante y parrilla; se
  quitaron porque no gustaban.
- **Moneda:** la moneda dorada gira y la cámara entra en ella.

### Tema de Navidad
Nieve continua, guirnaldas con luces, nieve que se acumula sobre las fotos, gorro de Papá Noel en el logo de la
cabecera y **gorro 3D** sobre el sello de la portada (se cae encima al aparecer y se bambolea), acebo y estrellas.
Todo está ajustado para que no dé tirones (animaciones a 30 pasos por segundo).
Nota: se probó el gorro con three.js y gustó menos; se volvió al trazado de rayos propio. **No cambiar a three.js.**

---

## 4. Qué tiene la página (de arriba abajo)

1. **Cabecera** con el logo y menú: Carta, Fotos, Dónde estamos, Contacto.
2. **Portada:** firma de Chelibo, frase, botones "Ver carta" e Instagram, y el **sello dorado interactivo**:
   se puede arrastrar (con inercia, vuelve de cara con un muelle), tocar para lanzarlo como una moneda, y con teclado.
   Se ve en 3D en un lienzo. En el móvil la portada va centrada.
3. **Cinta** que pasa con "Chelibo · Foodtruck".
4. **Carta** en tres columnas: Para empezar, Principales, Bebidas y postres (cada una con su foto).
5. **Fotos:** galería que se queda fija y las fotos pasan de lado al hacer scroll.
6. **Dónde estamos:** los 7 días con lugar y horario (se resalta el día de hoy), tarjeta con un mapa dibujado
   en negro y oro con botón "Ver en Google Maps", y **reseñas de Google** ("Ver todas" y "Escribir una reseña").
7. **Escríbenos (contacto):** recuadro negro con borde dorado; teléfono (llamar / copiar), WhatsApp, Instagram, Facebook.
8. **Pie** y botón flotante de WhatsApp (aparece cuando hay número).

Rendimiento: la página baja la calidad sola si el móvil va lento, se para cuando no hay nada que mover y a los 12 s sin
tocar nada pausa los efectos. Con "movimiento reducido" activado en el móvil, la página es estática.

### Guardado "en el cajón": Pincho, la mascota
Hay una mascota hecha y **oculta a propósito** (`pincho: false` en `CHELIBO`; con `true` vuelve a salir todo):
- **Pincho**, un puercoespín con púas doradas, en 3D y vivo: lleva gorra y camiseta negras con "la C de púas" (el
  símbolo de la marca: la C de Chelibo hecha con púas), respira, parpadea, sigue con la mirada el dedo o el ratón,
  saluda, salta y eriza las púas al tocarlo, y se duerme si no se toca la página.
- Apartado "Conoce a Pincho" con **merchandising de muestra** (camiseta, gorra, taza, pegatina).
- **Acompañante** en la esquina inferior izquierda que, al llegar a la carta, propone un menú (principal, guarnición y
  bebida) o pide algo para él como un niño ("¿me lo pillas? porfa"). Lee los platos de la propia carta.

---

## 5. Datos que FALTAN (lo más importante)

Todo se rellena en el objeto `CHELIBO`, al principio del `<script>` de `src/pagina.html`, y luego se vuelve a generar.
Lo que está vacío sale como "Próximamente" o no sale.

| Dato | Campo | Estado |
|---|---|---|
| Teléfono | `telefono` | Falta |
| WhatsApp | `whatsapp` (número con prefijo, ej. `34600123456`) | Falta |
| Facebook | `facebook` | Falta |
| Dirección o zona habitual | `direccion` | Falta (con ella salen el mapa real y "Cómo llegar") |
| 6 fotos | `fotos` (ej. `'fotos/plato-1.jpg'`, archivos en `chelibo/fotos/`) | Faltan |
| Reseñas de Google | `resenas`, `valoracion`, `numResenas` | Faltan |
| **Carta real** (platos, descripciones y precios) | En el HTML, sección `#carta` | Texto de relleno ("Plato 1 · 0,00 €") |
| **Horarios y lugares** de cada día | En el HTML, sección `#donde` | "Por confirmar" |

**Reglas importantes:**
- **Las reseñas nunca se inventan.** Se copian tal cual de la ficha de Google (nombre, estrellas, texto, cuándo).
  Claude no puede leer Google desde la nube, así que hay que pasárselas copiadas.
- Igual con la dirección y los horarios: hay que dárselos, no se pueden sacar de Google automáticamente.

---

## 6. Ideas recomendadas (aún no hechas)

Por orden de importancia:
1. **Rellenar el contenido real** (punto 5). Lo más rápido: hacer una foto a la carta del camión y pasársela a Claude.
2. **Portada que diga qué se come y dónde están hoy:** una frase con la especialidad y una ficha
   "Hoy: [sitio], de 20:00 a 23:30 · Abierto ahora" con botón "Cómo llegar".
3. **Dominio propio** (tipo chelibo.es, unos 10–15 € al año; alojamiento gratis, p. ej. Netlify). Permite el mapa real
   de Google, que se vea la imagen al compartir el enlace por WhatsApp, cambiar el sitio de cada día desde el móvil y,
   más adelante, reseñas que se actualicen solas. Con él, un **QR de la carta** para pegar en el camión.
4. **Pedir por WhatsApp desde la carta:** un "+" en cada plato y un botón que abre WhatsApp con el pedido escrito.
5. **Apartado de eventos:** "¿Llevamos el foodtruck a tu boda, fiesta o empresa?" (fecha, sitio, personas → WhatsApp).
6. **Alérgenos** con iconos y etiquetas (vegetariano, picante). En España hay que poder informar de los alérgenos.
7. **Intro solo la primera vez** que se entra (ahora sale en cada visita).
8. **Navidad automática:** que el tema navideño se ponga solo del 1 de diciembre al 7 de enero.

---

## 7. La idea de Odoo

> **PENDIENTE DE COMPLETAR:** describir aquí la idea de Odoo que se habló (qué se quiere conectar: carta y precios,
> pedidos, TPV, stock, reservas de eventos…). Esta conversación no se tuvo con este Claude, así que no está recogida.

---

## 8. Cómo seguir (instrucciones para el Claude de Laura)

1. Lee `CLAUDE.md` entero: explica cada parte del código, los nombres de funciones y las pruebas.
2. Edita solo `chelibo/src/pagina.html`. Después ejecuta `python3 chelibo/build.py`. **No edites `index.html` a mano.**
3. Para publicar cada versión, genera un archivo por versión con `--fragmento ... --version ...` y publícalo.
4. Mantén el estilo negro y dorado, las fuentes Anton e Instrument Sans y los efectos sin librerías externas.
5. Si añades animaciones continuas al tema navideño, que vayan a 30 pasos por segundo (`steps()`), como las demás.
6. Nunca inventes reseñas, teléfonos, direcciones ni precios: pídelos.
7. Antes de dar algo por terminado, mira la página en móvil (320–400 px) y en ordenador: que no se desplace de lado.

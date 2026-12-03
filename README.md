# Armario digital

Aplicación web para guardar tu ropa en un armario virtual, probártela en un maniquí con tus medidas y armar outfits según la ocasión y la temperatura.

Es un proyecto personal para aprender a programar con ayuda de herramientas de IA. Está hecho en un solo archivo (`index.html`) con HTML, CSS y JavaScript, sin frameworks.

## Probarlo en un minuto (sin cuenta y sin fotos)

1. Abrí `index.html` en tu navegador. Hace falta conexión a internet, porque la vista 3D carga three.js desde un CDN.
2. En **Medidas** ingresá las tuyas, o dejá las que vienen por defecto. El maniquí cambia al momento.
3. En **Armario** tocá **Cargar prendas de ejemplo**. Se agregan 21 prendas (camisetas, pantalones, abrigos, calzado y accesorios) para probar sin subir nada.
4. En **Probador** elegí prendas y mirá cómo quedan en el maniquí. Arrastrá para girarlo en la vista 3D.
5. Probá **¿Qué me pongo?**: elegís la ocasión y la temperatura de la calle, y la app propone un outfit. Podés guardarlo y armar el plan de la semana.

## Usar tus propias fotos

Podés cargar tus prendas reales sin ninguna cuenta, completando los datos a mano:

1. En **Armario**, tocá **Añadir prenda** y elegí o sacá una foto (opcionalmente, también la de la espalda).
2. Completá nombre, tipo, color, dibujo, corte, cuánto abriga, estilo, tejido, manga y cuello.
3. Tocá **Ajustar el recorte** y arrastrá cada punto hasta el borde de la tela. Tocando una pieza, la quitás o la añadís.
4. Guardá. La prenda aparece en el maniquí y se puede usar en outfits y en el plan de la semana.

Consejos para que la foto funcione bien:

- Una prenda por foto, estirada y sin doblar las mangas.
- Sobre un fondo liso de otro color que la prenda (una sábana clara para ropa oscura, y al revés).
- Desde arriba y de frente, con la prenda entera dentro de la foto.
- Con buena luz y sin sombras encima.

## Reconocimiento automático con IA

La versión original reconoce cada prenda a partir de la foto (tipo, color, dibujo, etc.) y recorta la tela sola. Esa función usa Claude y solo está disponible cuando la app se ejecuta dentro de Claude, donde pide permiso la primera vez y tarda hasta un minuto por prenda.

Fuera de Claude, por ejemplo abriendo este archivo directamente, la app avisa que no hay permiso para usarlo y propone completar los datos y el recorte a mano, como se explica arriba. Todo lo demás funciona igual.

## Qué incluye

- **Probador:** maniquí que toma tu forma a partir de tus medidas (altura, hombros, pecho, cintura, cadera y pierna), con vista 2D y vista 3D.
- **Armario:** prendas con fotos de frente y espalda, carga de a una, varias a la vez o desde un vídeo, búsqueda y orden.
- **Datos de cada prenda:** además de los atributos, marcas como favorita, en la lavadora o guardada fuera de temporada.
- **¿Qué me pongo?**, outfits guardados, últimos días y plan de la semana.
- **Copia de seguridad:** exportá todo el armario a un archivo y recuperalo después.

## Datos y privacidad

Todo se guarda en tu propio navegador (`localStorage`). Fuera de Claude, la app no envía nada a ningún servidor. Si cambiás de navegador o de dispositivo, usá la copia de seguridad para llevarte tu armario.

## Tecnologías

- HTML, CSS y JavaScript (un solo archivo)
- [three.js](https://threejs.org/) r128 para la vista 3D
- Procesamiento de imagen en el navegador con canvas
- `localStorage` para guardar los datos
- Claude para el reconocimiento de prendas (opcional)

## Autor

Santiago Shaban Castellanos

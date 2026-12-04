# GALERIA DECISIONES

## QUE PRETENDO CONSEGUIR?

- ¿Que contenido voy a publicar?
    - Imagenes de productos de mi tienda online

- ¿Que imagenes tendre?
    - Tendre las imagenes de 6 articulos, 1 imagen por cada uno

- ¿Que metadatos son necesarios?
    - Author, image URL, license

- ¿Que niveles de resolucion?
    - Movil 480px
    - Tablet 768px
    - Ordenador 1920px

## CASO DE PRUEBA

He abierto DevTools en mi navegador y he visto en diferentes modelos (movil y tablet) y he visto las imagenes.

## DECISIONES TOMADAS

- He añadido la etiqueta "srcset" para indicar la imagen en diferentes tamaños (diferentes imagenes) y su respectiva resolucion

- He añadido la etiqueta "sizes" para indicar el tamaño que debe usar dependiendo del formato

- He usado el tipo "Product" en el JSON.

## VALIDACIÓN

- Valida las imagenes dependiendo del formato
    - Las evidencias de como se adaptan las imagenes al formato estan en \evidencias\
        - \evidencias\vista-imagen-mobil.png
        - \evidencias\vista-imagen-ordenador.png
        - \evidencias\vista-imagen-tablet.png

- Comprueba el alt y accesibilidad
    - Si desactivo las imagenes se puede leer la descripción de la imagen, la cual, es suficiente para saber que producto estariamos viendo
    - Podras verlo en \evidencias\vista-sin-imagenes.png

- Valida el JSON
    - Podras verlo en \evidencias\schema_validacion.png
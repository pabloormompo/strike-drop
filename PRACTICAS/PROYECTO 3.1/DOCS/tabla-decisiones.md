# TABLA DE DECISIONES

## BOCETO

- Tabla:
    - Productos Tienda Online y sus categorias

- Encabezados de columna:
    - Categoria
    - Subcategoria
    - Marca
    - Color
    - Precio medio
    - Disponibilidad

- Encabezados por fila:
    - Jordan 1 UNC x OFFWHITE
    - Nike Mine 001
    - Reloj ON-TIME OFFWHITE
    - BOLSO DE HOMBRO OFFWHITE
    - TEE SUPREME CROSS BOX LOGO
    - HOODIE SUPREME CROSS BOX LOGO

- Decisión:
    - Para ver claramente las categorias de cada producto.

- Razón:
    - Se debe de mostrar "Jordan 1 UNC OFFWHITE, SNEAKERS, DEPORTIVAS, OFFWHITE, AZUL Y BLANCO, 1500€, DISPONIBLE" (producto, categoria, subcategoria, marca, color, precio medio, disponibilidad)

## PREGUNTAS QUE ME HAGO

- ¿QUÉ DATOS VOY A TABULAR?
    - Voy a tabular los productos de mi tienda online

- ¿CUÁLES SON ENCABEZADOS DE FILA?
    - Son los siguientes (los productos de la tienda):
        - Jordan 1 UNC x OFFWHITE
        - Nike Mine 001
        - Reloj ON-TIME OFFWHITE
        - BOLSO DE HOMBRO OFFWHITE
        - TEE SUPREME CROSS BOX LOGO
        - HOODIE SUPREME CROSS BOX LOGO

- ¿CUÁLES SON ENCABEZADOS DE COLUMNA?
    - Son los siguientes:
        - Categoria
        - Subcategoria
        - Marca
        - Color
        - Precio medio
        - Disponibilidad

- ¿HAY TOTALES?
    - No

## CASO DE PRUEBA

Si navego con el tabulador podre saber que producto estoy viendo y en que apartado estoy (precio, categoria...).

## DECISIONES TECNICAS SIGNIFICATIVAS

- He usado scope="col" para asignar las columnas de la tabla y scope="row" para identificar la fila de datos importante, en este caso el producto.

- He usado tabindex="0" para que dentro del navegador detecte las celdas de la tabla y se pueda navegar con el tabulador.

## PREGUNTA A LA IA

- He preguntado como hacer que el tabulador funcione, la IA, me ha mencionado la etiqueta tabindex="0"


# STRIKE DROP
## TABLA DE DECISIONES

| DECISION | MOTIVO | FUENTE |
|---|---|---|
| form action="/consulta" | He añadido la barra "/" ya que en un futuro no quiero que el servidor donde lleguen los datos del formulario dependa de la ubicación del html y que busque el html dentro de la raiz | He investigado por internet y con la ayuda de ChatGPT he visto ejemplos de codigos | 
| method post | He decidido usar el "post" ya que en un futuro quiero que la información del formulario sea privada y que no este explicita en la URL | El propio manual | 
| placeholder | Añadir un placeholder a cada parte del formulario para indicar como es el formato correcto | El manual y una ayuda para entender como funciona con ChatGPT |
| Fieldset, legend, strong | Para agrupar varios campos del formulario del mismo tipo, en mi caso "datos personales" y "información del pedido" | ChatGpt |
| Utilizar "hr" | He utilizado "hr" para delimitar las dos partes del formulario y también los titulos y subtitulos | ChatGPT |
| Pattern | He utilizado el pattern tanto en el telefono como en el numero de pedido para asi aceptar solo un formato posible dentro del rango que he marcado | El manual y chatgpt para ejemplos |
| Añadir dos botones | He añadido dos botones, uno envia el formulario y otro vacia lo que se ha rellenado en el | El manual |
| aria-describedby | Lo he usado en la celda del numero de pedido para explicar que debe de poner el numero de 8 digitos | El manual y ChatGPT para ver ejemplos |
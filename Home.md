
# Bienvenidos a la Wiki de MecadoEtsidi!

El objetivo inicial del trabajo era crear una simulación web de un mercado tradicional. En este mercado habría distintas secciones en las que podrías informarte acerca de los productos que dispone cada una, pudiendo realizar la compra online con opción de envío a domicilio, evitando aglomeraciones y reduciendo el riego de contagio. El programa esta organizado de la siguiente manera:
* 2 estructuras donde se incluyen las variables acerca de los distintos productos y de realizar el envío a domicilio.
* 6 funciones. Las cuales realizan:
    1. Muestra en pantalla el menú inicial, enumerando las distintas secciones del mercado.

       'void MenuMercado()'
    '{'
        'printf("\t\t\t\t\t-----------------------------------------\n");'
        'printf("\t\t\t\t\t-------------MERCADO ETSIDI.COM----------\n");'
        'printf("\t\t\t\t\t-----------------------------------------\n\n");'
        'Fecha();'
        'printf("\n");'
        'printf ("\t\t\t\t\t\t     1.-Charcuteria\n\n");'
        'printf ("\t\t\t\t\t\t     2.-Pescaderia\n\n");'
        'printf ("\t\t\t\t\t\t     3.-Panaderia\n\n");'
        'printf ("\t\t\t\t\t\t     4.-Fruteria\n\n");'
        'printf ("\t\t\t\t\t\t     5.-Salir del programa\n\n");'
        'printf ("\t\t\t\t\t\t     Elige una opcion: ");'
    '}'
    2. Abre un fichero que corresponde a las disposición de la tiendas.
    3. Abre un fichero que corresponde al letrero del mercado.
    4. Guarda en un fichero los datos recibidos para realizar la entrega.
    5. Muestra en pantalla la fecha actual.
    6. Integra una pequeña pausa al programa.

* El programa principal, todo ello dentro de un switch-case para que el cliente pueda realizar la compra en las distintas tiendas del mercado, repitiendo el bucle tantas veces como sea necesario.
* 7 ficheros. Uno por cada una de las distintas tiendas del mercado, enumerando los distintos productos e indicando su precio. `letero.txt` que contiene el letrero y `ImagenMercadoEtsidi.txt` que muestra la disposición del mercado. Y por ultimo `usuarios.txt` que almacena los datos introducidos para la entrega, guardando nombre, apellido, número de teléfono y dirección de entrega.
  
## Diagrama de flujo

'![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Diagram.png)'



## El programa funciona de esta manera

El usuario ve como carga automáticamente un letrero de MercadoEtsidi y un dibujo acerca de la disposición de las tiendas dentro del mercado.
Una vez haya pasado la animación correspondiente, el usuario tiene que elegir a que tienda quiere acceder o en su defecto, la opción de salir del programa.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen1.png)

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen2.png)

Cualquiera de las tiendas a las cuales el cliente haya decidido acceder, será una nueva pagina en la que le aparecerán una lista de productos con sus respectivos precios. En este caso, hemos elegido charcutería, pero las 4 tiendas funcionan de la misma forma.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen3.png)

Elegirá el producto que desee y la cantidad que corresponda. Una vez lo haya elegido se le preguntara si desea seguir comprando en esa misma tienda. 

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen4.png)

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen5.png)

Si elige que si, seguirá en esa misma sección. Si elige que no, le dará a elegir entre comprar en otra tienda y volver al menú principal, repitiendo este paso tantas veces como desee o elegir finalizar la compra.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen6.png)

El programa además se encarga de hacer una suma del precio de las distintas tiendas mostrando el pantalla el precio total de la compra.

Cuando se elige finalizar la compra, el programa le pide al usuario unos datos para realizar el envió a domicilio almacenándolos en un fichero. Le solicita nombre, apellidos, numero de teléfono y dirección de envío.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen7.png)









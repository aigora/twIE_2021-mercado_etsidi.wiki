# Bienvenidos a la Wiki de MecadoEtsidi!


![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/logo.png)

El objetivo del trabajo es crear una simulación web de un mercado tradicional. En este mercado habrá distintas secciones en las que las personas podrán realizar compras de primera necesidad, podrías informarte acerca de los productos que dispone cada una de las secciones, la compra se puede realizar de manera online con opción de envío a domicilio, evitando aglomeraciones y reduciendo el riesgo de contagio. El programa esta organizado de la siguiente manera:
* 3 librerías basicas:

     ```
           #include <stdio.h>
           #include <stdlib.h>
           #include <time.h>
     ```

* 2 estructuras, en la primera se incluyen las variables acerca de los distintos productos y la segunda es para guardar los datos del cliente para la realización del envío a domicilio y el previo pago con tarjeta de credito.

     ```
           typedef struct
           {
	          int orden;
	          char tipo[50];
	          char unidad_peso[5];
	          float peso;
	          float precio;
           }productos;
     ```

     ```
           typedef struct 
           {
                  char nombre[50];
                  char apellido[50];
                  long int telefono;
                  char direccion[100];
                  long int tarjeta;
                  float saldo;
            }enviar;
     ```
          

* 6 funciones. Las cuales realizan:
    1. Muestra en pantalla el menú inicial, enumerando las distintas secciones del mercado y la opción de salir del programa.
        ```
           void MenuMercado()
           {
              printf("\t\t\t\t\t-----------------------------------------\n");
              printf("\t\t\t\t\t-------------MERCADO ETSIDI.COM----------\n");
              printf("\t\t\t\t\t-----------------------------------------\n\n");
              Fecha();
              printf("\n");
              printf ("\t\t\t\t\t\t     1.-Charcuteria\n\n");
              printf ("\t\t\t\t\t\t     2.-Pescaderia\n\n");
              printf ("\t\t\t\t\t\t     3.-Panaderia\n\n");
              printf ("\t\t\t\t\t\t     4.-Fruteria\n\n");
              printf ("\t\t\t\t\t\t     5.-Salir del programa\n\n");
              printf ("\t\t\t\t\t\t     Elige una opcion: ");
           }
          ```

    2. Abre un fichero que corresponde a una imagen en la que se trata de ilustrar un supermercado con las secciones de nuestro MERCADO ETSIDI.

        ```
           void ImagenMercado()
             {
               char c;
               FILE *fd;

               printf("\033[2J");

               fd = fopen("ImagenMercadoEtsidi.txt", "r");

                if (fd == NULL)
                   {
                     printf("\nEl fichero no pudo ser abierto.");
                    }
                while (fscanf(fd,"%c",&c) != EOF)
                printf ("%c",c);
                printf("\n");
              }
        ```

    3. Abre un fichero que corresponde al letrero que muestra el nombre de la empresa: MERCADO ETSIDI.

        ```
           void ImagenLetrero()
           {
               char c;
               FILE *letrero;
               printf("\033[2J");
               letrero = fopen("letrero.txt", "r");//se abre el fichero que contiene el letrero en modo lectura
                if (letrero == NULL)
                   {
                    printf("\nEl fichero no pudo ser abierto.");
                     }
               while (fscanf(letrero,"%c",&c) != EOF)
               printf ("%c",c);
               printf("\n");
               fclose(letrero);
               delay(2);
            }
        ```

    4. Esta función guarda en un fichero los datos recibidos del cliente para realizar la entrega.

        ```
             void datosenvio(float pacumulado)
            {
              FILE *clientes;
              enviar datos;
              int eleccion_datos;

                printf("Necesitamos sus datos para realizar la entrega\n\n");
                 do{
                    printf("Introduzca su nombre separado con guiones (-):\n\n");
                    scanf("%s",datos.nombre);
                    printf("Introduzca sus apellidos separados con guiones (-):\n\n");
                    scanf("%s",datos.apellido);
                    printf("Introduzca un telefono de contacto:\n\n");
                    scanf("%li",&datos.telefono);
                    printf("Introduzca la direccion del envio separado con guiones (-):\n\n");
                    scanf("%s",datos.direccion);
                    printf("Introduzca el numero de su Tarjeta de credito:\n\n");
                    scanf("%li",&datos.tarjeta);
                    do{
                       printf ("Introduzca el saldo de su tarjeta de credito:\n\n");
                       scanf("%f",&datos.saldo);
                       clientes = fopen("usuarios.txt","w");//Apertura de fichero en modo escritura para guardar los datos del cliente
                       if (clientes == NULL)
                        {
                         printf("Error al abrir el fichero.\n");
                         }
                       else
                         {
                       fprintf(clientes,"Nombre:%s\n Apellido: %s\n Telefono:%li\n Direccion:%s\n Tarjeta:%li\n Saldo:%f\n ",
                       datos.nombre,datos.apellido,datos.telefono,datos.direccion,
                       datos.tarjeta,datos.saldo );
                       fclose(clientes);
                          }
	               delay (1);
	             printf("\033[2J");
                     printf("Muchas gracias: %s %s \n\n",datos.nombre,datos.apellido);
                     printf("El envio se realizara a la direccion: %s\n\n",datos.direccion);
                     printf("Para cualquier informacion lo llamaremos al numero: %li\n\n",datos.telefono);
                     do{
                     printf("\nSon estos datos correctos?\n\n");
                     printf("1.-Si\n\n");
                     printf("2.-No\n\n");
                     scanf ("%i",&eleccion_datos);
                      if (eleccion_datos != 2 && eleccion_datos !=1)
                       {
                        printf ("Opcion incorrecta, seleccione una opcion valida\n");
                       }
                     }while (eleccion_datos != 2 && eleccion_datos != 1);
                     delay (1);
	              if (datos.saldo<pacumulado)
                       {
                        printf ("No tiene saldo suficiente!!\n\n");
                       }
                      }while (datos.saldo<pacumulado);
                   }while (eleccion_datos==2);
                 }
        
        ```

    5. Esta función muestra en pantalla la fecha actual en tiempo real.

        ```
           void Fecha()
           {
               time_t t;
               struct tm *tm;
               char fecha_dia[100];

               t = time(NULL);

               tm = localtime(&t);
               strftime(fecha_dia, 100, "%d/%m/%Y", tm);
               printf(" Fecha actual: %s", fecha_dia);
           }
        ```


    6. Esta función trabaja generando una pausa de "x" segundos en el lugar donde se haya llamado a dicha función en el código.


        ```
           void delay(int number_of_seconds)
           {

               int milli_seconds = 1000 * number_of_seconds;


               clock_t start_time = clock();


               while (clock() < start_time + milli_seconds);
           }
        ```

* La función principal, todo ello dentro de un switch-case para que el cliente pueda realizar la compra en las distintas tiendas del mercado, repitiendo el bucle tantas veces como sea necesario.
* 7 ficheros. Uno por cada una de las distintas tiendas del mercado, enumerando los distintos productos e indicando su precio. `letrero.txt` que contiene el letrero y `ImagenMercadoEtsidi.txt` que muestra la disposición de las tiendas dentro del mercado. Y por ultimo `usuarios.txt` que almacena los datos introducidos para la entrega, guardando nombre, apellido, número de teléfono y dirección de entrega.

**charcuteria.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/charcuteria.png)

**fruteria.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/fruteria.png)

**panaderia.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/panaderia.png)

**pescaderia.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/pescaderia.png)

**Letreto.txt:**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/letrero.png)

**ImagenMercadoEtsidi.txt:**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/imagenmercado.png)



  
## Diagrama de flujo

'![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Diagram.png)'



## El programa funciona de esta manera

Al ejecutar el programa al usuario le aparecerá un letrero que dirá MercadoEtsidi 

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/1.png)

Luego de unos segundos una ilustración de un supermercado y la disposición de las tiendas dentro de él aparecerá en la pantalla y también aparecerá las secciones de nuestra tienda, el usuario tiene que elegir a que sección quiere acceder o en su defecto, la opción de salir del programa.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/2.png)

Si el cliente elige la opción de salir del programa entonces el programa dejará de ejecutarse.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/26.png)

Si el cliente elige acceder a cualquiera de las tiendas, se mostrará una nueva pagina en la que le aparecerán una lista de productos con sus respectivos precios. En este caso, hemos elegido panadería, pero las 4 tiendas funcionan de la misma forma.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/4.png)

El cliente deberá elegir el producto que desee, una vez elegido el producto se imprimirá en pantalla el nombre del producto y se le pedirá la cantidad que desee comprar de dicho producto. Una vez lo haya elegido se imprimirá en pantalla el precio del producto y también el precio de la compra total acumulada, luego de eso se le preguntará si desea seguir comprando en esa misma sección. 

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/5.png)

Si el usuario elige que sí quiere seguir comprando en la misma sección entonces se mostrara en pantalla el menú de la misma sección, en este caso de la sección de panadería para que el usuario haga mas compras, este paso se puede repetir las veces que se desee.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/4.png)

Si el usuario elige que no, se le preguntará si desea seguir comprando.
 
![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/6.png)

Si el usuario elige que sí quiere seguir comprando en la tienda entonces se mostrara en pantalla el menú principal donde aparecerán todas las secciones, el usuario podrá hacer compras en otra sección y el precio se ira acumulando. Como podemos ver en el siguiente ejemplo el usuario eligió comprar en la sección de frutería.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/19.png)

Una vez elegido el producto y la cantidad que se desee comprar, se imprimirá el precio de la compra en la sección que eligió y también se imprimirá el precio total acumulado de las 2 compras que se ha realizado, cabe aclarar que cuando el usuario introduce una opción no valida cuando se le pregunta si desea seguir comprando en esa sección, el programa imprimirá que es incorrecto y le volverá a hacer la pregunta al usuario.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/17.png)

De igual manera se le preguntara al usuario si desea seguir comprando en la tienda.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/6.png)

Si el usuario elige que no desea seguir comprando en la tienda el programa se encarga de hacer una suma del precio de las distintas compras realizadas y muestra en pantalla el precio total de la compra, como siguiente paso se le pide al usuario sus datos para completar el pago y el posterior envío de sus productos.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/7.png)


El programa le solicita al usuario nombre, apellidos, numero de teléfono, dirección de envío, numero de tarjeta de crédito y le pide al usuario que introduzca el saldo de su tarjeta, Los datos que el usuario pondrá se almacenarán en un fichero llamado `usuarios.txt`.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/21.png)

Una vez introducida la cantidad, Se imprime en pantalla los datos del usuario a excepción de el numero de tarjeta y el saldo, El programa preguntará si los datos son correctos.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/23.png)

En este ejemplo el usuario respondió que los datos eran correctos pero el saldo que introdujo es menor al precio total de la compra, entonces el programa le comunica que el saldo es insuficiente y le pide nuevamente que introduzca un saldo, este se repetirá hasta que el cliente introduzca un saldo mayor o igual a la compra.
 
![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/22.png)

Una vez se introdujo un saldo valido el programa preguntará nuevamente si los datos son correctos.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/25.png)

Una vez se confirma que los datos son correctos, luego de unos segundos se le comunicará al usuario que la compra se hizo correctamente.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/24.png)

Una vez realizada la compra se le preguntara al cliente si desea salir de la pagina del Mercado.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/15.png)

Si el cliente elige que no desea salir del mercado se volverá a mostrar en pantalla el menú principal permitiéndole hacer las compras que desee las veces que el usuario quiera.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/16.png)

Si el cliente elige que sí desea salir del mercado, entonces el programa dejara de ejecutarse.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/images/18.png) 









# Bienvenidos a la Wiki de MecadoEtsidi!


![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/logo.png)

El objetivo inicial del trabajo era crear una simulación web de un mercado tradicional. En este mercado habría distintas secciones en las que podrías informarte acerca de los productos que dispone cada una, pudiendo realizar la compra online con opción de envío a domicilio, evitando aglomeraciones y reduciendo el riego de contagio. El programa esta organizado de la siguiente manera:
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
                  int telefono;
                  char direccion[100];
                  int tarjeta;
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
               FILE *fd;

               printf("\033[2J");

               fd = fopen("letrero.txt", "r");

               if (fd == NULL)
                  {
                     printf("\nEl fichero no pudo ser abierto.");
                  }
               while (fscanf(fd,"%c",&c) != EOF)
               printf ("%c",c);
               printf("\n");
               delay(2);
             }
        ```

    4. Esta función guarda en un fichero los datos recibidos del cliente para realizar la entrega.

        ```
           void datosenvio()
           {
               FILE *clientes;
               enviar datos;

               printf("Añada sus datos para realizar la entrega\n");
               printf("Introduzca su nombre \n");
               scanf("%s",&datos.nombre);
               printf("Introduzca sus apellidos\n");
               scanf("%s",&datos.apellido);
               printf("Introduzca un telefono de contacto\n");
               scanf("%d",&datos.telefono);
               printf("Introduzca la direccion del envio\n");
               scanf("%s",datos.direccion);


               clientes = fopen("usuarios.txt","w");
               if (clientes == NULL)
                   {
                   printf("Error al abrir el fichero.\n");
                   return -1;
                   }
               else
                   {
                   fprintf(clientes,"Nombre:%49s\n Apellidos:%49s\n Telefono de contacto:%d\n Direccion:%s\n", datos.nombre, datos.apellido,                                  
                      datos.telefono, datos.direccion  );

                   fclose(clientes);

                   }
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

* El programa principal, todo ello dentro de un switch-case para que el cliente pueda realizar la compra en las distintas tiendas del mercado, repitiendo el bucle tantas veces como sea necesario.
* 7 ficheros. Uno por cada una de las distintas tiendas del mercado, enumerando los distintos productos e indicando su precio. `letero.txt` que contiene el letrero y `ImagenMercadoEtsidi.txt` que muestra la disposición de las tiendas dentro del mercado. Y por ultimo `usuarios.txt` que almacena los datos introducidos para la entrega, guardando nombre, apellido, número de teléfono y dirección de entrega.

**charcuteria.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/charcuteria.png)

**fruteria.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/fruteria.png)

**panaderia.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/panaderia.png)

**pescaderia.txt**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/pescaderia.png)

**Letreto.txt:**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/letrero.png)

**ImagenMercadoEtsidi.txt:**

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/imagenmercado.png)



  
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

El programa se encarga de hacer una suma del precio de las distintas tiendas mostrando el pantalla el precio total de la compra.

Cuando se elige finalizar la compra, el programa le pide al usuario unos datos para realizar el envió a domicilio almacenándolos en un fichero. Le solicita nombre, apellidos, numero de teléfono y dirección de envío.

![](https://github.com/aigora/twIE_2021-mercado_etsidi/blob/master/Images/Imagen7.png)









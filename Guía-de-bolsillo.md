# Guía de bolsillo.

## Como agregar la librería a nuestro proyecto.
Hay dos maneras de agregar la librería dominguezcnsl a nuestro proyecto. La más sencilla y universal consiste [descargar el código fuente](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/C%C3%B3digo/LiberiaDominguez) (Solamente los archivos con las extensiones .h y .cpp). En nuestro código incluiríamos la librería usando "#include "dominguezcnsl.h" al principio del programa.

El otro método es el "más profesional" y funciona en Visual Studio y en los IDEs que acepten el formato .lib para las librerías. Para ponerlo en funcionamiento hay que [descargar los archivos de cabecera](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/C%C3%B3digo/LiberiaDominguez) (Los que tienen la extensión .h) y los binarios [debug](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/Binarios%20Compilados/Debug) y [release](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/Binarios%20Compilados/Release). Una vez que tenemos todo, lo primero es ir a las propiedades de nuestro proyecto de Visual Studio.

![](https://lh4.googleusercontent.com/2vaL2HZn5nPg8QezIsFk9WTpoc1LVLKTdBoe3NM5ztSOaUMnCJ_m4RIu6FdTf-A-kBQWY6d-Zmp0t6E0PtHp=w1360-h653)

Una vez allí, vamos a *Propiedades de configuración > C/C++ > General"* y donde dice "directorios de inclusión adicionales" vamos a hacer *Click Derecho > Editar*. 

![](https://lh3.google.com/u/0/d/1DsgPrNLCwx-UvYdih6yOrEF_WVHGjakX=w1360-h653-iv1)
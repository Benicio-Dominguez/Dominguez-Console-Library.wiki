# Guía de bolsillo.

## Como agregar la librería a nuestro proyecto.
### Método fácil
Hay dos maneras de agregar la librería dominguezcnsl a nuestro proyecto. La más sencilla y universal consiste [descargar el código fuente](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/C%C3%B3digo/LiberiaDominguez) (Solamente los archivos con las extensiones .h y .cpp). En nuestro código incluiríamos la librería usando "#include "dominguezcnsl.h" al principio del programa.

### Método difícil
El otro método es el "más profesional" y funciona en Visual Studio y en los IDEs que acepten el formato .lib para las librerías. Para ponerlo en funcionamiento hay que [descargar los archivos de cabecera](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/C%C3%B3digo/LiberiaDominguez) (Los que tienen la extensión .h) y los binarios [debug](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/Binarios%20Compilados/Debug) y [release](https://github.com/Benicio-Dominguez/Dominguez-Console-Library/tree/main/Binarios%20Compilados/Release). Una vez que tenemos todo, lo primero es ir a las propiedades de nuestro proyecto de Visual Studio.

![](https://lh4.googleusercontent.com/2vaL2HZn5nPg8QezIsFk9WTpoc1LVLKTdBoe3NM5ztSOaUMnCJ_m4RIu6FdTf-A-kBQWY6d-Zmp0t6E0PtHp=w1360-h653)

Cuando se abra, nos aseguraremos que el menú desplegable "Configuración" (Arriba a la izquierda) esté en "Todas las config.".
Después, vamos a *Propiedades de configuración > C/C++ > General"* y donde dice "directorios de inclusión adicionales" vamos a hacer *Click Derecho > Editar*. 

![](https://lh3.googleusercontent.com/fife/AAWUweWbuK0Cn0HUz9mA3D__No3eA6tMRi8W4sQf7jp9D-2wy-_S8eMPxfabj_JgS3dOSB-Z3XBawHp2MnrAE1hfFSitsT5XqeZKZplek1XYisqIUQtW7gY-q4qq6B5mVPmgNChHe7AmcwPiNLfG84Mc0UUTxJ0AxQrEFwJoX4bs_d2_G-JiBeqyeZ3Joie__0KBN7K8UqRhh1YOrIh2PsnQ7oLE5X1xk8iGTtMnmEVHtSJyBXRjxMVxhAmFCdK2XQ8Ohr2Cn932UoXHaaLzfEcHC6aLKAnA63KnUdEWrIpPlN6Bf3z9S6rOtVwZCL59UEsT_L28CHImgQeCluamRtYlcbFQ1cD39Y32PiFBZXVW0CErV4ej7oTaCv1fT2bgTskfnCbuV6IGEVVHbJgrQ7BNKJolvxwJPbiliUUp0VF7i-pbu6Uo1ZzcPoKAZAG4B9Ap0BEjfOOKWbmeriP5L1vFGcwozXhwZ7Ram86XpTzwJjlM0h_MJCAlt9cOoqOJvUhuV6IIIbqo3QbD57N-as1vtH6XtM3pDaAOZQSP-r5m4tiMzvXTxa9HLrcvXz9uT0UQodi-21L6URGS0469xlLsKQJ8R4LG8yRSFNCa4eYtQOJn0egck6oUmyHBCNQecaYuj_102EBRZhVieDCL--PItbk93He6JwcoQC6rjZWUpArlGo4i4w_ZH85doR7OuoevufQs3c0o5mXiEHTSj7J_wTbeZGDsd1ojcA=w1360-h653-ft)

Eso nos abrirá un nuevo menú. Allí agregaremos un elemento a la lista, y escribiremos en él el directorio donde colocamos todos los archivos de cabecera.

![](https://lh3.googleusercontent.com/fife/AAWUweXEIPS3AKfTRVezbYKiyKRXL5K8JmLKRw7GTqF_Cukbl7jCfq3D3dMk5yKIb92TOvLE1zFLUob_uE7pRUuV-90JEgLD7sIBhdYBnlxcfrawjRzpbTICmyKpkHV_dr13fhDC0BcBptfsI-fCD8wQabWgEJPHlpX0hYawMB1c25SrKKXGb7wrnwcYwj0qSn5JqwszjJgeHqjKMEarMGy3tOwtknyLnJpVDQ5Wkh6Ja4XxnnwQ0bgfpYV103rRlozYYynnmyNBWGwwPdVjje1thHJkg3jMXcbsaduNKo0VG1qrP4awE1UjTtuID0TLIr0S6nusvIWCu-VHX1n1r6T5iU_xDOo4aMze2xEX66ubh5-rFaYZ4Q0YSEGRQOVwQjHxyVXtAS9pyn2tw8cF-jIoPPhpqVzKiiLXMRC23ZtqfW1vFLSkcrlNRQt6p0XCw3G88TB0U0hxCyE6jwXS6SkNHqoagPMHwf1EvC9HwB3BghMDAMZTI80InCkTKUOKxs91arxaB5z4meKhPoewOwr39qOlmiCHDhlWgndRtHU4ijlHxEBrLeWuwcI1I9S30q0aldx3apw_Fjd2yBVAISglW2Y2uKAR-W3ol1C1Q4zgZHSuQ7St0LOOhBCn_PotykQJDl78F9VZnJS9YH8Z91w51zRGzrjxeJ1yiBvTw_zYMGIn72klRoCp3Yw9shnqPxEaYS5uyHuqhCywoq06ou1Ey1kcUtP-QeeNrw=w1360-h653-ft)

## Ejemplo de código
A continuación se adjunta un ejemplo de código y el resultado que genera. Es importante para que los caracteres se muestren correctamente que el formato del archivo de código fuente sea OEM858. En Visual Studio podemos abrir un archivo de código fuente con la página de códigos que queramos haciendo *Click Derecho > Abrir con... > Editor de código fuente de C++ (con codificación)* y eligiendo OEM858 de la lista que aparece.

### Código
```
#include <iostream>
#include <dominguezcnsl.h> //Cambiar por "#include "dominguezcnsl.h" si incluimos la librería con el primer método.
using namespace std;


int main()
{
        //Se aplica la p gina de c¢digos OEM858 (Para que los acentos se muestren correctamente.
    OEM858CodePage cp;
        //Se configura la consola para que cuando termine el programa est‚ como antes de que este empiece.
    ReiniciarConsola rc;

        //Se configura el fondo del programa.
    Consola::ConfigurarFondo(colorConsola::azulOscuro, colorConsola::azul, '°', {27,120});
    Consola::ImprimirFondo();

        //Dibujamos una ventana con un mensaje.
    VentanaMensaje::DibujarVentana("BIENVENIDO", { 5,5 }, colorConsola::verde, colorConsola::negro,
        "Bienvenido a este ejemplo de la librer¡a\n"
        "dominguezcnsl. Espero que te sea de utilidad\n"
        "en tus proyectos.",
        "OK!");

        //Dibujamos una ventana con opciones.
    string opciones[]{ "Eleg¡ una opci¢n", "Opci¢n 1", "Opci¢n 2", "Opci¢n 3", "Opci¢n 4" };
    Menu menu1(opciones, 5);
    VentanaMenu::DibujarVentana("EJEMPLO DE MENé", { 8,14 }, colorConsola::cian, colorConsola::negro, &menu1);

        //Dibujamos una ventana de entrada de texto.
    CuadroEntrada entrada(25, 50);
    VentanaEntrada::DibujarVentana("ENTRADA", { 60,5 }, colorConsola::amarilloOscuro, colorConsola::amarillo,
        "Con este tipo de ventana pod‚s\n"
        "ingresar texto al programa.",
        &entrada);

        //Dibujamos una ventana de entrada de n£meros.
    Dial dial(10, 0, false);
    VentanaDial::DibujarVentana("DIAL", { 80,12 }, colorConsola::blanco, colorConsola::negro,
        "Adem s tambi‚n pod‚s ingresar n£meros\n"
        "en un rango determinado.",
        &dial);
}
```

### Imágen
![](https://lh3.googleusercontent.com/fife/AAWUweVz9cvQWRy62tgvxHAfjfDOZVCaQNRuG7PTQeVNaHO0V7YAHYXrQ_1v7XeV4JnJNNyGioZsmmZ5IOeE479O6eFgvI8RqwpGY08GDLZAVjkya93rQYhpoOq34bNG31M1PIKUeAtc13ypUOz-CK0sgXANHLGd_RemEsnEKHxCrU17NT63pq9pSiGrYp34HI6Q4L5qsfAWzBlfm_XIJGjUzeERVQfZuxw_dDmj1c_Q72Swf4d-vMi6jtZ043K7yTubsZYETElmKA2fBWhVPA0-OKhUSQfx-0R-hky6r1_vSVvli7JnvrjMczZ5G-hnLlRlcPX5l682m5yG2GbRuXK9ARTS9Ngc8mx9ZoYXJDmTK14ai6SONluaPhse5sRqIwJ_8E8XKjHnvW1mKyPB9k8Tb_JN8dvV3wGPpYSddnGcUkZ4WBQCbELz9DVMOpJoJAg4n_lGsTqAYlzEPi5ricCCTQpwDeI2pyT2Sk3nbhBvNaiYioZ1isP80Ou68gTQPyyxDGsl5M9XTu7eiHA6eMnZNedHZ-AGCK_DzGKggU86y82Mo1LnLXcak_jDIAmoTVMRGSWh1a9KcobwBHQUV7Ku6Jm1Wi4WntuDKtogk5d-UJ6yIQn6Vgm_Igj-znhW2_RRUuOSys0X-U8m_E5S_i3nuH12E-r-qs8sdKMsBQx_Zik5iwl8llsG5BxgghZDNFGVn8SLfMQJT8QzSW71N4g8itD4kS0u_cF9uw=w1360-h443-ft)
# Funciones con Ventanas.
La parte más atractiva de la librería es sin dudas la posibilidad de crear ventanas con contenido y con menúes, en está sección te explicaremos como.

## Configurar la consola.
```
        //Se aplica la página de códigos OEM858 (Para que los acentos se muestren correctamente)
    OEM858CodePage cp;
        //Se configura la consola para que cuando termine el programa est‚ como antes de que este empiece.
    ReiniciarConsola rc;

        //Se configura el fondo del programa.
    Consola::ConfigurarFondo(colorConsola::azulOscuro, colorConsola::azul, '°', {27,120});
    Consola::ImprimirFondo();
```

## Mostrar un mensaje.
### Código
### Resultado

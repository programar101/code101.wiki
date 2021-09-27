## `index.html` for the win
Un sitio está compuesto por varios archivos, `html`, `css`, imágenes, etc. Cuando el navegador intenta entrar a una página, tiene acceso a todos los archivos del directorio. Cómo elige cuál abrir? Por convención, busca el `index.html` - ese **siempre** debería ser el nombre de tu página de home (si es que tenés más de una página)

## sobre tildes y otras cosas más
**Acá viene una explicación bastante ñoña sobre lenguaje binario - si no te interesa, salteá directo al Resumen**
Los nombres de los archivos, que nosotrxs vemos como texto legible para humanos, en la computadora se guardan en código binario, siguiendo el ASCII encoding. Es decir, primero se le asgina un número a cáda caracter posible, y luego ese caracter se transforma a código binario y así se guarda.
Por ejemplo: 
* la letra _A_ mayúscula es el caracter número 65
* la _@_ es el 64 (te acordás cuando en Windows ponías Alt+**64**). 
* la _a_ minúscula es el 61
etc, etc. Esa es la convención del código ASCII.

Supongamos que escribimos la _A_ en un archivo, nuestra máquina tiene que guardarla en binario, entonces transforma la _A_ a _65_, y el _65_ lo guarda en binario: _01000001_ - fijate que nos entró en 7 bits (cáda 0 o 1 es un bit).
Bueno, todos los caracteres del idioma inglés y los signos tipográficos más usados (_?_, _!_, _-_, _<_, _>_, ___, etc), entran, en exactamente 8 bits. (osea del 0 al 255).

Como el inglés no es el único idioma del mundo luego se creó el "extended ASCII", que usa 16 bits o más para guardar aún más caracteres, incluyendo las tildes, las _ñ_ s y otros caracteres de otros idiomas.

La cuestión es, que el estandar de la arquitectura de las computadoras, y de los compiladores, traspiladores e intérpretes (son los programas que traducen tu código a lenguaje de computadora), se manejan en el estandar de UTF-8, osea ASCII de 8 bits.

Si querés saber más sobre el sistema binario (y el hexadecimal, que es el que usamos para definir colores - `#000000` = negro, `#FFFFFF` = blanco, `#FF0000` = rojo, etc...) te recomiendo este [video](https://www.youtube.com/watch?v=g9-MRBBcvdg&list=RDCMUCeidauAIxx_JeNcrleaPDqw&start_radio=1&rv=g9-MRBBcvdg&t=15)

**En Resumen**
**Todos nuestros archivos, nuestras variables, nombres de clases, etc. deberían contener únicamente los caracteres del inglés**
Podemos usar más caracteres en los textos de nuestro sitio, pero lo más seguro para garantizar que se lean bien en todos los dispositivos, es "escaparlos". Por ejemplo, si querés escribir _ñandú_ en el texto de una página (repito, solo en los textos, para nombres de archivos, variables, etc. quedate con el ASCII), vas a tener que escribirlo así : _&ntilde;and&uacute;_ (ñ = &ntilde; + and + ú = &uacute;).
Como es una paja tremenda, tenemos herramientas que lo hacen por nosotrxs. Por ejemplo, en [HTML Escape](https://www.freeformatter.com/html-escape.html#ad-output) no tenés más que pegar todo el texto que querés poner en la página y te lo devuelve todo escapado listo para usar.

## Estilado
Acá algunos tips de css que son medio estandar:
* Evitar tener bloques de texto que vayan de una punta de la pantalla a la otra. Fijate que todas las páginas (incluso las de los libros) tienen un espacio muerto a la izquierda y a la derecha. Resulta más relajante a la vista y más fácil de leer
* ... more to come

## Github pages
Si vas a las _settings_ de tu repo, abajo a la izquierda está la opción _pages_. En _source_, elegí _main_. Con eso, github te da una url para que cualquier persona pueda ver tu página sin tener que bajarse los archivos a su compu. Y listo, ya tenés tu primer sitio web online! (Acordate, para que esto funcione correctamente, tenés que tener un archivo `index.html` en la raíz del repositorio)

## Estructura estandar de archivos
Siempre es dificil decidir cómo organizar tus archivos, te dejo acá la conveción estandar que es la que te recomiendo usar (porque cuando le quieras sumar maś tools a tu página, va a ser mucho más fácil hacerlo si seguís estos guidelines)
[Guidelines](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/Dealing_with_files)
Aclaración: en el repositorio, todos estos directorios deberían en el primer nivel, **no** adentro de una carpeta "miproyecto"
Por ejemplo [acá](https://github.com/programar101/code101intro) podés encontrar el index.html sin tener que entrar a ninguna carpeta.

## Indentación
el estandar es que todo lo que este adentro de un tag, este a la misma altura que su padre + un tab. osea

entonces
MAL:
```    
    <div>
<p>hola</p>
    <div>
```


BIEN:
```
    <div>
        <p>hola</p>
    <div>
```

tambien se acostumbra a que cada elemento vaya en una linea separada, excepto tags como `span`, `strong`, etc

en vez de
```
<p>este es un texto</p><img src.../>
```
sería
```
<p>este es un texto</p>
<img src.../>
```

la mayoria de las IDE tienen un atajo en el teclado para hacer eso automaticamente. en paginas chicas quizas no se ve el beneficio, pero cuando el archivo empieza a leer, ayuda bastante a la hora de leer el codigo.
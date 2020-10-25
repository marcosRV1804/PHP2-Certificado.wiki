Welcome to the PHP2-Certificado wiki!
PHP es un lenguaje de programación de uso general que se adapta especialmente al desarrollo web.[2]​ Fue creado inicialmente por el programador danés-canadiense Rasmus Lerdorf en 1994.[3]​ En la actualidad, la implementación de referencia de PHP es producida por The PHP Group.[4]​ PHP originalmente significaba Personal Home Page (Página personal), pero ahora significa el inicialismo[n 1]​ recursivo PHP: Hypertext Preprocessor.[6]​

PHP
PHP-logo.svg
Desarrollador(es)
Grupo PHP
https://www.php.net
Información general
Extensiones comunes
.php, .phtml, .php3, .php4, .php5, .php7, .phps, .php-s, .pht
Paradigma
Multiparadigma: imperativo, funcional, orientado a objetos, procedural, reflexivo
Apareció en
1995
Diseñado por
Rasmus Lerdorf
Última versión estable
7.4.10[1]​ (3 de septiembre de 2020 (1 mes y 20 días))
Sistema de tipos
Dinámico, débil
Implementaciones
Motor Zend , HHVM , Phalanger , Quercus, Project Zero, Parrot
Influido por
Perl , C , C ++ , Java , Tcl
Ha influido a
Falcon, Hack
Sistema operativo
Tipo Unix , Windows
Licencia
Licencia PHP
[editar datos en Wikidata]
El código PHP suele ser procesado en un servidor web por un intérprete PHP implementado como un módulo, un daemon o como un ejecutable de interfaz de entrada común (CGI). En un servidor web, el resultado del código PHP interpretado y ejecutado —que puede ser cualquier tipo de datos, como el HTML generado o datos de imágenes binarias— formaría la totalidad o parte de una respuesta HTTP. Existen diversos sistemas de plantillas, sistemas de gestión de contenidos y frameworks que pueden emplearse para organizar o facilitar la generación de esa respuesta. Por otra parte, PHP puede utilizarse para muchas tareas de programación fuera del contexto de la web, como aplicaciones gráficas autónomas[7]​ y el control de drones.[8]​ También se puede interpretar y ejecutar un código PHP cualquiera a través de una interfaz de línea de comandos (CLI).

El intérprete estándar de PHP, impulsado por Motor Zend, es un software libre publicado bajo Licencia PHP. PHP ha sido ampliamente portado y puede ser desplegado en la mayoría de los servidores web en casi todos los sistemas operativos y plataformas, de forma gratuita.

El lenguaje PHP evolucionó sin una especificación formal escrita o un estándar hasta 2014, con la implementación original actuando como el estándar de facto que otras implementaciones intentaban seguir. Desde 2014, se ha trabajado para crear una especificación formal de PHP.[9]​

Para abril de 2020, más de la mitad de los sitios en la web que usan PHP siguen en la versión descontinuada[10]​ 5.6 o anterior.[11]​ y con la versión 7.0 y 7.1 más del 68%, que no están oficialmente soportadas por The PHP Development Team,[12]​ mientras que el soporte de seguridad es proporcionado por terceros, como Debian (hasta junio de 2020 para PHP 5).[13]​ Adicionalmente, la versión 7.2, la versión con soporte más popular, dejará de recibir actualizaciones de seguridad el 30 de noviembre de 2020.[10]​

Visión general
PHP puede ser desplegado en la mayoría de los servidores web y en todos los sistemas operativos y plataformas sin costo alguno. El lenguaje PHP se encuentra instalado en más de 20 millones de sitios web y en un millón de servidores. Migrar los servicios basados en PHP hacia las nuevas tecnologías que aparecen, supone un costo a justificar monetariamente (sobre todo, cuando hablamos de hardware y rendimiento), por ello, hablar si el número de sitios basados en PHP se ha visto reducido progresivamente en los últimos años, con la aparición de nuevas tecnologías como Node.js, Golang, ASP.NET, etc., o no, supone abrir un debate no carente de falacias y argumentos demagógicos. Es un hecho constatado que, en el mundo empresarial, solo se cambian las cosas cuando va a suponer una ventaja estratégica en el mercado. Las empresas carecen de un sentido que les polaricen los 'sentimientos', emergiendo una pauta de posicionamiento mercantilista a favor o en contra de algo solo por un sentido despectivo hacia ciertas tecnologías, tal como sucede con el mundo linux, windows y/o mac en el ámbito de los usuarios.

Poderse hacer una visión general de como PHP está evolucionando a día de hoy, es hablar sobre las nuevas librerías disponibles, el uso de matrices, [14]​manejo de números enteros, tratamiento de la criptografía cuando se usa una Base64,[15]​[16]​[17]​ Web scraping, indexación de webs, precocinado de datos, Macrodatos, set de datos, supervisión de datos, set de proposiciones dimensionales. Como vemos, una visión general de este lenguaje, es mucho más compleja que afirmar que es un lenguaje para desarrollo web. Dicha realidad, subyace en la aparición de dominios xyz, cuya finalidad y especialidad es el cacheado de los servicios PHP para servir contenido con una orientación al desempeño vinculada a servicios para consumo de otros servicios que necesitan datos, tales como I.A.s. donde PHP está viendo una acogida con un sentimiento de confianza en los resultados a obtener (sin pretender servir de lenguaje en sí mismo orientado a la I.A., dado que no fue su conceptualización origen). Aunque el marketing que está recibiendo este tipo de dominios, está relacionado con las nuevas generaciones de personas educadas en las nuevas tecnologías [18]​ Como parte de la visión general, habría que incluir un último aspecto, y es la capacidad de generar capas de seguridad autodependientes, en un paradigma solo emergente gracias a las librerías de las que dispone PHP (En proceso de desarrollo).

El sitio web de Wikipedia está desarrollado en PHP.[19]​ Es también el módulo Apache más popular entre las computadoras que utilizan Apache como servidor web.

El gran parecido que posee PHP con los lenguajes más comunes de programación estructurada, como C y Perl, permiten a la mayoría de los programadores crear aplicaciones complejas con una curva de aprendizaje muy corta. También les permite involucrarse con aplicaciones de contenido dinámico sin tener que aprender todo un nuevo grupo de funciones.

Aunque todo en su diseño está orientado a facilitar la creación de sitios webs, es posible crear aplicaciones con una interfaz gráfica de usuario, utilizando alguna extensión como puede ser PHP-Qt, PHP-GTK,[20]​ WxPHP, WinBinder, Roadsend PHP, Phalanger, Phc o HiP Hop VM. También puede ser usado desde la línea de comandos, de la misma manera como Perl o Python pueden hacerlo; a esta versión de PHP se la llama PHP-CLI (Command Line Interface).[21]​

Cuando el cliente hace una petición al servidor para que le envíe una página web, el servidor ejecuta el intérprete de PHP. Este procesa el script solicitado que generará el contenido de manera dinámica (por ejemplo obteniendo información de una base de datos). El resultado es enviado por el intérprete al servidor, quien a su vez se lo envía al cliente.

Mediante extensiones es también posible la generación de archivos PDF,[22]​ Flash, así como imágenes en diferentes formatos.

Permite la conexión a diferentes tipos de servidores de bases de datos tanto SQL como NoSQL tales como MySQL, PostgreSQL, Oracle, ODBC, DB2, Microsoft SQL Server, Firebird, SQLite o MongoDB.[23]​

PHP también tiene la capacidad de ser ejecutado en la mayoría de los sistemas operativos, tales como Unix (y de ese tipo, como Linux o Mac OS X) y Microsoft Windows, y puede interactuar con los servidores de web más populares ya que existe en versión CGI, módulo para Apache, e ISAPI.

PHP es una alternativa a las tecnologías de Microsoft ASP y ASP.NET (que utiliza C# y Visual Basic .NET como lenguajes), a ColdFusion de la empresa Adobe, a JSP/Java, CGI/Perl y a Node.js/Javascript. Aunque su creación y desarrollo se da en el ámbito de los sistemas libres, bajo la licencia GNU, existe además un entorno de desarrollo integrado comercial llamado Zend Studio. CodeGear (la división de lenguajes de programación de Borland) ha sacado al mercado un entorno de desarrollo integrado para PHP, denominado 'Delphi for PHP. También existen al menos un par de módulos para Eclipse, uno de los entornos más populares.[24]​



Sintaxis

La sintaxis de PHP, se fundamenta en los principios de programación de C.

El intérprete de PHP solo ejecuta el código que se encuentra entre sus delimitadores. Los delimitadores más comunes son <?php para abrir una sección PHP y ?> para cerrarla. El propósito de estos delimitadores es separar el código PHP del resto de código, como por ejemplo el HTML.[51]​ En los archivos que contienen solo código PHP, el delimitador ?> se puede omitir. De hecho, PHP-FIG a través de sus PHP Standard Recommendation (recomendaciones estándar para PHP) recomienda omitir el delimitador ?>, ya que así no se envía contenido HTML de manera accidental. Por ejemplo, si se envía un carácter "no PHP" (que no es procesado por el intérprete de PHP), no se podrán ejecutar ciertas acciones como enviar encabezados HTTP a través de la función header(), ya que el proceso de respuesta ya ha comenzado.

Las variables se prefijan con el símbolo del dólar ($) y no es necesario indicar su tipo. Las variables, a diferencia de las funciones, distinguen entre mayúsculas y minúsculas. Las cadenas de caracteres pueden ser encapsuladas tanto en dobles comillas como en comillas simples, aunque en el caso de las primeras, se pueden insertar variables en la cadena directamente, sin necesidad de concatenación.

Los comentarios se pueden escribir bien con dos barras al principio de la línea, o con una almohadilla. También permite comentarios multi-línea encapsulados en /* */.

En cuanto a las palabras clave, PHP comparte con la mayoría de otros lenguajes con sintaxis C las condiciones con if, los bucles con for y while y los retornos de funciones. Como es habitual en este tipo de lenguajes, las sentencias deben acabar con punto y coma (;).

Ejemplos de código	Editar
Programa Hola mundo con PHP embebido en código HTML:

<! DOCTYPE html> 
<html lang = "es">

<head> 
  <meta charset = "UTF-8" /> 
  <meta name = "viewport" content = "width = device-width, initial-scale = 1.0" /> 
  <title> Ejemplo básico PHP </title> 
</ cabeza>

<body>
  <?php
    echo 'Hola carro';
  ?>
</body>

</html>
Programa Hola mundo con PHP en forma de app monolítica:

<? php

// Area de cabeceras, constantes e includes (inicialización de la aplicación)
// Encabezado solo para demostración, no es necesario
header('Content-Type: text/html; charset=UTF-8');

$respuesta = '';

// Lógica de la aplicación, como obtener usuario de la sesión, contenido, etc.

// Este código podría venir de una plantilla externa para una fácil reutilización
$respuesta .= '<!DOCTYPE html>';
$respuesta .= '<html lang="es">';
$respuesta .= '';
$respuesta .= '<head>';
$respuesta .= '  <meta charset="UTF-8" />';
$respuesta .= '  <meta name="viewport" content="width=device-width, initial-scale=1.0" />';
$respuesta .= '  <title>Ejemplo básico de PHP</title>';
$respuesta .= '</head>';
$respuesta .= '';
$respuesta .= '<body>';
$respuesta .= '  <h1>Hola mundo!</h1>';
$respuesta .= '</body>';
$respuesta .= '';
$respuesta .= '</html>';

// Envía respuesta
echo $respuesta;

// Notar que no se cierra la "etiqueta" <?php. PHP-FIG recomienda esta práctica en
// archivos que contienen solo código PHP para así no enviar contenido HTML de
// manera accidental.
Programa Hola mundo con PHP respondiendo en formato JSON:

<? php

// Archivo respuesta_json.php
// Le comunica al navegador que la respuesta será JSON
header('Content-Type: application/json; charset=UTF-8');

$respuesta = [
    'mensaje' => 'Hola mundo!'
];

echo json_encode($respuesta);

// No se cierra la "etiqueta" <?php ya que el archivo contiene solo código PHP
El lado del cliente que realizará petición al archivo PHP:

<! DOCTYPE html> 
< html  lang = "es" >

< head > 
    < meta  charset = "UTF-8"  /> 
    < meta  name = "viewport"  content = "width = device-width, initial-scale = 1.0"  /> 
    < title > Ejemplo de respuesta en formato JSON desde PHP < / title > 
</ head >

< cuerpo > 
    < div > 
        < h2 > Respuesta en texto plano </ h2 > 
        < pre > < código  id = "respuesta-plana" > </ código > </ pre > 
    </ div > 
    < div > 
        < h2 > Respuesta procesada (campo "mensaje" de la respuesta JSON) </ h2 > 
        < pre > < code  id = "respuesta-procesada" > </ código > </ pre> 
    </ div >

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const contenedorRespuestaPlana = document.querySelector('#respuesta-plana');
            const contenedorRespuestaProcesada = document.querySelector('#respuesta-procesada');

            // Realiza petición asíncrona al archivo de php
            fetch('respuesta_json.php')
                .then(respuesta => respuesta.json()) // Transforma la respuesta a un objeto JSON
                .then(respuestaJson => {
                    // respuestaJson es un objeto con el formato { mensaje: "Hola mundo!" }

                    contenedorRespuestaPlana.innerHTML = JSON.stringify(respuestaJson);
                    contenedorRespuestaProcesada.innerHTML = respuestaJson.mensaje;
                });
                // manejar errores con .catch()
        });
    </script>
</body>

</ html >
<! DOCTYPE html> <html lang = "es">

<cabeza>

 <meta charset = "UTF-8" />
 <meta name = "viewport" content = "width = device-width, initial-scale = 1.0" />
 <title>Ejemplo básico PHP</title>
</head>

<cuerpo>

 <? php
   echo 'Hola mundo';
 ?>
</body>

</html>
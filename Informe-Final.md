<h1 align=center>Sistema de manufacturación robotizado</h1>

<H3>1. Objetivo</H3>
<p align=justify> Parametrizar un problema a través de las redes de Petri, para luego construir y ejecutar un framework asociado en lenguaje Java.</p>   
<p align=justify>El sistema a resolver, es el de un sistema de manufacturación roborizado consistente de tres robots y cuatro máquinas que procesan tres tipos de piezas diferentes.</p>

<H3>2. Introducción</H3>
<p align=justify>Una Red de Petri (RdP) es un modelo gráfico bipartito, formal y abstracto para describir y analizar el flujo de información. Conforma una herramienta matemática que puede aplicarse especialmente a los sistemas paralelos que requieran simulación y modelado de la concurrencia en los recursos compartidos.</p>
Los siguientes elementos conforman una RdP:  
 * <p align=justify> <i>Plazas</i>: graficados por un círculo, permiten representar estados parciales del sistema y toman valores enteros.
 * <p align=justify> <i>Token</i>: representan el valor específico de un estado parcial o plaza, interpretándose como recursos. El número y ubicación en las plazas varían dinámicamente en función de la ejecución de la red.
 * <p align=justify> <i>Transiciones</i>: graficadas por segmento rectos, representan el conjunto de sucesos que provocan la modificación de los estados del sistema.
 * <p align=justify> <i>Arcos dirigidos</i>: indican las conexiones entre lugares y transiciones, siendo esta asociación bidireccional, de plaza(s) a transición(es) o de transición(es) a plaza(s).
 * <p align=justify> <i>Peso</i>: número entero asociado a cada arco, que indica la cantidad de tokens que se consumen o generan al atravesarlo. Los arcos que no especifican un peso, se suponen con peso unitario.</p>

<H3>2.1 Definición matemática de la Red de Petri</H3>
A los fines del trabajo práctico definimos a la RdPT (red de Petri temporal) como una tupla <code>N\<P, T, F; Pre, Post; Mo; CIS></code>, donde:
 1. <p align=justify> P = {P<sub>1</sub>, P<sub>2</sub>, P<sub>3</sub>, P<sub>m</sub>}, conjunto finito y no vacío de lugares
 2. <p align=justify> T = {t<sub>1</sub>, t<sub>2</sub>, t<sub>3</sub>, t<sub>n</sub>}, conjunto finito y no vacío de transiciones
 3. <p align=justify> P ∩ T = Ø
 4. <p align=justify> P ∪ T ≠ Ø
 5. <p align=justify> F : (P x T)∪(T x P)→{0,1,2,3,...}, conjunto de arcos ponderados (relación de flujo)
 6. <p align=justify> Pre (I<sup>-</sup>): P x T → N, matriz de incidencia negativa. Esta matriz es de dimensión mxn y representa los pesos de los arcos que ingresan desde las plazas P a las transiciones T
 7. <p align=justify> Post (I<sup>+</sup>) T x P → N, matriz de incidencia positiva. Esta matriz es de dimensión mxn y representa los pesos de los arcos que salen desde las transiciones T hacia las plazas P
 8. <p align=justify> A partir de las dos últimas definiciones se obtiene la matriz de incidencia: I = I<sup>+</sup> - I<sup>-</sup>
 9. <p align=justify> M<sub>0</sub> es la función de marcado inicial M<sub>0</sub> : P→N
 10. <p align=justify> CIS es una correspondencia de intervalos estáticos, CIS : T→Q<sup>+</sup> x (Q<sup>+</sup> ∪ ∞), donde Q<sup>+</sup> es el conjunto de los números racionales positivos junto con el cero. Esto último asocia a cada transición un par (CIS(t<sub>i</sub>) = (α<sub>i</sub>, β<sub>i</sub>)), que define un intervalo temporal, por lo que se debe verificar: 0≤α<sub>i</sub>≤∞, 0≤β<sub>i</sub>≤∞, y α<sub>i</sub>≤β<sub>i</sub> si β<sub>i</sub>≠∞ ó α<sub>i</sub>\<β<sub>i</sub> si β<sub>i</sub>=∞ </p>


<H3>2.2 Formalismo a utilizar durante el trabajo</H3>
<p align=justify>La elección de las RdPT conlleva que se asuma una semántica de <i>tiempo de sensibilización</i> (el parámetro temporal determina el tiempo que ha de transcurrir desde que una transición queda sensibilizada hasta que se dispara, procediéndose entonces a la retirada y colocación de marcas de forma atómica) y de <i>tiempo fuerte</i> (se especifica un intervalo de tiempo en el cual el disparo debe producirse). Con el fin de reducir aún más el indeterminismo en el modelo base consideramos el uso de las siguientes extensiones:</p>

* Eventualmente asociaremos predicados a las transiciones, que condicionarán el disparo de las mismas (políticas). Los predicados dependerán de datos del sistema que no serán explicitamente representados en la red.
* Podremos asignar prioridades a las transiciones, que serán utilizadas para resolver conflictos.
* Para las transiciones que no tengan asociado un intervalo de disparo explícito supondremos un intervalo de [0,0], es decir el disparo será inmediato.

<H3>2.3 Modelado de sistemas mediante RdPT</H3>
<p align=justify>En el modelado de sistemas es preciso representar de manera no ambigua determinados aspectos como los siguientes:</p>

* Eventos a los que debe responder el sistema.
* Los patrones temporales que rigen estos eventos, es decir, su periodicidad o aperiodicidad.
* Las acciones activadas por estos eventos y sus características temporales.
* Las interacciones entre las distintas acciones, que pueden consistir en sincronizaciones, comunicaciones, relaciones de precedencia u otras.

<H3>2.4 Tipos de transiciones. Unidades de ejecución</H3>
<p align=justify>Con el fin de mostrar en nuestro modelo los diferentes papeles que una transición puede representar, y con el propósito último de hacer más clara la generación de código, vamos a distinguir tres tipos de transiciones que, junto con sus lugares de entrada, conformarán los elementos de modelado o <i>unidades de ejecución</i> básicos. Los tipos de transiciones son los siguientes:</p>

1. <p align=justify>Transiciones <b>CODE</b>. Cada una de estas transiciones junto con sus lugares de entrada representan una actividad desarrollada por el sistema. Este código comenzará a ejecutarse en el momento en que la transición sea sensibilizada, es decir, todos sus lugares de entrada estén marcados. Este tipo de transiciones están marcadas con dos valores temporales [<i>a</i>,<i>b</i>]. En el modelo, el significado de estos valores está asociado al tiempo de cómputo del código que representa. En el mejor caso la ejecución durará <i>a</i> y en el peor <i>b</i>. La finalización de la ejecución está representada por el disparo de la transición. Por lo tanto, la ejecución de la actividad asociada ocupa un tiempo entre [<i>a</i>,<i>b</i>]. Dibujaremos una transición CODE con un rectángulo de color negro.</p>
2. <p align=justify>Transiciones <b>TIME</b>. Son transiciones asociadas a alguna actividad temporal. Están etiquetadas con un intervalo temporal, si bien en este caso es puntual [<i>a</i>,<i>a</i>], donde <i>a</i> representa el instante, a partir del de sensibilización de la transición, en el que se producirá el evento. Dibujaremos este tipo de transición con un rectángulo de color blanco.</p>
3. <p align=justify>Transiciones <b>SYCO</b>. Son el resto de transiciones, y no tienen significado temporal explícito asociado. Su disparo será inmediato, lo que supone un intervalo temporal implícito de [0,0]. Dibujaremos este tipo de transición con un segmento negro delgado.</p>

<H3>2.5 Unidades de ejecución</H3>
<p align=justify>Como consecuencia de la anterior clasificación distinguiremos entre tres unidades de ejecución:</p>

1. <p align=justify>Unidad <b>CODE</b>: la formada por una transición CODE y sus lugares de entrada que modelará la ejecución de un cierto código en el sistema; esta unidad comenzará a ejecutarse cuando se sensibilice su transición, estará en ejecución mientras sus lugares de entrada permanezcan marcados, y terminará en un instante determinado por su intervalo temporal, o si deja de estar sensibilizada (abortada).</p>
2. <p align=justify>Unidad <b>TIME</b>: la integrada por una transición TIME y sus lugares de entrada, que corresponderá a la posible ocurrencia de un evento temporal; la unidad se ejecutará cuando transcurra la cantidad de tiempo especificada por su intervalo temporal, siempre que la transición permanezca sensibilizada de forma continuada durante esa cantidad de tiempo.</p>
3. <p align=justify>Unidad <b>SYCO</b>: la formada por una transición SYCO que representa acciones de control o sincronización; se ejecuta inmediatamente en el momento en que se detecta su sensibilización.</p>

<H3>3. Desarrollo</H3>

<p align=justify>La red de Petri propuesta modela el sistema de manufactura robotizado.
<p align=justify>Las plazas de p<sub>21</sub> a p<sub>23</sub> representan las etapas de la línea de producción de la pieza B, las plazas de p<sub>11</sub> a p<sub>18</sub> representan las etapas de la línea de producción de la pieza A consistente en dos caminos de producción, y las plazas de p<sub>31</sub> a p<sub>35</sub> representan las etapas de la línea de producción de la pieza C. 
<p align=justify>Las plazas p<sub>10</sub>, p<sub>20</sub> y p<sub>30</sub> representan los inventarios de cada línea de producción, y las marcas de cada una son la cantidad máxima de productos que pueden estar simultáneamente en cada línea de producción. Las piezas B y C presentan un único camino o traza de producción por tal motivo solo una única pieza se puede estar produciendo. Por el contrario la pieza A presenta dos caminos y a partir de cómo se estructura la red podemos determinar que la cantidad máxima de producto es cinco ya que, las plazas p<sub>12</sub> y p<sub>13</sub> pueden estar ocupadas en simultáneo a diferencia de las plazas p<sub>14</sub> y p<sub>15</sub> en donde debido al uso compartido del recurso de la plaza r<sub>2</sub> solo puede continuar un único camino. Para concluir el análisis podemos decir que los productos pueden situarse en las plazas p<sub>11</sub>, p<sub>12</sub>, p<sub>13</sub>, p<sub>14</sub> y p<sub>16</sub> ó p<sub>11</sub>, p<sub>12</sub>, p<sub>13</sub>, p<sub>15</sub> y p<sub>17</sub> dando en ambos casos un total de cinco productos en simultáneo.</p>
<p align=justify>La Figura 1 muestra la red en cuestión, la cual presenta interbloqueo.</p>

{Imagen}

<p align=justify>El disparo de las transiciones <code>t<sub>21</sub>←R<sub>2</sub></code>, <code>t<sub>22</sub>←M<sub>2</sub> | t<sub>22</sub>→R<sub>2</sub></code>, <code>t<sub>23</sub>←R<sub>2</sub> | t<sub>22</sub>→M<sub>2</sub></code>, <code>t<sub>24</sub>→R<sub>2</sub></code> causan el movimiento de tokens (producto) entre las plazas de la línea de producción de la pieza B, el disparo de las transiciones <code>t<sub>10</sub>←R<sub>1</sub></code>, <code>t<sub>11</sub>←M<sub>1</sub> | t<sub>11</sub>→R<sub>1</sub></code>, <code>t<sub>12</sub>←M<sub>3</sub> | t<sub>12</sub>→R<sub>1</sub></code>, <code>t<sub>13</sub>←R<sub>2</sub> | t<sub>13</sub>→M<sub>1</sub></code>, <code>t<sub>14</sub>←R<sub>2</sub> | t<sub>14</sub>→M<sub>3</sub></code>, <code>t<sub>15</sub>←M<sub>2</sub> | t<sub>15</sub>→R<sub>2</sub></code>, <code>t<sub>16</sub>←M<sub>4</sub> | t<sub>16</sub>→R<sub>2</sub></code>, <code>t<sub>17</sub>←R<sub>3</sub> | t<sub>17</sub>→M<sub>2</sub></code>, <code>t<sub>18</sub>←R<sub>3</sub> | t<sub>18</sub>→M<sub>4</sub></code>, <code>t<sub>19</sub>→R<sub>3</sub></code> causan movimiento de tokens (producto) entre las plazas de la línea de producción de la pieza A, y el disparo de las transiciones <code>t<sub>31</sub>←R<sub>3</sub></code>, <code>t<sub>32</sub>←M<sub>4</sub> | t<sub>32</sub>→R<sub>3</sub></code>, <code>t<sub>33</sub>←R<sub>2</sub> | t<sub>33</sub>→M<sub>4</sub></code>, <code>t<sub>34</sub>←M<sub>3</sub> | t<sub>34</sub>→R<sub>2</sub></code>, <code>t<sub>35</sub>←R<sub>1</sub> | t<sub>35</sub>→M<sub>3</sub></code>, <code>t<sub>36</sub>→R<sub>1</sub></code> causan el movimiento de tokens (producto) entre las plazas de la línea de producción de la pieza C. Las plazas de M<sub>1</sub> a M<sub>4</sub> y  de R<sub>1</sub> a R<sub>3</sub> representan la disponibilidad de los recursos del sistema, máquinas y robots respectivamente.</p>
<p align=justify>La precedente notación se realizo con el objeto de facilitar la lectura y análisis de la red. El etiquetado presenta una o dos partes dependiendo si toma recurso (izquierda), devuelve recurso (derecha), o ambos en simultáneo, representando la flecha el arco que une la plaza con la transición.</p>

<H3>3.1 Análisis de interbloqueo</H3>
<p align=justify>Debido a que la configuración inicial de la red presentaba interbloqueo, se realizo un análisis del árbol de alcanzabilidad buscando los nodos muertos a los fines de imponerle restricciones a la red mediante plazas de control c<sub>i</sub>, garantizando de esta manera su normal funcionamiento. Desarrollo en [[Anexo]]</p>

{imagen de RdP sin DL}

La Figura 2 muestra como queda la red una vez impuestas las restricciones para evitar el interbloqueo.

###Plazas y Transiciones

<table>
    <tr valign="top">
        <td width="10%" align=center><b>Plaza</b></td>
        <td width="40%" align=center><b>Descripción</b></td>
        <td width="10%" align=center><b>Transición</b></td>
        <td width="40%" align=center><b>Descripción</b></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>10</sub></td>
        <td width="40%" align=left>Pieza A esperando en deposito de entrada I<sub>1</sub> | Pieza A procesada en deposito de salida O<sub>1</sub></td>
        <td width="10%" align=center>t<sub>10</sub></td>
        <td width="40%" align=left>Selección de Pieza A de deposito I<sub>1</sub> por R<sub>1</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>11</sub></td>
        <td width="40%" align=left>Pieza A en posesión de R<sub>1</sub></td>
        <td width="10%" align=center>t<sub>11</sub></td>
        <td width="40%" align=left>Carga de Pieza A en M<sub>1</sub> por R<sub>1</sub> para Procesamiento 1</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>12</sub></td>
        <td width="40%" align=left>Pieza A en máquina M<sub>1</sub> en Procesamiento 1</td>
        <td width="10%" align=center>t<sub>12</sub></td>
        <td width="40%" align=left>Carga de Pieza A en M<sub>3</sub> por R<sub>1</sub> para Procesamiento 1</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>13</sub></td>
        <td width="40%" align=left>Pieza A en máquina M<sub>3</sub> en Procesamiento 1</td>
        <td width="10%" align=center>t<sub>13</sub></td>
        <td width="40%" align=left>Toma de Pieza A procesada de M<sub>1</sub> por parte de R<sub>2</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>14</sub></td>
        <td width="40%" align=left>Pieza A procesada en posesión de R<sub>2</sub></td>
        <td width="10%" align=center>t<sub>14</sub></td>
        <td width="40%" align=left>Toma de Pieza A procesada de M<sub>3</sub> por parte de R<sub>2</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>15</sub></td>
        <td width="40%" align=left>Pieza A procesada en posesión de R<sub>2</sub></td>
        <td width="10%" align=center>t<sub>15</sub></td>
        <td width="40%" align=left>Carga de Pieza A en M<sub>2</sub> por R<sub>2</sub> para Procesamiento 2</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>16</sub></td>
        <td width="40%" align=left>Pieza A en máquina M<sub>2</sub> en Procesamiento 2</td>
        <td width="10%" align=center>t<sub>16</sub></td>
        <td width="40%" align=left>Carga de Pieza A en M<sub>4</sub> por R<sub>2</sub> para Procesamiento 2</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>17</sub></td>
        <td width="40%" align=left>Pieza A en máquina M<sub>4</sub> en Procesamiento 2</td>
        <td width="10%" align=center>t<sub>17</sub></td>
        <td width="40%" align=left>Toma de Pieza A procesada de M<sub>2</sub> por parte de R<sub>3</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>18</sub></td>
        <td width="40%" align=left>Pieza A procesada en posesión de R<sub>3</sub></td>
        <td width="10%" align=center>t<sub>18</sub></td>
        <td width="40%" align=left>Toma de Pieza A procesada de M<sub>4</sub> por parte de R<sub>3</sub></td>
    <tr valign="top">
        <td width="10%" align=center></td>
        <td width="40%" align=left></td>
        <td width="10%" align=center>t<sub>19</sub></td>
        <td width="40%" align=left>Desplazamiento de Pieza A a deposito O<sub>1</sub> por parte de R<sub>3</sub></td>
    <tr valign="top">
        <td width="10%" align=center></td>
        <td width="40%" align=left></td>
        <td width="10%" align=center></td>
        <td width="40%" align=left></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>20</sub></td>
        <td width="40%" align=left>p<sub>20</sub>: Pieza B esperando en deposito de entrada I<sub>2</sub> | Pieza B procesada en deposito de salida O<sub>2</sub></td>
        <td width="10%" align=center>t<sub>21</sub></td>
        <td width="40%" align=left>Selección de Pieza B de deposito I<sub>2</sub> por R<sub>2</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>21</sub></td>
        <td width="40%" align=left>Pieza B en posesión de R<sub>2</sub></td>
        <td width="10%" align=center>t<sub>22</sub></td>
        <td width="40%" align=left>Carga de Pieza B en M<sub>2</sub> por R<sub>2</sub> para Procesamiento 1</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>22</sub></td>
        <td width="40%" align=left>Pieza B en máquina M<sub>2</sub> en Procesamiento 1</td>
        <td width="10%" align=center>t<sub>23</sub></td>
        <td width="40%" align=left>t<sub>23</sub>: Toma de Pieza B procesada de M<sub>2</sub> por parte de R<sub>2</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>23</sub></td>
        <td width="40%" align=left>Pieza B procesada en posesión de R<sub>2</sub></td>
        <td width="10%" align=center>t<sub>24</sub></td>
        <td width="40%" align=left>Desplazamiento de Pieza B a deposito O<sub>2</sub> por parte de R<sub>2</sub></td>
    <tr valign="top">
        <td width="10%" align=center></td>
        <td width="40%" align=left></td>
        <td width="10%" align=center></td>
        <td width="40%" align=left></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>30</sub></td>
        <td width="40%" align=left>Pieza C esperando en deposito de entrada I<sub>3</sub> | Pieza C procesada en deposito de salida O<sub>3</sub></td>
        <td width="10%" align=center>t<sub>31</sub></td>
        <td width="40%" align=left>Selección de Pieza C de deposito I<sub>3</sub> por R<sub>3</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>31</sub></td>
        <td width="40%" align=left>Pieza C en posesión de R<sub>3</sub></td>
        <td width="10%" align=center>t<sub>32</sub></td>
        <td width="40%" align=left>Carga de Pieza C en M<sub>4</sub> por R<sub>1</sub> para Procesamiento 1</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>32</sub></td>
        <td width="40%" align=left>Pieza C en máquina M<sub>4</sub> en Procesamiento 1</td>
        <td width="10%" align=center>t<sub>33</sub></td>
        <td width="40%" align=left>Toma de Pieza C procesada de M<sub>4</sub> por parte de R<sub>2</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>33</sub></td>
        <td width="40%" align=left>Pieza C procesada en posesión de R<sub>2</sub></td>
        <td width="10%" align=center>t<sub>34</sub></td>
        <td width="40%" align=left>Carga de Pieza C en M<sub>3</sub> por R<sub>2</sub> para Procesamiento 2</td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>34</sub></td>
        <td width="40%" align=left>Pieza C en máquina M<sub>3</sub> en Procesamiento 2</td>
        <td width="10%" align=center>t<sub>35</sub></td>
        <td width="40%" align=left>Toma de Pieza C procesada de M<sub>3</sub> por parte de R<sub>1</sub></td>
    <tr valign="top">
        <td width="10%" align=center>p<sub>35</sub></td>
        <td width="40%" align=left>Pieza C procesada en posesión de R<sub>1</sub></td>
        <td width="10%" align=center>t<sub>36</sub></td>
        <td width="40%" align=left>Desplazamiento de Pieza C a deposito O<sub>3</sub> por parte de R<sub>1</sub></td></table>
   
###Recursos
|Plaza|Descripción|
|:--:|:--|
|m<sub>1</sub>|Máquina 1|
|m<sub>2</sub>|Máquina 2|
|m<sub>3</sub>|Máquina 3|
|m<sub>4</sub>|Máquina 4|
|r<sub>1</sub>|Robot 1|
|r<sub>2</sub>|Robot 2|
|r<sub>3</sub>|Robot 3|

###Plazas de control
|Plaza|Descripción|
|:--:|:--|
|c<sub>1</sub>|Control 1|
|c<sub>2</sub>|Control 2|
# 2.4 Cómo ejecutar programas

No es necesario un conocimiento previo de la herramienta para comenzar a ejecutar programas. Los pasos principales son:

1. **Escribe el código**: en el editor, por defecto ya se dispone de una pestaña abierta, se escribe o se pega un código ASG.
2. **Pulsa ejecutar**: se pulsa el botón de reproducir, en los controles de ejecución. Al pulsarlo la aplicación compila el código introducido a instrucciones que el procesador simulado puede entender y empieza a ejecutarlas automáticamente, una tras otra, hasta el final.
3. **Observa los resultados**: durante la ejecución del programa, los paneles de registros, memoria, pipeline y cronograma muestran cómo cambian los valores cuando la instrucción que los modifica se ejecuta. También se puede seguir la ejecución en el editor, cuando una instrucción pasa a ejecutarse se remarca la línea actual en el editor.
4. **Si algo falla**: si el código contiene un error, la aplicación no ejecuta nada, se resalta en rojo la línea que contiene el error en el editor y se muestra un mensaje en el panel de “Log de eventos”. Si el error se produce durante la ejecución, se ejecutará el manejador de errores correspondiente y la salida del programa variará dependiendo del contenido de este último.
5. **Para volver a empezar desde cero**: se pulsa el botón de reiniciar procesador, en los controles de ejecución. Esta acción restaura la máquina a su estado inicial y la ejecución del programa a la primera instrucción.

Una vez en ejecución el programa, la herramienta dispone de varios paneles para hacer el seguimiento de los resultados.

## 2.4.1 Editor de código

El editor integrado soporta varias pestañas simultáneas, cada una con su propio módulo de código fuente independiente. La Figura 2.13 muestra el editor de la aplicación con varias pestañas abiertas y las diferentes opciones disponibles.

- **Añadir módulo**: el botón “+” crea un módulo adicional vacío. Al ejecutar un programa, todos los módulos abiertos se ensamblan juntos como si fueran ficheros de un mismo programa, compartiendo etiquetas y memoria de datos.
- **Cerrar pestaña**: el botón “x” elimina el módulo de forma permanente. Esta acción no se puede revertir.
- **Limpiar pestaña**: borra todo el contenido de la pestaña activa sin cerrarla.
- **Archivo**: el botón con el icono de carpeta abre un menú con tres opciones:
  - **Importar ficheros**: abre uno o varios ficheros de código (`.asg`, `.s`, `.asm` o `.txt`) o un `.zip` con varios módulos, y cada fichero se abre en una pestaña nueva. Si ya existe una pestaña con el mismo nombre, se añade un sufijo numérico, por ejemplo `main (2).asg`. Si solo está abierta la pestaña de ejemplo sin modificar (o una pestaña vacía), se sustituye por los ficheros importados. También se pueden importar arrastrando los ficheros sobre el editor. No se puede importar mientras el programa se está ejecutando, y los ficheros que no se pueden importar se indican en el “Log de eventos”.
  - **Exportar pestaña**: descarga el código de la pestaña activa como fichero `.asg`.
  - **Exportar todo**: descarga todas las pestañas en un fichero `.zip`, con un fichero por módulo, que se puede volver a importar tal cual.

  Los puntos de interrupción no se incluyen en los ficheros exportados.
- **Autoguardado**: el código de todas las pestañas, junto con sus puntos de interrupción, se guarda automáticamente en el navegador y se recupera al volver a abrir la aplicación en el mismo navegador. Para conservarlo en otro equipo o compartirlo, se debe exportar a fichero.
- **Planificador estático**: abre el planificador estático y carga el código de la pestaña activa.
- **Puntos de interrupción**: permite añadir puntos de interrupción en las líneas deseadas, para ello basta con hacer clic en el margen izquierdo de la línea deseada, lo que hará que aparezca un punto rojo, señal de que se ha añadido correctamente.
  - Para eliminar un punto de interrupción, basta con pulsar sobre el punto rojo y desaparecerá.
  - Al pulsar en ejecutar, la ejecución avanzará hasta que la instrucción en esa línea vaya a entrar al pipeline, momento en que se detendrá, permitiendo inspeccionar el estado de la máquina en ese punto.
  - Los puntos de interrupción solo pueden colocarse sobre líneas que contengan una instrucción real (no en comentarios, directivas o líneas vacías).
- **Barra de estado inferior**: muestra el número de módulos abiertos y el valor actual del contador de programa (PC) en hexadecimal.

![Editor con varias pestañas y un punto de interrupción.](images/manual-editor.PNG)
*Figura 2.13: Editor con varias pestañas y un punto de interrupción.*

Durante el proceso de escritura del código, el editor va sugiriendo el autocompletado de palabras clave, registros y directivas. La Figura 2.14 presenta cómo el editor muestra sugerencias durante la escritura del código. El código escrito no se ve plano, el editor dota a las palabras clave, registros, directivas y comentarios de diferentes colores para resaltarlos.

Si el código proporcionado contiene errores de ensamblado, la pestaña y línea exactas donde está el error se activan y resaltan en rojo automáticamente. La Figura 2.15 presenta cómo el editor muestra el error en una línea del código.

![El editor muestra sugerencias de autocompletado durante la escritura de código.](images/manual-editor-sugerencia.PNG)
*Figura 2.14: El editor muestra sugerencias de autocompletado durante la escritura de código.*

![El editor muestra la línea con error marcada en rojo.](images/manual-editor-error.PNG)
*Figura 2.15: El editor muestra la línea con error marcada en rojo.*

## 2.4.2 Banco de registros

El panel del banco de registros dispone de tres pestañas:

- **Enteros (R)**: muestra los registros R0-R31 además del registro especial IAR (dirección de retorno de interrupción). R0 siempre vale 0 y no puede modificarse. La Figura 2.17 muestra cómo el panel presenta los registros enteros.
- **Flotantes (F)**: muestra los registros F0-F31 además del bit de condición FPBC. Los registros de precisión doble ocupan un par de registros consecutivos empezando en uno par (F0, F2, F4…). El panel muestra el valor de 64 bits en el registro par y marca el impar como “no accesible” mientras esa pareja se use en doble precisión. La Figura 2.16 muestra cómo el panel presenta los registros flotantes.
- **Vectoriales (V)**: muestra los registros V0-V7, cada uno como un desplegable para ver sus elementos, además muestra los registros especiales VLR (longitud vectorial activa), MVL (longitud máxima del vector) y VM (máscara de vector). La Figura 2.18 muestra cómo el panel presenta los registros vectoriales.

Cuando el valor de uno de los registros se modifica en un ciclo, se muestra una animación y se resalta visualmente en color para una mejor identificación. En el modo superescalar, el registro pendiente de recibir su valor real desde el buffer de reordenamiento se marca como ocupado y muestra su robTag asociado de renombramiento. El selector DEC/HEX/BIN de la cabecera cambia el formato de todos los valores numéricos del panel.

![El panel de registros muestra el valor de los registros flotantes.](images/manual-registros-flotantes.PNG)
*Figura 2.16: El panel de registros muestra el valor de los registros flotantes.*

![El panel de registros muestra el valor de los registros enteros.](images/manual-registros-enteros.PNG)
*Figura 2.17: El panel de registros muestra el valor de los registros enteros.*

![El panel de registros muestra el valor de los registros vectoriales.](images/manual-registros-vectoriales.PNG)
*Figura 2.18: El panel de registros muestra el valor de los registros vectoriales.*

## 2.4.3 Memoria de datos e instrucciones

El panel de vista de memoria dispone de dos pestañas análogas que muestran el contenido de la memoria de datos y el de la memoria de instrucciones como una tabla de dos columnas con los valores de la dirección y el contenido de esta.

Al igual que en el panel de registros, es posible modificar el formato de los valores del panel con el selector DEC/HEX/BIN/ASCII de la cabecera del panel. Este componente también incluye un buscador en la cabecera que filtra las filas de la tabla mostrada por dirección o por contenido. La fila correspondiente a la última dirección leída o escrita se resalta, lo que permite comprobar visualmente que las instrucciones del código están accediendo a la posición esperada. La Figura 2.19 presenta cómo se visualiza la memoria de la máquina en la aplicación.

![El panel de memoria resalta la última dirección accedida o modificada.](images/manual-memoria.PNG)
*Figura 2.19: El panel de memoria resalta la última dirección accedida o modificada.*

## 2.4.4 Pipeline

Durante una ejecución, el panel de pipeline resume con colores en qué etapa interna se encuentra cada instrucción en el ciclo actual. Si la etapa se encuentra vacía, aparecerá vacía y si se encuentra bloqueada aparecerá en rojo y con la palabra “stall”. La Figura 2.20 presenta un pipeline segmentado durante la ejecución de un programa.

![El pipeline con instrucciones en cada etapa durante una ejecución.](images/manual-pipeline.PNG)
*Figura 2.20: El pipeline con instrucciones en cada etapa durante una ejecución.*

Para el procesador superescalar, se ha modificado el componente visual adaptándolo a un pipeline de seis etapas: IF (captura), ID (decodificación), II (emisión a las estaciones de reserva), EX (ejecución), WR (escritura del resultado en el CDB) y RI (retirada o commit desde el ROB). La Figura 2.21 muestra el pipeline del procesador superescalar.

![El pipeline superescalar con instrucciones en cada etapa durante una ejecución.](images/manual-superescalar-pipeline.PNG)
*Figura 2.21: El pipeline superescalar con instrucciones en cada etapa durante una ejecución.*

## 2.4.5 Cronograma de ejecución

El panel del cronograma permite visualizar un diagrama de Gantt con la ejecución del programa. Cada fila muestra una instrucción del programa y las columnas muestran los ciclos de ejecución, mostrando, para cada instrucción, las etapas por las que ha pasado dicha instrucción durante la ejecución y en qué ciclos ha ocurrido. Cada etapa se muestra con un color diferente. Las instrucciones descartadas (que no debieron ejecutarse por una mala predicción de un salto) se muestran tachadas y con opacidad. La Figura 2.22 presenta la visualización del cronograma de una ejecución.

El panel permite exportar el cronograma de la ejecución en formato CSV o en PNG con los botones disponibles en la parte superior derecha del componente. El modo de renderizado del cronograma (en vivo, al finalizar, o desactivado) se controla desde la configuración. En programas muy largos, el modo “al finalizar” o “desactivado” mejoran el rendimiento del navegador.

![El cronograma muestra el historial de etapas de la ejecución.](images/manual-cronograma.PNG)
*Figura 2.22: El cronograma muestra el historial de etapas de la ejecución.*

## 2.4.6 Métricas de rendimiento

Este panel muestra diversas métricas de rendimiento y estadísticas que se calculan automáticamente cada ciclo de ejecución. La Figura 2.23 muestra las estadísticas de ejecución en un procesador segmentado. Las estadísticas mostradas son:

- **CPI (Ciclos por instrucción)**: cuántos ciclos de reloj de media hacen falta para completar cada instrucción. Cuanto más bajo sea este valor, mejor. El valor ideal es 1.0. Valores mayores indican que el procesador tuvo que detenerse por algún riesgo.
- **Tasa de paradas**: porcentaje de ciclos que el procesador estuvo detenido en lugar de procesando instrucciones. Esta estadística se desglosa en varias: RAW, WAR, WAW, Estructurales (recursos ocupados) y de Control (saltos mal predichos y vaciado del pipeline).
- **Instrucciones completadas**: número de instrucciones que completan todas las etapas de la segmentación.
- **Precisión de saltos**: porcentaje de aciertos del predictor de saltos. Esta estadística solo se calcula si el programa incluye saltos condicionales. Se muestra también el número de predicciones correctas.

![Las estadísticas de la ejecución se calculan ciclo a ciclo.](images/manual-stats.PNG)
*Figura 2.23: Las estadísticas de la ejecución se calculan ciclo a ciclo.*

El panel es ligeramente diferente si se selecciona el procesador “superescalar”. La Figura 2.24 muestra cómo las estadísticas incluyen el uso de las estructuras del procesador. Las estadísticas mostradas son:

- **IPC (Instrucciones por ciclo)**: es la medida inversa al CPI. Mide cuántas instrucciones se pueden completar en un ciclo de reloj. Cuanto mayor sea el valor, mayor rendimiento.
- **Ciclos**: número de ciclos totales de ejecución del programa.
- **Instrucciones completadas**: número de instrucciones que completan todas las etapas de la segmentación.
- **Precisión de saltos**: porcentaje de aciertos del predictor de saltos. Esta estadística solo se calcula si el programa incluye saltos condicionales. Se muestra también el número de predicciones correctas y el número de fallos.
- **Vaciados de buffer**: número de veces que el buffer de lectura ha tenido que ser vaciado por un fallo en la predicción de un salto (perdiendo rendimiento al descartar esas instrucciones en vuelo).
- **Uso del ROB**: porcentaje de uso en el ciclo actual del buffer de reordenamiento. Útil para saber la ocupación.
- **Uso de las RS**: porcentaje de uso en el ciclo actual de las estaciones de reserva. Útil para saber la ocupación.
- **Paradas de captura de instrucciones**: número de veces que el procesador ha tenido que parar de leer nuevas instrucciones porque el buffer de lectura está lleno.
- **Paradas de entrada al ROB**: número de veces que el procesador ha tenido que parar de enviar nuevas entradas al ROB porque está lleno. Un valor alto indica que hay partes del programa que saturan el procesador y que conviene aumentar el tamaño del ROB.
- **Paradas de entrada a RS**: número de veces que el procesador ha tenido que parar de enviar nuevas entradas a las estaciones de reserva porque están llenas. Un valor alto indica que hay partes del programa que saturan el procesador y que conviene aumentar el tamaño de las estaciones de reserva.
- **Paradas estructurales**: número de veces que una instrucción lista para ejecutarse ha tenido que esperar porque todas las unidades funcionales de su tipo estaban ocupadas. Un valor alto indica que conviene aumentar el número de unidades funcionales de ese tipo.

![Las estadísticas de la ejecución del superescalar muestran sus elementos propios.](images/manual-stats-superescalar.PNG)
*Figura 2.24: Las estadísticas de la ejecución del superescalar muestran sus elementos propios.*

## 2.4.7 Entrada y salida por consola

Los programas pueden interactuar con el usuario mediante llamadas al sistema. Para ello, se dispone de un “terminal” en el que se imprime por pantalla la salida de los programas y en el que se reciben los datos por parte del usuario. Cuando un programa requiere que el usuario introduzca datos, se detiene la ejecución y el cursor del terminal queda parpadeando a la espera del dato. El usuario debe introducir los datos posicionándose en el terminal y pulsar “enter” cuando haya terminado, lo que hará que se reanude la ejecución. La Figura 2.25 muestra cómo la aplicación pide al usuario que introduzca un dato a través del terminal. El terminal conserva el historial de la ejecución y puede vaciarse con el botón “CLR” de la cabecera.

![El terminal puede pedir valores por pantalla.](images/manual-consola.PNG)
*Figura 2.25: El terminal puede pedir valores por pantalla.*

## 2.4.8 Componentes del procesador superescalar

El procesador superescalar dispone de tres componentes extra para procesar las instrucciones. La aplicación dispone de un panel visual para cada uno de ellos.

### Reorder buffer (ROB)

Es una lista circular que contiene cada una de las instrucciones del programa en ejecución que han entrado al procesador en orden de entrada. Garantiza que los resultados de la ejecución fuera de orden se retiren en orden en la etapa RI. La Figura 2.26 presenta la visualización del ROB de la aplicación. La columna estado indica si está finalizada (y cuando llegue a la cabeza del ROB podrá retirarse), emitida (a su estación de reserva correspondiente) o en espera (de ser emitida). El panel también muestra el opcode que originó la entrada, así como su registro destino (si lo tuviera) y su valor a escribir. El panel también muestra en su cabecera la ocupación como (Nº de entradas ocupadas / Nº de entradas totales).

![Lista ROB con instrucciones pendientes.](images/manual-superescalar-rob.PNG)
*Figura 2.26: Lista ROB con instrucciones pendientes.*

### Estaciones de reserva (RS)

Las instrucciones se emiten a su estación de reserva correspondiente para ser ejecutadas y esperan aquí a que sus operandos estén listos. Si alguno de sus operandos no está resuelto, se muestra una etiqueta con la fila del ROB que lo generará. Cada estación de reserva muestra su ocupación en la cabecera como (Nº entradas ocupadas / Nº de entradas totales). Y por cada fila muestra el opcode, el valor de sus operandos (si están resueltos se mostrará el valor y si no el robTag que lo resolverá), el destino de la operación (robTag que actualizará con su resultado) y el estado en que se encuentra. La Figura 2.27 muestra la ocupación de una estación de reserva de operaciones con enteros ocupada durante una ejecución.

![Estación de reserva de operaciones enteras ocupada.](images/manual-superescalar-rs.PNG)
*Figura 2.27: Estación de reserva de operaciones enteras ocupada.*

### Common Data Bus (CDB)

Cuando una unidad funcional termina de calcular un resultado, lo publica en este bus para que las estaciones de reserva que lo esperan actualicen sus operandos en el mismo ciclo. El panel visual muestra el tipo de la unidad funcional que ha publicado el resultado, el ciclo en el que lo ha publicado, el robTag que actualiza y el valor del resultado. La Figura 2.28 presenta un CDB con dos resultados publicados en el ciclo 22.

![Bus común de datos con dos resultados publicados.](images/manual-superescalar-cdb.PNG)
*Figura 2.28: Bus común de datos con dos resultados publicados.*

## 2.4.9 Registro de eventos (Log)

Durante la ejecución de programas, la herramienta dispone de un sistema de depuración para que el usuario pueda hacer un seguimiento más detallado de la misma. El panel muestra un histórico de todos los eventos relevantes que ocurren durante la ejecución: instrucciones capturadas, finalizadas, detenciones detectadas, saltos tomados o no tomados, fallos de predicción, excepciones o errores de ensamblado. Cada entrada muestra el ciclo en el que ocurrió, además de un fondo de color y un icono según su severidad (información, aviso, error o éxito). Al igual que la memoria, dispone de un buscador que filtra las entradas por el contenido de su mensaje. Permite también limpiar el panel sin afectar al resto de componentes. El registro se reinicia automáticamente al reiniciar el procesador.

Es el primer panel a consultar cuando un programa no se comporta como se espera, ya que suele señalar la causa. La Figura 2.29 muestra el panel con eventos durante una ejecución.

![El panel de log muestra un histórico de eventos de la ejecución.](images/manual-log.PNG)
*Figura 2.29: El panel de log muestra un histórico de eventos de la ejecución.*

## 2.4.10 Planificador estático

El botón de optimización disponible en el editor abre el diálogo “Planificador Estático (Optimización)”, que permite aplicar técnicas para optimizar el código actual del editor. El código no se modifica hasta que el usuario acepta los cambios propuestos por el planificador. La Figura 2.30 presenta el planificador estático con las diferentes opciones disponibles. Estas opciones son:

- **Reordenamiento (scheduling)**: reordena instrucciones independientes para reducir las paradas por dependencias.
- **Desenrollado de bucles (Loop unrolling)**: desenrolla bucles un número configurable de veces (factor entre 2 y 8, por defecto 2) para reducir saltos y aumentar el paralelismo entre iteraciones.
- **Renombrado estático de registros**: elimina falsas dependencias (WAW/WAR) asignando registros temporales distintos.
- **Relleno de slot de retardo (Delayed branch)**: rellena el slot de retardo tras un salto con una instrucción útil que se debe ejecutar independientemente del resultado del salto.

![Diálogo con el código original a la izquierda y el optimizado con las técnicas seleccionadas a la derecha.](images/manual-planificador.PNG)
*Figura 2.30: Diálogo con el código original a la izquierda y el optimizado con las técnicas seleccionadas a la derecha.*

El diálogo muestra el código original a la izquierda y el optimizado a la derecha. Al pulsar el botón “Usar código optimizado”, el código optimizado sustituye al de la pestaña activa del editor. Estas optimizaciones son estáticas (se aplican antes de ejecutar) y son independientes de la configuración de la máquina (salvo el relleno del slot de retardo, que requiere tener activado el Branch Delay Slot en la configuración del procesador).

---

← [Configuración de la ejecución](Configuracion) · [Índice](Home) · [Excepciones](Excepciones) →

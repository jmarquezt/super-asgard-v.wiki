# 2.3 Configuración de la ejecución

Desde el menú principal (icono engranaje - settings) se accede a la vista con el formulario para configurar los parámetros de la máquina que se quiere simular. Estos parámetros están agrupados según la categoría a la que aplican y se pueden cambiar individualmente, además se proporciona una configuración “de fábrica” con la que operar.

## 2.3.1 Procesador

![Parámetros de configuración del procesador.](images/manual-configuracion1.PNG)
*Figura 2.7: Parámetros de configuración del procesador.*

La Figura 2.7 muestra los parámetros de configuración disponibles para la categoría “procesador”, esta categoría permite personalizar los siguientes parámetros.

### Tipo de procesador

Permite seleccionar el tipo de procesador de entre los desarrollados que ejecutará el programa simulado.

**Procesador monociclo** (“No segmentado (Ciclo único)” en la interfaz): ejecuta una instrucción completa antes de comenzar la siguiente. Cada instrucción pasa por las etapas (IF, ID, EX, MEM, WB) de forma secuencial, cada una dura entre uno y varios ciclos de reloj según la latencia de la instrucción. No presenta riesgos de datos ni estructurales, ya que cada instrucción termina antes de que la siguiente empiece. El CPI es variable según la instrucción (dependiendo de la latencia) y no dispone de adelantamiento de datos ni predicción de saltos. Es útil para el aprendizaje inicial y para comparar el rendimiento con los procesadores segmentados.

**Procesador segmentado**: ejecuta las instrucciones de manera solapada en las etapas (IF, ID, EX, MEM, WB), permitiendo hasta 5 instrucciones simultáneas. Dispone de adelantamiento de datos para resolver dependencias RAW sin detener la segmentación y predicción de saltos para continuar la ejecución antes de la resolución del mismo. Ambas técnicas permiten mejorar la velocidad de ejecución y reducir detenciones. El objetivo es alcanzar un CPI de 1, donde se completa una instrucción en cada ciclo de reloj.

**Procesador superescalar**: arquitectura con ejecución fuera de orden que utiliza el algoritmo de Tomasulo (planificación dinámica) para maximizar el paralelismo y aumentar el rendimiento. El Reorder Buffer (ROB) mantiene el orden del programa. Las estaciones de reserva RS y las unidades FU se encargan de la ejecución fuera de orden y permiten procesar varias instrucciones en el mismo ciclo. Este procesador puede alcanzar un CPI menor que 1, pero a costa de aumentar el hardware del equipo.

### Tamaño de memoria

Tamaño del espacio de memoria de datos en bytes (por defecto 4096 bytes / 4 KB). Aumentar este valor permite programas más grandes, pero incrementa el uso de memoria del simulador. La memoria de instrucciones es independiente y no se puede configurar. El valor mínimo es 1024 y el máximo 65536. Los valores introducidos deben ser potencia de 2.

### Adelantamiento de datos

Activa o desactiva el envío de datos entre etapas del pipeline antes de su consolidación en los registros o memoria (adelantamiento). Con el adelantamiento activo, los resultados disponibles en las etapas EX/MEM y MEM/WB se propagan directamente a la entrada de la etapa EX de la instrucción siguiente, de forma que la única dependencia RAW que provoca una parada es la de una instrucción que usa el dato cargado por un load inmediatamente anterior (load-use). Al desactivarlo, la instrucción dependiente debe esperar en ID a que el dato esté disponible en la etapa WB de la instrucción anterior, aumentando el CPI. Valor por defecto: activado. Solo disponible si en tipo de procesador se selecciona “segmentado”. El procesador monociclo por sus características de construcción no dispone de adelantamiento de datos y en el superescalar es obligatorio por sus características.

### Branch Delay Slot

Opción “Slot de retardo de salto” en la interfaz. Permite configurar si la instrucción posterior a un salto se debe ejecutar siempre, se tome o no el salto. Valor por defecto: desactivado. Solo disponible si en tipo de procesador se selecciona “segmentado”. El procesador monociclo no dispone de slot de retardo, puesto que ejecuta una instrucción completa antes de la siguiente, y en el superescalar está desactivado por sus características especulativas, ya que se ejecutan instrucciones siguientes al salto antes de su resolución.

## 2.3.2 Predicción de saltos

![Parámetros de configuración de la predicción de saltos.](images/manual-configuracion2.PNG)
*Figura 2.8: Parámetros de configuración de la predicción de saltos.*

La Figura 2.8 muestra los parámetros de configuración disponibles para la categoría “predicción de saltos”, esta categoría permite personalizar los siguientes parámetros. Solo está disponible si en tipo de procesador se selecciona “segmentado” o “superescalar”: el procesador monociclo no dispone de predicción de saltos.

### Estrategia de predicción

Permite seleccionar entre una de las ocho estrategias de predicción de saltos disponibles en el sistema:

- `Ninguna`: sin predictor; se continúa siempre por la ruta secuencial, es decir, se predice el salto como no tomado (“Ninguna (Siempre No Tomado)” en la interfaz).
- `Estática siempre tomado`: se predice el salto siempre como tomado.
- `Estática BTFN`: Backward Taken, Forward Not. Se predice como tomado si el salto es hacia atrás en el código y como no tomado si el salto es hacia adelante.
- `Dinámica 1-bit`: predictor de 1 bit por entrada, recuerda el último resultado.
- `Dinámica 2-bit`: predictor de Smith con contador saturante de 2 bits.
- `Dinámica 2-bit gshare`: predictor con historial global combinado aplicando XOR con la dirección de salto.
- `Híbrida por torneo`: combina un predictor local con un predictor gshare global y evalúa el mejor resultado.
- `RAS`: pila de direcciones de retorno para predecir el destino de instrucciones JR, siendo su principal uso predecir el retorno de las subrutinas.

Valor seleccionado por defecto: Ninguna.

### Tamaño del registro GHR

Permite configurar los bits del registro de historial global. Mínimo 2 bits y máximo 12 bits. Valor por defecto: 2 bits. Cuanto mayor sea el registro, mayor será el número de combinaciones posibles y patrones más largos, pero puede llevar a un menor porcentaje de acierto. Solo disponible si en estrategia de predicción se selecciona “Dinámica 2-bit gshare” o “Híbrida por torneo”.

## 2.3.3 Arquitectura vectorial

![Parámetros de configuración de la arquitectura vectorial.](images/manual-configuracion3.PNG)
*Figura 2.9: Parámetros de configuración de la arquitectura vectorial.*

La Figura 2.9 muestra los parámetros de configuración disponibles para la categoría “arquitectura vectorial”, esta categoría permite personalizar los siguientes parámetros.

### Máxima longitud vectorial MVL

Número máximo de elementos que puede contener cada registro vectorial. Determina cuántas iteraciones de un bucle vectorizado caben en una sola instrucción vectorial. Los bucles con más elementos que el MVL necesitan dividirse en varios tramos del tamaño del MVL. El registro VLR nunca puede ser mayor que el valor de MVL configurado. Siempre en potencias de 2, con valor mínimo de 8 y valor máximo de 256. Por defecto con valor 64.

### Encadenamiento vectorial (chaining)

Permite que una instrucción vectorial que depende del resultado de otra (dependencia RAW) empiece a consumir sus elementos a medida que se van produciendo, sin esperar a que el vector completo esté calculado. Al desactivarlo, la instrucción dependiente espera a que la anterior obtenga el resultado completo, lo que puede aumentar el tiempo de ejecución vectorial en varios ciclos. Valor por defecto: activado. Solo disponible si en tipo de procesador se selecciona “segmentado” o “superescalar”. El procesador monociclo por sus características de construcción no dispone de encadenamiento.

### Carriles ALU vectoriales

Permite ajustar el número de “lanes” disponibles al realizar operaciones ALU vectoriales. Cada carril procesa un elemento por ciclo. El valor mínimo es 1 y el valor máximo 64. El valor por defecto es 4.

### Carriles memoria vectoriales

Permite ajustar el número de “lanes” disponibles al realizar operaciones de memoria vectorial. Cada carril procesa un elemento por ciclo. El valor mínimo es 1 y el valor máximo 64. El valor por defecto es 4.

## 2.3.4 Latencias de unidades funcionales

![Parámetros de configuración de latencias de unidades funcionales.](images/manual-configuracion4.PNG)
*Figura 2.10: Parámetros de configuración de latencias de unidades funcionales.*

La Figura 2.10 muestra los parámetros de configuración disponibles para la categoría “latencias de unidades funcionales”, esta categoría permite personalizar el número de ciclos que una operación permanece en la etapa EX según la operación que realiza (el valor configurable está siempre entre 1 y 256 ciclos). Valores altos de latencia simulan un hardware más lento para esa operación mientras que valores más bajos simulan un hardware más rápido.

1. **Operaciones enteras**: multiplicación entera por defecto a 7 y la división entera por defecto a 24.
2. **Operaciones de punto flotante**:
   - Suma / resta FP simple: por defecto a 2.
   - Multiplicación FP simple: por defecto a 7.
   - División FP simple: por defecto a 24.
   - Suma / resta FP doble: por defecto a 4.
   - Multiplicación FP doble: por defecto a 14.
   - División FP doble: por defecto a 48.
3. **Operaciones vectoriales**: se corresponden con la latencia inicial de la unidad funcional antes de poder operar (en el caso de las operaciones de almacenamiento se refiere a la latencia final hasta que el dato está disponible).
   - Memoria vectorial: por defecto a 12.
   - Suma vectorial: por defecto a 6.
   - Multiplicación vectorial: por defecto a 7.
   - División vectorial: por defecto a 20.
   - Comparación vectorial: por defecto a 1.

## 2.3.5 Configuración específica superescalar

![Parámetros de configuración del procesador superescalar.](images/manual-configuracion5.PNG)
*Figura 2.11: Parámetros de configuración del procesador superescalar.*

La Figura 2.11 muestra los parámetros de configuración disponibles para la categoría “superescalar”, esta categoría permite personalizar las opciones de ejecución para el procesador superescalar, solo aplican si el tipo de procesador seleccionado es “superescalar”.

### Tipo y tamaño de las estaciones de reserva

Permite seleccionar cómo se organizarán las estaciones de reserva entre “distribuidas” (cada unidad funcional tiene su propia RS; permite configurar el número de estaciones de reserva por unidad funcional, por defecto 4), “centralizadas” (una única RS compartida por todas las unidades funcionales. Permite configurar el tamaño de la estación, por defecto 32) y “por clústeres” (las unidades funcionales se agrupan en 4 clústeres según el tipo de operación. Cada uno tiene su propio tamaño de RS configurable).

### Ancho de emisión

Permite configurar cuántas instrucciones simultáneas se pueden enviar a las estaciones de reserva en un ciclo de reloj. También es el número de instrucciones que se capturan de manera simultánea en la etapa IF. Los valores disponibles son 1, 2, 4 y 8. Por defecto 4.

### Tamaño del ROB

Permite configurar cuántas entradas simultáneas en espera puede tener el buffer de reordenamiento, es decir, cuántas instrucciones pueden estar “en vuelo” a la vez. Si el ROB se llena, el procesador deja de capturar nuevas instrucciones en la etapa IF hasta que las existentes vayan saliendo haciendo commit en la etapa RI. Puede ser un valor entre 16 y 256. Valor por defecto 64.

### Ancho del CDB

Permite configurar el número de resultados que se pueden publicar en el bus común de datos en un ciclo de reloj. Ampliar el ancho del CDB permite reducir cuellos de botella cuando varias unidades funcionales terminan en el mismo ciclo. Puede ser un valor entre 1 y 16. Por defecto 4.

### Unidades funcionales

Permite configurar el número de unidades funcionales de cada tipo que hay disponibles en el procesador para realizar las operaciones. Aumentar el número de unidades de un tipo es de ayuda si el programa tiene varias instrucciones de ese tipo independientes entre sí esperando para ejecutarse. El número de unidades de cada tipo puede estar entre 1 y 8.

1. ALU enteras: por defecto a 2.
2. Multiplicación entera: por defecto a 1.
3. División entera: por defecto a 1.
4. Suma / resta FP: por defecto a 1.
5. Multiplicación FP: por defecto a 1.
6. División FP: por defecto a 1.
7. Unidades carga / almacenamiento: por defecto a 2.
8. Unidades de salto: por defecto a 1.
9. Unidades de memoria vectorial: por defecto a 1.
10. ALU vectoriales: por defecto a 1.
11. Multiplicación vectorial: por defecto a 1.
12. División vectorial: por defecto a 1.

### Solapamiento de inicio vectorial

Opción “Solapado de inicio vectorial” en la interfaz. Permite que una instrucción vectorial comience su fase de inicialización en una unidad funcional que sigue ocupada por otra instrucción vectorial anterior terminando de procesar sus elementos, reduciendo el tiempo total de procesamiento entre instrucciones vectoriales. Valor por defecto: activado.

### Presets de la configuración

Se han preparado tres configuraciones predefinidas jugando con los parámetros del superescalar anteriores para un ajuste automático:

- **Mínima**: Ancho de emisión = 2, ROB = 32, RS centralizada de 16, 1 ALU entera, 1 unidad de memoria, CDB = 2. Simula un procesador superescalar con configuración de hardware mínima.
- **Equilibrada** (valor por defecto): Ancho de emisión = 4, ROB = 64, RS distribuida (4 por unidad), 2 ALUs enteras, 2 unidades de memoria, CDB = 4. Simula un procesador superescalar de rendimiento medio.
- **Agresiva**: Ancho de emisión = 8, ROB = 128, RS agrupada en clústeres grandes, 4 ALUs enteras, 3 unidades de memoria, CDB = 8. Simula un procesador superescalar de alto rendimiento.

## 2.3.6 Registro y visualización

![Parámetros de configuración de rendimiento del sistema.](images/manual-configuracion6.PNG)
*Figura 2.12: Parámetros de configuración de rendimiento del sistema.*

La Figura 2.12 muestra los parámetros de configuración disponibles para la categoría “registro y visualización”, esta categoría permite personalizar dos opciones para mejorar el rendimiento general del sistema:

1. **Registro de eventos**: permite activar o desactivar completamente el componente de logs para no degradar el rendimiento con registros de log de la ejecución. Valor por defecto: activado.
2. **Nivel de detalle**: si la opción anterior está habilitada, permite restringir qué tipos de mensajes de log mostrar:
   - **Debug**: muestra todos los logs de la aplicación. Perfecto para hacer debug de un programa pero peor en rendimiento en programas grandes.
   - **Relevante** (valor por defecto): muestra solo los mensajes de éxito y los errores. Modo balanceado.
   - **Warning**: muestra solo mensajes de aviso y de error.
   - **Error**: muestra solo mensajes de error.
3. **Modo del cronograma**: define cómo debe mostrarse el cronograma de la ejecución. “En vivo” (valor por defecto) actualiza en tiempo real. “Al finalizar” genera el cronograma completo al terminar la ejecución del programa, lo que mejora el rendimiento. “Desactivado” no genera ningún cronograma.

---

← [Manual de usuario](Manual-de-usuario) · [Índice](Home) · [Cómo ejecutar programas](Como-ejecutar-programas) →

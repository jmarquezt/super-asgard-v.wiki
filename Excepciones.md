# 2.5 Excepciones

El simulador implementa un sistema de excepciones que gestiona los errores que pueden producirse durante las ejecuciones de los programas. Esto es válido para cualquier tipo de procesador seleccionado. El procedimiento es el siguiente:

- Ocurre una excepción durante la ejecución de una instrucción.
- Cuando la instrucción llega a la etapa de escritura (WB, o RI en el superescalar), el simulador guarda en el registro “IAR” la dirección de la instrucción que ha provocado la excepción y en el registro “CAUSE” el código de la excepción.
- Se descartan las instrucciones posteriores que estuvieran en el pipeline.
- El simulador carga en el PC la dirección de la entrada de la tabla de vectores correspondiente a ese código de excepción.
- Esa entrada contiene una instrucción de salto (`J`) al manejador, que se ejecuta a continuación.
- El manejador puede terminar con la instrucción RFE, que continúa la ejecución en la instrucción siguiente a la que provocó la excepción.

Los tipos de excepciones soportados son:

- Desbordamiento aritmético.
- División entera por cero.
- División por cero en punto flotante.
- Desbordamiento (overflow) en punto flotante.
- Subdesbordamiento (underflow) en punto flotante.
- Operación inválida en punto flotante (por ejemplo, un resultado NaN).
- Dirección de memoria no alineada.
- Dirección de memoria fuera de límites.
- Instrucción ilegal.

Las llamadas al sistema (`TRAP`) no son excepciones: el simulador las ejecuta directamente, sin pasar por la tabla de vectores.

Las excepciones son precisas: el estado del procesador refleja exactamente el punto donde ocurrió la excepción.

## 2.5.1 Tabla de Vectores

La tabla de vectores de excepción se genera en las primeras direcciones de la memoria de instrucciones (0x00 a 0x5F). Cada entrada ocupa 4 bytes y contiene una instrucción de salto (`J`) al manejador correspondiente:

- **0x00**: Reset.
- **0x04**: Overflow aritmético.
- **0x08**: División por cero.
- **0x0C**: División por cero flotante.
- **0x10**: Overflow flotante.
- **0x14**: Underflow flotante.
- **0x18**: Operación inválida flotante.
- **0x1C**: Dirección desalineada.
- **0x20**: Dirección fuera de límites.
- **0x24**: Instrucción ilegal.
- **0x28**: Trap 0.
- **0x2C**: Trap 1.
- **0x30**: Trap 2.
- **0x34**: Trap 3.
- **0x38**: Trap 4.
- **0x3C**: Trap 5.
- **0x40-0x5C**: Reservados a futuro.

A continuación de la tabla, en la dirección **0x60**, se sitúa el manejador por defecto (una instrucción `TRAP 6`), y el código del usuario comienza en la dirección **0x64**.

Cuando ocurre una excepción, el procesador salta a la entrada de la tabla correspondiente y la instrucción `J` que contiene lo lleva al manejador. Las entradas de los TRAP (0x28 a 0x3C) están reservadas: actualmente el procesador ejecuta los TRAP directamente y no salta a ellas.

## 2.5.2 Manejadores predefinidos

El simulador reconoce etiquetas especiales para los manejadores de excepción, que si se incluyen en el programa del usuario, permiten sobrescribir el manejador por defecto. Estas etiquetas de manejadores son:

- `__reset_handler`.
- `__overflow_handler`.
- `__divzero_handler`.
- `__fp_divzero_handler`.
- `__fp_overflow_handler`.
- `__fp_underflow_handler`.
- `__fp_invalid_handler`.
- `__mem_align_handler`.
- `__mem_bounds_handler`.
- `__illegal_instr_handler`.
- `__trap_exit_handler`.
- `__trap_open_handler`.
- `__trap_close_handler`.
- `__trap_read_handler`.
- `__trap_write_handler`.
- `__trap_printf_handler`.

Las excepciones que no tienen un manejador definido saltan al manejador por defecto (`__default_handler`, en la dirección 0x60), que genera el propio ensamblador y siempre detiene el programa. Para tratar una excepción hay que definir su manejador específico.

Cuando se define una de estas etiquetas en el código de usuario, la instrucción de salto de la entrada correspondiente de la tabla de vectores apunta al manejador del usuario, por lo que si ocurre una excepción de este tipo, el programa saltará a él, permitiéndole el control de la excepción. Las etiquetas de los TRAP (`__trap_*_handler`) se reconocen, pero actualmente no tienen efecto, ya que los TRAP no pasan por la tabla de vectores.

## 2.5.3 Manejador por defecto

Por defecto, cuando ocurre una excepción y no hay un manejador declarado en el código del usuario, el simulador ejecuta el manejador por defecto `__default_handler`, situado en la dirección 0x60. Este manejador ejecuta TRAP 6, que detiene inmediatamente la ejecución del programa. El tipo de excepción ocurrida se puede consultar en el panel de “Log de eventos”, que muestra el mensaje “EXCEPCIÓN PRECISA” junto a la dirección de la instrucción y el código de la excepción. La consola de entrada / salida no muestra ningún mensaje.

## 2.5.4 Registro IAR

Registro especial de 32 bits de la arquitectura que el propio procesador escribe automáticamente: al producirse una excepción guarda la dirección de la instrucción que la ha provocado, y al ejecutar un TRAP guarda la dirección de la instrucción siguiente al TRAP. Solo puede escribirlo el propio procesador: ninguna instrucción de usuario puede modificarlo. Se muestra en el panel de registros del simulador, al final del banco de enteros.

## 2.5.5 Registro CAUSE

Registro especial interno que almacena el código que identifica el tipo de excepción ocurrida. Lo actualiza el procesador al producirse una excepción y se borra al ejecutar RFE. No se muestra en el panel de registros ni puede leerse desde ninguna instrucción; el código de la excepción se puede consultar en el “Log de eventos”. Los valores posibles son:

- ARITHMETIC_OVERFLOW.
- DIVISION_BY_ZERO.
- FP_DIVISION_BY_ZERO.
- FP_OVERFLOW.
- FP_UNDERFLOW.
- FP_INVALID_OPERATION.
- MEMORY_ALIGNMENT_ERROR.
- MEMORY_OUT_OF_BOUNDS.
- ILLEGAL_INSTRUCTION.
- UNKNOWN.

## 2.5.6 Instrucción RFE

Esta instrucción especial permite retornar de un manejador de excepciones. Carga en el PC la dirección guardada en el IAR más 4 (PC ← IAR + 4) y borra el registro CAUSE. Como el IAR contiene la dirección de la instrucción que provocó la excepción, la ejecución continúa en la instrucción *siguiente* a ella: la instrucción que falló no se vuelve a ejecutar.

---

← [Cómo ejecutar programas](Como-ejecutar-programas) · [Índice](Home) · [Planificación estática](Planificacion-estatica) →

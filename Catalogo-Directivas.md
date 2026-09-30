# 3.8 Directivas

En esta sección se listan las directivas disponibles del ensamblador.

## .data

`.data [dirección]`

Marca el inicio del segmento de datos. Las directivas siguientes (`.word`, `.space`, `.asciiz`, etc.) reservan espacio en la memoria de datos. Opcionalmente admite una dirección inicial: los datos siguientes se colocan a partir de esa dirección de la memoria de datos.

El Listado 3.81 presenta un ejemplo de uso de la directiva `.data`.

```asm
.data
MiVar: .word 42
.data 0x1000     ; los datos siguientes empiezan en 0x1000
X:     .double 1.0, 2.0
```

*Listado 3.81: .data*

## .text

`.text [desplazamiento]`

Marca el inicio del segmento de código. Las instrucciones siguientes se ensamblan en la memoria de instrucciones. Es obligatoria: todo programa debe contener al menos una directiva `.text`. Opcionalmente admite un desplazamiento, relativo al inicio del código del usuario (0x64, justo después de la tabla de vectores).

El Listado 3.82 presenta un ejemplo de uso de la directiva `.text`.

```asm
.text
ADDI R1, R0, #5
```

*Listado 3.82: .text*

## .global

`.global label`

Declara una etiqueta como global, visible para todos los módulos que se ensamblen juntos. Sin esta directiva, las etiquetas son locales al módulo.

El Listado 3.83 presenta un ejemplo de uso de la directiva `.global`.

```asm
.global InputUnsigned
InputUnsigned:
```

*Listado 3.83: .global*

**Notas:** Necesaria cuando se ensamblan varios archivos (.s) juntos y un módulo referencia etiquetas de otro.

## .word

`.word value [, value2, ...]`

Reserva una o más palabras de 32 bits en la memoria de datos y las inicializa con los valores dados. Se puede usar con etiquetas para referenciar la dirección.

El Listado 3.84 presenta un ejemplo de uso de la directiva `.word`.

```asm
MiArray: .word 1, 2, 3, 4
```

*Listado 3.84: .word*

## .byte

`.byte value [, value2, ...]`

Reserva uno o más bytes en la memoria de datos.

El Listado 3.85 presenta un ejemplo de uso de la directiva `.byte`.

```asm
MiByte: .byte 0xFF
```

*Listado 3.85: .byte*

## .float

`.float value [, value2, ...]`

Reserva 4 bytes por cada valor y los inicializa con valores de punto flotante de precisión simple.

El Listado 3.86 presenta un ejemplo de uso de la directiva `.float`.

```asm
Pi: .float 3.14159
```

*Listado 3.86: .float*

## .double

`.double value [, value2, ...]`

Reserva 8 bytes por cada valor y los inicializa con valores de punto flotante de doble precisión. Es el formato de los elementos de los registros vectoriales (LV/SV).

El Listado 3.87 presenta un ejemplo de uso de la directiva `.double`.

```asm
E: .double 2.718281828
```

*Listado 3.87: .double*

## .space

`.space n`

Reserva n bytes en la memoria de datos. Su contenido inicial es 0, ya que la memoria de datos se pone a cero antes de cargar cada programa.

El Listado 3.88 presenta un ejemplo de uso de la directiva `.space`.

```asm
Buffer: .space 80
```

*Listado 3.88: .space*

## .ascii

`.ascii "string"`

Almacena la cadena de texto en memoria sin terminador nulo. Se procesan las secuencias de escape estándar (`\n`, `\t`, `\r`, `\\`, `\"`, `\0`).

El Listado 3.89 presenta un ejemplo de uso de la directiva `.ascii`.

```asm
.ascii "Hola mundo"
```

*Listado 3.89: .ascii*

## .asciiz

`.asciiz "string"`

Almacena la cadena de texto seguida de un byte nulo (0x00). Es la forma estándar para cadenas compatibles con C.

El Listado 3.90 presenta un ejemplo de uso de la directiva `.asciiz`.

```asm
Msg: .asciiz "Valor = %d\n"
```

*Listado 3.90: .asciiz*

**Notas:** Soporta secuencias de escape: `\n` (0x0A), `\t` (0x09), `\r` (0x0D), `\\` (0x5C), `\"` (0x22), `\0` (0x00).

## .align

`.align n`

Alinea el puntero del segmento actual (datos o código) al siguiente múltiplo de 2ⁿ bytes. Útil antes de `.word` o `.double` para cumplir requisitos de alineación.

El Listado 3.91 presenta un ejemplo de uso de la directiva `.align`.

```asm
.align 2  ; alinea a 4 bytes (2^2)
.word 0
```

*Listado 3.91: .align*

---

← [3.7 Instrucciones vectoriales](Catalogo-Vectoriales) · [Índice](Home) · [3.9 Llamadas al sistema](Catalogo-Llamadas-al-sistema) →

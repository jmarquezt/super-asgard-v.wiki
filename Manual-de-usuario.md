# 2. Manual de usuario

Este capítulo sirve como punto de entrada y manual de referencia a alumnos y docentes que quieran utilizar la aplicación.

## 2.1 Requisitos previos

Es necesario disponer de acceso a la aplicación instalada ya sea en un entorno local o cloud como se explicó en el Capítulo [Manual de instalación](Manual-de-instalacion), además de un navegador web para acceder a la misma.

## 2.2 Interfaz de usuario

La interfaz se presenta de dos posibles maneras, según se acceda utilizando un dispositivo de escritorio o un dispositivo móvil. Se considera un dispositivo móvil aquel con una resolución de pantalla inferior a 600px y orientación vertical o con una resolución de pantalla inferior a 960px y orientación horizontal.

![Interfaz desarrollada para escritorio.](images/desktop.PNG)
*Figura 2.1: Interfaz desarrollada para escritorio.*

![Interfaz desarrollada para dispositivos móviles.](images/mobile.PNG)
*Figura 2.2: Interfaz desarrollada para dispositivos móviles.*

La Figura 2.1 muestra cómo es la interfaz para un dispositivo de escritorio, dividida en tres columnas, poniendo el foco en el pipeline y el cronograma de la ejecución (en la columna central), rodeando a estos del resto de componentes del procesador, así el editor del código fuente y los registros quedan en la columna izquierda y la consola de entrada / salida y la memoria en la columna derecha. Por otro lado, la Figura 2.2 muestra cómo en dispositivos móviles con la pantalla más pequeña, la interfaz se divide en pestañas agrupando los diferentes componentes por etapa dentro del proceso, pero manteniendo los controles de ejecución siempre visibles.

### 2.2.1 Menú principal

El menú principal se muestra siempre visible en la parte de arriba de la pantalla, incluye el logo y nombre de la aplicación junto a las opciones básicas de navegación. La Figura 2.3 muestra las opciones del menú principal de la aplicación que, de izquierda a derecha son:

1. **Inicio**: carga la pantalla por defecto de la aplicación, el simulador.
2. **Documentación**: carga una pantalla especial que recoge tanto las instrucciones y directivas disponibles en la arquitectura como un pequeño manual de usuario de la aplicación.
3. **Ajustes**: presenta un formulario en popup con las opciones de configuración del simulador.
4. **Tema**: permite intercambiar entre un tema oscuro y claro de la interfaz.
5. **Idioma**: consiste en un selector que permite cambiar el idioma de la aplicación. Los idiomas disponibles a fecha de la redacción de este manual son “Inglés” y “Español”.

Hay que aclarar que todos los textos del apartado “Documentación” así como las traducciones del idioma “Inglés” han sido generados con la Inteligencia Artificial Generativa de Google “Gemini” y revisados posteriormente antes de su inclusión.

![Menú principal de la aplicación.](images/manual-menuppal.PNG)
*Figura 2.3: Menú principal de la aplicación.*

### 2.2.2 Menú móvil

El menú de pestañas que aparece en dispositivos móviles se muestra en la parte de abajo de la pantalla, siguiendo las líneas de diseño actuales tanto de iOS como de Android. La Figura 2.4 muestra las opciones del menú móvil de la aplicación que, de izquierda a derecha son:

1. **Editor**: es la pantalla por defecto en móvil y punto de entrada de la aplicación. Muestra el editor a pantalla completa.
2. **Ejecución**: muestra los componentes de pipeline, cronograma, consola de E/S y el log de eventos.
3. **Registros**: muestra los componentes de registros y memorias, además de los específicos del superescalar.
4. **Stats**: muestra las estadísticas de la ejecución.

El menú principal sigue estando visible siempre en la parte de arriba para poder seleccionar las opciones de navegación principales de la aplicación.

![Menú móvil de la aplicación.](images/manual-menumovil.PNG)
*Figura 2.4: Menú móvil de la aplicación.*

### 2.2.3 Controles de ejecución

Tanto en la interfaz de escritorio como en la interfaz móvil los controles de la ejecución están siempre visibles y a disposición del usuario para controlar el sistema. La Figura 2.5 muestra cómo los controles de ejecución en la interfaz de escritorio están integrados en el editor, mientras que la Figura 2.6 muestra cómo aparecen flotantes sobre el menú móvil, apareciendo siempre independientemente de la pestaña seleccionada.

![Controles de ejecución del simulador.](images/manual-controlesdesktop.PNG)
*Figura 2.5: Controles de ejecución del simulador.*

![Controles de ejecución del simulador flotantes.](images/manual-controlesmovil.PNG)
*Figura 2.6: Controles de ejecución del simulador flotantes.*

Los controles disponibles para el control de la ejecución son los siguientes:

1. **Ejecutar**: compila y ejecuta el código disponible en el editor o continúa una ejecución en pausa hasta el final del mismo sin interrupciones (salvo que encuentre una excepción).
2. **Pausar**: pausa la ejecución actual manteniendo el estado de ejecución, pudiendo reanudar la misma desde la instrucción en que se pausó.
3. **Detener ejecución**: para la ejecución actual sin mantener el estado de ejecución, siendo necesario reiniciar la ejecución desde la primera instrucción.
4. **Ciclo único (step)**: en una ejecución pausada, ejecuta el siguiente ciclo al actual, pausando el procesador al término del mismo.
5. **Ejecutar hasta breakpoint**: ejecuta el código disponible en el editor o continúa una ejecución en pausa hasta el siguiente breakpoint encontrado.
6. **Modo rendimiento**: permite configurar el simulador para ejecutar 500 ciclos de reloj por ciclo real, aumentando el rendimiento.
7. **Reiniciar procesador**: para el procesador y reinicia el estado de ejecución al inicial.
8. **Selector de velocidad**: permite seleccionar la velocidad (ciclos por segundo) a la que se ejecutan los ciclos para aumentar o disminuir el rendimiento de la máquina.

---

← [Manual de instalación](Manual-de-instalacion) · [Índice](Home) · [Configuración de la ejecución](Configuracion) →

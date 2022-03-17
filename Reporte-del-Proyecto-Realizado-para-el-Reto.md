Este proyecto fue realizado para la materia de Diseño con Lógica Programable.

Fue realizado por Daniela Berenice Hernández de Vicente A01735346 y Alejandro Armenta Arellano A01734879.

**Descripción del RETO**
El socio formador para este reto es Intel. 
Durante estas 5 semanas, trabajaremos en el prototipaje de un procesador denominado PicoBlaze en un FPGA de Xilinx. Vivirán todas las etapas de su desarrollo, bajo la supervisión de Intel, hasta llegar a un prototipo funcional. La Figura 4 muestra lo que se pretende lograr. Se estará utilizando una tarjeta de desarrollo de FPGAs Arty basado en un FPGA de la familia Spartan 7 de Xilinx. Para demostrar la funcionalidad de PicoBlzae, este tendrá que leer el valor de un sensor (e.g. acelerómetro) y controlar el movimiento de un objeto móvil de un juego corriendo en una Laptop. Para ello la tarjeta requiere comunicarse con la laptop vía comunicación serial.

![WhatsApp Image 2022-03-17 at 10 42 12 AM](https://user-images.githubusercontent.com/99983026/158850513-ddfe0f53-45bd-41a7-b817-b21367f871e3.jpeg)

**Etapas para la realización del RETO**

1. **Conocer el RETO:**
Antes de poder empezar a programar o de realmente intentar encontrar una solución para nuestro reto, fue necesario conocer ¿Qué es un FPGA? y su funcionamiento, también fue necesario aprender a utilizar Vivado el cual trabaja en un lenguaje de programación llamado VDHL.
2. **Identificar las etapas de proyecto y selección de componentes y ambientes de desarrollo:**
Una vez con este conocimiento fue necesario saber que componentes íbamos a requerir para la solución del reto.
En este caso se hizo uso de una tarjeta Arty y de un Acelerómetro ADXL345 (Analog Devices), los cuales con actividades previas aprendimos a manejar.

3. **Diseño conceptual y prototipaje inicial:**
En esta fase lo primero que se realizo fue entender y comprender el lenguaje que processing requiere, para posteriormente realizar una simulación de lo que sería una animación en processing, la cual inicialmente se movería solo con las letras del teclado.
Una vez con el visto bueno del profesor se pudo empezar a realizar el código de la siguiente etapa en processing.
De igual manera tuvimos que aprender como alambrar diferentes componentes en VDHL, todo esto con diferentes tareas.

4. **Prototipaje de alto nivel y verificación:**
Gracias a que en la fase 3 aprendimos como alambrar los componentes, pudimos realizar nuestro Top Level, el cual se encuentra anexado en la parte de Code de este repositorio.
Para este proyecto se tuvieron que integran en vivado diferentes componentes, como por ejemplo el Módulo uart y el Módulo Spi. 
Al mismo tiempo en el que mi compañero alambraba los componentes en Vivado, yo procedía a realizar el código en ensamblador, el cual por motivos de practicidad solo recibía los datos del sensor y los mandaba directamente mediante comunicación uart hacia processing. 
Ahora bien, incluso para más practicidad solo tomamos en cuenta los valor del eje X, debido a que crear los rangos de valores sería mucho más fácil.
Por lo que después procedimos a realizar el código en processing y lo único que se hacía era leer los datos y compararlos los valores, y si se encontraba en cierto rango  nuestro avatar se movía hacia adelante y si se encontraba en otro rango de valores nuestro avatar se movía hacia atrás.
5. **Pruebas de campo y presentar resultados al Socio Formador:**
En esta última etapa se nos pidió crear un video de una duración máxima de dos minutos en ingles, en donde se explicara a grandes rasgos nuestros códigos y la forma en la que trabaja nuestra solución al reto.

**Link hacia el video:**

[Video explicativo del proyecto en ingles ](https://youtu.be/1kfNe_PhK2U)


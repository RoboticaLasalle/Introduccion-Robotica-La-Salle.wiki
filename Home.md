### Robotica La Salle
Hola este es la Wiki de Robótica La Salle donde podrás encontrar los diferentes proyectos en los que trabajamos, podrás darle seguimiento a todos y cada uno de ellos. A continuación te explicaremos como es que esta conformado esta Wiki: Explicación, Código y Problemas Frecuentes. 

Hoy en día la Robotica juega un papel muy importante en el mundo y te tenemos una pregunta ¿Alguna vez has tenido contacto con un robot?

![Robots en el Mundo](https://www.computerworld.es/archivos/201707/robots.jpg)

En este repositorio te enseñaremos a 

- Usar el IDE de Arduino
- Programación en Arduino
- Uso de Librerías en Arduino
- Sensores y Actuadores en Arduino

Ejemplo de WIKI

Explicación

¿Qué es Arduino?
Arduino es una plataforma de hardware de código abierto (open-source). Su idea es ser gratis y sencillo de usar y desarrollar ideas sobre ella. Al ser de código abierto, cualquier persona o empresa puede crear su propia versión sin tener que pagar licencias o ‘royalties’. Esta situación hace de Arduino una plataforma ideal para realizar prototipos de proyectos hardware por su precio y licencias.

El programa que vamos a hacer va a mostrar el mensaje «¡Hola mundo!» por pantalla y a encender un segundo y apagar durante otro segundo el led incorporado en la placa.

``void setup()``

``{``
  ``pinMode(LED_BUILTIN, OUTPUT);//Inicializamos el led incorporado en la propia placa como una salida ` `
  `Serial.begin(9600);//Inicializamos el puerto serie como salida para poder ver mensajes en el monitor del mencionado puerto serie a 9600 baudios`
`}``

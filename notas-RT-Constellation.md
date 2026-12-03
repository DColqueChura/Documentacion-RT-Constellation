## about Reporter
Reporter se encarga procesar tu programa (el SUT) y traducirlos a formato de eventos para enviarlos al Runtime Monitor (RM) a través de RabbitMQ. 

### Cómo captura la información del SUT?
- Tu programa (SUT) escribe estos eventos en un pipe (una tubería de salida de datos). 
- El rt-reporter lanza tu programa como un proceso separado y se queda "escuchando" ese pipe constantemente.

### Qué hace con los eventos que recibe?
Una vez que el RR captura un evento desde el pipe:

- **Lo procesa**: Valida la información y le da el formato correcto.
- **Lo publica**: Envía ese evento al Exchange de RabbitMQ, y se olvida de él. No le importa qué pasa después, no espera respuestas ni nada. Su trabajo es solo enviar eventos al RM.

### Estructura clave
`reporter.py`: Es el "corazón". Contiene la lógica para ejecutar tu programa, capturar su salida y armar los logs de eventos.

`rabbitmq_server_connections.py`: Contiene el código para conectarse a RabbitMQ y asegurar que los mensajes lleguen al servidor.

`rt_reporter_sh.py`: Es la interfaz de comandos (CLI). Es lo que se ejecuta en la terminal para poner todo en marcha.

## about Toolbox
Tolboox proporciona agentes auxiliares que permiten interactuar con el flujo de eventos entre Reporter y Runtime Monitor, y otros que se enfocan en lo que sale del Runtime Monitor (los resultados de la verificación), ambos gestionado por RabbitMQ. \
Estos agentes son:
- Un agente `Event Writer` "Escritor": Es un "oyente". Se conecta al exchange de RabbitMQ, escucha lo que el Reporter está mandando y lo guarda en un CSV.
- Un agente `Event Reader` "Lector": Es un "simulador". Lee un CSV y lo inyecta en RabbitMQ. Esto sirve para hacer pruebas en lugar de tener el sistema real (SUT) funcionando, usas este agente para "reproducir" una ejecución pasada hacia el Monitor.
- Un agente `Results Logger`: Toma los resultados del análisis que viajan por RabbitMQ y los traduce a un formato que un humano pueda leer fácilmente en un archivo.
- Un agente `Statistics Analyzer`: No solo lee los resultados, sino que realiza cálculos. Te dice, por ejemplo, cuántas violaciones de propiedades hubo, tiempos promedio, etc., y genera un reporte estadístico.

## about C-Reporter-Api
En este proyecto, la c-reporter-api es una librería (un conjunto de código ya escrito), el programador solo tendrá que llamar a la función `report()` cada vez que quiera enviar un evento al Reporter. Su función es actuar como traductor y empaquetador dentro de tu programa en C.

Se divide en:
- El Mensajero `reporter_api.c`: Es el componente principal. 
Su única misión es recibir un evento y enviarlo fuera. \
Define la función `report()`. La API no envía los datos uno por uno (sería muy lento). Los guarda en una "caja" (buffer) y, cuando la caja está llena, la envía de golpe a través del "pipe" (tubería de datos de salida) hacia el Runtime Reporter.
- El Cronómetro Inteligente `stopwatch.c`: Es un componente auxiliar. Se encarga de medir el tiempo de manera precisa, pausar y reanudar el conteo cuando sea necesario.
Define funciones como `start()`, `pause()`, `resume()`, y `get_time()`.
    - ► Cada vez que llamas a report(), la API le pide la hora al stopwatch.
    - ► Esto asegura que cada evento tenga una marca de tiempo (timestamp) precisa.
- El Formulario de Datos `data_channel_defs.h`: Es un archivo de definiciones. \
Para que el Runtime Reporter (que está en Python) entienda lo que le envía el programa en C, ambos deben ponerse de acuerdo en el formato. Este archivo define la estructura reporterPkg, como el tamaÑo del mensaje y del buffer, y los tipos de eventos que se pueden enviar.

Notas Sueltas:
- En events-buggy.csv o events-patched.csv, cada línea es un EVENTO. 
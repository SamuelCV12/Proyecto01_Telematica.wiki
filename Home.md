# PLATAFORMA DISTRIBUIDA DE TELEMETRÍA Y GESTIÓN DE INFRAESTRUCTURA INTELIGENTE

## PROYECTO TELEMÁTICA / INTERNET: ARQUITECTURA Y PROTOCOLOS

### Descripcion
Este proyecto consiste en el desarrollo de una plataforma distribuida de telemetría y gestión de infraestructura inteligente, diseñada para monitorear instalaciones geográficamente distribuidas mediante dispositivos IoT simulados que reportan variables como temperatura, humedad, consumo energético y vibración.[1](https://docs.google.com/document/d/1pqzEin6yraC2seJJaywaFhWqUt4qNXRppj-BC-jtPQo/edit)

El sistema está compuesto por tres componentes principales:
* Nodos IoT (Python): Procesos que simulan sensores y envían mediciones periódicas y alertas al servidor central mediante datagramas UDP (puerto 9001) bajo un modelo de tipo fire and forget.

* Servidor Central (C / Sockets POSIX): Núcleo del sistema desplegado en la nube (AWS EC2) mediante contenedores Docker. Utiliza hilos en paralelo para recibir la telemetría UDP, validar rangos, detectar anomalías y gestionar la persistencia en una base de datos SQLite. Asimismo, atiende las consultas de los operadores a través de un socket TCP (puerto 9002) protegido por exclusión mutua (mutex).

* Cliente Operador y Servicio Web (Python): Permite a los operadores consultar el estado del sistema y el historial de alertas mediante una interfaz gráfica de escritorio (Tkinter) o a través de una API web HTTP (puerto 3000) que traduce las peticiones a comandos TCP.


### Integrantes
El desarrollo de este proyecto se ha distribuido estratégicamente entre los tres participantes, a cada uno de los integrantes del equipo cubrirá los requerimientos del proyecto distribuido de telemetría.

* Pablo Jose Benitez Trujillo: Desempeña el rol enfocado en la arquitectura de red y los nodos IoT. Sus responsabilidades abarcan el diseño y especificación del protocolo de aplicación, la programación de los nodos de telemetría simulados y el análisis técnico del tráfico de red utilizando herramientas como Wireshark (Contacto: pjbenitezt@eafit.edu.co).

* Samuel Correa Velasquez : Asume la responsabilidad del backend y la computación en la nube. Está a cargo de desarrollar el servidor central utilizando el lenguaje C, implementar los mecanismos de concurrencia mediante sockets TCP y UDP, y gestionar el despliegue del sistema en una infraestructura en la nube utilizando contenedores Docker (Contacto: scorreav5@eafit.edu.co).

* Juan Manuel Hernandez Martelo: Es el encargado del desarrollo del cliente operador y la integración web. Su función principal radica en la construcción de la interfaz gráfica para los operadores, la implementación del servicio web para el monitoreo general del estado del servidor y la ejecución de las pruebas integrales del sistema (Contacto: [jmhernanm1@eafit.edu.co](mailto:jmhernanm1@eafit.edu.co)).


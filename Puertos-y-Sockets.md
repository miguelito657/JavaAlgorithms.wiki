<!DOCTYPE html>
<html>
 <body>
  <h1> <a href="https://github.com/miguelito657/JavaAlgorithms/wiki"> Home </a> <h1>
  <h2> <b>¿Qué es un puerto?</b></h2>
  <p>Es un numero entre 0 y 65.536 que permite identificar un proceso en el computador, estos números hacen posible que el mensaje se entregue al proceso correcto. <span><sub>Por ejemplo: el proceso encargado de ateneder las solicitudes <i>FTP</i> utiliza el puerto 21</sub></span>.</p>
  <img align=center src="https://github.com/Cl0udX/Redes/blob/master/WhatsApp%20Image%202018-08-23%20at%203.13.48%20PM.jpeg?raw=true">
  <sub>Sacada de <i>Programación en red con java - Liliana Arboleda, Universidad ICESI</i></sub> 
  </img>
  <h3>Existen 2 esquemas de asignación de puertos</h3>
  <ul>
   <li>Asignación universal
    <p>
    Donde se maneja un rango de números fijos asociados a los procesos más utilizados y se recomiendo no utilizarlos para ejecución de aplicaciones o procesos diferentes alas que tiene asignados
    <sub>Por ejemplo: TCP/IP reserva los primeros 1024 puertos para sus protocolos especificos.</sub>
    </p>
   </li>
   
   <li>Asignación dinámica
    <p>
    Donde el emisor solicita al receptor que le asigne un número de puerto por medio del cual se pueda establecer la comunicación deseada y se utiliza una autoridad central <i> (en el sistema operativo servidor)</i> que se encarga de asignar puertos a los procesos, verificando previamente que dichos puertos no estén siendo ocupado por otros procesos   
   </p>
   </li>
  </ul>
  <h2><b>¿Qué es un socket?</b></h2>
  <p>Es un <i>conector de red</i>. Es el extremo de un enlace de comunicación de dos-vias entre dos programas que se ejecutan en la red. Se asocia con un número de puerto, para que el protocolo de transoporte (TCP o UDP) pueda identificar la aplicación a la cual se están enviando los datos</p>
  <p>Una aplicación crea un socket al especificar 3 elementos</p>
  <ul>
   <li>
    La dirección IP del equipo,
   </li>
   <li>
    el puerto que la aplicación esté utilizando y
   </li>
   <li>
    el tipo de servicio (TCP ó UDP) utilizado por la aplicación.
   </li>
  </ul>
  <p>Luego, la aplicación puede utilizar el socket para enviar datos a aplicaciones remotas utilizando un esquema orientado a conexión, para enviar datos de forma confiable</p>
  <img src="http://vteforte.tripod.com/Image10.gif"> <sub>De: <i>http://vteforte.tripod.com/sockets.htm</i></sub></img>
 </body>
</html>
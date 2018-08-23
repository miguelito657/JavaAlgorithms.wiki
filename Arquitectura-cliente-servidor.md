<!DOCTYPE html>
<head>
</head>
<body>
 <h1> <a href="https://github.com/miguelito657/JavaAlgorithms/wiki"> Home </a> </h1>
 <h2> Cliente-Servidor </h2>
 <p>Es el esquema o arquitectura <b>(no producto)</b> más utilizado actualmente para el itnercambio de datos en una red, donde:</p>
 <ul>
  <li>Uno de los equipos es el <strong>cliente</strong> <p>Generalmente un pc con GUI, que se encarga de solicitar un 
  <i>servicio</i>.</p> 
  </li>
  <li>El otro es el <strong>servidor</strong> <p> en donde se encuentran la base de datos y/o aplicaciones, que proporciona 
  un <i>servicio</i>
  </li>  
  <li>
   <p> el cliente y el servidor se conectan a través de una red <i>(canal de comunicaciones)</i> lo que implica que la 
   comunicación de los equipos a través de de ésta debe garantizarse</p>
  </li>  
 </ul>
 <h3>
  Proceso cliente
 <sub><span><i>Proceso activo</i></span></sub>
 </h3>
 <p>Interactua con el usuario, actuando como front-end, y se encarga de enviar un mensaje al servidor solicitándole que realice una tarea </p>
 <ul>
  <li>
   Manejo de la interfaz de usuario
  </li>
  <li>
   Validación de los datos
  </li>
  <li>
   Despacho de solicitudes a los servidores
  </li>
  <li>
   Interfaz entre el usuario y la aplicación
  </li>
  <li>
   Manejo de recursos locales en la estación de usuario
  </li>
 </ul>
 <h3>
  Proceso servidor
  <sub><span> <i>Elemento pasivo</i></span></sub>
 </h3>
 <p>Cualquier <i>nodo</i> que tenga uno o más recursos que puedan ser compartidos o que realicen un proceso especifico con datos enviados por el cliente, Generalmente se ejecuta en <i> background <span><b>(sin necesidad de establecer una interfaz directa con el usuario)</b><span> </i>  </p>
 <ul> <b>Responsabilidades:</b>
 <br>
 <li>
  Recepción de solicitudes.
 </li>
 <li>
  Ejecución de solicitudes.
 </li>
 <li>
  Despacho de solicitudes.
 </li>
 <li>
  Manejo de la lógica del negocio común.
 </li>
 <li>
  Back-end para tareas que resultan comunes para la aplicación.
 </li>
 </ul>
 <p>                                       <img align=center src="http://redestelematicas.com/wp-content/uploads/2017/09/modelo-cliente-servidor-00.jpg"><sub>Cliente servidor</sub></img> </p>
 <h2>
 Tipos de arquitecturas
 </h2>
 <ul>
  <li><h3>De dos niveles </h3> <p> Donde el <i> Cliente</i> se comunica directamente con el <i>Servidor</i>. 
  <sub>Usado tipicamente en ambientes pequeños, dado su buen desemepeño. Pero no es aconsejable escalarlo luego</sub></p>
  </li>
  <li><h3>Arquitectura de tres niveles</h3> <p> Introduce un agente entre el Cliente y el Servidor, dividiendo el sistema 
  en 3 capas </p>
    <ol>
     <li><b>La Capa de Presentación</b></li>
     <li><b>La Capa de Funcionalidad</b></li>
     <li><b>La Capa Lógica de los Datos</b></li>     
    </ol>
  <p> <b><i>Funcionalidades del agente: </i></b> Actúa como Monitor de Transacciones limitando el número de solicitudes simultaneas a un servidor, Traslada solicitudes a los servidores, Recolecta resultados, Retorna la respuesta al cliente. 
  </p>
  <ul><b>Ventajas</b><br>
   <li>
   El cliente no requiere entender el idioma del <i>Servidor</i>.
   </li>
   <li>
   Los cambios en la estructura del back-end de datos <b>NO</b> afectan la presentación de los clientes.
   </li>
  </ul>
  <br>
  <ul> <b>Desventajas</b><br>
   <li>
    Es necesario realizar administración sobre el tráfico de red, balanceo de carga del servidor y tolerancia de fallas.
   </li>
  </ul>
  </li>
  <li> <h3>Arquitectura de n-niveles</h3>
  <p> En este caso, los servicios requeridos por el cliente se encuentran dispersos en varios servidores </p>
  </li>
 </ul> 
 
 <h3> </h3>
 
</body>
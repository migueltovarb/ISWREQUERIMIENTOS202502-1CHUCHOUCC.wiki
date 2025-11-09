# **2.1 Perspectiva del producto**

<img width="1404" height="827" alt="Diagrama contexto" src="https://github.com/user-attachments/assets/70595f04-386d-4696-b39b-826ac04892bc" />


# **2.2 Funciones del producto**

La **Plataforma de Gestión de Tareas y Proyectos** permite una gestión modernizada de las tareas y proyectos que se hagan en la empresa. Teniendo gestores de tareas, un módulo de autenticación, control de proyectos y la generación de reportes, los cuales se obtienen de los requerimientos funcionales.  A continuación voy a dar una explicación de los modulos que ayudan a dar mejor comprensión del sistema.

<img width="914" height="836" alt="Captura de pantalla 2025-11-04 152206" src="https://github.com/user-attachments/assets/dc11d990-c263-4810-8fa7-d369d829dc5d" />



**Modulo de autenticación**
- Este contiene el registro e inicio de sesión del usuario el cuál se puede autenticar mediante correo electrónico o contraseña, Tambíen se encuentra la asignación de roles, ya sea **empleado**, **administrador**, **gerencia** o **Lider**. 

**Gestores de tarea**
- Esto abarca el registro de tareas, la asignación de tareas, el adjunto de imagenes y documentos de formato PDF Y Excel,completar tareas, comentar las tareas como tambien el guardado, la edición, la eliminación de tareas, también se encuentra la visualización tanto de tareas completadas como de tareas pendientes o a completar.

**Control de proyectos**
- Esto abarca la asignación de grupos, el establecimiento de fechas, actualizar el estado de las tareas, ver lista de empleados y poder encontrar a un empleado utilizando su nombre o su correo electrónico. 

 **Generación de reportes** 
- Se generarán reportes de productividad, que mostrará un resumen de las tareas compleatadas y pendientes ya sea de un empleado, de un grupo o de forma global, permitiendo a su vez la descarga de estos reportes ya sea en formato PDF o en formato Excel. El sistema pedirá filtros basandose en el rango de fechas, el usuario o grupo, y el proyecto.

# **2.3 Clases de Usuario y características**
La *Plataforma de Gestión de Proyectos y Tareas* se pensó para que usuarios de diferentes roles lo usen. Dependiendo del rol que se le asigne al usuario, esté tendrá o no tendrá ciertas funcionalidades, las cuales se alinean a los objetivos de cada rol. Los roles que tiene el sistema vendrían siendo **empleado**, **gerencia**, **administrador** y **Lider**, los cuales voy a explicar de forma descriptiva a continuación.

 **Empleado**
- El empleado es el rol que se le asigna a las personas que trabajan en la empresa y deben completar tareas y proyectos. Los empleados pueden completar tareas, adjuntar documentos de formato PDF o Excel, adjuntar imagenes, visualizar las tareas pendientes o completadas, dejar comentarios en las tareas o proyectos, Editar tareas asignadas y actualizar tareas. Este usuario no tiene todas las funcionalidades del sistema pero las funcionalidades necesarias para el desarrollo y envío de tareas como tambien la comunicación entre miembros acerca de la tarea o proyecto a través de los comentarios.

**Gerencia**

- El rol de gerencia se le asigna a las personas cuyo trabajo es el de supervisar y hacer un análisis respecto a la productividad o estado de un proyecto o tarea. Teniendo funciones como las de generar reportes de productividad, los cuales dan un resumen de las tareas completadas y pendientes de ya sea un grupo, empleado o de forma global. También pueden descargar los reportes ya sea en formato PDF o en formato Excel. pueden dejar comentarios en los proyectos si lo requieren. Sus funcionalidades se concentran en la lectura para facilitar el análisis y la supervisión de los proyectos o tareas.

**Lider**

- El rol de Lider se le asigna al lider del proyecto, este es uno de los que más funcionalidades tiene, ya que se encarga de la gestión del proyecto y la gestión de tareas. Entre sus funciones se encuentra la asignación de grupos, la asignación de tareas, el registro de tareas, donde puede editar, eliminar y guardar la tarea creada. puede encontrar a los empleados si es necesario ya sea por correo o por nombre. Si se lo necesita, puede ver el reporte de un empleado en concreto o grupo, puede comentar las tareas, puede adjuntar documentos en formato PDF o Excel, Puede adjuntar imágenes, puede establecer la fecha de los proyectos y tareas como también puede actualizar el estado de las tareas, ya sea que esté completada, en progreso, o pendiente. 

**Administrador**

- El rol de administrador lo obtiene la persona encargada del mantenimiento, configuración y control general del software, siendo su rol fundamental para que el sistema funcione y sea seguro. Este usuario es el que tiene mayor control de la plataforma, el cual tiene como funcionalidades todas las demás mencionadas, permitiendole editar proyectos, tareas, encontrar a través de nombre o correo electrónico un empleado en concreto, revisar los reportes de productividad ya sea globales, individuales o grupales y demás funciones, al tener acceso completo a todas las funcionalidades debe utilizar el sistema de manera frecuente. Dado a sus altos permisos, el administrador puede realizar configuraciones administrativas si se lo requiere en caso de requerir mantenimiento o modificar algo del sistema.


# **2.4 Entorno Operativo**

La **Plataforma de Gestión de Proyectos y tareas** va a funcionar como una aplicación web, el cual requiere de estar conectada a una red de internet para que el usuario pueda conectarse. Para el cliente, puede utilizar un **navegador moderno** como Chrome , Edge, Firefox o Safari, utilizando cini gestor de base de datos un **sistema relacional SQL** ya sea MySQL o PostgreSQL, en un entorno **Linux** o **Windows** que tenga soporte para **Node.js, Python o Java**, el cual permitirá el correcto funcionamiento de la plataforma para las computadoras. Siendo esta una aplicación web responsiva para adaptarse a la pantalla del usuario. Por fines de seguridad operar con acceso remoto mediante conexión segura como por ejemplo "VPN o HTTPS".

# **2.5 Restricciones de diseño e implementación**

- La aplicación web debe contar con un acceso restringido mediante la autenticación de usuario y contraseña, donde se tiene en cuenta el uso de HTTPS para la comunicación cliente-servidor, La cual debe tener una interfaz accesible y responsiva para la compatibilidad con dispositivos móviles. No se contemplan aplicaciones móviles nativas. 

- los datos sensibles deben estar encriptados y se debe contar con roles de usuario para la seguridad de estos mismos. 

- Puede ocurrir limitaciones en los recursos de hardware y conectividad por lo que se prioriza un sistema ligero, estable y de bajo consumo. 

- Se hara el uso de lenguajes de programación y frameworks modernos para facilitar el mantenimiento del sistema y escalabilidad de este mismo.

- Se deben tener en cuenta las políticas de seguridad informática, que para el caso de colombia se incluye la ley 1273 de 2009 sobre delitos informáticos, La política Nacional de Seguridad Digital(CONPES) y políticas internas de la entidad privada para proteger su información.

# **2.6 Documentación del usuario**

- En el sistema se incluirá un manual de usuario en formato PDF con una documentación clara y accesible para facilitar el uso de la plataforma a los usuarios que quieran utilizar el sistema. Esto incluirá una explicación de las funcionalidades básicas del sistema como el registro de usuario, registro de tareas, el inicio de sesión, la generación de reportes, y demás funcionalidades. 

- Las guías se adaptarán dependiendo del rol que tenga el usuario, para que esta tenga un mejor contexto del programa y sus funciones alineandose a su rol y objetivos.

- Tendrá una sección de ayuda la cual contendrá respuestas de preguntas frecuentadas para ayudar al usuario con cualquier duda.
El manual para el administrador incluirá intrucciones de instalación y mantenimiento para que este tenga una mejor idea en como hacer dichas acciones y se le facilite el proceso.

- La documentación se econtrará en el sistema con facilidad de acceso para que cualquier usuario pueda acceder a dicha documentación.

- Se planeará a futuro un tutorial interactivo inicial o videos explicativos para facilitar el entendimiento del sistema.

# **2.7 supuestos y dependencias**

Para el correcto funcionamiento de la **Plataforma de Gestión de Proyectos y Tareas* se tendrán en cuenta tanto suposiciones como dependencias que se esperan para que no ocurra errores en el sistema. A continuación explicaré las suposiciones y las dependencias.

En las suposiciones vendrían:

- Los usuarios cuentan con una conexión estable de internet. lo cual les permitirá conectarse al servidor y a la aplicación web, ejecutando las acciones del sistema correctamente.
- La empresa dispone de un servidor o servicio en la nube para almacenar los datos sensibles de la empresa.
- Cuentan con equipos que puedan utilizar el sistema, los cuales tienen lenguajes de programación y frameworks modernos, como también dispositivos con navegadores modernos y acceso al correo electrónico.
- Los usuarios serán capacitados ser capaces de usar el sistema.
- El navegador soporta HTML5,CSS3 y Javascript

En las dependencias vendrían:

- Un servidor de base de datos configurado de forma correcta utilizando un sistema relacional SQL
- Un navegador web para poder ejectar la aplicación web.
- La infraestructura de red de la empresa permitirá comunicación segura vía HTTPS.
- La cantidad de usuarios concurrentes no superará el límite establecido por LA configuración inicial del servidor.
- Depende de la disponibilidad del servicio SMTP o API (Ejemplo: "Gmail, SendGrid") para poder enviar notificaciones.
- Si se llegase a conectar servicios para autenticación de terceros o notificaciones externas, su funcionamiento dependerá de la disponibilidad de dichas APIs.
- El acceso remoto depende de la disponibilidad de los servidores y del proveedor de hosting.





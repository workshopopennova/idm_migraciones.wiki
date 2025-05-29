<h1>Introducción a Red Hat IDM</h1>

<p>
<strong>Meta:</strong>
<br>Entender el sistema Red Hat Identity Management.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Conocer la solución Red Hat IDM
</p>

<h3><strong>Red Hat Identity Management</strong></h3>
Red Hat Identity Management (IdM) proporciona una forma centralizada y unificada de administrar almacenes de identidades, autenticación, políticas y políticas de autorización en un dominio basado en Linux. IdM reduce significativamente la sobrecarga administrativa de administrar diferentes servicios individualmente y usar diferentes herramientas en diferentes máquinas.

IdM es una de las pocas soluciones de software de identidad, políticas y autorización centralizadas que admite:
<br>- Funciones avanzadas de los entornos del sistema operativo Linux
<br>- Unificación de grandes grupos de máquinas Linux
<br>- Integración nativa con Active Directory


<h3><strong>Antes de Red Hat IDM</strong></h3>
<br><strong>Administrar identidades y políticas con varios servidores Linux</strong>
<br>Sin IdM: cada servidor se administra por separado. Todas las contraseñas se guardan en las máquinas locales. El administrador de TI administra a los usuarios en cada máquina, establece las políticas de autenticación y autorización por separado y mantiene las contraseñas locales.

<br><strong>Inicio de sesión único empresarial</strong>
<br>Sin IdM: los usuarios inician sesión en el sistema y se les solicita una contraseña cada vez que acceden a un servicio o aplicación. Estas contraseñas pueden ser diferentes y los usuarios deben recordar qué credencial usar para qué aplicación.

<br><strong>Administrar un entorno mixto de Linux y Windows</strong>
<br>Sin IdM: los sistemas Windows se administran en un bosque de Active Directory, pero los equipos de desarrollo, producción y otros tienen muchos sistemas Linux. Los sistemas Linux están excluidos del entorno de Active Directory.

<h3><strong>Dominio de gestión de identidades</strong></h3>
<br>El dominio de administración de identidad (IdM) consta de un grupo de máquinas que comparten la misma configuración, políticas y almacenes de identidad. Las propiedades compartidas permiten que las máquinas dentro del dominio se conozcan entre sí y funcionen juntas.
Desde la perspectiva de IdM, el dominio incluye los siguientes tipos de máquinas:
<br>- Servidores IdM, que funcionan como controladores de dominio.
<br>- Clientes de IdM, que están inscritos en los servidores.
<br>Los servidores IdM también son clientes IdM inscritos con ellos mismos: las máquinas servidor proporcionan la misma funcionalidad que los clientes.
<br>IdM admite máquinas Red Hat Enterprise Linux como servidores y clientes de IdM.

<h3><strong>Servicios alojados en los servidores IDM</strong></h3>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm101.png?raw=true"></p>




<p><br><a href="home">volver</a></p>

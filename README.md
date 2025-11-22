Este proyecto implementa un sistema modular utilizando Apache Karaf y OSGi. Está compuesto por dos bundles: uno que ofrece un servicio (servicio-vallejo) y otro que lo consume (cliente-vallejo). Ambos funcionan de manera independiente, pero pueden comunicarse entre sí gracias al registro dinámico de servicios que ofrece OSGi.

El objetivo es mostrar cómo se pueden crear componentes desacoplados que pueden iniciarse, detenerse o actualizarse sin afectar al resto del sistema. Esto permite administrar los módulos mientras Karaf sigue funcionando normalmente.

Para compilar el proyecto se utiliza Maven. Desde la raíz del proyecto solo se debe ejecutar:

mvn clean install


Esto genera los archivos .jar de cada bundle en sus carpetas correspondientes.

Para ejecutarlos en Karaf, primero se inicia el contenedor desde la carpeta bin, y luego se instalan los bundles usando su ruta completa. Cada bundle recibe un ID dentro de Karaf, el cual se usa para iniciarlo o detenerlo cuando sea necesario.

Este proyecto fue desarrollado con fines académicos para demostrar modularidad, bajo acoplamiento y manejo dinámico de componentes dentro de un entorno OSGi.

## Requerimientos

Para ejecutar la aplicación final, el usuario deberá tener instalado el servidor Glassfish, así como Java EE 8 Web. 
Se requiere MySQL Server 8.0 o superior (librerías JDBC) para la base de datos.
Se requiere también un navegador como Google Chrome o Firefox.
Versión de Java JDK8.

## Instalación

Para la instalación del software será necesario contar con una computadora para realizar el hosteo. La computadora deberá contar con los requerimientos señalados (JDK 8, navegador Google Chrome o Firefox) y que pueda ejecutar Glassfish.

Se tiene que instalar la base de datos, se recomienda administrar a través de phpMyAdmin, para ello se puede instalar Xampp a través de: https://www.apachefriends.org/es/index.html

Se ejecuta Xampp, se abre el navegador y se abre el localhost/dashboard, se selecciona phpMyAdmin y se importa la base de datos. 

La URL, usuario y contraseña determinados para la base de datos, se modifican en la clase Conexion.java del proyecto, en caso de ser distintos a los asignados.

El puerto en que se debe realizar el hosteo del proyecto es el 8080, y se podrá acceder a través del navegador, en caso de acceso remoto, se debe abrir el puerto para generar la conexión.

### Pruebas manuales
Algunas de las pruebas para probar la funcionalidad son:

| Función de prueba | Dato introducido | Respuesta esperada | 
| ----------------- | ---------------- | -------------------|
| Cálculo de porcentaje de tiempo por pieza | Métrica: 2, Operador: 5 | 0.1 |
| Cálculo de porcentaje de piezas de retrabajo | Métrica: 25, Operador: 30 | 0.2083 |
| Cálculo de porcentaje de piezas completas | Métrica: 50, Operador: 25 | 0.125 |
| Cálculo de porcentaje de piezas de desecho | Métrica: 2, Operador: 3 | 0.1666 |
| Cálculo de porcentaje de bono de empleado | 0.1, 0.2083, 0.125, 0.1666 | 0.60 |
| Cálculo de bono otorgado | 800, 0.60 | 480 |


## Configuración

## Uso

## Contribución

## Roadmap



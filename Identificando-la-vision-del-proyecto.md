## Visión del proyecto El Roble

La aplicación de ventas surge de un proceso de Roble, el cual se conoce como venta de productos en puerta. Actualmente este proceso se realiza con formularios que se son llenados a mano, volviendo el proceso muy tardado en cuanto a entregas administrativas así como el registro de información de los compradores. Se espera que con la aplicación "AppVentas" (la cual se enfoca en la parte del proceso de ventas y supervisión), además de las aplicación "[Cobranza](https://github.com/QuiubApps/App-Cobranza)" siendo parte del proyecto general, logren agilizar el proceso, el registro de las compras y de los clientes que realizan estás compras, mediante formularios digitales que puedan subirse a una aplicación centralizada "[Administrativo]()" para que los administrativos puedan revisar dichos registros.

Esta aplicación reducirá el tiempo en el que la información llega a los administrativos, así como evitar perdida de información necesaria para la toma de decisiones. Los usuarios podrán mantener su pool de formularios para subirlos en cualquier momento con un servicio de internet.

El equipo tomo tiempo para mapear los sintomas y las causas raíz de los dolores del proceso actual experimenta.

## Causas raíz de los problemas de la carga masiva de clientes.

* Los registros al sistema backoffice se realiza de manera manual.
* Se consume mucho tiempo en el proceso.
* Puede haber perdida de información.
* El sopote puede ser tardado.
* Tiempos de respuesta a los clientes tardíos.

## Identificando los interesados claves como parte de la visión

<table>
  <tr>
    <th>Interesados</th>
    <th>Repesentante</th>
    <th>Descripción</th>
    <th>Responsabilidades</th>
  </tr>
  <tr>
    <td>Patrocinador de negocios</td>
    <td>Rodolfo</td>
    <td>El patroinador de negocio que da fondos al proyecto y es una de las personas que tiene la última decisión en cuanto a los issues del proyecto y requerimientos.</td>
    <td>Provee fondos, aprueba los planes de proyecto y las peticiones de cambio.</td>
  </tr>
  <tr>
    <td>Product Owner</td>
    <td>Patrick</td>
    <td>La voz del cliente, repesenta las necesidades de los interesados al equipo.</td>
    <td>Deterina y prioriza el alcance de la solución. Actua como conducto de todos los interesados a clarificar cualquier información necesaria por el equipo.</td>
  </tr>
  <tr>
    <td>Especialista</td>
    <td>Wendy</td>
    <td>Los especialistas usarán el sistema para realizar la carga masiva de clientes.</td>
    <td>El representante del área "Datos maestros" va a participar en las pruebas de usabilidad del nuevo sistema</td>
  </tr>
  <tr>
    <td>Cliente</td>
    <td>TBD</td>
    <td>Los clientes usarán el sistema, para realizar la carga masiva de clientes.</td>
    <td>Quienes juzgarán si la aplicación funcionaría o no.</td>
  </tr>
</table>

## Descripción del producto

El app de ventas y supervición se concentrará en registro de los productos entregados y su ubicación. Tendrá una conexión con el sistema central administrativo con proposito de compartir información de el estatus de los cobros.

### Lista de necesidades y características

* Se necesita que la solución sea fácil de usar y dar soporte.
  * Se realizarán sesiones de capacitación para los usuarios para el uso de la app.
  * Se realizará una guía de uso para los usuarios, por cualquier consulta respecto a la app.
* Se necesita que la solución sea segura y de confianza.
  * Cada usuario tendrá una clave de acceso única.
  * El administrador será el unico capaz de modificar claves desde el sistema administrativo.
* Se necesita que la solución disminuya las fugas de información.
  * Toda información será guardada para poder ser enviada al sistema central administrativo.
* Se necesita que la solución disminuya las perdidas de mercacía.
  * El app mantendrá un registro de los productos que se han entregado, así como la ubicación en donde se entregó la mercancía.
  * El app podrá enviar esta información mediante un servicio al sistema central.
* Se necesita que el proceso sea más rápido de lo que usualmente es.
  * El app de cobranza podrá utilizar la camará del dispositvo para realizar fotos.
  * Las fotos que se capturen en el app podrán ser enviadas mediante un servicio al sistema central.
* Se necesita que un supervisor pueda realizar una revisión antes de ser enviada al sistema central.
  * Se generará un rol "Supervisor" con caracteristicas para ver un listado de las ventas sin supervisar.
  * El "Supervisor" podrá aceptar o recharzar ventas según sea su criterio.
  * El "Supervisor" podrá modificar y/o complementar las ventas que consideré necesarias.

## Limitaciones

<table>
  <tr>
    <th></th>
    <th>Limitación</th>
  </tr>
  <tr>
    <td>CON1</td>
    <td>El sistema debe ser desarrollado en arquitecturas de .NET.</td>
  </tr>
</table>

## Criterios de aceptamiento

<table>
  <tr>
    <th>ID</th>
    <th>Criterio de aceptamiento</th>
  </tr>
  <tr>
    <td>AC1</td>
    <td>Cada historia de usuario no tendrá prioridad 1 (Urgente) ni 2 (Alta). (Considerando los pendientes mencionados en el archivo "Pendientes El Roble.docx" con este nivel de prioridad).</td>
  </tr>
</table>

## Requerimientos Visualizados.

La sección de requerimientos se pueden revisar en la sección [issues](https://github.com/adael2/el-roble/issues) levantados.

## Arquitectura Visualizada

![Arquitectura](https://user-images.githubusercontent.com/77755683/128092124-da871a75-1a7c-4680-9376-ec55c080837c.jpeg)

## Plan de Liberación

<img width="915" alt="2" src="https://user-images.githubusercontent.com/77755683/128092158-48804182-cf7b-4725-8567-fdaf4189b7e9.PNG">

### Estimación

La estimación la puedes visualizar en cada [issue](https://github.com/adael2/el-roble/issues).

### Identificando los riesgos iniciales

<table>
  <tr>
    <th>Riesgo</th>
    <th>Probabilidad (%)</th>
    <th>Impacto (1 -10)</th>
    <th>Magnitud</th>
  </tr>
  <tr>
    <td>El entendimiento del proyecto no sea el correcto.</td>
    <td>40%</td>
    <td>6</td>
    <td>7</td>
  </tr>
  <tr>
    <td>El involucramiento de los participantes e interesados no sea el adecuado.</td>
    <td>40%</td>
    <td>6</td>
    <td>7</td>
  </tr>
  <tr>
    <td>La curpa de aprendizaje en las tecnologías seleccionadas.</td>
    <td>80%</td>
    <td>5</td>
    <td>7</td>
  </tr>
</table>
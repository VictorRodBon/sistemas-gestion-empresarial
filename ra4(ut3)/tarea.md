# PRACTICA RA4

## Primer acceso a Odoo
1. La base de datos será **crm-XX** y la dirección de correo del administrador será **admin@canaveral-XX.sge**.
2. Anota la *master pasword* así como la contraseña del administrador.
3. Configura Español/España.
4. Habilita el uso de **datos de prueba**.

![Creacion base de datos](./fotos/casa/001.png)


## Instalación de módulos
1. Instalamos el módulo CRM y lo configuramos de la forma que sea necesaria. Justifica tu respuesta.
![Instalación modulo crm](./fotos/Selección_004.png)
2. Instalamos otros módulos necesarios para poder realizar todos los pasos de la práctica (topónimos). Los configuramos de la manera necesaria. Justifica tus respuestas.
![Creacion base de datos](./fotos/Selección_017.png)
![Creacion base de datos](./fotos/Selección_018.png)
![Creacion base de datos](./fotos/Selección_019.png)
![Creacion base de datos](./fotos/Selección_020.png)
![Creacion base de datos](./fotos/Selección_021.png)
![Creacion base de datos](./fotos/Selección_022.png)
![Creacion base de datos](./fotos/Selección_023.png)
![Creacion base de datos](./fotos/casa/004.png)

## Composición de los equipos de ventas
1. Creamos dos equipos de ventas nuevos:
   1. Equipo de preventa, encargado de generar leads.
   ![Creacion base de datos](./fotos/Selección_015.png)

   2. Equipo de ventas, encargado de gestionar el flujo de CRM y presupuestos.
   ![Creacion base de datos](./fotos/Selección_011.png)

2. El administrador será miembro de ambos equipos y lider del equipo de ventas. (Configurar pertenecer a varios grupos).
![Permitir pertenencia a varios grupos](./fotos/Selección_016.png)
![Asignar el usuario administrador al eqiupo de ventas](./fotos/Selección_013.png)
![Asignar el usuario administrador al equipo de preventas](./fotos/Selección_015.png)
1. Un nuevo usuario **comercial-XX** con el email **comercial-XX@canaveral.sge** será miembro y líder del equipo de preventa.
![Crear nuevo usuario](./fotos/Selección_007.png)
![Asignar el usuario comercial al equipo de preventas](./fotos/Selección_015.png)


## Generación de las iniciativas
El fichero ```LeadOportunidad (crm.lead) .csv``` contiene datos de centros educativos de la Región de Murcia en los que se imparten enseñanzas de Ciclos Formativos de Grado Superiro. Se trata de un fichero CSV codificado en **UTF-8**, con valores separados por comas en el que la primera fila son sus encabezados.

1. El fichero ha sido generado por un sistema externo y viene perparado para poder ser usado en Odoo excepto por el campo con etiqueta ```Imagen URL```, que no viene en el modelo de datos relativo a iniciativas de CRM y sonsidera crear en el modelo un campo personalizado llamado ```x_url_imagen```, con etiqueta ```ImagenURL``` y de tipo Carácter.
  1. Entramos en ```Tecnico > Estructura de la base de datos > Campos```
   ![Tecnico > Estructura de la base de datos > Campos](./fotos/casa/005.png)
  2. Añadimos el campo nuevo
   ![Tecnico > Estructura de la base de datos > Campos](./fotos/casa/006.png)
   ![Datos del campo](./fotos/casa/0057.png)
2. Una vez hecho, podremos importar el fichero csv con las nuevas iniciativas.

### Importar los datos
En la pantalla correpondiente al listado de iniciativas/leads, debes hacer lo siguiente:
1. Ir a menú acciones (rueda de engranajes)
   ![Indicamos que queremos importar un nuevo archivo](./fotos/casa/008.png)
2. Pulsar importar archivo
   ![Indicamos que queremos importar un nuevo archivo](./fotos/casa/009.png)
3. Pulsar subir archivo
   ![Indicamos que queremos subir un fichero con los datos](./fotos/casa/010.png)
4. Seleccionar el fichero
   ![Indicamos el fichero que contiene los datos](./fotos/casa/011.png)
5. Pulsar importar

## Personalización del módulo CRM
1. Además de haber incorporado un nuevo campo personalizado en el modelo de datos de iniciativas, crearemos un campo personalizado ```x_city_sanitized```, con etiqueta ```Ciudad``` y de tipo Carácter. El campo será de sólo lectura, no almacenado y se calculará a partir del vampo base ```city```, de modo que el valor calculado será el resultado de convertir ```city``` a minúsculas, excepto la primera letra de cada palabra, que estará en mayúsculas.
   ![Creamos el campo x_city_sanitized](./fotos/casa/012.png)
2. Se deben incorporar los nuevos **campos personalizados** en las vistas de listado (tree) del menú **CRM > Leads** y kanban del menú **CRM > Ventas > Mi flujo**. Configura el campo ```x_url_imagen``` con el atributo ```widget="image_url"```. En la vista listado (tree), queremos que el campo ```x_url_imagen``` pueda ser ocultado por el usuario.
   1. Incorporamos los campos en las vistas de listado:
   ![Editamos los campos en las vistas de listado](./fotos/casa/013.png)
   ![Añadimos los campos en las vistas de listado](./fotos/casa/014.png)
   ![Comprobamos las vistas de listado](./fotos/casa/015.png)
   2. Oncorporamos los campos en las vistas de kanban:
   ![Editamos los campos en las vistas de kanban](./fotos/casa/016.png)
   ![Añadimos los campos en las vistas de kanban](./fotos/casa/017.png)
3. El campo ```x_url_imagen``` también se incluirá en la vista **formulario** de iniciativas, de manera que se pueda visualizar y editar en una nueva pestaña, "Imágenes" situada antes de "Notas internas", con un aspecto como el siguiente:
![Imagen de ejemplo](./fotos/canvas.png)

![paso 1](./fotos/casa/018.png)
![paso 2](./fotos/casa/019.png)

## Configuración del flujo de CRM
1. Crearemos dos nuevas etapas:
   ![crear nueva etapa](./fotos/casa/020.png)
   ![etapas creadas](./fotos/casa/021.png)
   Instalamos el modulo ```Reglas de automatización```.
   ![crear nueva etapa](./fotos/casa/022.png)
   Creamos una nueva Actividad programada para cada nueva etapa
   ![crear nueva etapa](./fotos/casa/023.png)
   1. **Solvencia:** entre las capas de Calificación y Propuesta con una probabilidad del 35%.
   ![crear actividad programada](./fotos/casa/024.png)
   ![Ver nueva actividad programada](./fotos/casa/025.png)
   
   2. **Negociación:** que estará entre Propuesta y Ganada con una probabilidad del 75%.
   ![crear actividad programada](./fotos/casa/026.png)
   ![ver nueva actividad programada](./fotos/casa/027.png)
   
![ver actividades programadas](./fotos/casa/028.png)

2. El equipo de preventa gestionará las etapas iniciales y no podrá gestionar las etapas de Negociación y Ganado. 
3. El equipo de Ventas gestionará solamente las etapas de Negociación y Ganado.
4. Se valorará que la probabilidad de las opertunidades en las etapas de Solvencia y Negociación cambie automáticamente al cambiar de estado.

## Gestión de una opertunidad
1. Paso 1:
   1. Un potencial cliente de vuestra elección está interesado en que le proporcionesmos 125 sillas.
   2. Promocionamos la iniciativa a oportunidad y le damos un nombre descriptivo.
2. Paso 2:
   1. Planificamos una llamada para dentro de dos días para concretar la iniciativa.
   2. Tras producirse la llamada, calculamos que se podrían ganar 3.500€.
   3. Posteriormente pasamos la oportunidad a la etapa de calificación y nos aseguramos que hemos calificado bien los 3.000€.
   4. Posteriormente la pasa a la etapa de solvencia.
   5. Tras un supuesto informe favorable por parte del departamento financiero, pomociona la oportunidad a la etapa de Propuesta.
3. Paso 3:
   1. Creamos un nuevo presupuesto, creando un nuevo cliente a partir de los datos de contacto de la oportunidad.
   2. Enviamos el presupuesto por correo electrónico (Puedes consultar la recepción del correo accediendo a [http://localhost:8082/](http://localhost:8082/)). 

## Inteligencia artivifial
1. ¿Qué mejora crees que puede proporcionar el uso de inteligencia artificial en el módulo de CRM?
2. ¿Ha dado o va a dar Odoo algún paso addelante en este área? ¿Con qué funcionalidades y en qué versión?
3. Si nuestro actual cliente estuviera limitado a mantener su instalación de Odoo 17, ¿qué opción/es se le pueden sugerir para conectar su CRM a ChatGPT?
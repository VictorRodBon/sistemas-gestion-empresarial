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
![Creacion base de datos](./fotos/Selección_016.png)  
1. Un nuevo usuario **comercial-XX** con el email **comercial-XX@canaveral.sge** será miembro y líder del equipo de preventa.
![Creacion base de datos](./fotos/Selección_007.png)

## Generación de las iniciativas
El fichero ```LeadOportunidad (crm.lead) .csv``` contiene datos de centros educativos de la Región de Murcia en los que se imparten enseñanzas de Ciclos Formativos de Grado Superiro. Se trata de un fichero CSV codificado en **UTF-8**, con valores separados por comas en el que la primera fila son sus encabezados.

1. El fichero ha sido generado por un sistema externo y viene perparado para poder ser usado en Odoo excepto por el campo con etiqueta ```Imagen URL```, que no viene en el modelo de datos relativo a iniciativas de CRM y sonsidera crear en el modelo un campo personalizado llamado ```x_url_imagen```, con etiqueta ```ImagenURL``` y de tipo Carácter.
  1. Entramos en 
2. Una vez hecho, podremos importar el fichero csv con las nuevas iniciativas.

### Importar los datos
En la pantalla correpondiente al listado de iniciativas/leads, debes hacer lo siguiente:
1. Ir a menú acciones (rueda de engranajes)
2. Pulsar importar archivo
3. Pulsar subir archivo
4. Seleccionar el fichero
5. Pulsar importar

## Personalización del módulo CRM
1. Además de haber incorporado un nuevo campo personalizado en el modelo de datos de iniciativas, crearemos un campo personalizado ```x_city_sanitizez```, con etiqueta ```Ciudad``` y de tipo Carácter. El campo será de sólo lectura, no almacenado y se calculará a partir del vampo base ```city```, de modo que el valor calculado será el resultado de convertir ```city``` a minúsculas, excepto la primera letra de cada palabra, que estará en mayúsculas.
2. Se deben incorporar los nuevos **campos personalizados** en las vistas de listado (tree) del menú **CRM > Leads** y kanban del menú **CRM > Ventas > Mi flujo**. Configura el campo ```x_url_imagen``` con el atributo ```widget="image_url"```. En la vista listado (tree), queremos que el campo ```x_url_imagen``` pueda ser ocultado por el usuario.
3. El campo ```x_utl_imagen``` también se incluirá en la vista **formulario** de iniciativas, de manera que se pueda visualizar y editar en una nueva pestaña, "Imágenes" situada antes de "Notas internas", con un aspecto como el siguiente:
![Creacion base de datos](./fotos/canvas.png)

## Configuración del flujo de CRM
1. Crearemos dos nuevas etapas:
   1. **Solvencia:** entre las capas de Calificación y Propuesta con una rpobabilidad del 35%.
   2. **Negociación:** que estará entre Propuesta y Ganada con una probabilidad del 75%.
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
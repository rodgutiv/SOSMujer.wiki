# Descripción

La app móvil fue diseñada pensando en el creciente problema de violencia de género. Provee una herramienta para que mujeres en situaciones de peligro y/o emergencia puedan enviar una alarma a Policía Municipal por medio de su teléfono celular, de forma que se les brinde una atención inmediata y oportuna.

# Funcionamiento

La aplicación permite realizar un registro, en el cual se insertarán los siguientes datos:

* Nombre de la persona
* Teléfono celular
* Domicilio Particular
* Teléfono de Emergencia

La funcionalidad de logeo es única (únicamente requiere hacer login la primer vez, hasta cerrar sesión).

Posterior a ésto, la aplicación se abre y comienza a ejecutarse. Durante el tiempo que la sesión del usuario permanezca abierta, la aplicación monitorea, en segundo plano, la actividad del celular en espera de que ocurra una alarma, ya sea a través del botón lógico en la pantalla, o por medio de la funcionalidad "agitar". La funcionalidad agitar funciona utilizando el sensor "acelerómetro" del celular, el cual permite detectar cambios y movimientos bruscos del mismo. 

Es importante mencionar que la funcionalidad "agitar" funciona incluso teniendo el celular en estado de bloqueo, ejecutándose la aplicación en segundo plano.

Para cancelar una alerta enviada, se debe acceder al apartado "Cancelar alerta", el cual comunica a la aplicación central de control que se ha resuelto la situación. 

Se prevee que si se cierra la aplicación, y se tenía una alerta previamente dada sin resolver, se comunicará un cierre inesperado a la aplicación central de control, de forma que se aplicará una política dada por Policía Municipal para atender dicha eventualidad.

# Tecnologías utilizadas para su desarrollo

* NodeJS
* Codova
* HTML5
* Javascript
* JQuery
* CSS


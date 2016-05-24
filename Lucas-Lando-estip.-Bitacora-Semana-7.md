Esta semana se implemento la User Story de Ventas. La misma consiste en registrar las ventas del sistema.
Una venta tiene 4 estados: Pedido / En preparacion / Finalizado / Entregado. 
Para esta etapa, las ventas creadas siempre estan en estado "Pedido".
Las ventas consisten en una lista de productos, una fecha y hora de entrega, y un cliente quien fue el que realizo el pedido.

Desde la interface grafica se decidio implementar un ABM de ventas donde se encuentran los siguientes componentes:

Un formulario para alta de ventas, con un datepicker y timepicker de Angular UI, y combos para elegir cliente y productos. Los productos elegidos se acumulan en una lista, la cual sumariza el precio total de la venta como la suma de todos los productos elegidos.
La adicion de los componentes datepicker y timepicker presento algunas dificultades por incompatibilidad de versiones de librerias de Angular, pero fue resuelto cuando el problema fue detectado.



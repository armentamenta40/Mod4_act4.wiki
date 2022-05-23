En este proyecto tenemos 2 códigos act5.py y act5_2.py donde el act5_2.py es nuestro codigo principal y el encargado de llamar al otro.

El act5.py es el encargado de transformar nuesto programa de QT Designe a codigo python mediante la clase  "Ui_MainWindow(object):" que se encarga de asignarle nombre a los componentes , geometria y ubicacion de donde van a ir en la ventana principal.

El act5_2.py se encarga de darle instrucciones a los botones y realiza las operaciones que le solicitamos, siendo nuestra linea 17: "self.pushButton.clicked.connect(self.actualizar)"  la encargada de asignarle una accion a la hora de presionar el botón , donde posteriormente en la linea 19 defininmos la funcion actualizar para empezar con las intrucciones:

-linea 20-22 le asignamos nombre y convertimos en variables a las lineas de texto 

-linea 24-26 es la encargada de generar elarchivo de texto mediante la informacion dada en las lineas de texto

-linea 28-36 en esta seccion mediante dos for analizamos la dimension de la frase y sacamos las vocales y las consonates

-linea 38-39 asignamos el valor del numero de consonantes y vocales o dos lineas de texto para que impriman los resultados
# Swing - JFrame Java Interfaces. ( Marcos / Frames ).

 En la antigua versión en Java 1.0, venia un paquete el java.awt (Abstract Window Toolkit). En este se contenían las clases necesarias para la construcción de interfaces. Estas clases delegaban el comportamiento y la creación de la interfaces al sistema operativo huésped (es decir al sistema operativo donde se este ejecutando el programa). Lo que ocurría con las clases, al ejecutarse bajo según que sistema operativo, cada una tenía un comportamiento diferente.
 Al no saber cual iba a ser el comportamiento de nuestra aplicación fuera del sistema operativo en el que la probamos, conllevaba que no se cumpliera el lema en el que se basa Java (Write once, run anywhere) -> Escríbe tú programa una vez, ejecútalo donde quieras. 
  Por lo que se decidió, que no se podía dejar el comportamiento de nuestra aplicación al S.O huesped. Es aquí donde aparece el paquete Swing.

## ¿Que es javax.swing?
  Es el paquete que contiene las clases necesarias para hacer las interfaces, aparece en la versión Java 1.2.
  Este paquete hereda algunas clases del paquete AWT y tiene muchas similitudes, pero a diferencia de este, no deja el comportamiento de la interfaces al S.O donde se ejecute la misma, así cumple con el lema Java ( Write once, run anywhere ).
  Así mismo el paquete, como nombro con anterioridad. Contiene clases necesarias para la creación de interfaces. 
  Por ejemplo JFrame, que a su vez hereda de la clase Frame, que está contenida en el paquete java.awt que a su vez por la gerarquía de herencia, hereda de otras clases conteniendo cientos de métodos. 
  Un apunte sobre el nombre del paquete javax.swing (este contiene una x (javax), esto significa que es eXtendido y hereda de otro a su vez. En este caso java.awt).
  Un apunte sobre las clases contenidas en este paquete ( javax.swing ), la mayoría empiezan por J:
  - JButton
  - JFrame
  - ect...

![Esquema bloque javax.swing](C:\Users\jorge\Desktop\swing.PNG)

Creando Frames (Marcos).
  A la hora de crear un frame (marco-ventana), se necesita tener en cuenta varias cosas.
1. Nacen invisibles (por lo que debemos con el método `setVisible(bolean (true | false) )` hacerla visible.
2. Nacen con un tamaño inútil, es decir (width 0px y height 0px). Por lo que debemos asignar un tamaño con el método `setSize( int heigth, int width )` (En este punto consultar la clase Toolkit del paquete java.awt.
3. Debemos asignar una orden, para que a la hora de cerrar nuestra ventana sepa que hacer nuestro programa.









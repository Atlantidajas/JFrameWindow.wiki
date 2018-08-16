# Swing - JFrame Java Interfaces. ( Marcos / Frames ).

 En la antigua versión en Java 1.0, venia un paquete el java.awt (Abstract Window Toolkit). En este se contenían las clases necesarias para la construcción de interfaces. Estas clases delegaban el comportamiento y la creación de la interfaces al sistema operativo huésped (es decir al sistema operativo donde se este ejecutando el programa). Lo que ocurría con las clases, al ejecutarse bajo según que sistema operativo, cada una tenía un comportamiento diferente.
 Al no saber cual iba a ser el comportamiento de nuestra aplicación fuera del sistema operativo en el que la probamos, conllevaba que no se cumpliera el lema en el que se basa Java (Write once, run anywhere) -> Escríbe tú programa una vez, ejecútalo donde quieras. 
  Por lo que se decidió, que no se podía dejar el comportamiento de nuestra aplicación al S.O huesped. Es aquí donde aparece el paquete Swing.

## ¿Que es javax.swing?
  Es el paquete que contiene las clases necesarias para hacer las interfaces, aparece en la versión Java 1.2.
  Este paquete hereda algunas clases del paquete AWT y tiene muchas similitudes, pero a diferencia de este, no deja el comportamiento de la interfaces al S.O donde se ejecute la misma, así cumple con el lema Java ( Write once, run anywhere ).
  Así mismo el paquete, como nombro con anterioridad, contiene clases necesarias para la creación de interfaces. 
  Por ejemplo JFrame, que a su vez hereda de la clase Frame, que está contenida en el paquete java.awt que a su vez por la gerarquía de herencia, hereda de otras clases conteniendo cientos de métodos. 
  Un apunte sobre el nombre del paquete javax.swing (este contiene una x (javax), esto significa que es eXtendido y hereda de otro a su vez. En este caso java.awt).
  Un apunte sobre las clases contenidas en este paquete ( javax.swing ), la mayoría empiezan por J:
  - JButton
  - JFrame
  - ect...

![Esquema bloque javax.swing](C:\Users\jorge\Desktop\swing.PNG)

## Creando Frames (Marcos).

## Constructores:
  * JFrame();
  * JFrame( String title )

## A la hora de crear un frame (marco-ventana), se necesita tener en cuenta varias cosas:
  * Nacen invisibles (por lo que debemos con el método `setVisible(bolean (true | false) )` hacerla visible.
  * Nacen con un tamaño inútil, es decir (width 0px y height 0px). Por lo que debemos asignar un tamaño con el método 
   `setSize( int heigth, int width )` (En este punto consultar la clase Toolkit del paquete java.awt.
  * Debemos asignar una orden, para que a la hora de cerrar nuestra ventana sepa que hacer nuestro programa.

## Acciones de cierre
  * JFrame.EXIT_ON_CLOSE: Abandona aplicación.
  * JFrame.DISPOSE_ON_CLOSE: Libera los recursos asociados a la ventana.
  * JFrame.DO_NOTHING_ON_CLOSE: No hace nada.
  * JFrame.HIDE_ON_CLOSE: Cierra la ventana, sin liberar sus recursos.

ejemplo de creación de ventana:
    
    JFrame windowShows1 = new JFrame('Ventana de prueba');
    windowShows1 .setVisible( true );
    windowShows1.setSize( 400,300 );
    windowShows1.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

## Componentes de una ventana
* JLabel (Etiqueta).
* JButton (Uinput Button).
* JTextField (Input texto).
* JRadioButton (Input radio).
* JCheckBox (input checkbox).


    











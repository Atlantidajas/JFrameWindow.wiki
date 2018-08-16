# Clase JFrames (Marcos).

## Herencia de la JFrame:
  * java.lang.[Object](https://github.com/Atlantidajas/JFrameWindow/wiki/Object)
  * java.awt.[Component](https://github.com/Atlantidajas/JFrameWindow/wiki/Component)
  * java.awt.[Container](https://github.com/Atlantidajas/JFrameWindow/wiki/Container)
  * java.awt.[Window](https://github.com/Atlantidajas/JFrameWindow/wiki/Window)
  * java.awt.[Frame](https://github.com/Atlantidajas/JFrameWindow/wiki/Frame)
  * javax.swing.[JFrame](https://github.com/Atlantidajas/JFrameWindow/wiki/JFrame)

## Constructores:
  * JFrame();
  * JFrame( String title )

## Métodos:
  * `setTitle(String títuloVentana)`
  * `setSize(int anchoMarco, int altoMarco)`
  * `setResizable(boolean true)` //Se puede redimencionar marco
>   * `setDefaultCloseOperation(
>                               - `JFrame.EXIT_ON_CLOSE`: Abandona aplicación.
>                               - `JFrame.DISPOSE_ON_CLOSE`: Libera los recursos asociados a la ventana.
>                               - `JFrame.DO_NOTHING_ON_CLOSE`: No hace nada.
>                               - `JFrame.HIDE_ON_CLOSE`: Cierra la ventana, sin liberar sus recursos.
>                               );`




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
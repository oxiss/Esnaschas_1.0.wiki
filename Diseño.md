## 1. Colores

Los colores de la aplicación se han escogido a través de la página web [Material Design Color](https://www.materialpalette.com/orange/light-green). 

Como color principal se ha escogido #F57C00 (Naranja)

Como color de acento se ha escogido #8BC34A (Verde luminoso)

## 2. Fondo de pantalla

Los fondos de pantalla de toda la aplicación han sido diseñados completamente por el equipo de desarrollo. Se ha utilizado Photoshop para diseñarlos. Consisten basicamente en una capa naranja con una imagen inferior (imagen de un limon repetida varias veces) y el titulo de la aplicacion o la funcionalidad en la parte superior.

El estilo de letra utilizado para los titulos y subtitulos y que da personalidad a la aplicacion es AmaticSC-Regular.

## 3. Boton de login

El boton de Login es un añadido, realizado por el usuario de GitHub "dmytrodanylyk".
Para integrarlo con la aplicacion, hay que hacer un añadido en el manifest de la aplicacion.

```
dependencies {
    compile 'com.github.dmytrodanylyk.circular-progress-button:library:1.1.3'
}
```

Posteriormente, debemos añadirlo a nuestro Layout

```
<com.dd.CircularProgressButton
    android:id="@+id/btnWithText"
    android:layout_width="196dp"
    android:layout_height="64dp"
    android:layout_marginTop="16dp"
    android:textColor="@color/white"
    android:textSize="18sp"
    app:cpb_textComplete="@string/Complete"
    app:cpb_textError="@string/Error"
    app:cpb_textIdle="@string/Upload" />
```

Para pasar entre los diferentes estados del botón se puede utilizar el método

```
CircularProgressButton.setProgress(int value)
```

Siendo 0 el valor normal, 1-99 el valor de carga, 100 el valor completo y -1 el valor de error

## 4. Diseño de pantallas

![Diseño de pantallas](http://i.imgur.com/FMRm8l6.jpg?1).
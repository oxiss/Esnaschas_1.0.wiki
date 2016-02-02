El login de la aplicación se ha llevado a cabo con las herramientas que facilita la web Parse.com

1. Splash.Java --> La variable SPLASH_SCREEN_DELAY nos marca los milisegundos que el splash se encuentra activo


`private static final long SPLASH_SCREEN_DELAY = 3000;`


1. MainActivity.Java --> En primer lugar comprueba si estamos logueados en Parse. En caso negativo, nos manda a la pantalla de login

```ParseUser currentUser = ParseUser.getCurrentUser();
        if (currentUser != null) {
        }
        else{
            Intent intent = new Intent(this, LoginActivity.class);
            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
            startActivity(intent);
        }
```

Se realiza un intent para volver a login sin posibilidad de volver atrás

1. Login

En el login de la aplicacion se hace una comprobacion en varias fases. "Parse.com" comprueba que el usuario y la contraseña sean reales. También comprueba mediante la clase ParseException que los campos estén rellenos y que el email sea correcto (esté bien formado). En nuestro caso añadimos la comprobacion doble de que todos los campos estén rellenos para mostrar un mensaje de error en caso contrario



`if (tUsr.trim().isEmpty()|tPass.trim().isEmpty()) {`
            `circularButton1.setProgress(-1);`
            `esperar(circularButton1);`
            `builder.setMessage(message);`
            `builder.setTitle(errortittle);`
            `builder.setPositiveButton(android.R.string.ok, null);`
            `builder.setIcon(android.R.drawable.ic_dialog_alert);`

            `AlertDialog dialog = builder.create();`
            `dialog.show();`
        `}`



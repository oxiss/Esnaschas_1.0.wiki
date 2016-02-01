El login de la aplicación se ha llevado a cabo con las herramientas que facilita la web Parse.com

1 Splash.Java --> La variable SPLASH_SCREEN_DELAY nos marca los milisegundos que el splash se encuentra activo


`private static final long SPLASH_SCREEN_DELAY = 3000;`


2 MainActivity.Java --> En primer lugar comprueba si estamos logueados en Parse. En caso negativo, nos manda a la pantalla de login

`ParseUser currentUser = ParseUser.getCurrentUser();
        if (currentUser != null) {
        }
        else{
            Intent intent = new Intent(this, LoginActivity.class);
            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
            startActivity(intent);
        }`

Se realiza un intent para volver a login sin posibilidad de volver atrás
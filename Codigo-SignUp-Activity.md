##1 Metodo onSend(): 

En este método se realiza la comprobacion de que todos los campos están completos. Una vez se comprueba que los campos están listos, se llama al metodo SignUp();

##2 Método SignUp(): 

Llama al metodo done() de Parse

a. En caso de que el Logueo sea correcto, se inicia un intent que lleva a MainActivity

b. En caso de error, se establecen varios mensajes de error personalizados en funcion del error ocurrido

Para ver los códigos de error de Parse, puede consultarse: [Codigos de error en Parse (https://parse.com/docs/android/api/constant-values.html#com.parse.ParseException.ACCOUNT_ALREADY_LINKED) 

Por ejemplo, tratamos el error "El usuario o email ya existen" de la siguiente forma

```if (e.getCode() ==  203){
                        Toast toast1 = Toast.makeText(getApplicationContext(),"El usuario o email ya existen", Toast.LENGTH_SHORT);
                        toast1.show();
                    }```


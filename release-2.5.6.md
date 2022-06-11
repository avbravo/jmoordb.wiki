release -2.5.4
implementa encriptación mediante blake3

JmoordbBlake3.encripter(String textToEncripter, Integer... numberOfBytes)


String encriptado = JmoordbBlake3.encripter("Hola mundo"); //256

String encriptado256 = JmoordbBlake3.encripter("Hola mundo",256); //256 bytes

String encriptado128 = JmoordbBlake3.encripter("Hola mundo",128); //128 bytes
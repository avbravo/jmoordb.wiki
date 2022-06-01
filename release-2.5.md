# Release 2.5
  - Soporte para MongoDB Java Driver 4.0+
   - Ya no necesitas usar la clase JmoordbConection
```
//            JmoordbConnection jmc = new JmoordbConnection.Builder()
//                    .withSecurity(false)
//                    .withDatabase("basededato")
//                    .withHost("locahost")
//                    .withPort(27017)
//                    .withUsername("")
//                    .withPassword("")
//                    .withUri("")
//                    .build();

```

   - En su lugar se integro Microprofile Config
     Define el uri de conexion mongodb.uri en el archivo microprofile-config.properties
```
Atlas
mongodb.uri=mongodb+srv://user:password@mogodbAtlas

Local

mongodb.uri=mongodb://localhost:27017
```
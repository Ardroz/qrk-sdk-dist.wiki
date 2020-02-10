Verificar disponibilidad de usuario
======

> Debido a que estas funciones estan disponibles sin haber creado la instancia de Qrk es importante que se envie el domain como parámetro en cada llamada, por default apunta a producción.

- [mailAvailable](verificar-disponibilidad-usuario#mailAvailable-)

#### **mailAvailable( )**

Envia un correo para verificar su disponibilidad.

> Parámetros

> {

>   "email": String

> }

```javascript
qrk.mailAvailable({
  email: "USER_EMAIL",
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```
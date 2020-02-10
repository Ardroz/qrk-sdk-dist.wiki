Crear un usuario
======

- [userCreate](crear_usuario#usercreate-)

#### **userCreate( )**

Crear una cuenta de QRK.

> Parámetros

> {

>  "address": String

>  "birthday": String

>  "email": String

>  "name": String

>  "lastname": String

>  "lastname2": String

>  "sex": String

>  "password": String

>  "phone": String

>  "state": String

>  "type": String

>  "zipcode": String

>  "code": String (código de promoción)

> }

```javascript
qrk.userCreate({
  address: "ADDRESS",
  birthday: "BIRTHDAY",
  email: "EMAIL",
  name: "NAME",
  lastname: "LASTNAME",
  lastname2: "LASTNAME2",
  sex: "SEX",
  password: "PASSWORD",
  phone: "PHONE",
  state: "STATE",
  type: "TYPE",
  zipcode: "ZIPCODE",
  // Código de promoción
  code: "CODE",
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```

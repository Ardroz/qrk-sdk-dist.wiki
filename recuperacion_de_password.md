Recuperación de contraseña
======

> Debido a que estas funciones estan disponibles sin haber creado la instancia de Qrk es importante que se envie el domain como parámetro en cada llamada, por default apunta a producción.

- [recoverPassword](recuperacion_de_password#recoverpassword-)
- [recoverPasswordActivate](recuperacion_de_password#recoverpasswordactivate-)

#### **recoverPassword( )**

Envia un correo para recuperar la contraseña.

> Parámetros

> {

>   "email": String

> }

```javascript
qrk.recoverPassword({
  email: "USER_EMAIL",
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```

#### **recoverPasswordActivate( )**

Válida una recuperación de contraseña y la cambia por la nueva.

> Parámetros

> {

>   "email": String

>   "code": String

>   "password": String

> }

```javascript
qrk.recoverPasswordActivate({
  email: 'USER_EMAIL',
  code: 'CODE',
  password: 'PASSWORD',
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```
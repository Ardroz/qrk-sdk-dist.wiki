Login
======

- [login](login#login-)
- [loginFacebook](login#loginFacebook-)

#### **login( )**

Inicio de sesión con email y contraseña.

> Parámetros

> {

>   "email": String

>   "password": String

> }

```javascript
qrk.login({
  "email": "CORREO",
  "password": "PASS",
  "domain": "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (result) {
    console.log(result);
  })
  .catch(function (error) {
    console.log(error);
  });
```

#### **loginFacebook( )**

Inicio de sesión con un token de facebook.

> Parámetros

> {

>   "email": String

>   "token": String

> }

```javascript
qrk.loginFacebook({
  "email": "CORREO",
  "token": "TOKEN",
  "domain": "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (result) {
    console.log(result);
  })
  .catch(function (error) {
    console.log(error);
  });
```

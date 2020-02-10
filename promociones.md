Promociones
======

- [userPromotionsGet](promociones#userpromotionsget-)
- [userPromotionsAdd](promociones#userpromotionsadd-)

#### **userPromotionsGet( )**

Obtener la lista de promociones activas del usuario.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userPromotionsGet({
  user: "USER_ID"
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```

#### **userPromotionsAdd( )**

Agregar un código de promoción a un usuario.

> Parámetros

> {

>   "user": String

>   "code": String

> }

```javascript
qrk.userPromotionsAdd({
  user: 'USER_ID',
  code: 'CODE'
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```
Tarjetas de crédito/débito
======

- [userCardsGet](Metodos_de_pago#usercardsget-)
- [userCardsCreate](Metodos_de_pago#usercardscreate-)
- [userCardsRemove](Metodos_de_pago#usercardsremove-)
- [userCardsSetDefault](Metodos_de_pago#usercardssetdefault-)

#### **userCardsGet( )**

Regresa la lista de las tarjetas asociadas un usuario.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userCardsGet({
  user: "USER_ID"
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```

#### **userCardsCreate( )**

Agrega una tarjeta al usuario usando el token de la tarjeta via Conekta.

> Parámetros

> {

>   "user": String

>   "token": String

> }

```javascript
qrk.userCardsCreate({
  user: "USER_ID",
  token: "CONEKTA_TOKEN"
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```

#### **userCardsRemove( )**

Quitar una tarjeta al usuario.

> Parámetros

> {

>   "user": String

>   "card": String

> }

```javascript
qrk.userCardsRemove({
  user: "USER_ID",
  card: "CARD_ID"
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```

#### **userCardsSetDefault ( )**

Definir una tarjeta como la default para hacer cargos.

> Parámetros

> {

>   "user": String

>   "card": String

> }

```javascript
qrk.userCardsSetDefault({
  user: "USER_ID",
  card: "CARD_ID"
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```
---

Recargas con OXXO
======

- [oxxoRechargeCreate](Metodos_de_pago#oxxorechargecreate-)
- [oxxoRechargeRemove](Metodos_de_pago#oxxorechargeremove-)

#### **oxxoRechargeCreate ( )**

Crear una recarga en OXXO.

> Parámetros

> {

>   "user": String

>   "amount": Number

> }

```javascript
qrk.oxxoRechargeCreate({
  user: "USER_ID",
  amount: NUMBER
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```

#### **oxxoRechargeRemove ( )**

Eliminar una recarga en OXXO.

> Parámetros

> {

>   "user": String

>   "recharge": String

> }

```javascript
qrk.oxxoRechargeRemove({
  user: "USER_ID",
  amount: "RECHARGE_ID"
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```
Usuario
======

- [userGet](Usuario#userget-)
- [userUpdate](Usuario#userupdate-)
- [userBalanceGet](Usuario#userbalanceget-)
- [userRechargeGet](Usuario#userrechargeget-)
- [userResendVerifyMail](Usuario#userresendverifymail-)
- [userTransactionsGet](Usuario#usertransactionsget-)
- [userTransactionsTaxableGet](Usuario#usertransactionstaxableget-)
- [userTransactionsTaxableSet](Usuario#usertransactionstaxableset-)

#### **userGet( )**

Regresa la informacion de un usuario.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userGet({
  user: "USER_ID"
})
  .then(function (user) {
  })
  .catch(function (err){
  });
```

#### **userUpdate( )**

Actualiza la informacion de un usuario.

> Parámetros

> {

>   "user": String

>   "address": String

>   "name": String

>   "lastname": String

>   "lastname2": String

>   "phone": String

>   "profile_pic": String

>   "state": String

>   "zipcode": String

>   "location": Object > { "lat": Number, "lon": Number }

> }

```javascript
qrk.userUpdate({
  user: "USER_ID",
  name: "Juan"
  // Todos los demas parámetros deseados
})
  .then(function (result) {
  })
  .catch(function (err){
  });
```

#### **userBalanceGet( )**

Regresa el saldo de un usuario.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userBalanceGet({
  user: "USER_ID"
})
  .then(function (balance) {
  })
  .catch(function (err){
  });
```

#### **userRechargeGet ( )**

Regresa la recarga pendiente de un usuario si es que tiene.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userRechargeGet({
  user: "USER_ID"
})
  .then(function (recharge) {
  })
  .catch(function (err){
  });
```

#### **userResendVerifyMail ( )**

Reenvia el correo de verificación de cuenta.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userResendVerifyMail({
  user: "USER_ID"
})
  .then(function (recharge) {
  })
  .catch(function (err){
  });
```

#### **userTransactionsGet ( )**

Regresa la lista de transacciones de un usuario.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userTransactionsGet({
  user: "USER_ID"
})
  .then(function (transactions) {
  })
  .catch(function (err){
  });
```

#### **userTransactionsTaxableGet ( )**

Regresa la lista de transacciones de un usuario que se pueden facturar.

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userTransactionsTaxableGet({
  user: "USER_ID"
})
  .then(function (transactions) {
  })
  .catch(function (err){
  });
```

#### **userTransactionsTaxableSet ( )**

Actualiza las transacciones para definir cuales ya han sido facturadas.

> Parámetros

> {

>   "user": String

>   "transactions": Array > Strings

> }

```javascript
qrk.userTransactionsTaxableSet({
  user: "USER_ID",
  transactions: [
    "TRANSACTION_ID",
    "TRANSACTION_ID"
    /// etc
  ]
})
  .then(function (transactions) {
  })
  .catch(function (err){
  });
```

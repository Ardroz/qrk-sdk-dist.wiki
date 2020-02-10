Transferencias
======

- [userTransfer](transferencias#usertransfer-)
- [userTransferMulti](transferencias#usertransfermulti-)

#### **userTransfer( )**

Hacer una transfrencia de saldo.

> Parámetros

> {

>   "user": String

>   "email": String

>   "amount": Number

> }

```javascript
qrk.userTransfer({
  user: "USER_ID",
  email: 'MAIL',
  amount: AMOUNT
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```

#### **userTransferMulti( )**

Hacer multiples transferencias en una misma operación.

> Parámetros

> {

>   "user": String

>   "transfers": Array >> { "mail": String, "amount": Number }

> }

```javascript
qrk.userTransferMulti({
  user: "USER_ID",
  transfers: [
    {
      mail: 'MAIL',
      amount: AMOUNT
    },
    {
      mail: 'MAIL',
      amount: AMOUNT
    }
  ]
})
  .then(function (cards) { 
  })
  .catch(function (err){
  });
```
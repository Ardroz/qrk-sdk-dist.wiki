Beneficiarios
======

- [userBeneficiariesGet](beneficiarios#userbeneficiariesget-)
- [userBeneficiariesCreate](beneficiarios#userbeneficiariescreate-)
- [userBeneficiariesRemove](beneficiarios#userbeneficiariesremove-)

#### **userBeneficiariesGet( )**

Obtener uno o todos los  beneficiarios de un usuario

> Parámetros

> {

>   "user": String

>   "beneficiary": String

> }

```javascript
qrk.userBeneficiariesGet({
  user: "USER_ID",
  beneficiary: "BENEFICIARY_ID" // Se puede omitir y va a listar todos los beneficiarios
})
  .then(function (groups) { 
  })
  .catch(function (err){
  });
```

#### **userBeneficiariesCreate( )**

Crear un beneficiario para un usuario

> Parámetros

> {

>   "user": String

>   "email": String

>   "name": String

>   "lastname": String

>   "lastname2": String

>   "phone": String

>   "relationship": Number

> }

```javascript
qrk.userBeneficiariesCreate({
  user: "USER_ID",
  name: 'NAME',
  email: "EMAIL",
  lastname: "LASTNAME"
  lastname2: "LASTNAME2",
  phone: "+5215560769813",
  relationship: 1
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```

#### **userBeneficiariesRemove( )**

Elimina un beneficiario de un usuario

> Parámetros

> {

>   "user": String

>   "beneficiary": String

> }

```javascript
qrk.userBeneficiariesRemove({
  user: "USER_ID",
  beneficiary: 'BENEFICIARY_ID'
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```
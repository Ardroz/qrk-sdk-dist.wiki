Seguros
======

- [userInsurancesGet](insurances#userinsurancesget-)
- [userInsurancesStock](insurances#userinsurancesstock-)
- [userInsurancesPricing](insurances#userinsurancespricing-)
- [userInsurancesCheckout](insurances#userinsurancescheckout-)
- [userInsurancesToogleRenew](insurances#userinsurancestooglerenew-)

#### **userInsurancesGet( )**

Obtener los seguros activos de un usuario

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userInsurancesGet({
  user: "USER_ID"
})
  .then(function (insurances) {
  })
  .catch(function (err){
  });
```

#### **userInsurancesStock( )**

Obtener una lista de los seguros que un usuario puede comprar con los parametros indicados.

> Parámetros

> {

> "user": String

> "type": String

> "coverage": String

> "duration": Number

> "amount": String

> }

```javascript
qrk.userInsurancesStock({
  user: "USER_ID",
  type: "TYPE", // Tipo de seguro que se quiere cotizar [APM o APG]
  coverage: "COVERAGE", // Tipo de cobertura [time, journey]
  duration: 23, // Numero de días por los cuales se quiere adquirir
  amount: "AMOUNT" // Monto por el cual se va a cubrir el usuario
})
  .then(function (insurances) {
  })
  .catch(function (err){
  });
```

#### **userInsurancesPricing( )**

Realiza una cotización para 1 o múltiples seguros

> Parámetros

> {

>   "user": String

>   "insurances": Array >> { "insuranceId": String, "date": String, "beneficiaries": [{ "beneficiaryId": String, "percentage": Number }], "signature": String}

>   "combo": String

> }

```javascript
qrk.userInsurancesPricing({
  user: "USER_ID",
  insurances: [
    {
      insuranceId: "INSURANCEID",
      date: "07/09/2017", // Formato DD/MM/YYYY
      beneficiaries:[
        {
          beneficiaryId: "BENEFICIARYID",
          percentage: 100
        }
      ],
      signature: "a"
    }
  ],
  combo: "COMBO_ID" // El id del combo para esos seguros
})
  .then(function (response) {
    // La respuesta contiene la cotizacion para esos seguros aplicando los descuentos que tenga ese usuario
  })
  .catch(function (err){
  });
```

#### **userInsurancesCheckout( )**

Realiza una compra para 1 o múltiples seguros

> Parámetros

> {

>   "user": String

>   "insurances": Array >> { "insuranceId": String, "date": String, "beneficiaries": [{ "beneficiaryId": String, "percentage": Number }], "signature": String}

>   "type": String

>   "combo": String

>   "detail": Object

> }

```javascript
qrk.userInsurancesCheckout({
  user: "USER_ID",
  insurances: [
    {
      insuranceId: "INSURANCEID",
      date: "07/09/2017", // Formato DD/MM/YYYY
      beneficiaries:[
        {
          beneficiaryId: "BENEFICIARYID",
          percentage: 100
        }
      ],
      signature: "a"
    }
  ],
  type: "TYPE", // Puede ser time o journey
  combo: "COMBO_ID", // El id del combo para esos seguros
  detail: {} // Los detalles del viaje si es un journey
})
  .then(function (response) {
    // La respuesta contiene la cotizacion para esos seguros aplicando los descuentos que tenga ese usuario
  })
  .catch(function (err){
  });
```

#### **userInsurancesToogleRenew( )**

Activa o desactiva la renovacion automatica en un seguro.

> Parámetros

> {

>   "user": String

>   "id": String

> }

```javascript
qrk.userInsurancesToogleRenew({
  user: "USER_ID",
  id: "INSURANCE_ID"
})
  .then(function (response) {
  })
  .catch(function (err){
  });
```

Combos
======

- [userCombosStock](combos#usercombosstock-)

#### **userCombosStock( )**

Obtener una lista de los combos que un usuario puede comprar con los parametros indicados.

> Parámetros

> {

> "user": String

> "coverage": String

> "duration": Number

> }

```javascript
qrk.userCombosStock({
  user: "USER_ID",
  coverage: "COVERAGE", // Tipo de cobertura [time, journey]
  duration: 23 // Numero de días por los cuales se quiere adquirir
})
  .then(function (insurances) {
  })
  .catch(function (err){
  });
```

Información
======

> Debido a que estas funciones estan disponibles sin haber creado la instancia de Qrk es importante que se envie el domain como parámetro en cada llamada, por default apunta a producción.

- [infoInsurances](info#infoinsurances-)
- [infoInsurancesTypes](info#infoinsurancestypes-)
- [infoTour](info#infotour-)

#### **infoInsurances( )**

Devuelve la información para mostrar en las cards de tipo de seguro, incluyendo la ayuda.

> Parámetros

> {}

```javascript
qrk.infoInsurances({
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (combos) {
  })
  .catch(function (err){
  });
```

#### **infoInsurancesTypes( )**

Devuelve que tipos de seguros mostrar en la pantalla de seleccion de seguros.

> Parámetros

> {}

```javascript
qrk.infoInsurancesTypes({
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (combos) {
  })
  .catch(function (err){
  });
```

#### **infoTour( )**

Devuelve el detalle de las pantallas intermedias del tour.

> Parámetros

> {}

```javascript
qrk.infoTour({
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (combos) {
  })
  .catch(function (err){
  });
```

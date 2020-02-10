Consultar todos los seguros de QRK
======

> Debido a que estas funciones estan disponibles sin haber creado la instancia de Qrk es importante que se envie el domain como parámetro en cada llamada, por default apunta a producción.

- [insurancesGet](insurances_get#insurancesget-)

#### **insurancesGet( )**

Devuelve todos los seguros del sistema.

> Parámetros

> {}

```javascript
qrk.insurancesGet({
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (insurances) {
  })
  .catch(function (err){
  });
```

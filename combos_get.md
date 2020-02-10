Consultar todos los combos de QRK
======

> Debido a que estas funciones estan disponibles sin haber creado la instancia de Qrk es importante que se envie el domain como parámetro en cada llamada, por default apunta a producción.

- [combosGet](combos_get#combosget-)

#### **combosGet( )**

Devuelve todos los combos de QRK.

> Parámetros

> {}

```javascript
qrk.combosGet({
  domain: "URL" // Por default apunta a producción, agregar el domain para el ambiente de pruebas
})
  .then(function (combos) {
  })
  .catch(function (err){
  });
```

Consultar promotores
======

> Debido a que estas funciones estan disponibles sin haber creado la instancia de Qrk es importante que se envie el domain como parámetro en cada llamada, por default apunta a producción.

- [promotersGet](promoters_get#promotersget-)

#### **promotersGet( )**

Devuelve a un promotor.

> Parámetros

> {

>   "code": String

> }

```javascript
qrk.promotersGet({
  domain: "URL", // Por default apunta a producción, agregar el domain para el ambiente de pruebas
  code: 'CODE'
})
  .then(function (insurances) {
  })
  .catch(function (err){
  });
```

Documentos
======

- [userDocumentsGet](documentos#userdocumentsget-)
- [userDocumentsCreate](documentos#userdocumentscreate-)
- [userDocumentsRemove](documentos#userdocumentsremove-)

#### **userDocumentsGet( )**

Obtener los documentos de un usuario

> Parámetros

> {

>   "user": String

> }

```javascript
qrk.userDocumentsGet({
  user: "USER_ID"
})
  .then(function (documents) { 
  })
  .catch(function (err){
  });
```

#### **userDocumentsCreate( )**

Crear un documento a un usuario

> Parámetros

> {

>   "user": String

>   "kind": String

>   "url": String

> }

```javascript
qrk.userDocumentsCreate({
  user: "USER_ID",
  kind: "KIND",
  url: "URL"
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```

#### **userDocumentsRemove( )**

Elimina un documento

> Parámetros

> {

>   "user": String

>   "kind": String

> }

```javascript
qrk.userDocumentsRemove({
  user: "USER_ID",
  kind: 'KIND'
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```
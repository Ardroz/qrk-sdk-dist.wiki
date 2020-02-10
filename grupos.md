Grupos
======

- [userGroupsGet](grupos#usergroupsget-)
- [userGroupsCreate](grupos#usergroupscreate-)
- [userGroupsUpdate](grupos#usergroupsupdate-)
- [userGroupsRemove](grupos#usergroupsremove-)

#### **userGroupsGet( )**

Obtener uno o todos los grupos de un usuario

> Parámetros

> {

>   "user": String

>   "group": String

> }

```javascript
qrk.userGroupsGet({
  user: "USER_ID",
  group: "GROUP_ID" // Se puede omitir y va a listar todos los grupos
})
  .then(function (groups) { 
  })
  .catch(function (err){
  });
```

#### **userGroupsCreate( )**

Crear un grupo de QRK para mandar transferencias

> Parámetros

> {

>   "user": String

>   "name": String

>   "description": String

>   "members": Array >> { "email": String, "name": String }

> }

```javascript
qrk.userGroupsCreate({
  user: "USER_ID",
  name: 'NAME',
  description: "DESCRIPTION",
  members: [
    {
      "email": "darr.0725@gmail.com",
      "name": "Dan"
    }
  ]
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```

#### **userGroupsUpdate( )**

Actualiza un grupo de QRK para mandar transferencias

> Parámetros

> {

>   "user": String

>   "group": String

>   "name": String

>   "members": Array >> { "email": String, "name": String }

> }

```javascript
qrk.userGroupsUpdate({
  user: "USER_ID",
  group: 'GROUP_ID',
  name: 'NAME',
  members: [
    {
      "email": "darr.0725@gmail.com",
      "name": "Dan"
    }
  ]
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```

#### **userGroupsRemove( )**

Elimina un grupo de QRK

> Parámetros

> {

>   "user": String

>   "group": String

> }

```javascript
qrk.userGroupsUpdate({
  user: "USER_ID",
  group: 'GROUP_ID'
})
  .then(function (response) { 
  })
  .catch(function (err){
  });
```
# SDK

Para empezar a usar el sdk lo primero que hay que hacer es importar el sdk minificado que se encuentra en:

```
dist/qrk-sdk.min.js
```

Ese script agrega globalmente `qrk`.

---

Dentro del sdk hay 2 tipos de funciones:

- Funciones disponibles sin instanciar el sdk que son funciones que no necesitan firma en la peticiones debido a que no están ligadas a un usuario.
- Funciones que requieren una firma y para generarla correctamente es necesario instanciar el sdk con los parametros adecuados.

`qrk` debe ser instanciado de la siguiente forma:

```javascript
var Qrk = (function() {
  var opts = {
    // El dominio al cual se quieren hacer peticiones con esta instancia.
    domain: 'URL',
    // El email de la cuenta que va a realizar las peticiones.
    email: 'EMAIL',
    // La password que devuelve el server al hacer login éxitosamente.
    hash: 'PASSWORD'
  };
  return new qrk(opts);
})();
```

---

## Funciones sin instancia (no están ligadas a un usuario).

> Todas estas funciones deben de incluir el parámetro `domain` ya que por default apuntan a producción.

**[Información](info)**

- [infoInsurances](info#infoinsurances-)
- [infoInsurancesTypes](info#infoinsurancestypes-)
- [infoTour](info#infotour-)

**[Login](login)**

- [login](login#login-)
- [loginFacebook](login#loginfacebook-)

**[Crear un usuario](crear_usuario)**

- [userCreate](crear_usuario#usercreate-)

**[Verificar disponibilidad de usuario](verificar-disponibilidad-usuario)**

- [mailAvailable](verificar-disponibilidad-usuario#mailAvailable-)

**[Recuperación de contraseña](recuperacion_de_password)**

- [recoverPassword](recuperacion_de_password#recoverpassword-)
- [recoverPasswordActivate](recuperacion_de_password#recoverpasswordactivate-)

**[Consultar todos los seguros de QRK](insurances_get)**

- [insurancesGet](insurances_get#insurancesget-)

**[Consultar todos los combos de QRK](combos_get)**

- [combosGet](combos_get#combosget-)

**[Consultar promotores](promoters_get)**

- [combosGet](combos_get#combosget-)

## Funciones que requieren instancia (están ligadas a un usuario).

**[Usuario](Usuario)**

- [userGet](Usuario#userget-)
- [userUpdate](Usuario#userupdate-)
- [userBalanceGet](Usuario#userbalanceget-)
- [userRechargeGet](Usuario#userrechargeget-)
- [userResendVerifyMail](Usuario#userresendverifymail-)
- [userTransactionsGet](Usuario#usertransactionsget-)
- [userTransactionsTaxableGet](Usuario#usertransactionstaxableget-)
- [userTransactionsTaxableSet](Usuario#usertransactionstaxableset-)

**[Seguros](insurances)**

- [userInsurancesGet](insurances#userinsurancesget-)
- [userInsurancesStock](insurances#userinsurancesstock-)
- [userInsurancesPricing](insurances#userinsurancespricing-)
- [userInsurancesCheckout](insurances#userinsurancescheckout-)
- [userInsurancesToogleRenew](insurances#userinsurancestooglerenew-)

**[Combos](combos)**

- [userCombosStock](combos#usercombosstock-)

**[Documentos](documentos)**

- [userDocumentsGet](documentos#userdocumentsget-)
- [userDocumentsCreate](documentos#userdocumentscreate-)
- [userDocumentsRemove](documentos#userdocumentsremove-)

**[Beneficiarios](beneficiarios)**

- [userBeneficiariesGet](beneficiarios#userbeneficiariesget-)
- [userBeneficiariesCreate](beneficiarios#userbeneficiariescreate-)
- [userBeneficiariesRemove](beneficiarios#userbeneficiariesremove-)

**[Promociones](promociones)**

- [userPromotionsGet](promociones#userpromotionsget-)
- [userPromotionsAdd](promociones#userpromotionsadd-)

**[Transferencias](transferencias)**

- [userTransfer](transferencias#usertransfer-)
- [userTransferMulti](transferencias#usertransfermulti-)

**[Grupos](grupos)**

- [userGroupsGet](grupos#usergroupsget-)
- [userGroupsCreate](grupos#usergroupscreate-)
- [userGroupsUpdate](grupos#usergroupsupdate-)
- [userGroupsRemove](grupos#usergroupsremove-)

**[Métodos de pago](Metodos_de_pago)**

- [Tarjetas de crédito/débito](Metodos_de_pago#tarjetas-de-cr%C3%A9ditod%C3%A9bito)

  - [userCardsGet](Metodos_de_pago#usercardsget-)
  - [userCardsCreate](Metodos_de_pago#usercardscreate-)
  - [userCardsRemove](Metodos_de_pago#usercardsremove-)
  - [userCardsSetDefault](Metodos_de_pago#usercardssetdefault-)

- [Recargas con OXXO](Metodos_de_pago#recargas-con-oxxo)
  - [oxxoRechargeCreate](Metodos_de_pago#oxxorechargecreate-)
  - [oxxoRechargeRemove](Metodos_de_pago#oxxorechargeremove-)

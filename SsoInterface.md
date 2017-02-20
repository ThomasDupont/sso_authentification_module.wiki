#SSO Module

## Interface SsoInterface

_namespace sso_authentification_module\customers_

### public bool execute(_array_ $get)

$get parameter of url (here is openssl encrypt string) <br>
execute the SSO module for the specified customer <br>

### public array convertParameter(_array_ $decode)

$decode the array decode from decrypt <br>
Convert the parameter give by the customer to yours standard parameter. <br>
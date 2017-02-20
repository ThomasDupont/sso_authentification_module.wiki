Welcome to the sso_authentification_module wiki!

# SSO Module

## abstract class Sso

### abstract protected bool checkUser(_array_ $userData, _string_ $company = "")

$userData Decrypt SSO data <br>
$company company of SSO user <br>
Check the validity of the user. Try to connect user and if it's not, try to create the new user. <br>

### abstract protected bool createUser (_array_ $userData, _string_ $company = "")

$userData Decrypt SSO data <br>
$company company of SSO user <br>
Try to create the new user with the data and the company. <br>

### abstract protected bool connectUser (_string_ $login, _string_ $token = "")

$login login of the user <br>
$token secure token to prevent hack _@TODO_ <br>
Try to connect the user. <br>


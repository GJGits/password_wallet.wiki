The app let an user have a wallet for his or her secrets. Every item inside the wallet is called a wallet item, every item consists of a name, a description, a list of credentials for that item and a list of secrets. A credential can be anything from an email address to a phone number, a secret instead can be a password or a pin.

### Not authenticated section

When the app is launched an user must be seen as not authenticated by default, this prevents an unauthorized person to gain access to user's items if he or she has access to the user's device. A session timeout should be considered in order to reduce the exposistion of the items. On the first launch of the application on a device a register page must be provided to the user, on further launches a login page must be provided instead. User's credentials must expire after a given period of time, after which an user must be forced to renew his or her credentials.

### Authenticated section

When successfully logged an user must be redirected to the home page that contains a list of his wallet items. From this page must be easily possible to open or delete a wallet item. Open an item must show a new page where all the details of an item are shown. From this page must be possible to edit or add a credential or a secret.
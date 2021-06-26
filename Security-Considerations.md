# User Credentials

Every user account is secured by a password at minimum.  Options for two factor authentication (2FA) may be explored in the future.  Passwords are never stored in the system, as only a salted cryptographic hash of the password is needed to verify the identity of the user.

In addition to the password, each user possesses a private symmetric encryption key for protecting document keys, and an asymmetric key pair used for granting other users access to documents.  As with the password, neither the symmetric nor the asymmetric private keys are stored in the system.  Instead, they are derived from the user's credentials.  Initially, this is done only from the user's password using an appropriate key expansion algorithm, though other options may be explored in the future as 2FA methods are added.

# Document Encryption

Each document which is kept in the document store is encrypted with a unique symmetric encryption key.  This key is, in turn, salted and encrypted separately for each user with permission to access the document.  The encryption of a user's copy of the key is done with the user's private symmetric encryption key.

With this model, a given user account _cannot_ read documents which it has not been granted access to, because it does not possess keys for them.

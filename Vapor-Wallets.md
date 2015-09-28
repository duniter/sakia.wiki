# Vapor Wallets

## Introduction 
@Inso : Following this forum [[post|http://forum.ucoin.io/t/creation-dune-crypto-monnaie-locale-a-montpellier-dans-le-34/473/16?u=inso]] I think this is a must have feature. We need to decide of a Vapor Wallet format and a behaviour of these wallets.

## Proposal 
### Functionnal description

 - Vapor Wallets are made of a randomized salt + a user-set password
 - Vapor Wallets contain just needed money so that a pre-defined transaction amount could be realized by a user offline.
 - Vapor Wallets behave just like any paper money, thanks to a QR-Code
 - When scanning the Qr-Code on a client, it would ask to which pubkey/UID the amount should be sent.

### Technical implementation

 - Vapor Wallets, once generated, are saved in a Qr-Code. The format of the Qr-Code is yet to be specified, but it needs to contains : 
  - The fact that it is a vapor wallet
  - The salt of the wallet
  - The pubkey of the wallet (to check the password)
  - The pre-defined transactions
 - When scanning the Qr-Code on a client, it would detect that it is a Vapor Wallet via the "header" of the content.
 - After checking that the password is ok, the transaction would be broadcasted and the vapor wallet would then be unusable.

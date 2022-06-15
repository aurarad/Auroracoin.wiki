## Welcome to the Auroracoin wiki!

Here you will find technical documentation and development plans for upcoming releases.
This is currently work in progress, so there is not much yet.

### Coin specs

**Genesis block**

pszTimestamp : `Visir 10. oktober 2008 Gjaldeyrishoft sett a Islendinga`

Time : `1390598806`

Nonce : `538548`

Bits : `0x1e0fffff`

Value : `1 AUR` (in satoshies)

ScriptPubKeyHex : `04a5814813115273a109cff99907ba4a05d951873dae7acb6c973d0c9e7c88911a3dbc9aa600deac241b91707e7b4ffb30ad91c8e56e695a1ddf318592988afe0a`

Genesis block hash : `0x2a8e100939494904af825b488596ddd536b3a96226ad02e0f7ab7ae472b27a8e`

Genesis merkle root : `0x8957e5e8d2f0e90c42e739ec62fcc5dd21064852da64b6528ebd46567f222169` 

**Protocol**

Message Start : `0xfd 0xa4 0xdc 0x6c`

Prefix pubkey : `23`

Prefix script address : `5`

Prefix secret key : `176`

Prefix secret key old : `151`

Prefix ext pubkey : `0x04 0x88 0xB2 0x1E`

Prefix ext secret key : `0x04 0x88 0xAD 0xE4`

**Consensus**

COINBASE_MATURITY{,_2} : 80

**Network**

Default port : `12340`

RPC Port : `12341`

Seed nodes:
* electrum2.auroracoin.is (104.236.13.120), offline
* electrum3.auroracoin.is (178.62.202.79), offline
* electrum4.auroracoin.is (178.62.5.211), offline

Currently we don't have active seed nodes. Try one of the ip addresses below
to connect to using addnode in auroracoin.conf or through the RPC interface:
* 84.28.5.90



### Multi-algo
The multi-algo started at block 225000.


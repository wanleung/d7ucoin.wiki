These are the identity of the D7ucoins.
Just change the libs from others bitcoin projects to the following settings.  
```
pchMessageStart[0] = 0xbd;
pchMessageStart[1] = 0xd5;
pchMessageStart[2] = 0x5b;
pchMessageStart[3] = 0x59;
    
base58Prefixes[PUBKEY_ADDRESS] = list_of(182);
base58Prefixes[SCRIPT_ADDRESS] = list_of(66);
base58Prefixes[SECRET_KEY] =     list_of(222);
base58Prefixes[EXT_PUBLIC_KEY] = list_of(0x04)(0x88)(0xA3)(0xC3);
base58Prefixes[EXT_SECRET_KEY] = list_of(0x04)(0x88)(0x8B)(0x16);
```

For RPC
https://en.bitcoin.it/wiki/API_reference_(JSON-RPC)
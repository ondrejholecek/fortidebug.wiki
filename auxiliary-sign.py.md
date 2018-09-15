# Summary

This is the utility located in `auxi/sign.py`, which can be used to generate your own public and private keys and to manually sign or verify the XML script files for the [[script.py utility|utilities/script.py]].

Only the XML script files referenced by URL need to be signed. It is your responsibility review the XML script files stored on your local disk before you use them.

## Background

If the XML script file is referenced by the URL, all the HTTP(s) redirections are followed to get the final name of the real XML script file (this is to support redirections for the "latest" version). All checks are then performed on the final ("real") URL.

The signature itself is stored in a separate file, which name is extended with the `.sig` suffix. This file contains the base64 encoded RSA signature of the original file. The [[script.py utility|utilities/script.py]] downloads it together with the original XML script file.

## Usage

### Generate your own private and public key pair

By default the key length is 4096 and this can be changed with `--keylen` command line option.

If you don't enter any passphrase the private key will not be protected, otherwise it will be independently encrypted. 

The options `--private` and `--public` contain the file names that will be created.

```
$ ./sign.py generate --private /tmp/myprivatekey --public /tmp/mypublickey
Private key passphrase:
Repeat the private key passphrase:
Public key saved to /tmp/mypublickey
Private key saved to /tmp/myprivatekey
```

The public key file you should distribute to anybody using the [[script.py utility|utilities/script.py]], but the private key must remain private and protected.

### Sign your XML script file

You need the path to your original ("unsigned") XML script file on your local disk (`--file`) and the path to your private key (`--private`). If the private file is protected with passphrase, you will need to enter it.

The new file referenced by the `--signature` option will be created and will contain the base64 encoded RSA signature.

```
$ ./sign.py sign --file /tmp/generic-2018091201.xml --signature /tmp/generic-2018091201.xml.sig --private /tmp/myprivatekey
Private key passphrase:
File /tmp/generic-2018091201.xml signed into /tmp/generic-2018091201.xml.sig
```

## Using the signature file

You need to upload the signature file (`generic-2018091201.xml.sig` in this case) to the same HTTP(s) directory as the original XML script file (`generic-2018091201.xml` in this case). The [[script.py utility|utilities/script.py]] will download it automatically. 

To verify the signature in [[script.py utility|utilities/script.py]] you need to specify the path to your public key with its `--public-key` option. Alternatively you can overwrite the default `pubkeys/default.pem` file (but you will loose the ability to run the official URL script files).

## Verify the signature

The signature file will be verified automatically by the [[script.py utility|utilities/script.py]], but if you want to verify it manually on your local disk, you can use following command.

The `--file` is path to the original ("unsigned") file on your local disk and the `--signature` is path to the signature file. You need to specify the `--public` option to identify the public key file used for verification.

```
$ ./sign.py verify --file /tmp/generic-2018091201.xml  --signature /tmp/generic-2018091201.xml.sig --public /tmp/mypublickey
Signature of file /tmp/generic-2018091201.xml is valid
```

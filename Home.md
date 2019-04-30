Welcome to the hlf-cli wiki!

There is an alternative to using hlf-cli to extract the contents of a Hyperledger Fabric package file:

```
configtxlator proto_decode --type protos.ChaincodeDeploymentSpec --input mysterious.cds --output mysterious.json
jq -j .code_package mysterious.json | base64 --decode > mysterious.tgz
tar -tvf mysterious.tgz
```


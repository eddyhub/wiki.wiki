# cloudkey
- Generate CA and certs with tinyca2
- export CA and import it in chromium
- export generated key and crt as pem and copy it to the cloud key
- copy files for nginx: test it with ```nginx -t```
- export p12 from tinyca2 and add it to the cloudkey keystore
- restart both services 
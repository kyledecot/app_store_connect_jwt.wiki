##  Encoding 

```sh
$ app-store-connect-jwt encode \
    --issuer-id=$APP_STORE_CONNECT_ISSUER_ID \
    --key-id=$APP_STORE_CONNECT_KEY_ID \
    --private-key-path=$APP_STORE_CONNECT_PRIVATE_KEY_PATH
```

:information_desk_person: _Pro Tip: if you have the environment variables set that are listed above you can omit the flags entirely and the CLI will automatically pick up on them, thus making the command `app-store-connect-jwt encode`!_

## Decoding

```sh
$ app-store-connect-jwt decode \
    --token="..." \
    --private-key-path=$APP_STORE_CONNECT_PRIVATE_KEY_PATH
```

## cURL 

```sh
$ curl -H "Authorization: Bearer $(app-store-connect-jwt encode)" \
    https://api.appstoreconnect.apple.com/v1/apps
```
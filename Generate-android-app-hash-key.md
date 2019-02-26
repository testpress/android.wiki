Run this command on the directory where testpress.jks file should be present.

`keytool -exportcert -alias testpresshaskey -keystore testpress.jks | openssl sha1 -binary | openssl base64`
`82PMVneixgwdE2hDU6h+1QPVvTg=`

// Put it in bash_profile
`alias sha256sum="shasum -a 256"`
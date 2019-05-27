Run this command on the directory where testpress_JSK_key.jks file should be present. Put app package name in place of `in.testpress.demo`. After running the command you will be asked for the password for jks file.

`keytool -exportcert -alias testpress -keystore testpress_JSK_key.jks | xxd -p | tr -d "[:space:]" | echo -n in.testpress.demo `cat` | sha256sum | tr -d "[:space:]-" | xxd -r -p | base64 | cut -c1-11`

// Put it in bash_profile
`alias sha256sum="shasum -a 256"`
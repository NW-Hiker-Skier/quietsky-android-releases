# Quiet Sky Direct for Android

This repository publishes verification files for Quiet Sky Direct. The Android app is proprietary. Google Play uses a separate app and signing identity.

## Verify version 2.0.33 (build 233)

Compare the SHA-256 of your downloaded APK with the [checksum](quietsky-direct.sha256). On Windows, run `Get-FileHash .\quietsky-direct.apk -Algorithm SHA256`. On Linux, save the checksum in the same folder as the APK and run `sha256sum -c quietsky-direct.sha256`.

To verify the installed app with [AppVerifier](https://github.com/soupslurpr/AppVerifier), copy both lines from [appverifier.txt](appverifier.txt), select Quiet Sky Direct, then choose **Verify from clipboard**. Check that the result says **Success**. A missing entry in the internal database alone does not verify the app.

```text
app.getquietsky.android.direct
58:D9:6C:BD:8A:5B:DE:9B:2B:E0:8F:13:7C:5B:86:07:E7:55:06:51:52:42:66:EF:36:AA:9A:DF:28:70:CA:ED
```

If a check fails, stop installation and contact Quiet Sky through [getquietsky.app](https://getquietsky.app/). Never post a recovery key, email address or verification code in a public issue.

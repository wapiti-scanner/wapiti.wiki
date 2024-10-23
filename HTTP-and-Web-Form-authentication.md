## HTTP Authentication

Wapiti provides several options to authenticate using HTTP or web forms, allowing you to test authenticated areas of a website. You can use either basic/digest/NTLM authentication or handle web forms for login.

### HTTP Authentication Options

- **`-a`, `--auth-cred` <CREDENTIALS>**  
  *(Deprecated)*  
  Set credentials to use for HTTP authentication on the target. The value should be in the form of `login%password` (where `%` is used as a separator).

  Example:
  ```
  wapiti --auth-cred user%password
  ```

- **`--auth-user` <USERNAME>**  
  Set the username for HTTP authentication.

- **`--auth-password` <PASSWORD>**  
  Set the password for HTTP authentication.

- **`--auth-method` <TYPE>**  
  Set the authentication mechanism to use. Valid choices are:
  - `basic`
  - `digest`
  - `ntlm` (may require installing an additional Python module)

  Example:
  ```
  wapiti --auth-user admin --auth-password pass123 --auth-method basic
  ```

### Web Form Authentication Options

- **`--form-cred` <CREDENTIALS>**  
  *(Deprecated)*  
  Set credentials for web form authentication. The value should be in the form of `login%password` (where `%` is used as a separator).

- **`--form-user` <USERNAME>**  
  Set the username for web form authentication.

- **`--form-password` <PASSWORD>**  
  Set the password for web form authentication.

- **`--form-url` <URL>**  
  If `--form-data` is not provided, Wapiti will automatically extract and fill the login form at the given URL using the provided credentials.

  Example:
  ```
  wapiti --form-user admin --form-password pass123 --form-url https://example.com/login -u https://example.com/
  wapiti --form-data "uid=john&kpw=letmein&token=45854547" --form-url https://example.com/auth -u https://example.com/
  ```

- **`--form-enctype` <ENCTYPE>**  
  Send data specified with `--form-data` using the given content-type (default is `"application/x-www-form-urlencoded"`).

- **`--form-script` <FILENAME>**  
  Use a custom Python authentication plugin (you can get more information [here](https://github.com/wapiti-scanner/wapiti/blob/master/doc/cookies_and_scripts_auth.md#python-plugin-script)).

- **`--side-file` <FILENAME>**  
  Use a `.side` file generated using Selenium IDE to perform an authenticated scan.

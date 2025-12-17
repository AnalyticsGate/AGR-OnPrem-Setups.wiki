## host

**Description**

The IP address or hostname of the mail server.

**Required:** Yes

**Example**

    host: mail.your-server.de

## from

**Description**

The mail address from which the report is sent.
This option is required for sending mail.

**Required:** Yes

**Example**

    from: info@your-server.de

## port

**Description**

The port of the mail server.

**Default:** 25

**Required:** Yes

**Example**

    port: 587

## username

**Description**

The username to authenticate with the mail server.

**Example**

    username: myusername

## password

**Description**

The password to authenticate with the mail server.<br>
Mode: NONE -> default | AES256

**Example**

    password:
    {
      encryption: NONE
      value: mypassword
    }

## sendDelay

**Description**

With this parameter a delayed sending of emails can be achieved. The specification is made in seconds.

**Default:** 0

**Example**

    sendDelay: 10

## secureMode

**Description**

Defines the encryption method used when connecting to the mail server.  
`startTls` means the connection begins unencrypted and then upgrades to a secure TLS channel.<br>
Modes: NONE | SSlOnConnect | StartTls -> default | StartTlsWhenAvailable

**Required:** Yes

**Example**

    secureMode: startTls

## authType

**Description**

Specifies the authentication type for the service.  
`EXCHANGEONLINE` indicates Microsoft Exchange Online OAuth-based authentication.

**Required:** Yes

**Example**

    authType: EXCHANGEONLINE

## scopes

**Description**

Defines the OAuth scopes (permissions) requested when authenticating.
In this case, the `.default` scope grants access to the Outlook service.

**Required:** Yes

**Example**

    scopes: [
        "https://outlook.office365.com/.default"
    ]

## clientId

**Description**

The OAuth 2.0 client identifier used when authenticating via Azure AD.  
This ID is part of your registered application’s credentials.

**Required:** Yes

**Example**

    clientId:
    {
      encryption: NONE
      value: efde7944-afc9-41dd-b641-a4c927dc5afb
    }

## clientSecret

**Description**

The OAuth 2.0 client secret paired with the clientId.  
This value is used to authorize the application within Azure AD.

**Required:** Yes

**Example**

    clientSecret:
    {
      encryption: NONE
      value: 9Hu8Q~7YJvZ_ryNnAOYEhNSfvmnmY8KrufyjJc9X
    }

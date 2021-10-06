# Moveon Api SDK

Interact with this service is pain. Its documentation is private and just a small snippets of old php are showed.

Security is something old and hard to configure. Can you imagine that google, aws or azure force us to create a self signed certificate, register on its console and just after that, we are able to perform basic operations like: list persons? Why oauth2 is not used?

The http exchange is like a public bureaucratic  procedures. First you need to register your demand and then wait for the result in another room.

Anyway, if you are **forced** to use this service, you can check this sdk which is ready to use for java developers. Also if you are not a java developer, you could check the classes to replicate them in your favorite language.

## Requirements

- Testing or sandbox environment. Contact moveon support.
- User to access to this environment
- Important: Moveon support must confirm you that "data" loaded in this environment is correct or ready to use. This platform has a lot of errors due to data importation. I think because is a manual task.
- Create an internal contact in : Relations > Intitutions > Internal contacts
  - In this form, an email is required. Save it!
- Create an api user in: Settings > Users > User
  - In this form you need to select the created internal contact
  - Role: Administrator
  - Check the api user option
  - Enter the Api Certificate (I will explain how to create it)

That's all. You are ready to use this sdk.

## Api certificate creation(LINUX)

### p12 creation

1. Generate 2048-bit RSA private key:

   `openssl genrsa -out key.pem 2048`

2. Generate a Certificate Signing Request:

   `openssl req -new -sha256 -key key.pem -out csr.csr`

3. Generate a self-signed x509 certificate suitable for use on web servers.

   `openssl req -x509 -sha256 -days 365 -key key.pem -in csr.csr -out certificate.crt`

4. Create SSL identity file in PKCS12 as mentioned here

   `openssl pkcs12 -export -out client-identity.p12 -inkey key.pem -in certificate.crt`

### Get Serial Number

Your need a value called serial number which is inside of your certificate.crt, following this steps:

```
openssl x509 -in certificate.crt -serial -noout
```

Result will be something like this:

```
serial=610F5TYF68DGHTY67890ADE8
```

**610F5TYF68DGHTY67890ADE8** is what you need to put in field **Api Certificate** in create api user form.


# convert .p12 file to base64 text

```
base64 -w 0 /tmp/certificate.p12
```


# Moveon configuration

- create account in moveon
- bind this key to some api user

# Method 1: Using p12 file

- P12CertificateFileCredentials.java


# Method 2: Using p12 file as base64

- P12Base64CertificateContentCredentials-java


# Sources

- https://stackoverflow.com/a/63893731/3957754
- https://stackoverflow.com/a/65709104/3957754
- https://support.comodo.com/index.php?/comodo/Knowledgebase/Article/View/706/17/
- https://blog.pavelsklenar.com/how-to-create-pkcs-12-for-your-application/

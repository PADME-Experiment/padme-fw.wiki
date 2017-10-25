## Installing your certificate for Grid access

In order to use the Grid-enabled certificate for your daily work, you have to export it from the browser and store it on your disk in a different format.

If you obtained your certificate through a web-based procedure, it is now stored inside the browser you used for the operation and must be exported to a PKCS 12 (.p12) file.

As an example, from Firefox you must do: Preferences → Privacy & Security → View Certificates → Your Certificates → (Select your personal certificate) → Backup. During the export procedure you will be asked to provide a password to protect the generated file.

The certificate file must now be converted from .p12 to .pem format and installed to the ~/.globus directory inside your home directory. If the ~/.globus directory does not exist, create it now.

You can now use OpenSSL to convert your certificate and its private key. In the process you will be asked for the password that you just assigned to the file, and you will have to provide a “PEM pass phrase” to protect your private key. You will need to enter this same pass phrase everytime you run voms-proxy-init or similar commands, so **don’t forget it**.

Assuming that the .p12 certificate exported from your browser is called usercert.p12, the commands to convert it to .pem and install it to ~/.globus are:

    openssl pkcs12 -in usercert.p12 -nokeys -clcerts -out ~/.globus/usercert.pem
    openssl pkcs12 -in usercert.p12 -nocerts         -out ~/.globus/userkey.pem

The newly created files (usercert.pem and userkey.pem) must have access permission 444 and 400 respectively. Use chmod to change that: 

     chmod 444 ~/.globus/usercert.pem
     chmod 400 ~/.globus/userkey.pem

Your certificate is now ready.
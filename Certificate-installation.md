## Installing your certificate for Grid access

A new certificate is usually stored in a **PKCS 12 (.p12)** file.

If you obtained your certificate through a web-based procedure, it may be stored inside the browser you used for the operation and must be therefore be exported to a PKCS 12 (.p12) file. Please note that the easiest way to install the certificate is to download it from the browser inside the machine you plan to use it. As an example, from Firefox you must do:

Preferences → Privacy & Security → View Certificates → Your Certificates → (Select your personal certificate) → Backup

During the export procedure you will be asked to provide a password to protect the generated file.

Once you have obtained the .p12 file, the certificate file must be converted to .pem format and installed to the ~/.globus directory inside your home directory. If the ~/.globus directory does not exist, create it now.

You can now use OpenSSL to convert your certificate and its private key to .pem format. In the process you will be asked for the password that you assigned to the .p12 file, and you will have to provide a “PEM pass phrase” to protect your private key. You will need to enter this same pass phrase everytime you run voms-proxy-init or similar commands, so **don’t forget it**.

Assuming that the .p12 certificate file is called usercert.p12, the commands to convert it to .pem and install it to ~/.globus are:

    openssl pkcs12 -in usercert.p12 -nokeys -clcerts -out ~/.globus/usercert.pem
    openssl pkcs12 -in usercert.p12 -nocerts         -out ~/.globus/userkey.pem

The newly created files (usercert.pem and userkey.pem) must have access permission 444 and 400 respectively. Use chmod to change that: 

     chmod 444 ~/.globus/usercert.pem
     chmod 400 ~/.globus/userkey.pem

Your certificate is now ready.
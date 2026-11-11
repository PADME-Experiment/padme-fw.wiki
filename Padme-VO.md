## The PADME virtual organization (VO)

### About VOs

Virtual organizations (VOs) are sets of grid identities, organized in groups, with roles assigned to individuals. Typically, these are groups of people that sit at different physical locations all over the world to achieve a common goal, e.g. looking for Dark Matter in our case.

Before you can start using grid resources, you have to join one of these organizations, as they have an agreement with collaborating universities, institutes, and national labs to use their computing resources. You will send a request to join a VO, which will be approved by a representative of your experiment (you can join only the VO for the experiment(s) of which you are a member). Then your "distinguished name" (DN), i.e. your unique identity on the grid, will be added to the list of DNs for your VO, and all collaborating sites all around the world will recognize you as being part of your virtual organization.

### The PADME VO

The PADME experiment's VO is called **vo.padme.org** and is managed via a VOMS (VO membership service) hosted at INFN-CNAF in Bologna (Italy).

### Joining the PADME VO

In order to join the PADME VO you must first obtain a GRID-enabled certificate and install it in your browser. The same certificate must also be installed on all nodes from which you  plan to access the grid (e.g. UI nodes) following [[these instructions|Certificate installation]]. Instructions on how to obtain a certificate depend on the user's home institute. INFN users can refer to [[this page|INFN Grid Certificates]].

Once the certificate is installed in the browser, the user can go to the IAM registration page to request access to the PADME VO:

1. From your browser (this must be the same browser where you installed the certificate) go to the [INFN IAM login page](https://iam-t1-computing.cloud.cnaf.infn.it/)
2. Access the site using your INFN AAI credentials (click on INFN AAI button and complete the usual authentication procedure).
3. If this is your first login to the site, you will be asked to register: verify that all your data are correct, add your Institute (e.g. Roma1) and give “Member of the PADME VO” as the reason to request access.
4. An email will be sent to you with a link to confirm your identity: look for the email in your inbox or spam folders and click on the link in the email.
5. Wait for a confirmation email from the IAM administrators that your account has been approved. This usually takes a few hours.
6. Once the IAM administrators’ email arrives, you will be asked to set a password for your account. Set the password and save it, but don't use it: see point 7. below.
7. At this point you can go to the [INFN IAM login page](https://iam-t1-computing.cloud.cnaf.infn.it/) again and login using the "Login with INFN AAI" button (don’t use the account/password system).
8. Once you are in your IAM Home page, look for the “X.509 certificates” section and click on the “Link certificate” button there.
9. Finally, in the “Group requests” section click on the “Join a group” button and on the pop-up window write “vo.padme.org” as group name and “Member of the PADME collaboration” as motivation.
10. As soon as your request is approved by the PADME group manager, you will receive an e-mail confirming that you can start using the IAM-based VOMS server.

Once the procedure is complete, you may want to verify the correct functioning of your certificate by logging on a LNF Tier2 UI and issuing the command
```
voms-proxy-init2 --voms vo.padme.org --vomses /etc/vomses/vo.padme.org-voms-padme.cloud.cnaf.infn.it --valid 288:00
```

N.B. when the transition to the new system will be completed, the `--vomses /etc/vomses/vo.padme.org-voms-padme.cloud.cnaf.infn.it` will not bee needed anymore.
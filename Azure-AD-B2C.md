## Azure Active Directory Business to Consumer (AD B2C)

Azure AD B2C maakt het mogelijk ook zelf een account aan te maken of met een account bij een bestaande identity provider in te loggen (Google, Microsoft, Facebook, etc.). Binnen Azure AD B2C kunnen user flows gedefinieerd worden om zaken als inloggen, wachtwoord wijzigen of accounts aanmaken te regelen. Voor complexere gevallen kunnen ook Custom Policies gedefinieerd worden. Dit project gebruikt Custom Policies om via een Azure Function de Security group van de gebruiker aan de token toe te voegen op het moment dat ze inloggen.

## Useful links

**Wat is Azure AD B2C?**
* https://docs.microsoft.com/nl-nl/azure/active-directory-b2c/overview

**Azure AD B2C Tenant aanmaken**
* https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-create-tenant

**Web Applicatie Registreren**
* https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-register-applications?tabs=app-reg-ga

**Opzetten van Custom Policies**
* https://docs.microsoft.com/en-us/azure/active-directory-b2c/tutorial-create-user-flows?pivots=b2c-custom-policy

**AD B2C in ASP.NET web applicatie**
* https://docs.microsoft.com/en-us/aspnet/core/security/authentication/azure-ad-b2c?view=aspnetcore-6.0

**Azure Function for adding groups to token**
* https://blog.redbaronofazure.com/?p=7751
* https://github.com/cljung/B2C-AppRoles/tree/main/AzFunc

## Updating Client Secret
The Client secret has to be updated in the following places:

* Github OrdinaNederland/StichtingNUTwente > Settings > Environments > Development > AZURE_AAD_CLIENTSECRET
* Azure AD B2C (Dev) > Identity Experience Framework > Policy keys > B2C_1A_MSASecret
* Azure AD B2C (Dev) > Identity Providers > Microsoft Account
* Azure Function APP (Dev) > Configuration > B2C_22eda50f-ec98-45d3-b689-282277d4f1f0_ClientSecret

* Appsettings.Json (use a seperate secret)



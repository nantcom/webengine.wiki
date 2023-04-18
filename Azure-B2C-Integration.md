# Using Azure AD B2C for Authentication and Authorization
NC Webengine have built-in support for Azure AD B2C authentication. Follow these steps to configure Azure AD B2C and configure NC Web Engine to use Azure AD B2C for authentication and authorization.

# Configuration Steps
## 1) add custom attribute named `Roles`
![image](https://user-images.githubusercontent.com/7698652/232470547-f0b12219-4e0f-4a50-9073-cd423a07463a.png)

## 2) Configure User Flow to include `Roles` as part of the token
![image](https://user-images.githubusercontent.com/7698652/232470892-2dd7198e-53dd-4f47-b19f-4d36f2b87ce7.png)

## 3) Create Application on Azure AD B2C using App Registrations
Specify `http://localhost:5000/__membership/receivetoken` as Redirect URIs for local testing. In production, use the actual URL of production domain.

## 3) Add API Permission `User.ReadWrite.All` for Microsoft Graph 
Using `Application Permissions`
![image](https://user-images.githubusercontent.com/7698652/232469309-dfabd89d-452e-40c8-a08e-8734b872d049.png)

## 4) Note the B2C Extension App Client Id
![image](https://user-images.githubusercontent.com/7698652/232468633-2d8c3937-311f-41f0-9bbd-5934ce04af29.png)

## 5) Configure ASP.NET using appsettings.json or other more secure way to do so
Following Configuration sections are required

```json
{
  "AzureAdB2C": {
    "Instance": "https://<your login domain>.b2clogin.com",
    "Domain": "<your ad tenant>.onmicrosoft.com",
    "ClientId": "<your application client id>",
    "SignUpSignInPolicyId": "<sign in policy nae>"
  },
  "RBAC": {
    "SiteId": "<generate guid for your site>",
    "IsUseSiteSpecificRole": true,
    "TenantId": "<your tenant id>",
    "ClientId": "<your app client id>",
    "ClientSecret": "<your app client secret>",
    "RoleAttribute": "extension_<b2c extension app client id without dash>_Roles"
  }
}
```

### Important Notes:
* If you plan to use the same directory with multiple websites, make sure to set `IsUseSiteSpecificRole` to true and not reuse `SiteId`. Otherwise, users with Roles in the directory will have the same role for all sites which share the directory. This is due to the Role being implemented using Directory Extension for Azure AD B2C. (Unlike Azure AD which has built-in support for role)

# Register the first Admin
Visit `/__admin/selfenroll` to Register yourself as admin. The enroll key is written to `selfenrollkey.txt` in the Current Directory of the running web application.

![image](https://user-images.githubusercontent.com/7698652/232664701-42fa27c8-123d-49a0-96c9-b96bec28494c.png)

After you are an admin, you can get the current enrollment code by visiting this page again. Note that each time any user with Admin Role visits this page the code will be re-generated.

![image](https://user-images.githubusercontent.com/7698652/232667666-67f65a68-c0ec-4f11-9f36-2834aa43ee1b.png)

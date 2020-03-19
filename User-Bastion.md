The **User Bastion** is an AWS Account for use as a centralized location for user management and login. The User Bastion account is separate from all other production/stage/lab infrastructure and requires that users assume roles into other AWS accounts in order to manage resources. MFA is required to assume any role.

See [`aws/organization/user-bastion`](https://github.com/CruGlobal/cru-terraform/tree/master/aws/organization/user-bastion) for further information on what the User Bastion account provides as well as the Terraform configuration.

## User Management
All users are managed through Terraform configuration in the [users](https://github.com/CruGlobal/cru-terraform/tree/master/users) folder. Bastion Users have permission to change their passwords, enable/reset MFA devices, and create API keys.

### Add a User
To add a new user to the the User Bastion, create a `Firstname_Lastname.tf` Terraform file using one of the existing files as a template. Follow the [CONTRIBUTING](https://github.com/CruGlobal/cru-terraform/blob/master/CONTRIBUTING.md) document to create a Pull Request. When Atlantis has applied the infrastructure changes, the user may receive one or more emails from [One Time Secret](https://onetimesecret.com/).
* When `console_access = true` (default), the user will receive an email that contains their Username and temporary Password.
* When `api_access = true`, the user will receive an email with an API access token and secret. These can be used with the AWS command line interface to assume roles, but only after MFA has been setup.

See [Setup Bastion User]() for step-by-step instructions a user can follow to configure password, MFA and API access/secret.

### Add User Permissions
Bastion users have no permissions in AWS except to manage their own user. All permissions are granted at the application or role level, and the user must assume the role, with MFA, before they can accomplish any AWS console or CLI tasks. Application and Role permissions are all managed through Terraform config.

#### Applications
You can give a bastion user permission to an application by adding them to the `developers` list of the application. This is usually defined in the `locals.tf` file and will grant the user permission to assume the application task role and perform any tasks that the application could do.
```terraform
# applications/{name}/{env}/locals.tf
locals {
  developers = [
    # user-bastion account names
    "Tony.Stark",
    "Bruce.Banner",
  ]
}
```
Some applications may handle permissions differently, as well as providing different levels of permissions for developers or contractors. Contact AWSInfrastructure@cru.org or the lead application developer for questions on how a specific app may handle permissions.

Application task roles are also utilized by `ecs_config` to deploy the application, manage secrets, and run an application locally. See [ecs_config](https://github.com/CruGlobal/ecs_config/blob/master/README.md) for more information.

#### Roles
**TODO:** We are still in the process of building and figuring out roles.

### Remove a User
To remove a user from the User Bastion, you delete the `Firstname_Lastname.tf` file, create a Pull Request and Atlantis will remove the user from the infrastructure. You should also search Terraform config for references to the user (in `locals.tf' or other files) and remove them as well.

To leave a user in the User Bastion and just remove them form a specific application, you'll just remove them from the `locals.tf` and Atlantis will revoke their access to that application.

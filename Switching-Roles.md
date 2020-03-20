Switching roles enables you to manage resources across AWS accounts using your User Bastion user. When you switch
roles, you temporarily take on the permissions assigned to the new role. When you exit the role, you give up those
permissions and get your original permissions back.

This page will guide you, step-by-step, through using the User Bastion account to switch roles and gain permissions
in other Cru AWS Accounts.

#### Background
Cru utilizes a separate AWS account to manage all users. This account is known as the **User Bastion** and it provides a
separation between users and application infrastructure. See [User Bastion](User-Bastion.md) if you want more information or are just
curious about it.

# Step-by-Step
This guide requires that you have a **User Bastion** account with MFA enabled and have been granted permissions in another Cru AWS account.
Contact AWSInfrastructure@cru.org if you have any questions or require access.
1. [Login to the User Bastion](#login-to-the-user-bastion)
2. [Switch Role](#switch-role)

# Login to the User Bastion
#### 1. Login to AWS
[[images/sign-in.png]]

You can login to AWS using the URL: https://cru-users.signin.aws.amazon.com/console?region=us-east-1

Enter your Username and Password and click **Sign In**.

#### 2. Multi-factor Authentication
[[images/mfa.png]]

You'll now be prompted to enter an MFA code. Doing so and clicking **Submit** will successfully sign in.

# Switch Role
This section will guide you through switching roles to another AWS account.

#### 1. Switch Role
[[images/my-security-creds.png]]

To switch roles, you'll need to go to the **Switch Role** page. You can get there by clicking on your Username in the top right of the AWS console, and then **Switch Role** in the dropdown.

#### 2. Switch Role (optional)
[[images/switch-role.png]]

If you've never switched roles before, you'll be taken to a page with information about switching roles in AWS. Click **Switch Role** to continue.

#### 3. Switch Role Details
[[images/switch-role-details.png]]

In order to switch roles to another Cru AWS account, you'll need the **Account** number of the account you are switching to. This number should have been provided to you, if not, we have a list [here](https://github.com/CruGlobal/cru-terraform/blob/master/README.md#aws-accounts) or you can email us at AWSInfrastructure@cru.org.

The **Role** will be of the form `User/First.Last`, where First.Last is the same as your AWS username.

You can also enter an optional **Display Name** and **Color**. These will be displayed in the Identity Menu when this is the active role.

Click **Switch Role** to continue.

If it's been more than two hours since you logged into the User Bastion account, you will need to re-login in order to switch roles. All Cru Accounts require that the MFA token used to be less than two hours old.

#### 4. Switch Role Success
[[images/switch-role-success.png]]

Successfully switching roles will take you to the AWS Console with the new Role in the upper right menu.

You are now in thw switch AWS account and can perform and tasks for which you've been given permissions.

You can switch back to the User Bastion account by clicking **Back to First.Last** in the Identity Menu or clicking **Sign Out**.

### :tada: **Congratulations** :tada:
You've been given access to Cru's Amazon Web Services.

This page will guide you, step-by-step, through setting up your user account.

#### Background
Cru utilizes a separate AWS account to manage all users. This account is known as the **User Bastion** and it provides a
separation between users and application infrastructure. See [User Bastion](User-Bastion.md) if you want more information or are just
curious about it.

So, on to the good stuff...

# Step-by-Step
1. [One Time Secret Email](#one-time-secret-email)
2. [Login to the User Bastion](#login-to-the-user-bastion)
3. [Configure an MFA device](#configure-an-mfa-device)
4. [Generate API key/secret](#generate-api-keysecret)
5. [Configure AWS CLI](#configure-aws-cli)

# One Time Secret email
You've received an email that says:
```text
From: awsinfrastructure@cru.org
Subject: awsinfrastructure@cru.org sent you a secret

We have a secret for you from awsinfrastructure@cru.org:

https://onetimesecret.com/secret/q214ZzWzbHDMDiVbTin93prXNz1lsp

If you don't know the sender or believe it to be spam, send us the details here:
https://onetimesecret.com/feedback
```
[One Time Secret](https://onetimesecret.com/about) is a service we use to securely send secrets and passwords without leaving a copy of them in an instant messaging app, email or fax. **It is safe to click on the link in the email.**

#### 1. View Secret
[[images/view-secret.png]]

When you click `View Secret`, you'll never be able to open it again, so make sure to save the contents somewhere, or leave the browser tab open until you've completed your user setup.

#### 2. Message for you
[[images/message-for-you.png]]

This is the contents of the secret we sent you. It includes a link to this guide, as well as your Username and temporary Password. Copy the Username and Password as you'll need them in the next step, [Login to the User Bastion](#login-to-the-user-bastion).
If you've lost your Username or Password and can't proceed with the next step, let us know and we can reset and re-send the One Time Secret email.

# Login to the User Bastion
In this section you'll login to the User Bastion and set up a new password.

#### 1. Login to AWS
[[images/sign-in.png]]

You can login to AWS using the URL: https://cru-users.signin.aws.amazon.com/console?region=us-east-1

Enter the Username and Password provided in the One Time Secret and click **Sign In**. The **Account ID** should be pre-populated, but if it isn't, use `cru-users` as the value.

#### 2. Change your Password
[[images/change-password.png]]

The Password provided in the One Time Secret was temporary. You will need to set your own password to continue. The password requirements are:
* Minimum length of 16 characters.
* Requires at least 1 lowercase character.
* Requires at least 1 uppercase character.
* Requires at least 1 number.
* Requires at least 1 symbol.

We recommend using a Password Manager (ex: [LastPass](https://www.lastpass.com/)) to generate and save passwords for you.

# Configure an MFA device
This section will guide you through adding a virtual MFA (multi-factor authentication) device to your account. We require MFA as an added security measure for any actions performed in AWS.

#### 1. My Security Credentials
[[images/my-security-creds.png]]

To configure MFA, you'll need to go to the **My Security Credentials** page. You can get there by clicking on your Username in the top right of the AWS console, and then **My Security Credentials** in the dropdown. You can also get there by going to `https://console.aws.amazon.com/iam/home?region=us-east-1#/security_credentials`.

#### 2. Assign MFA device
[[images/assign-mfa.png]]

You'll want to scroll down to the **Multi-factor authentication (MFA)** section and click on the **Assign MFA device** button.

#### 3. Manage MFA device
[[images/manage-mfa-device.png]]

Select **Virtual MFA device** and click **Continue**.

#### 4. Set up virtual MFA device
[[images/setup-virtual.png]]

To configure MFA, you'll need a Multi-factor application installed on your mobile device. We recommend either Google Authenticator ([iOS](https://apps.apple.com/us/app/google-authenticator/id388497605), [Android](https://play.google.com/store/google.authenticator)) or [Authy](https://authy.com/).

Once installed, click on the **Show QR code** link, then follow the app's directions for scanning the code and setting up the account.

When complete, you'll need to enter two consecutive codes. That means entering one, then waiting approximately 30 seconds and entering the second one.

When done, click **Assign MFA** to finalize configuration of the MFA device.

#### 5. MFA Success
[[images/mfa-success.png]]

You've now successfully configured and MFA device for your account. Click **Close** to continue.

#### 6. Sign Out
[[images/my-security-creds.png]]

As stated earlier, any action in AWS requires authenticating with an MFA device. The one exception is assigning a new MFA device. To proceed, you'll need to Sign Out and Sign back in again.

You can Sign Out by clicking on your Username in the top right, then **Sign Out** from the drop down.

#### 7. Sign In
[[images/sign-in.png]]

You can login to AWS using the URL: https://cru-users.signin.aws.amazon.com/console?region=us-east-1

Enter your Username and Password (the new one you setup in [Login to the User Bastion](#login-to-the-user-bastion)) and click **Sign In**.

#### 8. Multi-factor Authentication
[[images/mfa.png]]

You'll now be prompted to enter an MFA code. Doing so and clicking **Submit** will successfully sign in.

# Generate API key/secret
This section will guide you through generating an API key and secret for use through programmatic APIs such as the
AWS command line interface or Ruby/JavaScript SDKs. Only developers or individuals who have been instructed to use API access should setup an API key/secret.

#### 1. My Security Credentials
[[images/my-security-creds.png]]

To configure API key/secret, you'll need to go to the **My Security Credentials** page. You can get there by clicking on your Username in the top right of the AWS console, and then **My Security Credentials** in the dropdown. You can also get there by going to `https://console.aws.amazon.com/iam/home?region=us-east-1#/security_credentials`.

#### 2. Access keys for CLI, SDK, & API access
You'll want to scroll down to the **Access keys for CLI, SDK, & API access** section and click on the **Create access key** button. The button will be disabled if you have not [Configured an MFA device](#configure-an-mfa-device) or used an MFA token to Sign In.

#### 3. Create access key
[[images/create-access-key.png]]

Your API key and secret have been generated. This is the only opportunity you'll have to view or download (Download .csv file) the secret. Save the key and secret in a safe location. You'll need both values when configuring the CLI or using them in an SDK.

Click **Show secret access key** to view and copy the secret, and **Close** when you're done.

## Configure AWS CLI
This section will guide you though configuring the AWS command line interface. You wil need the key/secret from the previous section to continue.

#### 1. Install AWS CLI
We recommend using [Homebrew](https://brew.sh/) to install and manage applications on Mac. Follow the instructions on the Homebrew page to install it if you haven't already.
```shell script
brew install awscli
```

#### 2. Migrate Existing key/secret
If you've used the AWS CLI in the past, chances are you've already got an API key/secret for the `cruds` account.
We require that the User Bastion API key/secret are the default credentials in the AWS CLI as the `cruds` access will
eventually be turned off. If you have not used the AWS CLI previously, skip to [3. Configure `aws`](#3-configure-aws).

Edit `~/.aws/credentials` and rename the `default` profile to `cruds`:
```diff
- [default]
+ [cruds]
aws_access_key_id = AKIAQ2EYLEMJQDR2SREP
aws_secret_access_key = Mjtrj8Rn4fpGU9l5jB6o/0DIYCJpF146QzOi3G8PDexI6fB6NLN
```

And edit `~/.aws/config`:
```diff
- [default]
+ [profile cruds]
region=us-east-1
output=json
```

You'll be able to continue using the `cruds` account by passing `--profile cruds` to the `aws` command, or setting `AWS_PROFILE=cruds` in the environment.
```shell script
# examples of using cruds profile
aws --profile cruds s3 cp filename.txt s3://bucket/
AWS_PROFILE=cruds prod_console
```

#### 3. Configure `aws`
You will need the API key/secret from the previous section to configure AWS CLI. Run the `aws configure` command and enter the values when prompted.
```shell script
aws configure
AWS Access Key ID [None]: AKIAQ2EYLEMJQDR2SREP
AWS Secret Access Key [None]: Mjtrj8Rn4fpGU9l5jB6o/0DIYCJpF146QzOi3G8PDexI6fB6NLN
Default region name [None]: us-east-1
Default output format [None]: json
```

#### 4. Test your credentials
You can test the AWS CLI and your key/secret by executing the following command. It will return the AWS IAM identity of the current user.
```shell script
aws sts get-caller-identity
```
```json
{
    "UserId": "AKIAQ2EYLEMJQDR2SREP",
    "Account": "725722162525",
    "Arn": "arn:aws:iam::725722162525:user/Tony.Stark"
}
```

# That's It!
You've successfully set up your AWS user, MFA device and API key/secret (optional). If you are a developer/contractor
working on an application, you may now have access manage the apps secrets, run the app locally, and issues commands
(s3, sns) on behalf of the application. See [ecs_config](https://github.com/CruGlobal/ecs_config/blob/master/README.md#commands)
for a list of commands that use MFA to interact with applications running in ECS.

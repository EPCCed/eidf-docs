# User accounts on Cirrus

!!! important "Cirrus projects on EIDF Portal and on EPCC SAFE"
    There are two approaches to managing project resources and accounts on Cirrus: using the EIDF Portal website or using the EPCC SAFE website. Typically, each project will use one of these approaches. If you have an EIDF project (i.e. the project code is something like `eidf001`) then you should use the EIDF Portal. If your project code is not in this form, you should use [EPCC SAFE](https://safe.epcc.ed.ac.uk) to manage the project and accounts instead. Documentation on the SAFE approach is available in the dedicated [Cirrus documentation](https://docs.cirrus.ac.uk).

If your project has been setup for Cirrus access then you will be able to create/setup accounts to allow you to use Cirrus. In order to use Cirrus, you must first setup accounts for users in the project and then grant access to Cirrus to those accounts.

!!! tip "Existing accounts can be granted Cirrus access"
    If people already have accounts within the project (for example to access VMs) you should skip the account creation step and go straight to adding access.

## Managing user accounts

Accounts are managed by the project lead or project managers.

### Create a user account

User accounts allow project members to log in to Cirrus via SSH or on the Open OnDemand web interface. The project lead and project managers manage user accounts for each member of the project. Users usually use one account (username) to log in to Cirrus in the project; however, a user may have multiple accounts in a project, for example for different roles.

1. Select your project at [https://portal.eidf.ac.uk/project/](https://portal.eidf.ac.uk/project/).
2. From the project page in the portal click on the 'Create account' button under the 'Project Accounts' table at the bottom
3. Complete the 'Create User Account' form as follows:

    1. Choose 'Account user name': this could be something sensible like the first and last names concatenated (or initials) together with the project name. The username is unique across all EPCC systems so the user will not be able to reuse this name in another project once it has been assigned.
    1. Select the project member from the 'Account owner' drop-down field
    1. Click 'Create'

The user can now [setup SSH access](#set-up-cirrus-ssh-access) to allow them to login to Cirrus.

### Adding access to Cirrus for a user account

User accounts can be granted or denied access to Cirrus.

1. Click 'Manage' next to an existing user account in the 'Project Accounts' table on the project page, or click on the account name and then 'Manage' on the account details page
2. Select the checkboxes in the column "Access" for Cirrus
3. Click the 'Update' button
4. After a few minutes, the job to give them access to Cirrus will complete and the account status will show as "Active".

## Set up Cirrus SSH access

These steps should be completed by the user account owner.

To access Cirrus via SSH from your terminal or console, you will need:

1. An EIDF project account to have been created for you.
2. Access to Cirrus to have been granted for your project account.

The above steps need to be done by your project lead.

Once your account has been created and access granted, you need to set up your SSH access as follows:

1. [Create SSH private and public keys](#create-ssh-private-and-public-keys) on the host from which you want to access the EIDF VM via SSH.
1. [Add the public key to your project account](#add-the-public-key-to-your-project-account) within the EIDF Portal.
1. [Get a multi-factor authentication app](#get-a-multi-factor-authentication-app).
1. [Set up multi-factor authentication](#set-up-multi-factor-authentication) for your project account within the EIDF Portal.

Once you have done these setup steps, you can [connect to Cirrus via SSH (on Cirrus documentation website)](https://docs.cirrus.ac.uk/user-guide/connecting/#logging-in).

### Create SSH private and public keys

To create SSH private and public keys on the host from which you want to access Cirrus via SSH:

1. Run `ssh-keygen` as follows:

    * **EITHER** (recommended) Create private and public keys with a custom file name defined by you, where `-f <key_file>` specifies the path of the private key file to be created:

        ```bash
        ssh-keygen -f $HOME/.ssh/<key_file>
        ```

        For example:

        ```bash
        ssh-keygen -f $HOME/.ssh/id_ed25519_eidf000
        ```

        !!! Tip "Naming the private key file"

             It is recommended that the private key file name include both the default algorithm used to create the key, `ed25519`, and the EIDF project number, `<project_id>` i.e., `<key_file>` is `id_ed25519_eidf<project_id>`. This can be useful if you have multiple keys for multiple projects or for other services. However, your choice of key name is up to you.

    * **OR** Create private and public keys with a default file name:

        ```bash
        ssh-keygen
        ```

        You will be prompted to specify the key file name. For example:

        ```bash
        Enter file in which to save the key (/home/some-user/.ssh/id_ed25519):
        ```

        Press Enter/Return to accept the default.

        !!! Warning "`.ssh/id_ed25519 already exists. Overwrite (y/n)?`"

            If you have an existing key with the default name, then you will see this request. It is recommended that you enter `n` and then go down to [Add the public key to your project account](#add-the-public-key-to-your-project-account).

            If you enter `y`, your current key will be overwritten, and a new public and private key created, and any services that you currently use it to access will need to have your new public key registered with them.

        The default private key file name has a prefix `id_` followed by the default algorithm used to create the key e.g., `ed25519`.

1. You will be prompted to enter, then re-enter a passphrase to protect your private key. For example:

    ```bash
    Generating public/private ed25519 key pair.
    Enter passphrase for "/home/some-user/.ssh/id_ed25519_eidf000" (empty for no passphrase):
    Enter same passphrase again:
    ```

    Whenever you use the private key, you will be prompted for the passphrase.

    !!! Tip "Use a unique non-empty passphrase"

        It is **strongly recommended** that you use a unique, **non-empty**, passphrase for each key that your create.

1. Private and public key files will be created in your `.ssh` directory:

    ```text
    Your identification has been saved in /home/some-user/.ssh/id_ed25519_eidf000
    Your public key has been saved in /home/some-user/.ssh/id_ed25519_eidf000.pub
    ...
    ```

    The files are:

    * `.ssh/<key_file>`, the private key file, which includes the private key itself. **Do not** share your private key with anyone.
    * `.ssh/<key_file>.pub`, a complementary public key file, which shares the private key file name with a `.pub` suffix. The public key file has content:

        ```text
        <key_type> <base64_encoded_public_key> <comment>
        ```

        The default `<key_type>` is `ssh-ed25519`.

        The default `<comment>` is `<username>@<hostname>` where `<username>` and `<hostname>` are inferred by `ssh-keygen` from your local host. You can specify a comment by using the `ssh-keygen` parameter `-C <comment>`.

### Add the public key to your project account

To add the public key to your project account:

1. On the [Your Projects](https://portal.eidf.ac.uk/project) page within the [EIDF Portal](https://portal.eidf.ac.uk/), click your project. Your selected project's page will appear.
2. Within the 'Your Accounts' table, click your account username. Your 'User Account Info' page will appear.
3. Under 'Credentials', click the **+ (plus)** button.
4. Either: 
    1. Paste the contents of the public key file, `$HOME/.ssh/<key_file>.pub`, into the **Credential** field; or
    2. Click **Choose File** and select the public key file, `$HOME/.ssh/<key_file>.pub`
5. Click **Upload Credential**.

The 'User Account Info' page will reappear. Your public key will be shown in the 'Credentials' table. An excerpt of the start of the public key will be shown under 'Credential' and the public key's comment will be shown under 'Identifier'.Initially, the public key will have a 'Status' of 'Pending'. If you refresh the page, the 'Status' will eventually update to 'Active'.

!!! Warning "Delay in public key being usable"

    There may be a lag, possibly of a few minutes, between a public key being added and it being usable, even if the public key is marked as 'Active'. This is due to the time taken for the update to be reflected across the EIDF infrastructure.

### Get a multi-factor authentication app

To provide additional security, Cirrus uses multi-factor authentication (MFA). When you access an EIDF VM with the EIDF Gateway you will be prompted not only for your private key's passphrase but also for a time-based one-time password (TOTP) code. To provide this password you will need to have installed a suitable authenticator app on your mobile device. There are many such apps available. Popular options include:

* [Apple Passwords app](https://support.apple.com/en-gb/120758)
* [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2)
* [Microsoft Authenticator](https://www.microsoft.com/en-gb/security/mobile-authenticator-app)

!!! Note "Your mobile device and EIDF"

    Use of these apps does not require you to register your mobile device with the EIDF infrastructure. Instead, these apps rely on the use of a shared secret between the EIDF infrastructure and the app. How this secret is shared is described in the next section.

### Set up multi-factor authentication

To set up multi-factor authentication for your project account within the EIDF Portal:

1. On the [Your Projects](https://portal.eidf.ac.uk/project) page within the [EIDF Portal](https://portal.eidf.ac.uk/), click your project. Your selected project's page will appear.
2. Within the 'Your Accounts' table, click your account username. Your 'User Account Info' page will appear.
3. Click **Set MFA Token**. The 'Set MFA token' page will appear. This will show both a QR code and a **Key** field with a complementary key.
4. Within your authenticator app, either scan the QR code or enter the key value. Your authenticator app will add an entry for your project account username and display a TOTP code.
5. Enter the TOTP code from your authenticator app into the **Verification code** field in the EIDF Portal.
6. Click **Set Token**.

The 'User Account Info' page will reappear, with the text 'Added MFA Token'. The 'MFA token' entry on the 'User Account Info' page will show a tick/check mark.

## Access Cirrus

### Access via SSH

See:

- [Connect to Cirrus via SSH (on Cirrus documentation website)](https://docs.cirrus.ac.uk/user-guide/connecting/#logging-in).

### Access via Open OnDemand web portal

See:

- [Using Open OnDemand (on Cirrus documentation website)](https://docs.cirrus.ac.uk/user-guide/open_ondemand/).
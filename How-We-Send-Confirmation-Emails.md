In order to allow users to create their own accounts on nettsl.org, we allow them to register with a confirmation email. The two major components in this process are:
- AWS SES (Simple Email Service). Setting up our own mail server would be difficult and potentially insecure/costly. Instead, we use AWS's built-in mailing service. 
- The `nettemail` plugin, located in `auth/nettemail`. This plugin was originally developed for NETT 2.2. It overrides Moodle's default email self-registration. The script which actually sends the email is `auth/nettemail/nettSendEmail.php`.

Essentially, the order of operations is (simplified)
1. NETT receives an account registration from a user,
2. NETT builds the email and the confirmation link,
3. NETT accesses an IAM account which has permission to send this email via SES,
4. The user receives the email via amazonses. 

Step 3 is the most vital. How do we communicate with our AWS account? We do have a daily limit of sent emails (50k), as well as a sending reputation to uphold, so we want to make sure we are the only people who can send emails via our AWS account. It turns out there's many ways to set this up.

## The Old Way
Once AWS SES is setup, we can create a dedicated AWS IAM user that can send emails through SES. Then, we can create an Access Key for the IAM user that has access to SES on our AWS account. This key is essentially a short token with an associated secret that is only available at the time of key creation. Using these two credentials, we access our IAM account programmatically. This account has permission to invoke the SMTP (Simple Mail Transfer Protocol) in order to send an email via SES. This is called a permission policy and is shown below in JSON. 

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ses:SendRawEmail",
            "Resource": "*"
        }
    ]
}
```

We can utilize our IAM credentials on our website with many different methods. Previously, we have used the PHPMailer package to in `nettSendEmail.php` to authenticate ourselves to IAM and send an email. The credentials were simply passed as strings to a PHPMailer object. 
  
There are many ways to obfuscate the credentials -- through secrets managers or environmental variables -- but we simply hard-coded the values. Theoretically, this could be fine, since our code is in a private GitHub repository, but this method is not recommended. At some point recently, these SES credentials were exposed and used to send about 7000 spam emails. This could be due to the issue I just described, or many other issues. Note that we are fairly sure they only had access to the IAM user and not anything else since the live site's EC2 instance did not log any email sends. Regardless, it was a wake-up call to change how we handle our email service. 

## The New Way
This method is recommended by AWS for sending emails from services hosted on EC2 instances. At the end of this article, I have linked the resources I used to put this together. The issue with the Old Way is that anyone who has access to our IAM SES credentials could send emails with it. AWS has made a way to limit the accessibility of IAM credentials, while making it easier for developers to manage them. This is through IAM Roles. Our IAM user for sending emails (called ses-smtp-user) still has the same permissions as above. However, we have added a Role to the user. Roles allow other AWS resources to invoke IAM users to do things like send an email. So, I have set up a Role called EC2_Send_Email_Via_SES with the following policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "ses:SendEmail",
                "ses:SendRawEmail"
            ],
            "Resource": [
                "arn:aws:ses:*:<NETT-AWS-ACCOUNT-ID>:identity/*",
                "arn:aws:ses:*:<NETT-AWS-ACCOUNT-ID>:configuration-set/*"
            ]
        }
    ]
}
```

I have replaced our AWS Account ID for safety. This Role policy allows resources within our AWS account to access the listed actions through our ses-smtp-user IAM account. We can then assign this role to the EC2 instance which is running the live site to give that instance access to that IAM user. What this means is that credentials for the IAM account will be exposed directly to the EC2 instance. Moreover **AWS will cycle these credentials intermittently**, meaning credentials will only be valid for a short period. 

Previously, we accessed our credentials by hard-coding them into `nettSendEmail.php`. How do we access these regularly cycled credentials within `nettSendEmail.php`? Once again, there are a few ways to do this, but what is most likely the best way is through AWS's SDK (Software Development Kit) for PHP. This is essentially a PHP extension that we can access in `nettSendEmail.php`, which provides a client for sending emails via SES. This is very similar to PHPMailer, but a bit nicer. This is because the AWS SDK for PHP already knows where to find our IAM user credentials, even if we (the developers) don't. This means we don't have to store credentials within the file itself, eliminating one route for exposing our credentials. In order to install this, we needed to install Composer, which is a package manager for PHP. 

With this package installed, I rewrote `nettSendEmail.php` to use the SES client rather than the PHPMailer one. This change happened in the following commit (though more work could follow to clean it up) https://github.com/Servant-Heart/nett/commit/541bf19b10bb2f4521ca5c5a7378fa7ea17bc335. Notice how the SesClient object never asks for credentials -- the SDK already knows where to find them. 

## Preventing Our Emails from Being Marked as Spam

Starting in 2024, Google began requiring DMARC (Domain-based Message Authentication, Reporting, and Conformance) compliance to prevent. This was causing our registration emails to be sent to spam on Gmail accounts. This is because the domain that delivered our mail and the sending address did not match. Our mail was delivered via amazonses.com with nett.moodle@gmail.com as the sender. Because these domains did not match, we failed to be DMARC compliant. 
  
In order to be DMARC compliant, we had to set up SES such that our mail was delivered via *our* domain (nettsl.org) and an email address within that domain. In order to do that, we needed to set up a custom MAIL FROM domain. [This article from AWS](https://docs.aws.amazon.com/ses/latest/dg/mail-from.html) details this process. Since Route 53 handles our DNS resolution (even though GoDaddy owns the domain), setting up the necessary records (MX, DKIM, and SPF) is fairly straightforward. Once this is done, we can send emails from **any** address in the domain. We just had to simply change the `$sender` variable in `nettSendEmail.php` to something like `register@nettsl.org`. Now, our mail is delivered via nettsl.org, and the sender is within nettsl.org. Combined with our SPF and DKIM records, this makes us DMARC compliant.
  
Note that register@nettsl.org does not have an email inbox, so it cannot receive emails. Instead, we have changed the REPLY TO field of the registration email to our Gmail, nett.moodle@gmail.com. This means that if anyone replies to a registration email, that reply is sent to our gmail. 

## Summary
So here's a more detailed rundown of how we send an email:
1. NETT receives an account registration from a user,
2. NETT builds the email and the confirmation link,
3. NETT invokes the AWS SDK for PHP to find the credentials for accessing an IAM user which can send emails,
4. AWS authenticates NETT as the IAM user ses-smtp-user, allowing it to utilize the user's ability to send emails with SES,
5. The user receives the email via amazonses. 

Note that this does have some caveats:
- Our emails are still sent to spam in Gmail inboxes. Working on this!
- Moodle's built-in Test Outgoing Email Configuration page does not accurately reflect the status of the email self-registration system. 
- This adds two dependencies in Composer and the AWS SDK for PHP. 
- Only time will tell if this method is effective at stopping email spammers. 

## Resources: 
- [Sending email through Amazon SES using an AWS SDK](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-using-sdk-programmatically.html#send-an-email-using-sdk-programmatically-examples). Provides a code example for sending emails. States that you need to "create a shared credentials file" -- not necessary. 
- [Installing the AWS SDK for PHP Version 3](https://docs.aws.amazon.com/sdk-for-php/v3/developer-guide/getting-started_installation.html). Note that Version 3 refers to the SDK, not to PHP. Many Composer tutorials will include details about how to use Composer to set up a project, but this accurately reflect the necessary steps for a project that already exists. **Note that composer will be resistant to being used in a write-only repository, like that which NETT code is stored on a webserver (`/var/www/html`)**. Just use sudo and go past the warnings. 
- [Email format in Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/send-email-concepts-email-format.html).
- [Use an IAM role to grant permissions to applications running on Amazon EC2 instances](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html?icmpid=docs_iam_console).
- [Retrieve security credentials from instance metadata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-security-credentials.html). Has good info on how to test that an EC2 instance has access to an IAM account without sending an email (or doing anything else). 
- [Identity and access management in Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/control-user-access.html). General reference on the relationship between IAM and SES. 
- [Leverage IAM Roles for email sending via SES from EC2 and eliminate a common credential risk](https://aws.amazon.com/blogs/messaging-and-targeting/leverage-iam-roles-for-email-sending-via-ses-from-ec2-and-eliminate-a-common-credential-risk/). Blog post that walks through the steps of setting up the IAM permission policies/role. 
- [Amazon Simple Email Service -- AWS SDK for PHP 3.x Reference](https://docs.aws.amazon.com/aws-sdk-php/v3/api/api-email-2010-12-01.html). Documentation for *all* SES capabilities within the AWS SDK PHP. You are probably looking for the sendEmail or sendRawEmail function. 
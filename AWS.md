# AWS

## General information on using AWS CLI in Linux

### API & CLI Pre-requisites

* Access to an [AWS Account](https://aws.amazon.com/account/sign-up)
  - Free Tier will work for most casual experimentation
* Environment with installation of [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#cliv2-linux-install)

## Create API Account
* Log into the AWS Console with a root account (original account you signed up under)
* Open [IAM Users](https://us-east-1.console.aws.amazon.com/iamv2/home#/users) or use the search bar:

  ![image](https://user-images.githubusercontent.com/1840682/196053941-9543f462-a13c-4582-a0e7-44fddc1e9090.png)

* Create a new user

  ![image](https://user-images.githubusercontent.com/1840682/196054065-075aa6ac-6633-4417-91ca-3f6bbe1a68f8.png)<br />

  For example:

  ![image](https://user-images.githubusercontent.com/1840682/196054188-73751e19-f4b3-4c6c-89bc-7ac48be37cb1.png)<br />

  For security reasons, only select "Programmatic access" for this account. Use your root account, ideally with MFA, for the management console

* Create a group with the needed permissions for the account's purpose. You may wish to grant EC2 permissions if you're creating instances, for example. A permissions boundary may be desired. This is beyond the scope of this document. If you don't know what it is, don't set it

  ![image](https://user-images.githubusercontent.com/1840682/196054779-f65fb4a0-ecd2-4b7e-95b4-993b252ea2ba.png)

* Optionally add tags. This is for your own future reference. It's not required and of limited value for personal AWS accounts with a few resources
* Review & Create the user. Be sure to save the Access key ID and Secret access key in a safe place!

  ![image](https://user-images.githubusercontent.com/1840682/196055215-7ef2b7e1-3367-44ca-bc68-3b1483fcb25d.png)

* Configure AWS CLI to use your new account's credentials. In this example I've already created a container that I've logged into with a non-privileged account:  

  ![image](https://user-images.githubusercontent.com/1840682/196056127-8e09bd82-a026-4bda-833d-961bc53ca417.png)






 

  



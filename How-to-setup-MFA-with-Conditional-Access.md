![Blue Dotted Friendly Corporate Corporate X-Frame Banner (1)](https://user-images.githubusercontent.com/129883775/230056751-0d70d3bb-d311-4f50-9893-0d6a06de8d1c.png)

This guide will quickly run through how to setup MFA using conditional Access. 

Business case:
_We want to setup MFA for all users except the group of users "Dept_FirstResponders"._

**Guide:**
First navigate to the [Azure Portal](https://portal.azure.com/) and sign in using an account with relevant permissions

_To set up Conditional Access policies in Azure, you need to have the following permissions:

* Global Administrator or Conditional Access Administrator role assigned to your account.
* The Azure AD Premium P1 or P2 license assigned to your account.
* Read and write permissions to the Conditional Access policies.
Note that you can assign the Conditional Access Administrator role to a user or group of users, which allows them to create, edit, and delete Conditional Access policies without requiring global administrative permissions._

Go to the Security Section > Conditional Access

Under the polices tab click + New Policy
Then firstly select "Users" and then All users [Do not click save straight after this] From here you then want to click Exclude.
Under Exclude you want to firstly put yourself or a global administrator - this is so you don't lock yourself out. Then you want to put the excluded group which in the business case of this example is "Dept_FirstRespinders" this will exclude both your account/global admin account and the users in the group Dept_FirstRespinders.

To apply the MFA Rule now go to Grant in the Conditional Access Policy and tick "Require multifactor authentication"
![image](https://user-images.githubusercontent.com/129883775/230059231-f9893ae1-cda9-4ba6-9b20-d73f7600c8b8.png)

Once you have done this press save. This should now apply the policy to the parameters to meet the business case while also creating a breakglass point.


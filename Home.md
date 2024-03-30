Create a community DataBricks Account

![](https://github.com/caswebxyz/pyspark/blob/main/1.DataBricks%20Account.png)

Create a Cluster using Compute option
![](https://github.com/caswebxyz/pyspark/blob/main/2.%20Compute%20Cluster.png)

Click on Compute option after mention name
![](https://github.com/caswebxyz/pyspark/blob/main/3.%20Compute%20Cluster.png)

Once the Cluster is ready - Create a Notebook
![](https://github.com/caswebxyz/pyspark/blob/main/4.%20Create%20Notebook.png)

Workspace location
![](https://github.com/caswebxyz/pyspark/blob/main/5.%20Create%20Notebook%20-%20workspace%20loc.png)

![](https://databricks-prod-cloudfront.cloud.databricks.com/public/4027ec902e239c93eaaa8714f173bcfc/7173136555110863/1315304516185615/4073385041663006/latest.html)

`Create First Pyspark Notebook `

- Create a table and upload googleplaystore.csv data
- Create a Notebook & read data
- Format and Cleanse data
- Fetch top rows using sql interpreter 

Download csv dataset from - https://github.com/caswebxyz/pyspark/blob/main/googlestore.csv

![](https://github.com/caswebxyz/pyspark/blob/main/pyspark%20table%20example.ipynb)[https://github.com/caswebxyz/pyspark/blob/main/pyspark%20table%20example.ipynb](https://github.com/caswebxyz/pyspark/blob/main/pyspark%20table%20example.ipynb)

![](https://github.com/caswebxyz/pyspark/blob/main/6.%20Create%20Table.png)

![](https://github.com/caswebxyz/pyspark/blob/main/7.%20Create%20Table.png)

![](https://github.com/caswebxyz/pyspark/blob/main/8.%20AWS%20Login.png)

![](https://github.com/caswebxyz/pyspark/blob/main/11.%20AWS%20S3%20File.png)

![](https://github.com/caswebxyz/pyspark/blob/main/12.%20AWS%20Upload%20S3%20File.png)

![](https://github.com/caswebxyz/pyspark/blob/main/13.%20AWS%20Upload%20S3%20File%20contents.png)

![](https://github.com/caswebxyz/pyspark/blob/main/14.%20AWS%20IAM.png)

![](https://github.com/caswebxyz/pyspark/blob/main/15.%20AWS%20IAM%20Add%20User.png)
![](https://github.com/caswebxyz/pyspark/blob/main/16.%20AWS%20IAM%20Add%20User.png)
![](https://github.com/caswebxyz/pyspark/blob/main/17.%20AWS%20IAM%20Add%20User.png)

![](https://github.com/caswebxyz/pyspark/blob/main/18.%20ConnectS3AWS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/19.%20ConnectS3AWS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/20.%20ConnectS3AWS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/21.%20%20Enable%20DBFS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/22.%20%20Enable%20DBFS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/223%20%20Enable%20DBFS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/24.Enable%20DBFS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/25.Enable%20DBFS.png)

![](https://github.com/caswebxyz/pyspark/blob/main/26.Enable%20DBFS.png)
![](https://github.com/caswebxyz/pyspark/blob/main/27.Enable%20DBFS.png)
![](https://github.com/caswebxyz/pyspark/blob/main/28.Enable%20DBFS.png)
![](https://github.com/caswebxyz/pyspark/blob/main/29.AWSS3pyspark.png)

![](https://github.com/caswebxyz/pyspark/blob/main/30.AWSS3pyspark.png)
![](https://github.com/caswebxyz/pyspark/blob/main/31.AWSS3pyspark.png)
![](https://github.com/caswebxyz/pyspark/blob/main/32.AWSS3pyspark.png)

`### Create a Unity Catalog metastore`
https://docs.databricks.com/en/data-governance/unity-catalog/create-metastore.html

```
Before you begin
Before you begin, you should familiarize yourself with the basic Unity Catalog concepts, including metastores and managed storage. See [What is Unity Catalog?](https://docs.databricks.com/en/data-governance/unity-catalog/index.html).

You should also confirm that you meet the following requirements for all setup steps:

You must be a Databricks account admin.

Your Databricks account must be on the [Premium plan or above](https://databricks.com/product/pricing/platform-addons).

If you want to set up metastore-level root storage, you must have the ability to create S3 buckets, IAM roles, IAM policies, and cross-account trust relationships in your AWS account.

Step 1 (Optional): Create an S3 bucket for metastore-level managed storage in AWS
In this step, which is optional, you create the S3 bucket required by Unity Catalog to store managed table and volume data at the metastore level. You create the S3 bucket in your own AWS account. To determine whether you need metastore-level storage, see [(Optional) Create metastore-level storage](https://docs.databricks.com/en/data-governance/unity-catalog/get-started.html#metastore-storage).

In AWS, create an S3 bucket.

This S3 bucket will be the metastore-level storage location for managed tables and managed volumes in Unity Catalog. This default storage location can be overridden at the catalog and schema levels. See [Managed storage](https://docs.databricks.com/en/data-governance/unity-catalog/index.html#managed-storage)

Requirements:

If you have more than one metastore, you should use a dedicated S3 bucket for each one.

Locate the bucket in the same region as the workspaces you want to access the data from.

The bucket name cannot include dot notation (for example, incorrect.bucket.name.notation). For more bucket naming guidance, see the [AWS bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html).

Make a note of the S3 bucket path, which starts with s3://.

If you enable KMS encryption on the S3 bucket, make a note of the name of the KMS encryption key.

Step 2 (Optional): Create an IAM role to access the storage location
In this step, which is required only if you completed step 1, you create the IAM role required by Unity Catalog to access the S3 bucket that you created in the previous step.

Role creation is a two-step process. First you simply create the role, adding a temporary trust relationship policy that you then modify in a later step. You must modify the trust policy after you create the role because your role must be self-assuming—that is, it must be configured to trust itself. The role must therefore exist before you add the self-assumption statement. For information about self-assuming roles, see this [Amazon blog article](https://aws.amazon.com/blogs/security/announcing-an-update-to-iam-role-trust-policy-behavior/).

Find your Databricks account ID.

Log in to the Databricks [account console](https://accounts.cloud.databricks.com/).

Click your username.

From the menu, copy the Account ID value.

In AWS, create an IAM role with a Custom Trust Policy.

In the Custom Trust Policy field, paste the following policy JSON, replacing <DATABRICKS-ACCOUNT-ID> with the Databricks account ID you found in step 1 (not your AWS account ID).

This policy establishes a cross-account trust relationship so that Unity Catalog can assume the role to access the data in the bucket on behalf of Databricks users. This is specified by the ARN in the Principal section. It is a static value that references a role created by Databricks. Do not modify it.

Copy to clipboardCopy
JSON
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": [
        "arn:aws:iam::414351767826:role/unity-catalog-prod-UCMasterRole-14S5ZJVKOTYTL"
      ]
    },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": {
        "sts:ExternalId": "<DATABRICKS-ACCOUNT-ID>"
      }
    }
  }]
}
Skip the permissions policy configuration. You’ll go back to add that in a later step.

Save the IAM role.

Modify the trust relationship policy to make it “self-assuming.”

Return to your saved IAM role and go to the Trust Relationships tab.

Edit the trust relationship policy, adding the following ARN to the “Allow” statement.

Replace <YOUR-AWS-ACCOUNT-ID> and <THIS-ROLE-NAME> with your actual IAM role values.

Copy to clipboardCopy
"arn:aws:iam::<YOUR-AWS-ACCOUNT-ID>:role/<THIS-ROLE-NAME>"
Your policy should now look like this (with replacement text updated to use your Databricks account ID and IAM role values):

Copy to clipboardCopy
JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": [
          "arn:aws:iam::414351767826:role/unity-catalog-prod-UCMasterRole-14S5ZJVKOTYTL",
          "arn:aws:iam::<YOUR-AWS-ACCOUNT-ID>:role/<THIS-ROLE-NAME>"
         ]
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "<DATABRICKS-ACCOUNT-ID>"
        }
      }
    }
  ]
}
In AWS, create an IAM policy in the same AWS account as the S3 bucket.

To avoid unexpected issues, you must use the following sample policy, replacing the following values:

<BUCKET>: The name of the S3 bucket you created in the previous step.

<KMS-KEY>: Optional. If encryption is enabled, provide the name of the KMS key that encrypts the S3 bucket contents. If encryption is disabled, remove the entire KMS section of the IAM policy.

<AWS-ACCOUNT-ID>: The Account ID of the current AWS account (not your Databricks account).

<AWS-IAM-ROLE-NAME>: The name of the AWS IAM role that you created in the previous step.

Copy to clipboardCopy
JSON
{
 "Version": "2012-10-17",
 "Statement": [
     {
         "Action": [
             "s3:GetObject",
             "s3:PutObject",
             "s3:DeleteObject",
             "s3:ListBucket",
             "s3:GetBucketLocation"
         ],
         "Resource": [
             "arn:aws:s3:::<BUCKET>/*",
             "arn:aws:s3:::<BUCKET>"
         ],
         "Effect": "Allow"
     },
     {
         "Action": [
             "kms:Decrypt",
             "kms:Encrypt",
             "kms:GenerateDataKey*"
         ],
         "Resource": [
             "arn:aws:kms:<KMS-KEY>"
         ],
         "Effect": "Allow"
     },
     {
         "Action": [
             "sts:AssumeRole"
         ],
         "Resource": [
             "arn:aws:iam::<AWS-ACCOUNT-ID>:role/<AWS-IAM-ROLE-NAME>"
         ],
         "Effect": "Allow"
     }
   ]
}
Note

If you need a more restrictive IAM policy for Unity Catalog, contact your Databricks representative for assistance.

Attach the IAM policy to the IAM role.

On the IAM role’s Permissions tab, attach the IAM policy that you just created.

Step 3: Create the metastore and attach a workspace
Each Databricks region requires its own Unity Catalog metastore.

You create a metastore for each region in which your organization operates. You can link each of these regional metastores to any number of workspaces in that region. Each linked workspace has the same view of the data in the metastore, and data access control can be managed across workspaces. You can access data in other metastores using [Delta Sharing](https://docs.databricks.com/en/data-sharing/index.html).

If you chose to create metastore-level storage, the metastore will use the the S3 bucket and IAM role that you created in the previous steps.

To create a metastore:

Log in to the Databricks [account console](https://accounts.cloud.databricks.com/).

Click Catalog icon Catalog.

Click Create Metastore.

Enter the following:

A name for the metastore.

The region where you want to deploy the metastore.

This must be in the same region as the workspaces you want to use to access the data. Make sure that this matches the region of the storage bucket you created earlier.

(Optional) The S3 bucket path (you can omit s3://) and IAM role name for the bucket and role you created in [Step 1 (Optional): Create an S3 bucket for metastore-level managed storage in AWS](https://docs.databricks.com/en/data-governance/unity-catalog/create-metastore.html#cloud-tenant-setup-aws).

Click Create.

When prompted, select workspaces to link to the metastore.

For details, see [Enable a workspace for Unity Catalog](https://docs.databricks.com/en/data-governance/unity-catalog/enable-workspaces.html).

Transfer the metastore admin role to a group.

The user who creates a metastore is its owner, also called the metastore admin. The metastore admin can create top-level objects in the metastore such as catalogs and can manage access to tables and other objects. Databricks recommends that you reassign the metastore admin role to a group. See [Assign a metastore admin](https://docs.databricks.com/en/data-governance/unity-catalog/manage-privileges/admin-privileges.html#assign-metastore-admin).

Enable Databricks management of uploads to managed volumes.

Databricks uses cross-origin resource sharing (CORS) to upload data to [managed volumes](https://docs.databricks.com/en/connect/unity-catalog/volumes.html) in Unity Catalog. See [Configure Unity Catalog storage account for CORS](https://docs.databricks.com/en/data-governance/unity-catalog/storage-cors.html).
```
![](https://github.com/caswebxyz/pyspark/blob/main/1.png)
![](https://github.com/caswebxyz/pyspark/blob/main/2.png)
![](https://github.com/caswebxyz/pyspark/blob/main/3.png)
![](https://github.com/caswebxyz/pyspark/blob/main/4.png)
![](https://github.com/caswebxyz/pyspark/blob/main/5.png)
![](https://github.com/caswebxyz/pyspark/blob/main/6.png)
![](https://github.com/caswebxyz/pyspark/blob/main/7.png)
![](https://github.com/caswebxyz/pyspark/blob/main/8.png)
![](https://github.com/caswebxyz/pyspark/blob/main/9.png)
![](https://github.com/caswebxyz/pyspark/blob/main/10.png)
![](https://github.com/caswebxyz/pyspark/blob/main/11.png)
![](https://github.com/caswebxyz/pyspark/blob/main/12.png)
![](https://github.com/caswebxyz/pyspark/blob/main/13.png)
![](https://github.com/caswebxyz/pyspark/blob/main/14.png)
![](https://github.com/caswebxyz/pyspark/blob/main/15.png)
![](https://github.com/caswebxyz/pyspark/blob/main/16.png)
![](https://github.com/caswebxyz/pyspark/blob/main/17.png)
![](https://github.com/caswebxyz/pyspark/blob/main/18.png)
![](https://github.com/caswebxyz/pyspark/blob/main/19.png)
![](https://github.com/caswebxyz/pyspark/blob/main/20.png)

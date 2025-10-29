# Create-a-S3-bucket-and-put-objects-in-bucket-through-local-PC-using-AWS-CLI

🎥 **Video Tutorial:** [https://youtu.be/mxeNyaXGsJM](https://youtu.be/O1UCqlA5cq0)

Step 1: Install and Configure AWS CLI

Install the AWS CLI from https://aws.amazon.com/cli/

Verify installation by running:
aws --version

Configure AWS CLI with your credentials:
aws configure
Enter the following details when prompted:
AWS Access Key ID: <Your_Access_Key_ID>
AWS Secret Access Key: <Your_Secret_Access_Key>
Default region name: us-east-1
Default output format: json

Step 2: Create a New S3 Bucket
Run the following command to create a new bucket:
aws s3 mb s3://my-demo-bucket-12345 --region us-east-1

To verify the bucket was created successfully:
aws s3 ls

Step 3: Upload Files to S3 Bucket

To upload a single file:
aws s3 cp "C:\Users\YourName\Documents\example.txt" s3://my-demo-bucket-12345/

To upload an entire folder:
aws s3 cp "C:\Users\YourName\Pictures" s3://my-demo-bucket-12345/ --recursive

Step 4: List Files in the Bucket
To view all files in your S3 bucket:
aws s3 ls s3://my-demo-bucket-12345/

To list all files recursively:
aws s3 ls s3://my-demo-bucket-12345/ --recursive

Step 5: Download Files from S3

To download a single file from S3 to your local system:
aws s3 cp s3://my-demo-bucket-12345/example.txt "C:\Users\YourName\Downloads\example.txt"

To download all files from the bucket:
aws s3 cp s3://my-demo-bucket-12345/ "C:\Users\YourName\Downloads" --recursive

Step 6: Delete Files or Bucket (Optional)

To delete a single file:
aws s3 rm s3://my-demo-bucket-12345/example.txt

To delete all files in a bucket:
aws s3 rm s3://my-demo-bucket-12345/ --recursive

To delete the entire bucket:
aws s3 rb s3://my-demo-bucket-12345 --force

Step 7: Verify Using AWS Console

Go to https://s3.console.aws.amazon.com/s3/home

Find your bucket name (e.g., my-demo-bucket-12345)

Check the uploaded files in your bucket

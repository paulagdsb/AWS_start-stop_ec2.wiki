### ## Welcome to the AWS_start-stop_ec2 wiki! 👩‍💻 

I create this repository because sometimes we need to stop/start more than one instance at the same time on AWS and the easiest way is using AWS Lambda!

On-demand-provisioning is one of the many advantages of Cloud computing and when we talk for example about a ERPs on companies that don't operate outside of office hours the best option is using Lambda to automate this process of turning off and on instances.

Let's start the step-by-step:

1- Create a custom AWS Identity and Access Management (IAM) execution policy as https://github.com/paulagdsb/AWS_start-stop_ec2/blob/main/IAM_ec2-policy and function for your Lambda function
2- After that, we create the lambdas using: 

TO START> https://github.com/paulagdsb/AWS_start-stop_ec2/blob/main/start-ec2-lambda-function 
TO STOP> https://github.com/paulagdsb/AWS_start-stop_ec2/blob/main/stop-ec2-lambda-function

IMPORTANT: Choose the limit time to 10 seconds and save, in this case you have to manually activate the lambdas when you want them to work but you can also follow the next steps to make it automatically on the time that you need.

3-
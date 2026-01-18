<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-iam)

**Author:** Md. Fahim Parvez  
**Email:** parvez22205341185@diu.edu.bd

---

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate Cloud Security with AWS Identity and Access Management service to control who is authenticated (signed in) and authorized (has permissions) in my AWS account.

We'll launch an EC2 instance, then control who has access to it by creating some IAM policies and user groups. 

I'm doing this project to learn AWS IAM Service and EC2 instances, also, this is part of my learning AWS and Cloud Engineering process

### Tools and concepts

Services I used were AWS EC2 and IAM service  Key concepts I learnt include Launching EC2 instances, Create an IAM Policy, Create an AWS account Alias, Create IAM Users and User Groups also Tested my intern's account

### Project reflection

This project took me approximately 2 hours. The most challenging part was keeping the concentration level high and documenting at the same time; sometimes it was hard to write these processes. It was most rewarding to see that now I could navigate the AWS console confidently and create IAM polices, EC2 instances, and IAM users and groups. 

---

## Tags

### What I did in this step

In this step, I will launch two Amazon EC2 instances so that we can increase NextWork's computing power. Cause As we gear up for the upcoming holiday season, we need to:

⚡️ Boost our computing power to match increased traffic to the website. Lots of new students want to learn with NextWork over the break!

👩‍💻 Onboard an intern working at NextWork - they should have the right permission settings to contribute while keeping the company's resources secure.

### Understanding tags

Tags are like labels you can attach to AWS resources for organization.
These are useful for the following:

1️⃣ Resource organization

Helps identify instances easily when you have many EC2 instances.

Makes management simpler in large environments.

2️⃣ Cost tracking and billing

AWS can group costs by tags.

Example: Track how much Production vs Development servers cost.

3️⃣ Access control

Can be used with IAM policies to allow or deny access based on tags.

Example: Only allow admins to stop instances tagged Environment=Dev.

4️⃣ Automation

Scripts and tools can act on instances with specific tags.

Example: Automatically stop instances tagged Environment=Test at night.

5️⃣ Operational clarity

Helps teams know:

Who owns the instance

What project it belongs to

What environment it runs in

### My tag configuration

The tag I’ve used on my EC2 instances is called "Env," which means environment. The values I’ve assigned for my instances are "development" and "production."

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, I will create an IAM policy that gives access to the development instance, because our intern should have permission to the development EC2 instance, but not the production instance. We don't want them to accidentally shut down the platform or push their changes to the production environment while they're just testing things!

### Understanding IAM policies

IAM Policies are specific permissions that determine which AWS actions are allowed or denied on specific resources.
IAM policies control permissions in AWS.
They answer three key questions:
1. Who can do something? (user, group, role)
2. What actions can they perform? (read, write, delete, start, stop)
3. On which resources? (EC2, S3 bucket, DynamoDB table, etc.)

### The policy I set up

For this project, I’ve set up a policy using JSON, which allows for adding permissions by selecting services, actions, resources, and conditions. Build permission statements using the JSON editor.

### Policy effect

I’ve created a policy that allows full EC2 access only to resources tagged as development, allows read-only access to all EC2 resources, and explicitly denies the ability to create or delete EC2 tags.

### Understanding Effect, Action, and Resource

The Effect, Action, and Resource attributes of a JSON policy means ‍:
Effect
‍This can have two values - either Allow or Deny - to indicate whether the policy allows or denies a certain action. Deny has priority. Looking at the first statement, "Effect": "Allow" means this statement is trying to allow for an action.

‍Action
‍A list of the actions that the policy allows or denies. In this case, "Action": "ec2:*" means all actions that could possibly take on EC2 instances are allowed. Woohoo!

‍Resource
‍Which resources does this policy apply to? Specifying "*" means all resources within the defined scope 

---

## My JSON Policy

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

In this step, I will create an AWS account alias because we have given our intern access to the development instance and they're going to the team's AWS account

### Understanding account aliases

An account alias is a friendly name for any AWS account that anyone can use instead of account ID(which is a bunch of digits) to sign in to the AWS managment console.

### Setting up my account alias

Creating an account alias took me less that 3 min's Now, my new AWS console sign-in URL is https://nextwork-alias-fahimayon.signin.aws.amazon.com/console

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, I will set up a dedicated IAM group for all NextWork interns, so I can manage all interns' permissions from one place.

Set up a dedicated IAM user for our new intern, so they have a way to log in. Since our new intern doesn't currently have access to log in to the team's AWS account, what should their username and password be?

I wouldn't want to just share my account details with them. After all, you have access to the production instance, which they shouldn't get access to.

### Understanding user groups

An IAM user group is a collection/folder of IAM users. It allows you to manage permissions for all the users in your group at the same time by attaching policies to the group rather than individual users.

### Attaching policies to user groups

I attached the policy I created to this user group, which means that attaching a policy to a user group means that all users in that group automatically receive the permissions defined in the policy.

🔍 What this does in practice

Every user who is a member of the group inherits the policy’s Allow and Deny rules.

You don’t need to attach the policy to each user individually.

If a user is removed from the group, they immediately lose those permissions.

### Understanding IAM users

IAM users are individual identities in AWS that represent a person or an application and are used to authenticate and authorize access to AWS resources.

What IAM users are:

Created inside an AWS account

Have credentials (password, access keys)

Used for long-term access

Granted permissions using IAM policies

---

## Logging in as an IAM User

### Sharing sign-in details

There are two ways to share a new IAM user’s sign-in details in AWS:

1. Send the sign-in instructions by email

Share the AWS account ID or account alias

Share the IAM username

Share the temporary password

The user is prompted to change the password at first login

📌 This is the most common and recommended method.

2. Provide the sign-in details directly (manual sharing)

Give the user:

Sign-in URL

Username

Temporary password

This can be done via a secure message, document, or in person

📌 Used when email is not available or for internal onboarding.

### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed that some of my new user dashboard panels were showing Access denied already. This was because the IAM user did not have the required permissions to access those AWS services or dashboard widgets.
Explanation:

When you log in as an IAM user, AWS only allows actions that are explicitly permitted by the attached IAM policies.
If no policy (or an insufficient policy) allows access to certain services:

Dashboard panels try to fetch data (for example, EC2, Billing, or IAM)

AWS checks permissions

The request is denied

The panel shows “Access denied”

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, I will log in to AWS using the intern's IAM user.

Test the intern's access to your production and development instances. Because we have to check the interns' IAM Users' access first. That way, we can make sure that they have the right access to our development instance (and not the production instance).

### Testing policy actions

I tested my JSON IAM policy by trying to stop instances in both the development environment and the production environment. The development instance got deleted, whereas the production instance didn't.

### Stopping the production instance

When I tried to stop the production instance, it showed that we had failed to stop this instance. This was because the banner tells us it's because we're not authorized! We don't have permission to stop any instance with the production tag. 

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

Next, when I tried to stop the development instance, it stopped. This was because the AWS account alias, IAM user, has access to delete the development instance

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

To extend my project, I'm going to use the IAM Policy Simulator to test user access. And showcase this secret mission in my project documentation.

I'm doing this because in the last step, I have ended up shutting down the development instance to test my intern's access. Shutting down EC2 instances could get pretty disruptive for other engineers and your users, so it's best practice to run these tests in another way.

We could use a special IAM tool called the Policy Simulator to validate policies without affecting your actual AWS resources. Let's try it out!

### Understanding the IAM Policy Simulator

You would use the IAM Policy Simulator to test and understand what actions an IAM user, group, or role is allowed or denied before actually trying them in AWS.

🔍 Why it’s useful

Verify permissions safely
Check whether a policy allows or denies an action without risking changes to real resources.

Troubleshoot access issues
Understand why a user is getting AccessDenied errors.

Validate policy logic
Confirm that Allow, Deny, conditions, and tag-based rules behave as expected.

Practice least-privilege access
Ensure users have only the permissions they need, no more.

Learn IAM behavior
See how AWS evaluates multiple policies, including explicit denies.

### How I used the simulator

I set up a simulation for deleting tags and stopping instances. The results were both denied, I had to adjust the stop instances for development, and then it allowed

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-security-iam_069d8a621)

---

---

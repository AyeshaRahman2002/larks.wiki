# Our AWS EC2 Instance link:

http://13.42.9.210/

https://ec2-13-42-9-210.eu-west-2.compute.amazonaws.com/

# Setup Process

We followed the basic process from previous year documentation

https://github.com/AyeshaRahman2002/larks/wiki/Flask-on-EC2

## Step 1: Creating an Account and choose location

To follow the process you must create an account on AWS and set up your location/region for the instance. To do this login to your account and at the top right corner choose your location.

<img width="594" alt="ec2-region" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/adf56eef-67ed-4c45-8408-c90fdd98c74e">

## Step 2: Creating a Ubuntu EC2 instance

To create an instance to deploy the backend on, follow the below process.

### 1. Start by going to the EC2 browser by searching it in the AWS search bar.

<img width="949" alt="ec2" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/c4e13978-57dd-4c8b-8e47-7a61992265c0">

### 2. EC2 dashboard and instance launch

You should be able to see the below dashboard and to create an instance, click on the yellow button "Launch Instance".

<img width="1006" alt="ec2-dashboard" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/9a4b8740-4d69-4aa2-a1f6-fa20f6ffaa4f">

### 3. Naming your instance

Give a name to your instance, in this case we chose to name it 'LARKS'.

### 4. Choosing AMIs

After naming your instance, choose an AMI - Ubuntu in this process

<img width="781" alt="choosing-AMI" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/6e81aa2b-be38-4aa6-b943-8efc1e07af49">

### 7. Instance type

Since we are using the AWS Free Tier, we will keep the instance type as t2.micro.

### 6. Connect to your key pair

If you don't have a key pair previously made, create a new key pair. Give it a name. Choose key pair type as RSA and Private key file format as .pem. Then press 'Create key pair'. 

After creating the key pair, make sure to same the .pem file created in a secure location to allow you to ssh into the instance from your terminal on your device in the directory where the .pem file is saved.

<img width="603" alt="create-key-pair" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/f50afd0f-2cec-48b8-90c0-98b045748275">

<img width="779" alt="keypair" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/c44b3e45-9ccb-4878-bb3c-f77b9516471b">

### 7. Network Settings

To allow both HTTP and HTTPS traffic from the internet settings to be able to reach our Flask app from the browser, you must create a security group for 'Anywhere 0.0.0.0/0'
Also make sure to tick all 3 boxes
* Allow SSH traffic from
* Allow HTTPS traffic from the internet
* Allow HTTP traffic from the internet

<img width="777" alt="network-settings" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/4e678254-fc8f-49db-899a-7bff198bb89b">

### 8. Run the instance.

After following all of the above steps, click on 'Launch instance' yellow button on the bottom-right corner of the page and check whether the instance is running.

<img width="1551" alt="instance-running" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/05c746db-715b-4b3b-b057-58f7fa2cd652">

We will be using the Public IPv4 address to test whether the backend is deployed on the instance correctly. You can view this on the instance summary.

# SSH into the instance and basic installments

To connect to your EC2 instance, you can either connect it from the AWS connection server or the terminal from your device.

1. Open your terminal and go to the directory where you have saved the private key .pem file previously created.
2. In the correct directory on your terminal, type the following code:

    <span dir="">`chmod 400 <your key name>.pem`</span>

    Make sure to put in the key pair name according to your saved file.

3. Once done without any error, type the following line of code:
    
   <span dir="">`ssh -i <your key name>.pem ubuntu@<Public DNS of your EC2>`</span>
   
   Your public DNS of your EC2 can be found on your AWS EC2 instance summary.
   This will directly connect you inside your ubuntu EC2 instance.
   
   If you want to SSH Using MobaXTerm, please follow the directions below taken from the GitHub wiki from the previous year students.

----------------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------------
   MobaXTerm is a handy tool for SSH-ing into anything. It even helps save sessions so you **don't have to keep entering the same details in 
   over and over**.

   #### <span dir="">Top left of the screen click session</span>

   We'll create a new SSH session that we can reuse

   <span dir="">![](https://lh6.googleusercontent.com/8K7ZQhvoHSoJj9BrrdC2eOtNohSHckqH_FyXOAlVuvlcPU-ki_oLWMmHS7dca5xMSHd4j5LK3jjiw38jbqsGPrS_WE_V0BhHFOoIHILQQwCfbPTiOVK22LuLKwwfzC43ZjT2BXrXccCX6s8lbTW7zY5Zz08SVsUCuLPyj0KtfmDU-cQNeFks7-q5QEO_Cg)</span>

   Click SSH

   <span dir="">![](https://lh5.googleusercontent.com/ooNFJQSW3dS0flWK6xPupGr6sR3CQ0Iq0C-sS2-V83t8COWHyJEOmYoQnZpR7qx8FBYsuUUSV6ukd5RJ86fzL5ZGGyLi8zeQgkhen97iCkTfVIMNoIiHfJ8V-SsXz17lrCsyUP8Kw5kLfK5-EvAJHOLN-sYGTbF4gyeERGxYQBIiM3QCd5j093Alu56XxA)</span>

   <span dir="">Define remote host as </span>your Public DNS

   <span dir="">![](https://lh5.googleusercontent.com/FFeLJ-Nd84h3ov9I3I4y93tIiEdwAwixeY_CKhqG2w56zXyjpQlrTnkXF8iHZg7OS4cGH4qn22V8l03Xtz2eqdgxHv9HdMbs0KIMzTPtJExUmt3l2HDegbEeEa-h2KSlsGd1FWsegNCng6O2uJwngCwuiqjP-52cuyVwjwl0x6igysk18_w-dvFGtqWoVQ)</span>

   Click advanced SSH settings

   <span dir="">![](https://lh4.googleusercontent.com/UU4D9TvjR3Of_ztM7n97NS9kikjjuATuoYV9HCN1ho-RrushoFqXseUi0m9c9AbmFO5j0KGiTYghuf4vY5Qw3vkHg2lZlCfC_xV58O25XNzSP50vLQj35u78wMz8XGk_nnFEzeMi5Ri--OjXxa9RYNvYRZkeKstF4y8RhwAaLM8vhyd3VjlVBaEdg2itjg)</span>

   <span dir="">Check the “User private key box”</span>

   <span dir="">![](https://lh4.googleusercontent.com/at2SzjlRT6J5lQBZVrIVOExSrualHRAB-3qUiSILRV90ZbYaOWqjUA-u3RfskcrtIE0EaUSpUDdXwD55cStu1jaZCKFNjHTZw3yrJh9sc_J1UnqEU-Rw2Pz6e0QJwrZxnLvoz0jMLFAOeteNEyEL3xRQKeZp8TV9yy4OwM157KI1rX_qjnSBD53L41ME6w)</span>

   Click the blue file icon in the text box and select the larks.pem file

   <span dir="">![](https://lh3.googleusercontent.com/zl6q1bUuOUqQqpcXHb_iKNk-W18e8X_jiN67sNaw3fKp26zOp62rnepxZXg_PaampB8yQiuWow8GZ6D3VbZyR3HPY0nH29d8MXhB1PkvyC-KRjLuaBTEXyNEBmIXDiPewVPQSd--%3Cspan%3E%3Cspan%3E%3Cspan%3E<span%20data-escaped-char>\_</span>%3C/span%3E%3C/span%3E%3C/span%3EGzcAPTjiOH9mkmwnNIQedS1On2kv6VX_M4NUoYATwLFDq7tgFkC7A)</span>

   <span dir="">When logging in and prompted for a username, just type ubuntu</span>

   ubuntu is the default user for amazon ubuntu EC2 instances. If you want you could also have **specified username** as ubuntu in the earlier steps during the creation process of the session, this is just in case you'll want to login as a specific user down the line.

   <span dir="">![](https://lh4.googleusercontent.com/zFVDT-JcJrrXWW1CX8LoksPhTTFCNYELK8pUPlJi2sDClfg5jCd8y47yXjV-FmSdLMOODD-YcvCNcjev201_KsWBnWLunXFAWMuY7VTUsJLnLQUxSJEMR1e9QBh38Ha7pHp3PhZ_VnYvLOvsAlzHsxOmh14UVxnzZxXO_GUIqnkVXjINcS2BHukVrt0pdw)</span>

   Copy and pasting stuff into MobaXTerm

   So if you paste something from clipboard **into the MobaXTerm session**, just right click on the line you want to paste on.

----------------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------------

4. Getting the ubuntu ready to clone your GitHub repository
   
   Run the following commands:
   
   <span dir="">`sudo apt update`</span>

   <span dir="">`sudo apt upgrade`</span>

5. Cloning the GitHUb repository

   Clone your Github Repository by creating a pubic key and using it to clone using the ssh cloning method.

6. Installing Flask Virtual environment

   Follow the below command to install Flask   

   `sudo apt-get install python3-venv`

   To activate the virtual environment follow the below step:

   <span dir="">`source venv/bin/activate`</span>

7. Installing Flask and other requirements

   Go to the code directory which you have cloned from your GitHub.

   Make sure you are inside a virtual environment.

   Then install Flask for the project using the following command:

   <span dir="">`pip install Flask`</span>

   If you have a requirements.txt file for your project, you must install it using the below command in this step.

   <span dir="">`pip install -r requirements.txt`</span>

8. Running the backend

   To check whether the backend is running, you can try by running it the same way as you would normally do on your local device:

   <span dir="">`flask run`</span>

   <span dir="">`python run.py`</span>

   Fix all instalment errors and make sure your code is working without any errors before moving ahead.

7. Deactivating the Virtual Environment

   If you need to deactivate the venv type the following command line. You'll know it works when you stop seeing (venv) at the start of the input of the command line.
   `deactivate`

# Configure nginx

You do not have to be in the venv to configure nginx but it is advised to be the the venv during the process in case of testing.

## Installing nginx

<span dir="">`sudo apt-get install nginx`</span>

## Run Nginx

Once installed, type the following commands to start nginx:

<span dir="">`sudo systemctl start nginx`</span>\
`sudo systemctl enable nginx`

To check the status of your nginx run the following command:

<span dir="">`sudo systemctl status nginx`</span>

At this moment it will show as not running as we have not yet configured it.

Normally nginx has a default file that it uses when routing generic connections. We will not be using this file. You can keep or remove it as you prefer.

## Nginx configuration

Start by creating a new file in the directory /etc/nginx/sites-allowed.

<span dir="">`cd /etc/nginx/sites-enabled`</span>

To edit the file do 

<span dir="">`sudo nano /etc/nginx/sites-enabled/13.42.9.210`</span>

In this file put the below details to enable nginx on the Public IPv4 address, here [13.42.9.210](http://13.42.9.210/), at the link you are locally running at, here http://127.0.0.1:5000.

```nginx
server 
{
   listen 80; 
   listen [::]:80;
   server_name 13.42.9.210;
   location / 
   { 
     proxy_pass http://127.0.0.1:5000;
     include proxy_params; 
   } 
}
``` 

Once you have made the changes to your nginx file, run the following commands again to make your the changes to nginx is in effect.

`sudo systemctl restart nginx`

`sudo systemctl status nginx`

## Screen

For reference, we used the following link for our deploying process:

https://training.nih-cfde.org/en/latest/Cloud-Platforms/Introduction-to-AWS/aws3/

Screen is generally used to allow multiple terminal sessions from a single terminal interface, which means that the backend will be continuously running for all backend runs required.

To do this follow the below steps:

`screen`
This starts a new screen session, which can keep running in the background even if your SSH connection drops

Once you type the above command and press enter, you will see the following screen

<img width="1134" alt="Screenshot 2024-04-25 at 21 10 01" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/aca98a74-dfc1-4c1b-a42f-105c2400432a">

When you see this just press Enter and the screen shoud disappear. But this will have taken you out of your Flask virtual environment. 

So to continue back into the venv run the following:

`source flask/bin/activate`

This shoud bring you back inside your venv.

After this you should run your backend like you usually do, here we used

`python run.py`

Once you have it running, without exiting press 

Ctrl + a + d

This should bring you out of your screen and back to your normal directory. 

This key combination removes the screen session but leaves your Flask app running in the background. 

You can log out safely, and the app should continue to run.

Now when you try running the Public IPv4 address, here [13.42.9.210](http://13.42.9.210/), it should show you your '/' directory.

Using this link if you put it in your .env file in your frontend like below,

`REACT_APP_DEV="http://13.42.9.210/`

It should allow you to run your frontend without you having to run your backend locally.

## Limitation to screen

If you have a storage/memory limit, like we have for the AWS Free Tier, it is possible that the screen stops running the flask application in the background. In this case you might not be able to see your application on the Public IPv4 address. To fix this just follow the `screen` steps again to re-run the process.


# Our application hosting - limitation

Please be warned that our application backend hasn't been completely hosted on the EC2 instance due to storage and financial constraints. We have however installed the basic requirements for the hosting process. 

This is to demonstrate the hosting process to show how we would host the application without any fiancial constraints.

Any other part of the application which you might access would require the student who has deployed the backend to install several other requirements. 

Hence it is advised to run the application backend locally to view the application to its full extent.

## Installed requirements

We have installed the following libraries:

`sudo apt install python3-flask`

`pip3 install flask_sqlalchemy`

`pip3 install flask_migrate`

`pip3 install flask_bcrypt`

`pip3 install flask_cors`

`pip3 install flask_jwt_extended`

`pip3 install opencv-python`

`pip3 install matplotlib`

`pip3 install rembg`

`pip3 install scikit-learn`

# Connecting to the frontend (which is deployed on GitHub)

## CloudFront

After the backend has been deployed, we used CloudFront to connect the deployed backend to the deployed frontend.

We were unable to completely do this but managed to get the CloudFront working. It just didn't connect to the application we wanted.

We followed the below process to do this:

## Setting up CloudFront

On the AWS search bar, search for CloudFront and go to its home page. It should look like below:

<img width="1792" alt="cloudfront" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/5e07d28f-3156-42d1-8fe5-6551fbfdf474">

Click on the yellow 'Create Distribution' button

### Step 1: Origin domain

Put the Public IPv4 DNS from your EC2 instance, here we had https://ec2-13-42-9-210.eu-west-2.compute.amazonaws.com/.

<img width="607" alt="cloudfront2" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/65346569-92b6-43eb-ab3c-ab16a9fc653f">

### Step 2: Protocol

Following the image above, Put the protocol as match viewer.

### Step 3: Default cache behaviour

Change the Viewer protocol policy to Redirect HTTP to HTTPS and Allowed HTTP methods to allow all the methods you are using in your backend.

We kept this to GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE

<img width="628" alt="cloudfront3" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/4e355abd-6c62-41fa-8c31-c3017119cd0b">

### Step 4: Cache key and origin requests

We kept CacheOptimised

<img width="676" alt="cloudfront4" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/97a5f469-69c6-447b-ae30-c54fd3a0883f">

### Step 5: Web Application Firewall (WAF)

For general purpose disable the protections as this normally asks for extra payment. 

If the application was not a prototype and was to be deployed officially in public domain, we would have chosen enable security protections and added SQL protections and Rate Limiting.

### Step 6: Settings

Choose your desired location/region for the deployment. 

For Supported HTTP versions enable HTTP/2 and HTTP/3 both.

Set your standard logging on or off depending on your S3 bucket. 

If you want to keep the logging on, you would be required to create an S3 bucket. We did not do this for our project.

Keep your IPv6 On and then create the distribution by clicking on the yellow 'Create distribution' button.

### Step 7: Directing nginx to the backend

Once deployed, you must connect the nginx to the backend. We did this by add the following in the default nging location.

To access the nginx default page, run the following command on your EC2 instance ubuntu on your terminal:

`sudo nano /etc/nginx/sites-available/default`

```
location / {
            proxy_pass http://localhost:5000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
```

### Deployed

It should originally say deploying. 

Once deployed you can access your CloudFront on the Distribution domain name. For us this was https://d28uu5wwh8m9ry.cloudfront.net.

Unfortunately when you access our distribution you cannot view the spplication and will only see the default nginx welcome home page.

This can be considered as future work to fix this link in the project.
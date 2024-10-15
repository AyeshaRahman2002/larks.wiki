# AWS URL

https://<span dir="">ec2-3-249-104-153.eu-west-1.compute.amazonaws.com</span>

## Setup tutorial

We mainly follow this guide: <span dir="">https://medium.com/techfront/step-by-step-visual-guide-on-deploying-a-flask-application-on-aws-ec2-8e3e8b82c4f7</span>

For this guide you'll need a new AWS account. Make sure you save your login details and password.

## Step 1. Creating the EC2 instance

### Logging into AWS and Setting Region

Login to AWS and navigate to the home page. On the top right of the nav bar you'll be able to select your region. EC2 instances are going to be created in the region that you're currently in, so if you want to choose a server closer to you that's fine.

![image](uploads/aa8747aa6f3fd049717a54cbe096fcfb/image.png)

### Creating an Ubuntu EC2 Instance

This is the instance that we're going to deploy our Flask app in. In order to get here, you'll need to login to your AWS account and navigate to the EC2 page. This can be done through the search bar or through clicking services and finding the EC2 option.

![image](uploads/db66da97f3457db93002697ac3848f5d/image.png)

Once you're there, you'll need to **launch a new instance** using the button.

![image](uploads/8bf8b49300e535dcfb0fdca138426b88/image.png)

There are a few settings we need to fiddle with:

#### Naming your instance

Feel free to give your instance a name

![image](uploads/4d0843e82ae7eca65926cd892d28f14b/image.png)

#### Picking the OS

Here you'll want to pick Ubuntu, it's under the free tier thankfully

![image](uploads/d481d110d9eba5776da39914f882fa4a/image.png)\\

#### Picking instance type

Your instance type should be t2 micro, also in the free tier.

![image](uploads/773bf47904631b0f8abf28ff22a27521/image.png)

#### Creating a key pair

A key pair is used to authenticate when SSH-ing into your instance. Building without a key pair means any person can SSH into our instance, which is a security risk. For us we'll pick these options. **MAKE SURE TO SAVE THE KEY PAIR SOMEWHERE SAFE.**

![image](uploads/ffc937881676235b6dd000b106280d94/image.png)

#### Network Settings

We'll need to tick the HTTPS and HTTP traffic from the internet settings to be able to reach our Flask app from the browser. Just make sure all of this is the same as the below image.

![image](uploads/8b661d523377c065e0ceb29392e2b7c3/image.png)

Confirm and check that your instance is running!

#### Finding the details of your instance

There's a few things you'll need to **save and keep track of for your instance**. One is the key file as we've gone over, the other is the **public DNS of the EC2 instance**. This is used to connect to our flask app from the browser as well as SSH into it (treat it like an IP address or URL).

You'll find this information on the status screen of the running instance here:

Look for Public IPv4 DNS.

## Step 2. SSH Into Our Instance

If you're unfamiliar with SSH, what we're basically trying to do is use our computer to connect to the EC2 instance, then open up a linux terminal on that instance that we can freely mess around with. There's a bunch of different ways of doing this, from using your own computer's terminal and the ssh command, or using an application with a GUI like MobaXTerm to help us. We'll go over doing it from your own computer's terminal and using MobaXTerm (Windows).

#### SSH Using Terminal

Open up a terminal window on your computer, change directories until **you can see your key file**, then type in the following line of code:

<span dir="">`chmod 400 <your key name>.pem`</span>

Here is just whatever you named your key file. **Make sure you have access to this file from your terminal** (change directories until you can see it if you have to).

Technically speaking this might not necessary, but there's a chance that an error will occur when using this keyfile in the SSH process, something about permission and ownership.

Once done, type this line of code to try to SSH into your EC2 instance:

<span dir="">`ssh -i <your key name>.pem ubuntu@<Public DNS of your EC2>`</span>

is the Public IPv4 DNS we mentioned earlier.

If all goes well your terminal has now turned into a linux terminal of the EC2 instance!

#### SSH Using MobaXTerm

MobaXTerm is a handy tool for SSH-ing into anything. It even helps save sessions so you **don't have to keep entering the same details in over and over**.

#### <span dir="">Top left of the screen click session</span>

We'll create a new SSH session that we can reuse

#### <span dir="">![](https://lh6.googleusercontent.com/8K7ZQhvoHSoJj9BrrdC2eOtNohSHckqH_FyXOAlVuvlcPU-ki_oLWMmHS7dca5xMSHd4j5LK3jjiw38jbqsGPrS_WE_V0BhHFOoIHILQQwCfbPTiOVK22LuLKwwfzC43ZjT2BXrXccCX6s8lbTW7zY5Zz08SVsUCuLPyj0KtfmDU-cQNeFks7-q5QEO_Cg)</span>

#### <span dir="">Click SSH![](https://lh5.googleusercontent.com/ooNFJQSW3dS0flWK6xPupGr6sR3CQ0Iq0C-sS2-V83t8COWHyJEOmYoQnZpR7qx8FBYsuUUSV6ukd5RJ86fzL5ZGGyLi8zeQgkhen97iCkTfVIMNoIiHfJ8V-SsXz17lrCsyUP8Kw5kLfK5-EvAJHOLN-sYGTbF4gyeERGxYQBIiM3QCd5j093Alu56XxA)</span>

#### <span dir="">Define remote host as </span>your Public DNS

<span dir="">![](https://lh5.googleusercontent.com/FFeLJ-Nd84h3ov9I3I4y93tIiEdwAwixeY_CKhqG2w56zXyjpQlrTnkXF8iHZg7OS4cGH4qn22V8l03Xtz2eqdgxHv9HdMbs0KIMzTPtJExUmt3l2HDegbEeEa-h2KSlsGd1FWsegNCng6O2uJwngCwuiqjP-52cuyVwjwl0x6igysk18_w-dvFGtqWoVQ)</span>

#### <span dir="">Click advanced SSH settings![](https://lh4.googleusercontent.com/UU4D9TvjR3Of_ztM7n97NS9kikjjuATuoYV9HCN1ho-RrushoFqXseUi0m9c9AbmFO5j0KGiTYghuf4vY5Qw3vkHg2lZlCfC_xV58O25XNzSP50vLQj35u78wMz8XGk_nnFEzeMi5Ri--OjXxa9RYNvYRZkeKstF4y8RhwAaLM8vhyd3VjlVBaEdg2itjg)</span>

#### <span dir="">Check the “User private key box”</span>

<span dir="">![](https://lh4.googleusercontent.com/at2SzjlRT6J5lQBZVrIVOExSrualHRAB-3qUiSILRV90ZbYaOWqjUA-u3RfskcrtIE0EaUSpUDdXwD55cStu1jaZCKFNjHTZw3yrJh9sc_J1UnqEU-Rw2Pz6e0QJwrZxnLvoz0jMLFAOeteNEyEL3xRQKeZp8TV9yy4OwM157KI1rX_qjnSBD53L41ME6w)</span>

#### <span dir="">Click the blue file icon in the text box and select the larks.pem file![](https://lh3.googleusercontent.com/zl6q1bUuOUqQqpcXHb_iKNk-W18e8X_jiN67sNaw3fKp26zOp62rnepxZXg_PaampB8yQiuWow8GZ6D3VbZyR3HPY0nH29d8MXhB1PkvyC-KRjLuaBTEXyNEBmIXDiPewVPQSd--%3Cspan%3E%3Cspan%3E%3Cspan%3E<span%20data-escaped-char>\_</span>%3C/span%3E%3C/span%3E%3C/span%3EGzcAPTjiOH9mkmwnNIQedS1On2kv6VX_M4NUoYATwLFDq7tgFkC7A)</span>

#### <span dir="">When logging in and prompted for a username, just type ubuntu</span>

ubuntu is the default user for amazon ubuntu EC2 instances. If you want you could also have **specified username** as ubuntu in the earlier steps during the creation process of the session, this is just in case you'll want to login as a specific user down the line.

<span dir="">![](https://lh4.googleusercontent.com/zFVDT-JcJrrXWW1CX8LoksPhTTFCNYELK8pUPlJi2sDClfg5jCd8y47yXjV-FmSdLMOODD-YcvCNcjev201_KsWBnWLunXFAWMuY7VTUsJLnLQUxSJEMR1e9QBh38Ha7pHp3PhZ_VnYvLOvsAlzHsxOmh14UVxnzZxXO_GUIqnkVXjINcS2BHukVrt0pdw)</span>

#### Copy and pasting stuff into MobaXTerm

So if you paste something from clipboard **into the MobaXTerm session**, just right click on the line you want to paste on.

## Step 3. Putting Flask Into the EC2 Instance

From now on you can basically treat the EC2 instance as a fresh computer running ubuntu. It's got nothing on it but the OS and some basic stuff like Python, so we'll need to install some stuff:

#### Install Python Virtualenv

Use apt-get to grab python3-venv:

<span dir="">`sudo apt-get update`</span>

`sudo apt-get install python3-venv`

Just run this on the base directory

#### Create a new directory for the venv

Now we'll make a new directory to set up the venv inside, and we'll place our Flask application in that directory as well

`mkdir yourapp`

`cd yourapp`

Here we've called it yourapp, **just make sure that you're keeping track of what you've called this directory**.

Then we'll pop into the venv by activating it:

<span dir="">`source venv/bin/activate`</span>

And inside the venv we'll install Flask:

<span dir="">`pip install Flask`</span>

It's here that you'll also pip install **any other things that your Flask application might need**. Pandas, SQLAlchemy, or mysql? pip install it into this venv so your app has access to it!

Once you've set up the venv, it's time to place your Flask app inside it. This can be done through copying and pasting the code directly, installing git and cloning a repository, or what have you. For the purposes of this tutorial we'll just make a basic Flask app and keep going.

Use the command line to create a file called app.py

<span dir="">`sudo nano`</span> <span dir="">`app.py`</span>

Inside app.py copy and paste this stuff:

<span dir="">from flask import Flask</span>\
\
<span dir="">app = Flask(\_\_</span>name<span dir="">\_\_</span>)\
\
<span dir="">@app.route('/')</span>\
<span dir="">def hello_world():</span>\
<span dir=""> return 'Hello World!'</span>\
\
<span dir="">if **name** == "\_\_</span>main<span dir="">\_\_</span>":\
<span dir=""> app.run()</span>

You can double check it works by typing this into command line:

`python` `app.py`

#### Deactivating the Virtual Environment

If you need to get out of the venv (like we'll need to do for the systemd step later on) just type `deactivate` into the command line. You'll know it works when you stop seeing (venv) at the start of the input of the command line.

## Running Gunicorn

#### Install Gunicorn

Type this into command line **while inside the virtual environment**:

`pip install gunicorn`

Then run it:

<span dir="">`gunicorn -b 0.0.0.0:8000 app:app`</span>

When running, Gunicorn will take up your command line. It's good enough for us to know that it runs, so once it starts up and runs we can exit with Ctrl+C.

## Restart Gunicorn
After pulling code changes into the instance, run this to allow your code to be reflected:  
`sudo systemctl restart larks` 

Check it work by running:  
`curl localhost:8000`

## Using Systemd for Gunicorn

This just helps us restart Gunicorn if the EC2 instance ever goes down or restarts.

For the next steps, **we shouldn't be inside the virtual envrionment or the project folder. Go back to the home directory.**

<span dir="">`sudo nano /etc/systemd/system/<your app>.service`</span>

in this case should be whatever you've named your folder for your app. **Keep track of this**

Then copy and paste this into the file:

\[Unit\]

Description=Gunicorn instance for \
After=network.target

\[Service\] \
User=ubuntu \
Group=www-data \
WorkingDirectory=/home/ubuntu/ \
ExecStart=/home/ubuntu//venv/bin/gunicorn -b [localhost:8000](http://localhost:8000) \
app:app \
Restart=always

\[Install\] \
WantedBy=multi-user.target

Again, make sure you fill in correctly.

Afterwards run these lines of code in succession:

<span dir="">`sudo systemctl daemon-reload`</span>

`sudo systemctl start <your app>`

`sudo systemctl enable <your app>`

You can check that your Flask app is running with this:

<span dir="">`curl`</span> [<span dir="">`localhost:8000`</span>](http://localhost:8000)

## Running Nginx for Our Web Server

Nginx handles incoming requests and routes it properly to our Gunicorn (then to our app)

#### Install Nginx

Run this line of code at the home directory:

<span dir="">`sudo apt-get install nginx`</span>

#### Run Nginx

Once installed, type these two lines of code to start nginx:

<span dir="">`sudo systemctl start nginx`</span>\
`sudo systemctl enable nginx`

Nginx has a default file that it uses when routing generic connections. We'll edit this file with some additions to handle our web app:

<span dir="">`sudo nano /etc/nginx/sites-available/default`</span>

Once inside the text file, **add this to the top of the file:**

<span dir="">`upstream <your app> {`</span>\
`server 127.0.0.1:8000;`\
`}`

Again, keep track of .

Scroll down in the text file, you'll see a part of the file that's some like:

<span dir="">`location /`</span> `{`\
`...`

<span dir="">`}`</span>

We can to replace **the whole location { } section with this code:**

<span dir="">`location / {`</span>\
`proxy_pass http://<your app>;`\
`}`

Make sure the part is the same as the upstream . This basically is telling nginx that if anyone visits our site at the default landing page (represented by the "location /") send them to http:// instead.

#### Adding new routes to nginx

Because the web server is running with CORS, you'll need to add CORS headers to new routes in the nginx config. Routes such as login and verification have been added, with the CORS allowed methods and headers etc. An example is shown in the screenshot below, in the same config file as mentioned above.

![MobaXterm_lYTiHvyX5e](uploads/1c74b1fa1bc37c3fb0eaab76fb921a07/MobaXterm_lYTiHvyX5e.png)

#### Restarting nginx

There's a chance that **every change you make to the app that we need to reflect on the live web page** requires an nginx restart.

Restart nginx with:

<span dir="">`sudo systemctl restart nginx`</span>

And now the Flask application should be up!

#### Checking NGINX Access Logs
ssh into the instance then run:  
`tail -f /var/log/nginx/access.log`

## Adding CORS to Flask and Nginx

#### Update Flask

Create a virtual env in the larks directory then install flask-cors using:

`pip install flask-cors`

Open the app.py file by typing:

<span dir="">`sudo nano`</span> <span dir="">`app.py`</span>

Inside app.py edit it so it looks like:\
`from flask import Flask` \
`from flask_cors import CORS` 

`app = Flask(__name__)`\
`app.config.from_object('config')`

`CORS(app)`

`from app import views`

#### Update Nginx config

You'll need to enable CORS on Nginx as well. To begin you'll need to edit the server block file. To iopen it you need to be in the root directory and enter: `sudo nano /etc/nginx/sites-available/default`

You should have a server block for every endpoint you Flask app has (e.g. /login or /lanre). You'll need to edit each server block in this file and add:

```
add_header Access-Control-Allow-Origin *;
add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
add_header 'Access-Control-Allow-Credentials' 'true';
add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range' always;
```

In the end all your server blocks should look like so:

```
location /login {
        add_header Access-Control-Allow-Origin *;
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        add_header 'Access-Control-Allow-Credentials' 'true';
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range' always;
        proxy_set_header Connection "";
        proxy_pass http://flasklarks/login;
        # proxy_redirect off;
}
```

Finally, you should restart nginx

## Adding HTTPS to Nginx

You can follow [this tutorial](https://www.techrepublic.com/article/how-to-enable-ssl-on-nginx/). The steps are also explained in less detail below but this tutorial will be referred back to.

#### The problem

We need HTTPS to transfer data from the backend to the front end securely. We'll be sending images of user's and sensitive health details so this is important.

To set up HTTPS for the EC2 you'll need an SSL certificate. We initially tried using a self signed certificate, however this gave the user's a warning that the site was not secure, for example:

![image](uploads/08c0b0e7b34894b2fd16a4ebf4e9fbd4/image.png)

If this warning was on the front end then a user could always choose to continue to the site anyways (although this would be poor usability). Since the message appears in the backend there's no way for the user to choose to continue with the site unless they first navigate to the backend to accept the risk.

This meant we needed a valid SSL certificate, i.e. one that was signed by a valid Certificate Authority (CA). AWS offers a Certificate Manager that can handle this for you.

#### The solution

First you'll need a domain name. **You'll have to pay for this.** We paid $5 for the larks-medicine.link domain. You can buy a domain and register it on Route 53 by following [this tutorial](https://aws.amazon.com/getting-started/hands-on/get-a-domain/).

You can then request a certificate for the domain. You'll need to set up the certificate in the US East (N. Virginia) region if you want to attach the SSL certificate. You can change the region using the drop down in the top right hand corner of the AWS console. To create the certificate you can follow [this tutorial](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request-public.html). If you choose to use DNS validation (as we did) you'll need to add the CNAME the certificate produces to the DNS Hosted Zone created when you registered you're domain name. For instance, when we select the created certificate in ACM we see: ![image](uploads/20f6439a96780084986ad2a63926adf1/image.png)

Click 'Create Records in Route 53' Make sure the correct domain name is selected then click 'Create Records': ![image](uploads/79c95a3f28085abee70b7137f0cd6536/image.png)

Your status should soon change from 'Pending Validation' to 'Issued'.

You can now begin setting up the HTTPS. You can only install an SSL certificate directly onto \[your Ubuntu instance using OpenSSL\] (https://help.ubuntu.com/community/OpenSSL) or if you're using an Amazon Linux 2 AMI you can follow [this tutorial](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/SSL-on-amazon-linux-2.html). We chose to set up a Cloudfront CDN in front of our EC2 and attach the certificate to this. Alternatively you can use a Load Balancer but to get requests from the internet [you'll need be in a public subnet so that you can use an Internet Gateway](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-internet-facing-load-balancers.html).

You'll need to create a CloudFront distribution with the EC2's 'Public IPv4 DNS' as it's origin. You'll also need to attach the created SSL certificate as the 'Custom SSL certificate'. See the tutorial mentioned at the start for the steps to do this.

You'll need to set up your front end to send requests to the CloudFront instead of the EC2 in the .env file if you chose to sue a CloudFront. The same applies if you chose to use a load balancer. If you chose to install the certificate onto your EC2 you'll still need to change the URL to use https:// instead of http://.

## Connecting to The Web App From Browsers

The URL you want to enter to connect **is the public DNS for the EC2 instance**.

Current URL is: https://<span dir="">ec2-52-210-38-56.eu-west-1.compute.amazonaws.com</span>
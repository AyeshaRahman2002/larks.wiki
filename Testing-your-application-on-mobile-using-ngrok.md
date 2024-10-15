**Problem**  
Most of our applications need to use a camera.

To test the on mobile application locally, we'll need:
- React front end running on an HTTPS connection because the camera will not work on mobile on an http connection. 
- Backend also running on a HTTPS connection because all web browsers by default prevent you from receiving content / incoming connections over HTTP so our backend can't be http but web browsers somehow don't let you to visit the http to accept the dangerous site warning.


**Solutions (only tested on Mac, no idea if windows even needs to do this)**  
Admittedly, it is long but hey it works.
  
  
**Running your React front over HTTPS**  
Mac users: `$ HTTPS=true npm start`  
Windows users:  `$ set HTTPS=true&&npm start`  
Source: https://create-react-app.dev/docs/using-https-in-development/ 


**Running Flask backend over HTTPS: ngrok**  
  
What is ngrok?  
A tool that allows you to serve up local host over the internet. It create an https link and allows you to tunnel all request to that link to your local host e.g. on port 5000.  

Note the free account only allows your to generate a link for 1 hour so you'll need to generate a new link every hour.  

Signup for a free ngrok account at https://ngrok.com  
Download the tool and run the commands on your account in terminal to get set up.  
  
  
**Steps Testing your application on your mobile device**  

1. Run your backend localhost on port 5000 ( on standard http)  
2. In a new terminal window / tab, run `$ ./ngrok http 5000` to create a links that tunnel to port 5000.  
3. This should generate a few links. Copy the https link.
4. Visit that link in your browser. You'll get a browser warning page. We don't want to see this page - it'll prevent the front end from reaching the backend automatically.  
5. So in front end, In Login.js, add this to the header for the login request: "ngrok-skip-browser-warning":"*"

Like so:
![Screenshot_2023-02-11_at_19.00.19](uploads/08c5e9fa68aad086eb8a5c213fe42166/Screenshot_2023-02-11_at_19.00.19.png)
   
6. In your .env file in frontend, change the development environment variable(REACT_APP_DEV) to the https link you generated. (You'll need to change this every hour lool) and **remember to  change back to localhost 5000 it when you make your commits**  
7. **Add a forward slash.**  
8. Run your React front end over **HTTPS** using one of the command list in the above section.    
9. Find your IP address and visit port 3000 (https) on your mobile device for front end.  
10. Try to login, fingers cross it works.  
11. Good luck! 😂  




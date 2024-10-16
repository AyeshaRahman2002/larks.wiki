# Architecture Diagram

## First Draft
![image](https://github.com/AyeshaRahman2002/larks/assets/313498773-5e9e2a6f-20b6-4155-bb4d-e4809eb86b43.png)

### Digitalised First Draft
<img width="1493" alt="Screenshot 2024-03-18 at 19 48 02" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/ca08c36d-f07a-4a00-8e25-34452fdbf4af">



***
**The architecture diagram outlines a software application's structure and workflow, divided into backend and frontend components:**

Backend:
* Test Suite: Automated tests ensuring functionality and performance.
* DATABASE: Connected to a relational database storing application data.
* Models: Data models representing the application's structure.
Shared Model Architecture:
* Auth Endpoints: API endpoints for user authentication.
* Shared Endpoints: Used across various application parts.
* Individual App API: Supporting multiple services or modules with their APIs.

Frontend:
* Shared Components: Reusable components like buttons and input fields.
* Individual App: Corresponds to backend's individual app APIs.
* Test Suite (Front): Automated tests for frontend features.
* Linter: Tool ensuring code adherence to standards.
Continuous Integration (CI) Pipelines:
* Backend CI Pipeline: Tests, lints, and builds backend code.
* Frontend CI Pipeline: Similar process for frontend code.
Git Branching and Deployment:
* Main Branch (protected): Holds final code, requires pull request approval.
* Prod Branch (protected): For production-ready code, also protected.
* deploy-prod-pipeline: Automates deployment of production code.
* GitHub Pages Service: Hosts frontend using GitHub Pages.

In summary, the architecture facilitates structured development with automated testing and linting, leading to deployment via protected branches and specific pipelines, ensuring the stability of the live application.


## AWS Architecture

<img width="1493" alt="Screenshot 2024-04-28 at 01 38 37" src="https://github.com/AyeshaRahman2002/larks/assets/124456828/9ca8da92-5129-4d2d-86b3-ddded89c1e79">

***
### AWS EC2 Instance:

* Default VPC: The network environment in which the EC2 instance resides.

* EC2 Instance: A virtual server in AWS's Elastic Compute Cloud for running applications.

* Flask Backend: The server-side web application written in Flask running on the EC2 instance.

* User Database: A database associated with the Flask application, likely running on the same EC2 instance or elsewhere in the AWS infrastructure.

* Security Port: Ports that are opened for communication; typically, port 22 for SSH, port 443 for HTTPS, and port 80 for HTTP.

### GitHub Deployment:

* Frontend Static: The static files for the frontend (HTML, CSS, JavaScript) hosted on GitHub, possibly using GitHub Pages.

### Amazon CloudFront:

* Proxy Server: CloudFront acts as a content delivery network (CDN) proxy server to cache and distribute the static content and dynamic content API responses.

### User Device:

* Operating System: The OS running on the user's device, which could be anything like Windows, macOS, Linux, iOS, Android, etc.

* Web Browser: The application through which the user accesses the frontend content.

### Connections and Interactions:

* The EC2 Instance is configured within a Default VPC, which provides a secure and isolated network.

* The Flask Backend handles server-side requests and interacts with the User Database.

* Security Ports are configured to allow traffic on specified ports for web access and secure SSH connections.

* The static frontend content hosted on GitHub is delivered to users through CloudFront, enhancing load times and performance.

* CloudFront also proxies requests to the Flask Backend, potentially caching the responses to improve efficiency.

* Users interact with the application through a web browser running on their device's operating system, fetching both static content from CloudFront and dynamic content from the Flask backend.
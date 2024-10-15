Our application prioritizes the security of user data, implementing best practices and robust technologies focused on authentication and secure handling of sensitive information.

## Password Security
- **`bcrypt` for Hashing**: Securely transforms passwords into hashes, incorporating salting and work factors to prevent brute-force attacks.

## Authentication
- **JWT for Sessions**: Utilizes JSON Web Tokens (JWT) with expiration mechanisms, ensuring secure and stateless authentication.
- **HTTPS Recommended**: For secure data transmission, HTTPS is advised to encrypt data in transit.

## Cross-Origin Resource Sharing (CORS)
- **`flask_cors` Usage**: Manages which domains can request resources from our application, safeguarding against cross-site attacks.

## AWS Hosting Security
Using AWS for backend hosting provides the application with various security features including Firewalls
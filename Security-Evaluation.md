# Evaluation table
![Screenshot_2023-05-01_at_10.04.07_pm](uploads/6e0f2c757d391d28b896ac12e38ebf38/Screenshot_2023-05-01_at_10.04.07_pm.png)

Used Wireshark to ensure packets are encrypted.
Used nikto open source vulnerability scan to scan web server and to add response headers to every request (check server @app.after_request decorator to look at headers added.
XSS Injection prevented using RisXSS, prevented use of DangerouslySetInnerHTML and forced DOM Purification

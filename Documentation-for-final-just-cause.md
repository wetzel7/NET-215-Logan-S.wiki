An "Expert" has been called in to fix the nightmare depicted in "[realMess.PNG](https://inst-fs-iad-prod.inscloudgate.net/files/3014ffdd-741b-44e1-9948-bed68415e29a/realMess.PNG?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiIsImtpZCI6Im5ldy1xdWl6emVzL21haW4ifQ.eyJyZXNvdXJjZSI6Ii9maWxlcy8zMDE0ZmZkZC03NDFiLTQ0ZTEtOTk0OC1iZWQ2ODQxNWUyOWEvcmVhbE1lc3MuUE5HIiwidGVuYW50X2F1dGgiOnsibG9jYXRpb24iOiJxdWl6LzE3NzYwMDAwMDAwMDAyMTgyIn0sImV4cCI6MTc2NTI4NjgyMCwiaWF0IjoxNzY1MjQwMDIwLCJpc3MiOiJuZXctcXVpenplcyIsImF1ZCI6Imh0dHBzOi8vaW5zdC1mcy1pYWQtcHJvZC5pbnNjbG91ZGdhdGUubmV0In0.rYTvymlfD8hTFh-9YbYvZFNv6LnbbUo4GkhwFXkuB2uglnYF4Dvr8Vcu0OsJtTjlWrlSK4jre15gFb_KJIUMYw)

[Links to an external site.](https://inst-fs-iad-prod.inscloudgate.net/files/3014ffdd-741b-44e1-9948-bed68415e29a/realMess.PNG?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiIsImtpZCI6Im5ldy1xdWl6emVzL21haW4ifQ.eyJyZXNvdXJjZSI6Ii9maWxlcy8zMDE0ZmZkZC03NDFiLTQ0ZTEtOTk0OC1iZWQ2ODQxNWUyOWEvcmVhbE1lc3MuUE5HIiwidGVuYW50X2F1dGgiOnsibG9jYXRpb24iOiJxdWl6LzE3NzYwMDAwMDAwMDAyMTgyIn0sImV4cCI6MTc2NTI4NjgyMCwiaWF0IjoxNzY1MjQwMDIwLCJpc3MiOiJuZXctcXVpenplcyIsImF1ZCI6Imh0dHBzOi8vaW5zdC1mcy1pYWQtcHJvZC5pbnNjbG91ZGdhdGUubmV0In0.rYTvymlfD8hTFh-9YbYvZFNv6LnbbUo4GkhwFXkuB2uglnYF4Dvr8Vcu0OsJtTjlWrlSK4jre15gFb_KJIUMYw)". They have consolidated down to three switches, set up vlans, set up routing between Marketing and Accounting, but not to Engineering as no one wants to talk to Engineering. 

Before the "Expert" can finish troubleshooting they have been called to another job which pays more. YOU have been called in to troubleshoot and get fix it such that all Marketing and Accounting systems can communicate (a ping is sufficient) with each other, and Engineering can communicate with other Engineering systems, but not with Marketing and Accounting.

What the "Expert" discovered before leaving is:

*   The first floor can not communicate with anyone.
    
*   Marketing PC3 can communicate with Accounting PC2, but not with Accounting PC3.
    
*   None of the Engineering systems can communicate with anyone. 
    

Use the Packet Tracer File: [Net-215-Final-Debug.pkt](https://inst-fs-iad-prod.inscloudgate.net/files/ac357f36-2155-413e-9093-afebda80d1f6/Net-215-Final-Debug.pkt?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiIsImtpZCI6Im5ldy1xdWl6emVzL21haW4ifQ.eyJyZXNvdXJjZSI6Ii9maWxlcy9hYzM1N2YzNi0yMTU1LTQxM2UtOTA5My1hZmViZGE4MGQxZjYvTmV0LTIxNS1GaW5hbC1EZWJ1Zy5wa3QiLCJ0ZW5hbnRfYXV0aCI6eyJsb2NhdGlvbiI6InF1aXovMTc3NjAwMDAwMDAwMDIxODIifSwiZXhwIjoxNzY1Mjg3MzI5LCJpYXQiOjE3NjUyNDA1MjksImlzcyI6Im5ldy1xdWl6emVzIiwiYXVkIjoiaHR0cHM6Ly9pbnN0LWZzLWlhZC1wcm9kLmluc2Nsb3VkZ2F0ZS5uZXQifQ.UyGu_tYpw3gFRTe2FnThkB7CoszOFQznzqtyoZi90Ge9ywuytXJBj9tty6qgSJeE3gQfXl_axA9ERFyBLvPofw)

[Links to an external site.](https://inst-fs-iad-prod.inscloudgate.net/files/ac357f36-2155-413e-9093-afebda80d1f6/Net-215-Final-Debug.pkt?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiIsImtpZCI6Im5ldy1xdWl6emVzL21haW4ifQ.eyJyZXNvdXJjZSI6Ii9maWxlcy9hYzM1N2YzNi0yMTU1LTQxM2UtOTA5My1hZmViZGE4MGQxZjYvTmV0LTIxNS1GaW5hbC1EZWJ1Zy5wa3QiLCJ0ZW5hbnRfYXV0aCI6eyJsb2NhdGlvbiI6InF1aXovMTc3NjAwMDAwMDAwMDIxODIifSwiZXhwIjoxNzY1Mjg3MzI5LCJpYXQiOjE3NjUyNDA1MjksImlzcyI6Im5ldy1xdWl6emVzIiwiYXVkIjoiaHR0cHM6Ly9pbnN0LWZzLWlhZC1wcm9kLmluc2Nsb3VkZ2F0ZS5uZXQifQ.UyGu_tYpw3gFRTe2FnThkB7CoszOFQznzqtyoZi90Ge9ywuytXJBj9tty6qgSJeE3gQfXl_axA9ERFyBLvPofw) to troubleshoot to a solution. There are three problems 

**Deliverables:**

**Provide detailed notes of the steps you went through troubleshoot these problems.**

**The next question will ask you to specify the problem and the solution.**

Provide description for each of the three problems in the exercise above and the solution you implemented to solve the problem.
# Serverless Notes API

[Read the walkthrough](https://melshae2.github.io/Melshaer2.github.io/notes-api.html) · [Current portfolio](https://melshae2.github.io/)

I used API Gateway, a Python Lambda function and DynamoDB to create and retrieve notes by ID. These pages document the project and its request flow.

![Client to API Gateway to Lambda to DynamoDB](notes-architecture.png)

| Request | Result |
| --- | --- |
| `POST /notes` | A valid note is stored under a generated UUID. The response includes the ID and content. |
| `GET /notes/{id}` | The handler looks up that ID and returns the saved note. |

I compared the ID and content in a Postman response, a browser request and a DynamoDB record. The walkthrough uses an example ID so you can follow the exchange without an AWS account.

To preview the documentation locally, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [the walkthrough](http://127.0.0.1:8000/notes-api.html).

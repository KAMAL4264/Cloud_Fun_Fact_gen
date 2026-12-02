Cloud Fun Facts

**Project owner and maintainer:** Kamalnath GK  


A small cloud project that displays random cloud-computing facts in a web page. The frontend is hosted on AWS Amplify. Amazon API Gateway sends requests to an AWS Lambda function, which reads facts from Amazon DynamoDB.

> **Current status:** The website retrieves random facts from DynamoDB through the API.

## Live demo

- **Website:** https://index-013p5e.amplify.app/
- **API endpoint:** https://2eatby8y74.execute-api.ap-south-2.amazonaws.com/funfact

The API returns one random fact as JSON, for example:

```json
{"fact":"More than 90% of Fortune 100 companies use AWS."}
```

## Architecture

```text
Browser
  └── AWS Amplify (static index.html)
        └── Amazon API Gateway: GET /funfact
              └── AWS Lambda: CloudFunFacts
                    └── Amazon DynamoDB: CloudFacts
```

The Amplify frontend and API are in different AWS Regions in this project. That is supported, but the browser request must use the full API URL and API Gateway CORS must allow the exact Amplify website origin.

## Project components

- **Frontend:** `index.html` — displays the fact and requests another one when the button is clicked.
- **Hosting and deployment:** AWS Amplify Hosting.
- **API:** Amazon API Gateway HTTP API, route `GET /funfact`.
- **Compute:** AWS Lambda function named `CloudFunFacts`.
- **Data:** DynamoDB table named `CloudFacts`.

## DynamoDB data format

The `CloudFacts` table uses these fields:

| Field | Type | Purpose |
|---|---|---|
| `factId` | String | Partition key identifying a fact |
| `Fact` | String | The cloud fact text returned by the API |

Add items with both fields present. The Lambda function expects the fact text in the `Fact` attribute.

## Run or deploy the frontend

1. Keep `index.html` at the top level of the project folder.
2. In `index.html`, set the API URL to:

   ```js
   const API_URL = 'https://2eatby8y74.execute-api.ap-south-2.amazonaws.com/funfact';
   ```

   Do not include angle brackets around the URL, and include `/funfact` at the end.
3. Upload `index.html` to the root of a GitHub repository, or upload a ZIP whose top level contains `index.html` when using manual Amplify deployment.
4. For automatic deployment, connect the Amplify app to the GitHub repository and select the branch you use (for example, `main`).
5. Open the Amplify website and click **Generate Another Fact** to verify the API request.

## API and CORS checklist

In API Gateway, confirm:

- The API is in `ap-south-2`.
- The route is `GET /funfact` and is integrated with the `CloudFunFacts` Lambda function.
- The `$default` stage is deployed (automatic deployment is enabled in this project).
- CORS allows this origin exactly: `https://index-013p5e.amplify.app`
- CORS allows the `GET` and `OPTIONS` methods and the `content-type` header.

If the browser shows a CORS error, check the browser's Network tab and verify the request URL is exactly the API endpoint above. A 404 usually means the route or `/funfact` path is missing or incorrect.

## Security and cost notes

- Never commit AWS passwords, access keys, private keys, or other secrets to GitHub.
- Restrict AWS permissions to the services and resources the Lambda function needs.
- Check AWS Billing and Cost Management regularly. Free account plans and service allowances have limits and end; usage can require a paid plan or incur charges depending on your account and resources.
- Delete resources you no longer need, and check for retained database snapshots or backups before considering cleanup complete.

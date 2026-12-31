# AWS Serverless CV Summarizer

Serverless CV summarization engine utilizes an event-driven AWS architecture to ensure high scalability and loose coupling. Files uploaded to `Amazon S3` trigger a `AWS Lambda` function, which uses `Amazon Textract` to extract text and structured data from CVs. Extracted data is persisted in `Amazon DynamoDB`, while asynchronous AI processing is offloaded to `Amazon SQS` to ensure system resiliency during high traffic.

The entire backend infrastructure is defined as code using **AWS SAM (Serverless Application Model)** and deployed via `sam build && sam deploy`, replacing the previous manual per-function zip upload workflow.

A consumer Lambda processes queued tasks to execute summarization via [AI Groq LPU](https://console.groq.com/docs/overview) and updates the database with the final results. Upon successful completion, the system sends a notification email.

`Amazon EventBridge` manages scheduled jobs that archive processed records into a file stored in Amazon S3, after which the corresponding records in DynamoDB and related S3 files are purged to optimize storage and maintain lifecycle management.

**Visit Here:** https://m-antoni-serverless-cv-summarizer.vercel.app

#### Flow Diagram:

![FlowDiagram](/img/image01.jpeg)

#### Frontend: Reactjs + Shadcn-ui

![FrontEndUI](/img/image02.jpeg)

---

### Cloud Infrastructure

<table>
  <thead>
    <tr>
      <th style="width:15%; white-space: nowrap;">Service</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="white-space: nowrap;">AWS Lambda</td>
      <td>Serverless service used to run backend functions for CV file processing, queue, and jobs.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS DynamoDB</td>
      <td>NoSQL database used to store CV processing jobs, metadata, and summarization results.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS API Gateway</td>
      <td>Handles public API endpoints, routing requests to Lambda functions and enforcing authorization.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS S3 Bucket</td>
      <td>Object storage used for uploading and temporarily storing CV files before processing.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS SQS</td>
      <td>Message queue used to decouple CV upload events from AI processing tasks.</td>
    </tr>
     <tr>
      <td style="white-space: nowrap;">AWS SNS</td>
      <td>Notification service used to capture and send alerts for Lambda errors.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS Textract</td>
      <td>Extract text from uploaded CV files (PDFs or images), allowing the system to process and summarize.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS EventBridge</td>
      <td>Event scheduler used for background jobs such as archiving and cleanup tasks.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS Secrets Manager</td>
      <td>Secure storage for API keys and sensitive configuration such as AI and email credentials.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS IAM</td>
      <td>Manages roles and permissions for services to securely interact with AWS resources.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS CloudWatch</td>
      <td>Logging and monitoring service used to track Lambda execution, errors, and system metrics.</td>
    </tr>
    <tr>
      <td style="white-space: nowrap;">AWS SAM</td>
      <td>Infrastructure-as-code framework that defines, builds, and deploys all serverless resources from a single `template.yaml`.</td>
    </tr>
  </tbody>
</table>

### Other Technologies

| Category                       | Technologies                                            |
| ------------------------------ | ------------------------------------------------------- |
| Rate Limiting & Logging        | [Redis (Upstash)](https://upstash.com/)                 |
| AI & Processing                | [AI Groq (LPU)](https://console.groq.com/docs/overview) |
| Frontend                       | React.js + TypeScript                                   |
| UI Components                  | [Shadcn-ui](https://ui.shadcn.com/)                     |
| Client Email Notification      | [Nodemailer](https://nodemailer.com/)                   |
| Backend Job Email Notification | [Resend](https://resend.com/)                           |
| CI/CD                          | [Vercel](https://vercel.com/) + [GitHub Actions](https://github.com/features/actions) |
| Infrastructure as Code         | [AWS SAM](https://aws.amazon.com/serverless/sam/)       |

---

### Key Features

#### Architecture & Infrastructure

- **Serverless Architecture** – Fully built on AWS serverless services for high scalability and minimal infrastructure management.
- **Event-Driven Processing** – Uses S3 triggers, AWS Lambda, and Amazon SQS for a loosely coupled and resilient workflow.
- **Asynchronous Processing** – SQS ensures reliable background processing even under high traffic.
- **Automated Data Lifecycle Management** – Scheduled EventBridge jobs archive processed records and clean up old data.
- **Serverless Deployment Pipeline** – Frontend deployed via Vercel for fast global delivery.
- **Infrastructure as Code** – Entire backend defined in `template.yaml` and deployed via AWS SAM CLI.

#### File Handling & Security

- **Direct File Upload via Pre-signed URLs** – Securely upload CVs to S3 without exposing backend credentials.
- **Secure API Access** – Custom API Gateway Lambda authorizer validates incoming requests.
- **Rate Limiting** – Redis (Upstash) protects API endpoints from abuse and excessive requests.

#### AI & Processing

- **AI-Powered CV Summarization** – Automatically generates structured summaries of uploaded CVs using Groq AI (LPU inference).

#### User Experience

- **Email Notification System** – Automatically sends summarized CV results via Nodemailer.
- **Modern Frontend UI** – Built with React, TypeScript, and Shadcn-UI for a responsive and clean interface.

#### Monitoring & Observability

- **Real-Time Monitoring & Logging** – AWS CloudWatch tracks system performance, logs, and errors.

---

### Processing Flow

1. User enters their email and uploads a CV file.
2. The file is uploaded directly to **Amazon S3** using a **pre-signed URL**.
3. The **S3 upload event** triggers an **AWS Lambda** function.
4. The Lambda function sends a message to an **Amazon SQS FIFO queue**.
5. A **consumer Lambda** processes the queued job:
   - **AWS Textract** extracts text from the CV document
   - Sends the extracted text to the **Groq AI** to summarize.
6. The generated AI summary is stored in **Amazon S3** as a JSON file.
7. A confirmation email containing the results is sent to the user.
8. The job record is updated in **Amazon DynamoDB** with the status `COMPLETED`.
9. A scheduled **Amazon EventBridge rule** runs daily at **12:00 AM** to clean up old records and delete associated files from **S3**.

---

### Lambda Functions

- `cv-summarizer-auth-request-authorizer` - Handles API Gateway request authentication to ensure only authorized users can trigger the summarization process.
- `cv-summarizer-get-s3-presigned-url` - Generates secure, time-limited URLs allowing the frontend to upload CV files directly to the intake S3 bucket.
- `cv-summarizer-s3-intake-service` - Triggers upon file upload to validate the CV and prepare metadata before pushing the job to the processing queue.
- `cv-summarizer-s3-queue-consumer` - Processes messages from the SQS queue, pulling CVs from S3 to perform the actual AI summarization logic.
- `cv-summarizer-dispatch-email` - Sends the final AI-generated summary back to the user via the Nodemailer once processing is complete.
- `cv-summarizer-archive-job-records` - Moves finished job metadata from the active DynamoDB table to long-term storage or an archive table.
- `cv-summarizer-cleanup-job-records` - Scheduled to run every midnight, this process deletes files from S3 and removes records from DynamoDB to manage storage costs, and sends a summary email via the Resend Email API.

### Running Locally (Local Development)

**Can this repo run 100% locally/offline?** Not out of the box.

- **Frontend** runs fully locally with Vite.
- **Backend** is tightly coupled to AWS and external cloud services:
  - Every Lambda loads secrets from **AWS Secrets Manager** (secret `cv-summarizer/api-keys` in hardcoded region `ap-southeast-1`) at module startup — it does **not** read `backend/.env`. `backend/.env.example` is for reference only.
  - Handlers import shared utilities from `/opt/nodejs/utils/...` (the Lambda Layer mount path), so they only run directly inside a Lambda-compatible Linux environment/container.
  - Functions call real AWS services (S3, SQS, DynamoDB, Textract, SNS, and other Lambdas) and third-party APIs (Groq, Upstash Redis, SMTP, Resend). There is no LocalStack or mock adapter configured.
  - `template.yaml` expects **pre-existing** IAM roles, S3 bucket, and SQS FIFO queue, and does not create the DynamoDB tables or the Secrets Manager secret.

Because of this, the practical ways to develop locally are:

1. **Run the frontend locally against your deployed AWS backend (recommended — fastest and easiest).**
2. **Run individual Lambdas locally via AWS SAM Local (`sam local`)** — executes Lambda code in local Docker containers while still calling real AWS resources.

---

#### Option 1 — Run Frontend Locally Against Deployed AWS Backend (Recommended)

This runs the React UI on `http://localhost:5173` while using your real backend in AWS.

**Prerequisites:**

- Node.js `20.19+` or `22.12+` (Vite 7 requirement — Node 24+ also works) and npm installed (`nodejs24.x` is used in `template.yaml` for the backend).
- Backend deployed to your AWS account via SAM (see [Deployment](#deployment) below).
- AWS Console/CLI access to that account to retrieve the API URL, auth secret, and configure CORS.

##### Step 1 — Get the real API Gateway Invoke URL

Find your deployed API's URL from one of these places (make sure your AWS Console region is **`ap-southeast-1`**):

- **CloudFormation (easiest):** CloudFormation → Stacks → `aws-serverless-cv-summarizer` → **Outputs** tab → copy **`ApiGatewayEndpoint`** (then remove its trailing `/`).
- **API Gateway Console:** API Gateway → `aws-serverless-cv-summarizer` → **Stages** → click **`Prod`** → copy **Invoke URL**.
- **AWS CLI:**
  ```bash
  aws cloudformation describe-stacks --stack-name aws-serverless-cv-summarizer --region ap-southeast-1 --query "Stacks[0].Outputs[?OutputKey=='ApiGatewayEndpoint'].OutputValue" --output text
  ```

> **Important URL rules:**
> - Use the **current API ID** from your stack. If the API was redeployed/recreated, an old API ID hostname will fail DNS lookup (`net::ERR_NAME_NOT_RESOLVED`).
> - Stage names are **case-sensitive**: `Prod` works, `/prod` returns `403 Forbidden`. Check your stage name under API Gateway → Stages.
> - Do **not** include `/authorizer` at the end and do **not** include a trailing slash. The frontend already appends `/authorizer` (`MainCard.tsx`), so `VITE_API_URL` must end right after the stage name (e.g. `.../Prod`).

##### Step 2 — Create `frontend/.env`

```bash
cd frontend
cp .env.example .env   # Windows PowerShell: Copy-Item .env.example .env
```

Edit `frontend/.env`:

```dotenv
VITE_API_URL="https://<your-api-id>.execute-api.ap-southeast-1.amazonaws.com/Prod"
VITE_AUTH_KEY="<AUTH_SECRET_ID value from Secrets Manager>"
```

- `VITE_AUTH_KEY` must match **`AUTH_SECRET_ID`** inside the Secrets Manager secret **`cv-summarizer/api-keys`** (`ap-southeast-1`). Paste the raw key value in quotes — do not include the variable name or `Bearer `.

##### Step 3 — Allow `http://localhost:5173` with CORS (two places required)

Your deployed resources default to only allowing your Vercel domain (`FrontendUrl` CloudFormation parameter). Testing from `http://localhost:5173` requires allowing localhost in **both** API Gateway and S3:

**A. API Gateway CORS (for `/authorizer` requests)**

Browsers send a preflight `OPTIONS` request before `POST`. Preflight is answered by API Gateway itself (not Lambda), so CORS blocks here **never** appear in Lambda CloudWatch logs.

1. Open **API Gateway** (`ap-southeast-1`) → `aws-serverless-cv-summarizer` → **Resources** → **`/authorizer`** → click **`OPTIONS`**.
2. Under **Integration response** → status **`200`** (or **Edit**), find HTTP response header **`Access-Control-Allow-Origin`**.
3. Change its mapping value from `'${FrontendUrl}'` / your Vercel domain to **`'*'`** (include the single quotes) or **`'http://localhost:5173'`**, then **Save**.
   - Note: `Access-Control-Allow-Origin` only accepts **one origin or `*`** — comma-separated lists of origins are rejected by browsers. If you want to keep the Vercel origin and also allow localhost without changing API Gateway, use a local Vite dev proxy (`server.proxy` in `vite.config.ts`) and point `VITE_API_URL` to the proxied path instead.
4. Click **Deploy API** → select stage **`Prod`** → **Deploy**. *Changes do not take effect until you deploy the stage.*

**B. S3 Bucket CORS (for the direct CV file upload)**

After `/authorizer` returns a presigned URL, the browser uploads the file **directly to S3** with `PUT` and custom `x-amz-meta-*` headers (`MainCard.tsx`).

1. Open **S3** Console → bucket **`cv-summarizer-dev`** (or your `S3BucketName` stack parameter value).
2. Go to **Permissions** → **Cross-origin resource sharing (CORS)** → **Edit**.
3. Keep your existing production origin and **add `http://localhost:5173`** to `AllowedOrigins`:

```json
[
  {
    "AllowedHeaders": [
      "*"
    ],
    "AllowedMethods": [
      "PUT",
      "POST",
      "GET"
    ],
    "AllowedOrigins": [
      "https://m-antoni-serverless-cv-summarizer.vercel.app",
      "http://localhost:5173"
    ]
  }
]
```

4. Click **Save changes**.

##### Step 4 — Install and run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` (or the local URL Vite prints) and hard-refresh with **`Ctrl + Shift + R`**.

> **Always restart `npm run dev`** (`Ctrl + C`, then `npm run dev` again) after changing `.env` or `vite.config.ts`. Vite only loads environment variables when the dev server starts.

##### Notes when testing locally against AWS

- **Real side effects:** uploads use your real S3 bucket, DynamoDB tables, SQS queue, Textract, and Groq API, and **send real emails** to the address typed in the form. Use an email address you control.
- **Rate limit:** `/authorizer` allows **3 requests per 1 minute per IP address** (Upstash sliding window). Exceeding this returns `429 Too many requests`.
- **Secrets caching in warm Lambdas:** Lambdas cache Secrets Manager values in memory while a container is warm (`utils/secrets.mjs`). After updating secrets in Secrets Manager (e.g. rotating Redis keys), already-warm containers keep using the old values until cold start. To force a reload immediately without deleting existing env vars: **Lambda Console → function → Configuration → Environment variables → Edit → Add environment variable** (e.g. `CACHE_BUST` = `1`, leave existing variables untouched) → **Save**. Otherwise, warm containers recycle after roughly 10–15 minutes of inactivity.

##### Troubleshooting local frontend uploads

| Error / Symptom | Cause | Fix |
| --- | --- | --- |
| `net::ERR_NAME_NOT_RESOLVED` or `Failed to fetch` to `*.execute-api...` | `VITE_API_URL` has a deleted/wrong API ID hostname (even if stage path looks right) | Copy the current `Invoke URL` / `ApiGatewayEndpoint` from your stack and replace the **entire** `VITE_API_URL` line |
| `403 Forbidden` (`{"message":"Forbidden"}`) | Wrong stage name or lowercase `/prod` | Use exact case-sensitive stage name, e.g. `/Prod` |
| `TypeError: Cannot read properties of undefined (reading 'error')` in `MainCard.tsx` | Secondary error when `fetch` fails (`authAndPresignedURLAPI` returns `undefined`) | Fix the underlying network/CORS error in the request above it; no separate code change needed |
| CORS error on `OPTIONS .../authorizer` | API Gateway preflight `Access-Control-Allow-Origin` only allows your Vercel domain | Update `OPTIONS` integration response header (Step 3A) **and click Deploy API to `Prod`** |
| CORS error on `PUT` to `*.s3.*.amazonaws.com` | S3 bucket CORS missing `http://localhost:5173` | Add `http://localhost:5173` to S3 CORS `AllowedOrigins` (Step 3B) |
| `401 Unauthorized, Invalid or expired token` | `VITE_AUTH_KEY` doesn't match `AUTH_SECRET_ID` | Check `AUTH_SECRET_ID` in secret `cv-summarizer/api-keys` and restart `npm run dev` |
| `429 Too many requests` | Rate limit exceeded (3 req/min per IP) | Everything is working — wait 1 minute |
| `500 Something went wrong` | Redis (Upstash) connection failure or stale cached secrets in warm Lambda | Verify `UPSTASH_REDIS_REST_URL` (starts with `https://`) and `UPSTASH_REDIS_REST_TOKEN` in `cv-summarizer/api-keys`, force a cold start (see Notes above), and check CloudWatch Logs `/aws/lambda/cv-summarizer-auth-request-authorizer` |

---

#### Option 2 — Run Backend Lambdas Locally with AWS SAM Local (`sam local`)

`sam local` runs Lambda functions inside local Docker containers (with the shared layer mounted at `/opt/nodejs`), while those containers still call **real AWS services** using your AWS credentials.

**Prerequisites:**

- Docker Desktop installed and **running**.
- AWS SAM CLI installed ([install guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html); Windows: `winget install Amazon.SAM-CLI`).
- AWS CLI configured (`aws configure`) with credentials allowed to read secret `cv-summarizer/api-keys` in `ap-southeast-1` and access the stack's S3 bucket, DynamoDB tables, SQS queue, Textract, SNS, and Lambda functions.

**Build the functions and shared layer:**

```bash
cd backend
sam build
```

**Run the HTTP API locally (exposes `/authorizer` only):**

```bash
sam local start-api --region ap-southeast-1
```

- Endpoint: `http://localhost:3000/authorizer` (GET and POST).
- If prompted for missing template parameters (IAM role ARNs, `SqsQueueArn`, `FrontendUrl`), supply them via `--parameter-overrides` or a local `samconfig.toml` (`samconfig.toml` is gitignored and not committed to this repo).

**Invoke non-HTTP Lambdas manually with test events:**

Since only `/authorizer` is wired to API Gateway, trigger the other functions with synthetic events:

```bash
# S3 intake function (S3 trigger is NOT defined in template.yaml — bucket notification is set up manually in AWS)
sam local generate-event s3 put --bucket cv-summarizer-dev --key uploads/test-user/sample.pdf > s3-event.json
sam local invoke S3IntakeServiceFunction --event s3-event.json --region ap-southeast-1

# SQS queue consumer
sam local generate-event sqs receive-message > sqs-event.json
sam local invoke S3QueueConsumerFunction --event sqs-event.json --region ap-southeast-1
```

**Limitations of `sam local` for this project:**

- **Real AWS resources are used:** test runs read/write real S3 objects, DynamoDB items, SQS messages, and publish SNS errors. Prefer a separate dev stack/bucket to avoid touching production data.
- **Lambda-to-Lambda calls go to AWS, not local:** `auth-request-authorizer` calls `LambdaClient` with the hardcoded name `cv-summarizer-get-s3-presigned-url`. Inside `sam local`, that call invokes the **deployed AWS Lambda**, not a local container. The same applies to other internal `InvokeCommand` calls between Lambdas.
- **Secrets still come from Secrets Manager:** functions ignore `backend/.env` / `--env-vars` because `utils/secrets.mjs` reads directly from AWS Secrets Manager at startup.
- **S3 triggers are external:** S3 event notifications live on the S3 bucket in AWS, not in `template.yaml`, so uploading to S3 won't automatically invoke your local container — invoke it manually with `sam local invoke` as shown above.

### Deployment

The backend is deployed to AWS as infrastructure-as-code using **AWS SAM** (defined in `backend/template.yaml`). There are **two ways** to deploy backend changes:

- **Method 1 — Deploy via GitHub Actions (CI/CD):** push backend code to the `release/dev` branch (or run the workflow manually).
- **Method 2 — Deploy locally with AWS SAM CLI:** run `sam build` and `sam deploy` directly from your computer.

> **Important — CORS resets on every deploy (`FrontendUrl`):**
> `template.yaml` sets API Gateway's CORS `AllowOrigin` from the `FrontendUrl` parameter. Any `sam deploy` (via GitHub Actions or locally) **resets manual CORS edits made in the AWS Console** back to `FrontendUrl`. Both the workflow and the sample config below set `FrontendUrl` to your Vercel URL, which blocks `http://localhost:5173` preflight requests. If you want local frontend testing to keep working after backend deploys, set `FrontendUrl` to `*` (in the workflow's `FRONTEND_URL` env var and/or `samconfig.toml`). `FrontendUrl` is only used for CORS in `template.yaml`.
>
> S3 bucket CORS is **not** managed by `template.yaml` (the bucket is pre-existing), so `sam deploy` never overwrites S3 CORS settings.

---

#### Method 1 — Deploy via GitHub Actions (push to git)

**Workflow:** `.github/workflows/dev-backend.yml` (`Backend Deploy (release/dev)`)

**Automatic trigger — both conditions must be true:**
1. You push to the **`release/dev`** branch (pushing to `master` alone does **not** deploy the backend).
2. The push modifies files in **`backend/**`** or **`.github/workflows/dev-backend.yml`** (`paths:` filter — pushing only `readme.md` or frontend files will not trigger a deploy).

**Deploy your local backend changes via git:**

```bash
# Commit your backend changes
git add backend/
git commit -m "describe your backend change"

# Push to release/dev so the GitHub Actions workflow runs:
# If release/dev is behind your current branch with no extra commits, you can push directly without switching branches:
git push origin HEAD:release/dev

# Or push your branch and open/merge a Pull Request into release/dev on GitHub
```

**Manual trigger (no new commit required):**
1. Go to GitHub → **Actions** tab → **Backend Deploy (release/dev)** in the left sidebar.
2. Click **Run workflow** (top right) → choose branch **`release/dev`** → click **Run workflow**.

The pipeline runs in the **`dev-backend`** GitHub Environment (which can require manual approval before applying), runs `sam validate` → `sam build` → `sam deploy`, and passes all stack parameters from environment variables defined in `.github/workflows/dev-backend.yml`. See [GitHub Actions (CI/CD)](#github-actions-cicd) below for required GitHub secrets.

---

#### Method 2 — Deploy locally from your computer (`sam deploy`)

Deploy backend changes straight to AWS from your machine without pushing to GitHub.

**Prerequisites:**

- **AWS CLI** installed and configured (`aws configure`) with an IAM identity allowed to deploy CloudFormation, Lambda, API Gateway, IAM passes for the function roles, and S3.
- **AWS SAM CLI** installed (`brew install aws-sam-cli` on macOS, `winget install Amazon.SAM-CLI` on Windows, or [official install guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)). Restart your terminal after installing and verify with `sam --version`.
- **Node.js 24.x** recommended (`template.yaml` uses `nodejs24.x` runtime and `BuildMethod: nodejs24.x` for the layer). Docker is **not** required for a standard `sam build` here (dependencies are pure JS), but is required if you pass `--use-container` or use `sam local`.
- **An S3 staging bucket** in the same region to hold deployment artifacts (e.g. your existing SAM staging bucket).
- **Pre-existing AWS resources** referenced by `template.yaml` (it does not create these):
  - 7 IAM execution roles (one per Lambda function)
  - SQS **FIFO** queue
  - S3 intake bucket
  - DynamoDB tables (`cv_summarizer_metadata` and `cv_summarizer_archived_logs`)
  - Secrets Manager secret `cv-summarizer/api-keys` in `ap-southeast-1` (containing `AUTH_SECRET_ID`, `S3_BUCKET_NAME`, `SQS_QUEUE_URL`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `AI_API_KEYS`, SMTP/Resend keys, etc.)

**Step 1 — Create `backend/samconfig.toml` (required — not committed to git):**

`samconfig.toml` is listed in `backend/.gitignore`, so **it does not exist on a fresh clone**. Without it, `sam deploy` will fail or prompt interactively because `template.yaml` has 10 required parameters with no defaults.

Create a file at **`backend/samconfig.toml`** with the following template, and **replace every `<...>` placeholder** with your real values:

```toml
version = 0.1

[default.build.parameters]
region = "ap-southeast-1"

[default.deploy.parameters]
stack_name = "aws-serverless-cv-summarizer"
region = "ap-southeast-1"
s3_bucket = "<SAM_STAGING_BUCKET_NAME>" # S3 bucket for SAM build artifacts
s3_prefix = "aws-serverless-cv-summarizer"
capabilities = "CAPABILITY_IAM"
confirm_changeset = false
fail_on_empty_changeset = false
parameter_overrides = [
  "AuthRequestAuthorizerRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<AUTH_REQUEST_AUTHORIZER_ROLE_NAME>",
  "GetS3PresignedUrlRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<GET_S3_PRESIGNED_URL_ROLE_NAME>",
  "S3IntakeServiceRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<S3_INTAKE_SERVICE_ROLE_NAME>",
  "S3QueueConsumerRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<S3_QUEUE_CONSUMER_ROLE_NAME>",
  "DispatchEmailRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<DISPATCH_EMAIL_ROLE_NAME>",
  "ArchiveJobRecordsRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<ARCHIVE_JOB_RECORDS_ROLE_NAME>",
  "CleanupJobRecordsRoleArn=arn:aws:iam::<AWS_ACCOUNT_ID>:role/<CLEANUP_JOB_RECORDS_ROLE_NAME>",
  "SqsQueueArn=arn:aws:sqs:ap-southeast-1:<AWS_ACCOUNT_ID>:<SQS_FIFO_QUEUE_NAME>",
  "S3BucketName=<S3_INTAKE_BUCKET_NAME>",
  "FrontendUrl=<FRONTEND_ORIGIN_OR_WILDCARD>" # e.g. https://your-app.vercel.app or * (use * for localhost CORS to survive deploys)
]
```

**Parameter reference:**

| Key / Parameter | Where to find your value |
| --- | --- |
| `stack_name` | CloudFormation stack name (default here: `aws-serverless-cv-summarizer`) |
| `region` | AWS region (`ap-southeast-1` — Secrets Manager region is hardcoded to this) |
| `s3_bucket` | An existing S3 bucket in that region for SAM deployment artifacts |
| `*RoleArn` (7 parameters) | IAM execution role ARNs for each Lambda. To view values on an already-deployed stack: **CloudFormation → Stacks → your stack → Parameters** tab, or run:<br>`aws cloudformation describe-stacks --stack-name aws-serverless-cv-summarizer --region ap-southeast-1 --query "Stacks[0].Parameters" --output table` |
| `SqsQueueArn` | ARN of your existing SQS FIFO queue (SQS Console → queue → ARN) |
| `S3BucketName` | Name of your existing S3 intake bucket (e.g. `cv-summarizer-dev`) |
| `FrontendUrl` | Frontend origin for CORS (e.g. `https://your-app.vercel.app`) or `*` for any origin |

> **Alternative to manual file creation:** run `sam deploy --guided` in `backend/` once — SAM CLI asks for each parameter interactively and writes `backend/samconfig.toml` for you. Never commit `samconfig.toml` with your real values.

**Step 2 — Build:**

```bash
cd backend
sam build
```

This packages each Lambda function's source code and builds the shared layer's dependencies from `layers/shared-dependency/nodejs/package.json` into `.aws-sam/build/` (gitignored).

**Step 3 — Deploy:**

```bash
sam deploy
```

Because `samconfig.toml` is present in `backend/`, parameters are passed automatically — no extra flags needed. (`sam deploy --confirm-changeset` lets you preview changes before applying.)

This uploads artifacts to S3, then CloudFormation creates or updates:
- 7 Lambda functions with the shared layer attached
- API Gateway endpoints (`/authorizer`, GET and POST) and its CORS configuration
- SQS event source mapping for the queue consumer
- EventBridge schedule for midnight archive
- Lambda permission allowing S3 to invoke the intake function

**One-time manual steps after first deploy (or when recreating resources):**

1. **S3 bucket notification:** `template.yaml` does not attach S3 event notifications to the bucket. In the AWS Console, go to your S3 intake bucket → **Properties → Event notifications** and configure `All object create events` (`s3:ObjectCreated:*`) to trigger `cv-summarizer-s3-intake-service`.
2. **S3 CORS for browser uploads:** add your frontend origin(s) (e.g. your Vercel domain and `http://localhost:5173` for local testing) to the bucket's CORS `AllowedOrigins` — see [Running Locally](#running-locally-local-development).

### GitHub Actions (CI/CD)

The backend is deployed via **GitHub Actions** (Method 1 in [Deployment](#deployment)) when backend code (`backend/**` or the workflow file) is pushed to `release/dev`, or manually via `workflow_dispatch`.

**Workflow:** `.github/workflows/dev-backend.yml`

On each qualifying push to `release/dev` (or manual `workflow_dispatch`), the pipeline:

1. Checks out the code and installs Node.js 24.x + the AWS SAM CLI
2. Authenticates to AWS using credentials stored as GitHub secrets
3. Validates the SAM template (`sam validate`)
4. Builds all Lambda functions and the shared layer (`sam build`)
5. Deploys/updates the CloudFormation stack (`sam deploy`)

The job runs in the `dev-backend` GitHub **Environment**, so deploys can require approval before they apply. All stack parameters (IAM role ARNs, SQS queue ARN, S3 bucket name, frontend URL) are embedded in the workflow as environment variables, mirroring `samconfig.toml`.

**Required GitHub Secrets** (Settings → Secrets and variables → Actions):

| Secret                | Description                                 |
| --------------------- | ------------------------------------------- |
| `AWS_ACCESS_KEY_ID`   | AWS access key with permission to deploy SAM |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key                     |

> The runtime secrets (Groq, Resend, Upstash, SMTP, etc.) are stored in **AWS Secrets Manager** and read by the Lambda functions at execution time — they are not required by the pipeline.

### Lambda Layer

**Layer Name:** `cv-summarizer-dependencies`

Shared backend utils and dependencies, built automatically by SAM from `layers/shared-dependency/nodejs/`.

```
nodejs/
├─ utils/
│   ├─ authorization.mjs
│   ├─ secrets.mjs
│   ├─ redis.mjs
│   └─ sns.mjs
├─ node_modules/
├─ package.json
└─ package-lock.json
```

The layer is attached to all functions globally via `template.yaml`:

---

### DyanmoDB (sample data)

Table name: `cv_summarizer_metadata`

```
{
  "job_id": "a88552fd-3e67-443b-b0cc-1e76c8ad9f76",
  "created_at": "2026-03-14T14:39:09.281Z",
  "email": "sample@gmail.com",
  "email_sent": true,
  "email_sent_at": "2026-03-14T14:39:19.403Z",
  "ip_address": "136.158.40.158",
  "process_at": "2026-03-14T14:39:06.723Z",
  "s3_bucket_arn": "arn:aws:s3:::cv-summarizer-dev",
  "s3_bucket_name": "cv-summarizer-dev",
  "sqs_message": {
    "arn": "arn:aws:sqs:ap-southeast-1:<AWS_ACCOUNT_ID>:cv-summarizer-dev-process-queue.fifo",
    "message_group_id": "uploads",
    "message_id": "652a7b3f-6bde-4ab0-9678-b725c0e8a800",
    "received_at": "2026-03-14T14:39:11.232Z",
    "received_count": "1",
    "sender_id": "AROAYAEVQ6IUMF76TH7WD:cv-summarizer-s3-intake-service",
    "sent_timestamp": "1773499150079"
  },
  "stage_1_upload": {
    "file_metadata": {
      "file": "michael.pdf",
      "format": "pdf",
      "size_bytes": 124231
    },
    "key": "uploads/<USER_ID>/michael.pdf",
    "url": "https://<YOUR-AWS-API-URL>/uploads/<USER_ID>/michael.pdf"
  },
  "stage_2_document_parsing": {
    "key": "uploads/<USER_ID>/2026-03-14T14-39-16-870Z_extracted-text.txt",
    "length": 4037,
    "url": "https://<YOUR-AWS-API-URL>/uploads/<USER_ID>/2026-03-14T14-39-16-870Z_extracted-text.txt"
  },
  "stage_3_ai_summary": {
    "key": "uploads/<USER_ID>/2026-03-14T14-39-18-269Z_ai_summary.json",
    "length": "2387",
    "url": "https://<YOUR-AWS-API-URL>/uploads/<USER_ID>/2026-03-14T14-39-18-269Z_ai_summary.json"
  },
  "status": "COMPLETED",
  "updated_at": "2026-03-14T14:39:18.338Z",
  "user_id": "<USER_ID>"
}
```

Table name: `cv_summarizer_archived_logs`

```
{
  "log_id": "ac5c6d33-9f5c-4b63-8ce2-20b8ddfa052a",
  "created_at": "2026-03-15T17:12:10.795Z",
  "dynamodb_cleanup": {
    "success": true,
    "table_name": "cv_summarizer_metadata",
    "total_deleted_items": 21,
    "total_failed": 0
  },
  "s3_cleanup": {
    "bucket_name": "cv-summarizer-dev",
    "s3_folder": "uploads/",
    "source_key": "cleanup-jobs/cleanup_job_2026-03-15_.json",
    "source_url": "https://<YOUR-AWS-API>/cleanup-jobs/cleanup_job_2026-03-15_.json",
    "success": true,
    "total_deleted_files": 18,
    "total_failed": 0
  }
}
```

---

### AWS Secrets Manager

```
# Custom Key (Authorizer)
AUTH_SECRET_ID=
# AWS Cloud Services
AWS_REGION_ID=ap-southeast-1
S3_BUCKET_NAME=
API_PRESIGNED_URL=
PRESIGNED_URL_EXPIRES=300
DYNAMODB_TABLE_NAME=
DYNAMODB_LOG_TABLE=
SQS_QUEUE_URL=
SNS_ERROR_TOPIC_ARN=

# UpStash (Redis)
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=

# Groq AI
AI_API_KEYS=

# Resend Email API
RESEND_API_KEY=

# Nodemailer
SMTP_HOST=
SMTP_PORT=
SMTP_SECURE=
SMTP_USER=
SMTP_PASS=
```

### Frontend .ENV

```
VITE_API_URL=https://api.example.com.ap-southeast-1.amazonaws.com/dev
VITE_AUTH_KEY="your-secret-key"
```

---

### Project Purpose

This project was created to strengthen my practical experience with AWS serverless technologies and event-driven architecture by building a scalable CV summarization system. It demonstrates the integration of services such as Lambda, API Gateway, DynamoDB, S3, SQS, and EventBridge along with external APIs for AI processing and email notifications. The backend is fully managed via **AWS SAM** for automated infrastructure-as-code deployments.

---

### Author

**Michael B. Antoni**  
LinkedIn: [https://linkedin.com/in/m-antoni](https://linkedin.com/in/m-antoni)  
Email: michaelantoni.tech@gmail.com

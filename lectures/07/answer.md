# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

Paste the filtered plan from STEP 3 item 5.

- STEP 3 final plan line: `Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "XZtcWD5f8FoHAE/mISfz3ou8wEEdAqhqaQqJP/CfhBY="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 final apply line: `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 `cloudfront_distribution_id`: `EORTLT06BO5NE`
- STEP 5 unauthenticated API result (first curl line): `HTTP/1.1 401 Unauthorized`
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text
2026-12-14T06:49:02.865000+00:00 2026/12/14/[$LATEST]bd6fa9231a2544aab5da592555c993be Using model: us.amazon.nova-lite-v1:0
2026-12-14T06:49:03.605000+00:00 2026/12/14/[$LATEST]bd6fa9231a2544aab5da592555c993be Bedrock response: {"output": {"message": {"content": [{"text": "..."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T06:49:03.627000+00:00 2026/12/14/[$LATEST]bd6fa9231a2544aab5da592555c993be REPORT RequestId: b7b5b98d-9722-4e5c-a6f2-97768c819892    Duration: 2525.87 ms    Billed Duration: 2806 ms        Memory Size: 128 MB    Max Memory Used: 90 MB     Init Duration: 279.86 ms
```

- Observations and questions:
  - Direct Bedrock access to `us.amazon.nova-lite-v1:0` in `us-east-1` succeeded from the assigned `Student` role, so the fallback shared role was not needed.
  - The first invocation showed a **cold start** (`Init Duration: 279.86 ms`, `Max Memory Used: 90 MB` of `128 MB`).
  - Unauthenticated calls to `POST /chat` are rejected with `401` by API Gateway's Cognito authorizer before Lambda runs, preventing unauthorized inference charges.
  - Running locally on Windows PowerShell 5.1 required three minor adjustments: passing `--messages` via `file://`, quoting `"-backend-config=backend.hcl"`, using `curl.exe` instead of the `curl` alias, and filtering `aws logs tail` with `Select-String` instead of nested quotes in `--filter-pattern`.

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress (Basic / Implementation / Advanced 1 / Advanced 2): **Basic** completed
- Work performed:
  - Executed Steps 1–5 locally using isolated Terraform `v1.17.2`, AWS CLI `2.43.7`, Node.js `v26.14.0`, and SSO profile `lecture-practical-ai-engineering`.
  - Created the versioned/encrypted S3 Terraform state bucket (`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`), built the Vite/React frontend, initialized/validated/planned/applied the stack, verified Cognito login and Nova Lite replies in the browser, confirmed `401` on unauthenticated `POST /chat`, and inspected CloudWatch Logs.
- Basic results (operation, access, architecture and monthly estimate):
  - **Operation log (`2026-12-14T06:49Z`):** model `us.amazon.nova-lite-v1:0`, `stopReason: "end_turn"`, `inputTokens: 2`, `outputTokens: 34`, `totalTokens: 36`, `Duration: 2525.87 ms`, `Billed Duration: 2806 ms`, `Init Duration: 279.86 ms`, `Max Memory Used: 90 MB / 128 MB`.
  - **Access control:**
    - Anyone with the CloudFront URL can load the static login UI (`index.html`, JS, CSS) served via CloudFront + S3 OAC.
    - Self-service sign-up is disabled; only emails listed in `allowed_emails` can receive a temporary password and sign in through Cognito.
    - Only authenticated users with a valid Cognito token can call `POST /chat` on API Gateway (unauthenticated requests return `401` without invoking Lambda).
  - **Architecture mapping (`terraform state list` — 44 entries: 36 resources + 8 data sources):**
    - CDN: `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website`
    - Static hosting (S3): `aws_s3_bucket.website`, `aws_s3_bucket_cors_configuration.website`, `aws_s3_bucket_policy.website`, `aws_s3_bucket_public_access_block.website`, `aws_s3_object.config_js`, `aws_s3_object.index_html`, `aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`, `aws_s3_object.frontend["assets/index-DXK_Cz3P.js"]`
    - Authentication (Cognito): `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]`
    - API entry (API Gateway): `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_resource.chat`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_integration.chat_post`, `aws_api_gateway_method.options["chat"]`, `aws_api_gateway_method.options["root"]`, `aws_api_gateway_integration.options["chat"]`, `aws_api_gateway_integration.options["root"]`, `aws_api_gateway_method_response.options["chat"]`, `aws_api_gateway_method_response.options["root"]`, `aws_api_gateway_integration_response.options["chat"]`, `aws_api_gateway_integration_response.options["root"]`, `aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]`, `aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]`, `aws_api_gateway_deployment.chatbot`, `aws_api_gateway_stage.prod`
    - Compute & IAM (Lambda): `aws_lambda_function.chat`, `aws_lambda_permission.api_gateway`, `aws_iam_role.chat_lambda`, `aws_iam_role_policy.chat_lambda_bedrock`, `aws_iam_role_policy_attachment.chat_lambda_basic`
    - Logs (CloudWatch): `aws_cloudwatch_log_group.chat_lambda`
  - **Monthly inference cost estimate (`us.amazon.nova-lite-v1:0` at `$0.06 / 1M` input tokens, `$0.24 / 1M` output tokens, before free tier):**
    - Assumed traffic: `100 users × 10 questions/day × 20 days = 20,000 calls/month`.
    - Using the observed single-turn call (`2` in, `34` out): `40,000 × $0.06/1M + 680,000 × $0.24/1M = $0.0024 + $0.1632 ≈ $0.17/month`.
    - With typical multi-turn conversation history (`2,000` in, `500` out per call, matching the lecture benchmark): `40M × $0.06/1M + 10M × $0.24/1M = $2.40 + $2.40 = $4.80/month`.
    - Additional AWS services (Lambda, API Gateway, CloudFront, S3, CloudWatch Logs) are billed separately.
- Where you used AI and what you verified yourself:
  - AI assisted with isolating Terraform `v1.17.2`, syncing the fork with `upstream`, explaining each AWS component and CLI line, adapting commands for Windows PowerShell 5.1, and drafting the markdown structure.
  - Verified personally: AWS Access Portal login, `aws configure sso --use-device-code`, Bedrock Nova Lite `converse` test, `setup-state-bucket.sh`, frontend build, `terraform.tfvars` values, `terraform init`/`validate`/`plan`/`apply`, browser login and chat response, `curl.exe` `401 Unauthorized`, and CloudWatch Logs output.
- Observations and questions:
  - Seeing `Init Duration` on the first request highlighted the real latency impact of cold starts vs. warm executions.
  - Confirming the `401` before Lambda execution made the cost-protection role of Cognito + API Gateway very concrete.

### Implementation

- Change and reason:
- Plan differences (final line and changed resources):
- Before/after results for the same question:
- Rollback procedure and result:

### Advanced 1

- Provider and model:
- API details (authentication and request/response format):
- How the API key was provided (omit the key):
- Observed failure and evidence for its cause and fix:
- Results (for example Lambda logs):
- Restoration before Advanced 2 (final plan line and `Using model:`):

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green:
- 2-1 Green change:
- 2-1 final plan lines for alias, canary, switch and rollback:
- 2-1 canary counts by version and observed differences:
- 2-1 switch or rollback decision and reason:
- 2-1 rollback time:
- 2-1 drift after changing the alias outside Terraform and how you reconciled it:
- 2-2 AI used and prompt:
- 2-2 deployment report and decision:
- 2-2 canary report and decision:
- 2-2 switch report and decision:
- 2-2 AI mistakes or rule violations and differences from 2-1:

## Cleanup

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date): `scheduled, 2026-12-14` (keeping resources temporarily until finishing optional levels or running `terraform destroy` + `delete-state-bucket.sh` immediately after Lecture 08 submission).
- Final `terraform destroy` line:
- Final state bucket deletion line (redact the account ID):

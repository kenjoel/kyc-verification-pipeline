# KYC Verification Workflow (n8n)

This workflow automates the KYC verification process by integrating a backend API, PostgreSQL, and Slack. It handles document submission, status polling, result persistence, and notifications, including error handling.

## Workflow Overview

The workflow receives a KYC request via a webhook, submits it to a backend service, polls for completion, stores the result in a database, and notifies the team via Slack.

### Node-by-Node Explanation

1.  **Webhook**
    *   **Type**: `Trigger`
    *   **Function**: Starts the workflow when a POST request is made to `/kyc/start`.
    *   **Configuration**: Handles `multipart/form-data` to receive customer details (JSON) and the ID document (Binary).

2.  **Submit to Backend**
    *   **Type**: `HTTP Request`
    *   **Function**: Forwards the customer data and ID document to the FastAPI backend (`/kyc/submit`).
    *   **Configuration**:
        *   Uses `$BACKEND_URL` from environment variables.
        *   Sends the binary file received from the Webhook.
        *   Maps `customer.full_name`, `customer.national_id`, and `document_type` to the request body.

3.  **Wait 20s**
    *   **Type**: `Wait`
    *   **Function**: Pauses execution for 20 seconds to allow the backend time to process the KYC request context.
    *   **Looping**: This node acts as the entry point for the polling loop.

4.  **Poll Status**
    *   **Type**: `HTTP Request`
    *   **Function**: Checks the current status of the verification (`/kyc/status/{verification_id}`).
    *   **Configuration**: Uses the `verification_id` returned by the "Submit to Backend" node.

5.  **Is Processing Complete?**
    *   **Type**: `If`
    *   **Function**: Determines if the verification is still pending.
    *   **Logic**:
        *   **True**: Status is NOT "PENDING" (Process finished). Proceeds to save results.
        *   **False**: Status is "PENDING". Loops back to the **Wait 20s** node.

6.  **Save to Postgres**
    *   **Type**: `Postgres`
    *   **Function**: Writes the final KYC result to the database.
    *   **Configuration**: Inserts `verification_id`, `status`, `national_id`, and `rejection_reason` into the `kyc_results` table.

7.  **Decision: Approved?**
    *   **Type**: `If`
    *   **Function**: Branches the workflow based on the final status.
    *   **Logic**:
        *   **True**: Status is "APPROVED".
        *   **False**: Status is "REJECTED".

8.  **Slack: Approved**
    *   **Type**: `HTTP Request`
    *   **Function**: Sends a formatted "Approved" notification to Slack.
    *   **Configuration**: Uses Slack Block Kit for rich formatting. Authentication via `$SLACK_TOKEN`.

9.  **Slack: Rejected**
    *   **Type**: `HTTP Request`
    *   **Function**: Sends a "Rejected" notification to Slack with the reason.
    *   **Configuration**: Uses Slack Block Kit. Includes the `rejection_reason` in the message.

10. **Error Trigger**
    *   **Type**: `Error Trigger`
    *   **Function**: activiates if any node in the workflow fails (crashes/timeouts).
    *   **Role**: Acts as a "Catch" block for the entire workflow.

11. **Slack: Error Handler**
    *   **Type**: `HTTP Request`
    *   **Function**: Alerts the team of a system failure.
    *   **Configuration**: Sends the error details (`{{$json["message"]}}`) to Slack.

## Environment Variables

Ensure these variables are set in your n8n environment:

*   `BACKEND_URL`: Base URL of your FastAPI backend (e.g., `http://localhost:8001`).
*   `SLACK_TOKEN`: Your Slack Bot User OAuth Token (starts with `xoxb-`).

# Dynamic Mail Service - API Documentation

This API allows you to send emails dynamically using configured API Accounts and SMTP services.

## Authentication

All API requests must include the following headers for "pure" authentication:

- `X-API-KEY`: Your unique API Key.
- `X-SECRET-KEY`: Your unique Secret Key.

These keys can be found/generated in the **API Accounts** section of the Admin Dashboard.

## Rate Limiting

The API is rate-limited to **60 requests per minute** per API Account. 
If you exceed this limit, you will receive a `429 Too Many Requests` response.

---

## Endpoints

### 1. Send Email
Sends an email using the sender identity and SMTP configuration associated with the provided credentials.

- **URL:** `/api/send-mail`
- **Method:** `POST`
- **Auth Required:** Yes
- **Content-Type:** `application/json`

#### Request Body
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `to` | `string` | Yes | Recipient email address. |
| `subject` | `string` | Yes | The subject of the email. |
| `body` | `string` | Yes | The HTML or plain text body of the email. |

#### Example Request (cURL)
```bash
curl -X POST http://your-domain.com/api/send-mail \
     -H "X-API-KEY: your_api_key_here" \
     -H "X-SECRET-KEY: your_secret_key_here" \
     -H "Content-Type: application/json" \
     -d '{
           "to": "recipient@example.com",
           "subject": "Hello from API",
           "body": "<h1>Test Success!</h1><p>This was sent via API.</p>"
         }'
```

#### Successful Response (`200 OK`)
```json
{
    "success": true,
    "message": "Email sent successfully."
}
```

#### Error Responses
- **401 Unauthorized**: Missing or invalid `X-API-KEY` or `X-SECRET-KEY`.
- **422 Unprocessable Entity**: Validation failed (e.g., invalid email format).
- **429 Too Many Requests**: Rate limit exceeded.
- **500 Internal Server Error**: SMTP failure or server error. Logs will be updated in the dashboard.

---

## IP Whitelisting

If an API Account has whitelisted IPs configured, requests from non-whitelisted IPs will be rejected with a `500` error (logged as "IP not whitelisted"). Ensure your client server IP is added to the account settings.

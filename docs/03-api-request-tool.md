# Step 3: API Request Tool Configuration

Complete guide to creating the API Request tool in VAPI for email sending.

## Prerequisites

- ✅ VAPI assistant created (Step 1)
- ✅ Zapier webhook configured (Step 2)
- ✅ Zapier webhook URL available

---

## 3.1 Access Tools Section

### Step 1: Open VAPI Dashboard

1. Go to https://vapi.ai/
2. Click **"Dashboard"**
3. Select **"Puja"** assistant

### Step 2: Go to Tools

1. Click **"Tools"** tab
2. Click **"Create Tool"** or **"+"** icon

---

## 3.2 Create API Request Tool

### Step 1: Choose Tool Type

When creating a new tool, select: **"API Request"**

This tool type allows POST/GET requests to external webhooks.

---

## 3.3 Basic Configuration

### Tool Name

**Field:** Tool Name

**Value:** `send_email`

This is the name Puja uses to call the tool.

### Description

**Field:** Description

**Value:** `Send an email with clinic information to the caller`

This helps Puja understand when to use this tool.

### Tool Icon (Optional)

Choose an email icon to identify the tool.

---

## 3.4 Request Configuration

### Request URL

**Field:** Request URL

**Value:** Your Zapier webhook URL
```
https://hooks.zapier.com/hooks/catch/XXXXX/XXXXX/
```

**⚠️ IMPORTANT:** Replace with your actual webhook URL from Zapier Step 2.

### Request Method

**Field:** Request HTTP Method

**Value:** `POST`

This tells the API to send data (not retrieve it).

---

## 3.5 Add Headers

### Step 1: Add Header Section

Click **"Add Header"** or **"+"** under "Request Headers"

### Step 2: Add Content-Type Header

**Key:** `Content-Type`

**Value:** `application/json`

This tells the API we're sending JSON data.

### Headers Summary

| Header | Value |
|--------|-------|
| Content-Type | application/json |

---

## 3.6 Add Request Parameters

Parameters are the fields Puja will pass to the API.

### Parameter 1: Recipient Email

Click **"Add Property"** or **"+"**

**Name:** `to`

**Type:** `string`

**Description:** `Recipient's email address`

**Required:** Yes (usually)

### Parameter 2: Email Subject

Click **"Add Property"** again

**Name:** `subject`

**Type:** `string`

**Description:** `Email subject line`

**Required:** Yes (usually)

### Parameter 3: Email Body

Click **"Add Property"** again

**Name:** `body`

**Type:** `string`

**Description:** `Email message content`

**Required:** Yes (usually)

### Final Parameter List

You should now see three parameters:

```
- to (string) - Recipient's email address
- subject (string) - Email subject line  
- body (string) - Email message content
```

---

## 3.7 Authorization (Optional)

### Authentication Type

**Value:** `None` (for webhook, usually no auth needed)

If your Zapier webhook requires authentication:

1. Select **"API Key"** or **"Bearer Token"**
2. Add your authentication credentials
3. Zapier webhooks typically don't need this

---

## 3.8 Response Configuration

### Response Handling

Zapier will return:

```json
{
  "success": true,
  "message": "Email sent successfully"
}
```

VAPI will handle the response automatically.

### Optional: Add Response Variables

If you want to extract specific response data:

1. Click **"Add Property"** under "Response Body"
2. Name the variable (e.g., `success`)
3. Map to response field

For most use cases, this is optional.

---

## 3.9 Test the Tool

### Step 1: Go to Test Tab

Click **"Test"** tab to test the tool configuration.

### Step 2: Enter Test Data

Fill in test values for each parameter:

**to:** `test@gmail.com`

**subject:** `Test Email from Puja`

**body:** `This is a test email to verify the API request tool is working correctly.`

### Step 3: Send Test Request

Click **"Send Test"** or **"Test Request"**

### Step 4: Check Results

**Success Response:**
```
Status: 200 OK
Response: {"success": true}
```

**Check your email** to verify you received the test email.

### Troubleshooting Test

If test fails:

- [ ] Check Zapier webhook URL is correct
- [ ] Verify Zapier Zap is published (ON)
- [ ] Ensure email parameters are valid
- [ ] Check Gmail authorization in Zapier
- [ ] Review Zapier task history for errors

---

## 3.10 Save and Deploy

### Step 1: Save Tool Configuration

Click **"Save"** button (top right)

The tool should show as configured in VAPI.

### Step 2: Deploy Assistant

After saving the tool:

1. Go to main assistant page
2. Click **"Save"** or **"Deploy"**
3. Assistant is updated with new tool

---

## 3.11 System Prompt Integration

Your system prompt already includes email sending instructions:

```
MANDATORY: EMAIL SENDING PROTOCOL

CRITICAL INSTRUCTION: Before you EVER call the send_email tool, you MUST:

1. GET THE EMAIL ADDRESS
   - Ask: "What email address should I send this to?"
   
2. COMPOSE THE COMPLETE EMAIL
   - Write the full subject line
   - Write the complete body with all requested information
   
3. CALL THE TOOL WITH ALL VALUES POPULATED:
   You will call send_email with:
   - to: [THE ACTUAL EMAIL ADDRESS - NOT EMPTY]
   - subject: [THE ACTUAL SUBJECT LINE - NOT EMPTY]
   - body: [THE ACTUAL COMPLETE EMAIL MESSAGE - NOT EMPTY]
```

No additional changes needed to system prompt.

---

## 3.12 Tool Usage Examples

### Example 1: Send Clinic Hours

**Trigger:** User asks "Send me your hours"

**Puja's Actions:**

1. Asks for email address
2. Gets confirmation
3. Calls tool with:

```
to: "customer@email.com"
subject: "SmileCare Dental Clinic - Operating Hours"
body: "Dear Customer,\n\nOur operating hours are:\nMonday-Saturday: 9 AM - 1 PM, 2 PM - 8 PM\nSunday: Closed\n\nThank you,\nSmileCare Dental Clinic"
```

4. Confirmation: "Email sent successfully!"

### Example 2: Send Doctor Schedule

**Trigger:** User asks "Send me Dr. Priya's schedule"

**Puja's Actions:**

1. Asks for email address
2. Composes detailed doctor info
3. Calls tool with complete information
4. Confirms email was sent

### Example 3: Send Multiple Information

**Trigger:** User asks for clinic address, phone, and hours

**Puja's Actions:**

1. Collects email address
2. Composes comprehensive email with all requested info
3. Sends single email with everything organized
4. Confirms

---

## 3.13 Advanced Configuration

### Custom Headers

Add additional headers if needed:

**Example - Authentication:**
```
Authorization: Bearer YOUR_TOKEN
X-API-Key: YOUR_KEY
```

### Rate Limiting

Most webhooks have rate limits. Monitor:
- Emails per minute
- Emails per hour
- Concurrent requests

### Error Handling

VAPI automatically handles:
- Network timeouts
- Failed requests
- Invalid responses

You can configure fallback behavior in VAPI settings.

---

## 3.14 Testing Checklist

Before going live, verify:

- [ ] Tool created in VAPI
- [ ] Webhook URL is correct
- [ ] Headers configured (Content-Type)
- [ ] All three parameters added (to, subject, body)
- [ ] Test email sent successfully
- [ ] Email received in inbox
- [ ] Subject line is correct
- [ ] Body content is complete
- [ ] Sender is correct Gmail address
- [ ] System prompt is updated (already done)
- [ ] Assistant is deployed with tool

---

## 3.15 Common Issues

### Issue: "Invalid URL" Error

**Cause:** Webhook URL is incorrect or missing

**Solution:**
- Verify Zapier webhook URL
- Copy entire URL including protocol (https://)
- No extra spaces before/after URL

### Issue: "Connection Timeout"

**Cause:** Webhook not responding

**Solution:**
- Verify Zapier Zap is ON
- Test webhook directly with Postman
- Check network connectivity
- Wait and retry

### Issue: "Email Not Received"

**Cause:** Email parameters are empty or invalid

**Solution:**
- Update system prompt to enforce collection
- Manually test with non-empty values
- Check email address is valid
- Review Zapier task history

### Issue: "Parameter Validation Failed"

**Cause:** Parameters don't match schema

**Solution:**
- Verify parameter names match exactly
- Check parameter types (all should be string)
- Ensure no special characters in names
- Re-add parameters if needed

---

## 3.16 Monitoring & Logs

### VAPI Logs

1. Go to assistant
2. Click **"Logs"** or **"Analytics"**
3. View recent calls and tool usage

### Zapier Logs

1. Go to Zapier Zap
2. Click **"Task History"**
3. See successful/failed email sends

### Gmail

Check Gmail inbox:
1. Look for emails from your Gmail address
2. Check spam folder
3. Verify sender information

---

## 3.17 Security Considerations

### Webhook URL Security

- **Keep URL private** - Don't share publicly
- **Rate limit** - Consider Zapier rate limiting
- **Validate data** - Zapier validates email addresses
- **Monitor usage** - Watch for unusual activity

### Email Privacy

- Never expose personal information
- Use only for requested communication
- Follow clinic privacy policies
- Comply with email regulations

---

## Next Steps

✅ **Step 3: API Request Tool** - COMPLETED

⏭️ **Step 4: Full System Testing** - See `04-testing.md`

⏭️ **Step 5: Deployment** - See `troubleshooting.md`

---

## Quick Reference

| Setting | Value |
|---------|-------|
| Tool Name | send_email |
| Tool Type | API Request |
| Method | POST |
| URL | Your Zapier webhook URL |
| Content-Type | application/json |
| Parameters | to, subject, body |

---

## Resources

- VAPI Tools Documentation: https://vapi.ai/docs/tools
- API Request Tool Guide: https://vapi.ai/docs/tools/api-request
- This Guide: `03-api-request-tool.md`

---

**Next:** Move to Step 4 - Testing and verification!

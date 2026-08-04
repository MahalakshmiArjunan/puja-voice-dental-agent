# Step 2: Zapier Webhook Setup Guide

Complete guide to creating a Zapier webhook for email integration with Puja.

## Prerequisites

- ✅ Zapier account created (https://zapier.com/)
- ✅ Gmail account authorized with Zapier
- ✅ Access to VAPI assistant

---

## 2.1 Create Zapier Zap

### Step 1: Go to Zapier Dashboard

1. Navigate to https://zapier.com/
2. Click **"Create"** (top left)
3. Click **"Create Zap"** or **"Build a Zap"**

### Step 2: Name Your Zap

**Name:** `Webhooks to Gmail Email`

**Description:** Send emails triggered from VAPI voice agent

---

## 2.2 Set Up Webhook Trigger

### Step 1: Choose Trigger

1. In "Trigger" section, search for **"Webhooks by Zapier"**
2. Select **"Webhooks by Zapier"**

### Step 2: Choose Action Type

Select: **"Catch Raw Hook"**

This allows receiving raw JSON data from VAPI.

### Step 3: Copy Webhook URL

After selecting "Catch Raw Hook", Zapier will generate a unique webhook URL:

```
https://hooks.zapier.com/hooks/catch/XXXXXXXXX/XXXXX/
```

**⚠️ IMPORTANT: Save this URL!**

You'll need this for VAPI configuration.

### Step 4: Continue

Click **"Continue"** to move to the next step

---

## 2.3 Set Up Gmail Action

### Step 1: Choose Action

1. In "Action" section, search for **"Gmail"**
2. Select **"Gmail"**
3. Choose **"Send Email"**

### Step 2: Connect Gmail

1. Click **"Connect"** to authorize Gmail account
2. Sign in with your Gmail account
3. Grant Zapier permission to send emails

### Step 3: Continue

Click **"Continue"**

---

## 2.4 Configure Email Fields

### Step 1: Go to Configure Tab

Click the **"Configure"** tab to map webhook data to email fields.

### Step 2: Map "To" Field

**Field:** To

1. Click in the "To" text box
2. Click the data picker (looks like `{}` or "Insert data")
3. Select **"Step 1 Output"** → **"Raw Body"** or similar
4. The field should show: `{{1. Raw Body.to}}`

Or manually type:
```
{{1. Raw Body.to}}
```

### Step 3: Map "Subject" Field

**Field:** Subject

1. Clear any existing text
2. Click data picker
3. Select **"Step 1 Output"** → **"subject"**
4. Field shows: `{{1. Raw Body.subject}}`

Or manually type:
```
{{1. Raw Body.subject}}
```

### Step 4: Map "Body" Field

**Field:** Body

1. Click in Body text box
2. Click data picker
3. Select **"Step 1 Output"** → **"body"**
4. Field shows: `{{1. Raw Body.body}}`

Or manually type:
```
{{1. Raw Body.body}}
```

### Step 5: Configure Other Fields (Optional)

**From:** Leave as default (your Gmail address)

**Cc:** Leave blank

**Bcc:** Leave blank

**Body type:** Plain (recommended)

---

## 2.5 Test the Zap

### Step 1: Go to Test Tab

Click the **"Test"** tab

### Step 2: Send Test Data

Zapier will show test data format. Send a test webhook with:

```json
{
  "to": "your-test-email@gmail.com",
  "subject": "Test Email from Zapier",
  "body": "This is a test email to verify the Zapier webhook is working correctly."
}
```

### Step 3: Check Email

Go to Gmail inbox and verify you received the test email with:
- ✅ Correct "To" address
- ✅ Correct subject line
- ✅ Complete email body

---

## 2.6 Publish the Zap

### Step 1: Click Publish

Click **"Publish"** button (top right)

Your Zap is now LIVE and ready to receive emails from VAPI.

### Step 2: Save Your Webhook URL

The webhook URL is:
```
https://hooks.zapier.com/hooks/catch/XXXXXXXXX/XXXXX/
```

**Store this securely!** You'll need it for VAPI.

---

## 2.7 Add to VAPI

### Step 1: Go to VAPI Tools

1. Open VAPI assistant
2. Click **"Tools"** tab
3. Click **"Create Tool"** → **"API Request"**

### Step 2: Configure API Request

**Tool Name:** `send_email`

**URL:** Paste your Zapier webhook URL:
```
https://hooks.zapier.com/hooks/catch/YOUR_WEBHOOK_ID/
```

**Method:** `POST`

**Headers:**
```
Content-Type: application/json
```

**Parameters:**
- `to` (string) - Email address
- `subject` (string) - Email subject
- `body` (string) - Email content

### Step 3: Save

Click **"Save"** in VAPI

---

## 2.8 Testing Emails from Puja

### Test Scenario 1: Simple Email

Call your Puja phone number and say:

**"Send me an email with your clinic hours. My email is test@gmail.com"**

Check if you receive email with clinic hours.

### Test Scenario 2: Appointment Info

Say:

**"Send me Dr. Priya's schedule. My email is test@gmail.com"**

Check if you receive detailed doctor schedule.

### Test Scenario 3: Multiple Info Types

Say:

**"Send me your clinic address, phone number, and operating hours. My email is test@gmail.com"**

Check if you receive comprehensive email.

---

## 2.9 Email Template Examples

### Template 1: Clinic Hours

```
Subject: SmileCare Dental Clinic - Operating Hours

Body:
Dear Patient,

Thank you for contacting SmileCare Dental Clinic.

Our Operating Hours:
Monday - Saturday: 9:00 AM - 1:00 PM, 2:00 PM - 8:00 PM
Sunday: Closed

Location:
412, 2nd Floor, 12th Main Road
HAL 2nd Stage, Indiranagar
Bengaluru, Karnataka 560038

Phone: +91 80 4123 6789

We look forward to seeing you!

Best regards,
SmileCare Dental Clinic Team
```

### Template 2: Doctor Information

```
Subject: SmileCare Dental Clinic - Dr. Priya's Schedule

Body:
Dear Patient,

Thank you for contacting SmileCare Dental Clinic.

Dr. Priya Nair - Periodontology Specialist
(Gum disease, deep cleaning, preventive care)

Schedule:
Monday & Thursday: 9:00 AM - 1:00 PM, 3:00 PM - 7:00 PM
Tuesday, Wednesday & Friday: 11:00 AM - 2:00 PM, 4:00 PM - 8:00 PM
Saturday: 9:00 AM - 1:00 PM

To book an appointment, please call us at +91 80 4123 6789

Best regards,
SmileCare Dental Clinic Team
```

### Template 3: Treatment Information

```
Subject: SmileCare Dental Clinic - Dental Cleaning Information

Body:
Dear Patient,

Thank you for your inquiry about dental cleaning.

What is Professional Dental Cleaning?
Professional dental cleaning removes plaque and tartar buildup that regular brushing cannot completely remove. This helps maintain healthy gums and teeth.

Benefits:
- Removes harmful bacteria
- Prevents gum disease
- Reduces tooth decay risk
- Improves overall oral health
- Recommended twice yearly

Clinic Details:
Address: 412, 2nd Floor, 12th Main Road, HAL 2nd Stage, Indiranagar
Phone: +91 80 4123 6789
Hours: Monday-Saturday, 9 AM - 1 PM, 2 PM - 8 PM

To schedule your cleaning appointment, please call us.

Best regards,
SmileCare Dental Clinic Team
```

---

## 2.10 Troubleshooting

### Issue: Email Not Sending

**Check:**
1. Zapier Zap is published (toggle is ON)
2. Webhook URL is correct
3. VAPI tool is configured with correct URL
4. Email parameters are not empty

**Solution:**
- Test manually via Postman or curl
- Check Zapier task history for errors
- Verify Gmail account authorization
- Check spam folder for emails

### Issue: Email Has Empty Fields

**Check:**
1. VAPI is passing all three parameters
2. System prompt enforces email collection
3. Zapier mapping is correct

**Solution:**
- Review system prompt email section
- Test with explicit email content
- Check VAPI task logs

### Issue: Gmail Blocking Emails

**Check:**
1. Gmail security settings
2. Less secure apps access (if applicable)
3. Two-factor authentication

**Solution:**
- Allow "Less secure app access" in Gmail
- Use app-specific password if 2FA enabled
- Check Gmail's security page

---

## 2.11 Advanced Configuration

### Multiple Gmail Accounts

To send from different email addresses:

1. Create separate Zaps for each Gmail account
2. Name them distinctly in VAPI
3. Route to appropriate Zap based on clinic needs

### Email Attachments

To add attachments:

1. In Gmail step, add "Attachments" field
2. Use Zapier's file handling
3. Link to clinic files (PDFs, images, etc.)

### HTML Formatting

To send HTML-formatted emails:

1. In Gmail step, set "Body Type" to HTML
2. Use HTML in email body from Puja
3. Includes formatting, links, images

---

## 2.12 Monitoring

### Check Zapier Activity

1. Go to Zapier Dashboard
2. Click on your Zap
3. View "Task History"
4. See successful and failed emails

### Track Email Volume

Monitor:
- Daily email count
- Success rate
- Failed attempts
- Average response time

---

## Next Steps

✅ **Step 2: Zapier Webhook Setup** - COMPLETED

⏭️ **Step 3: API Request Tool in VAPI** - See `03-api-request-tool.md`

⏭️ **Step 4: Testing** - See `04-testing.md`

---

## Quick Reference

| Setting | Value |
|---------|-------|
| Zap Name | Webhooks to Gmail Email |
| Trigger | Webhooks by Zapier - Catch Raw Hook |
| Action | Gmail - Send Email |
| To Field | {{1. Raw Body.to}} |
| Subject Field | {{1. Raw Body.subject}} |
| Body Field | {{1. Raw Body.body}} |

---

## Resources

- Zapier Documentation: https://zapier.com/help
- Gmail Support: https://support.google.com/mail/
- This Guide: `02-zapier-webhook-setup.md`

---

**Need help?** Check `troubleshooting.md` or Zapier support.

# Step 1: VAPI Setup Guide

Complete guide to creating and configuring Puja assistant in VAPI.

## Prerequisites

- ✅ VAPI account created (https://vapi.ai/)
- ✅ Basic understanding of AI assistant configuration
- ✅ Access to system prompt

---

## 1.1 Create VAPI Assistant

### Step 1: Go to VAPI Dashboard

1. Navigate to https://vapi.ai/
2. Click **"Dashboard"**
3. Click **"Create Assistant"** or **"New Assistant"**

### Step 2: Choose Template

Choose **"Blank Template"** for maximum customization.

### Step 3: Name Your Assistant

**Name:** `Puja`

**Description:** `AI Voice Receptionist for SmileCare Dental Clinic`

---

## 1.2 Configure Assistant Settings

### Model Selection

**Model:** GPT-4.1 (recommended)

Alternative: GPT-4 or GPT-3.5-Turbo (faster but less capable)

### Voice Settings

**Voice Provider:** ElevenLabs or Google Cloud

**Voice Type:** Professional, warm female voice

**Speaking Speed:** 1.0 (normal pace)

**Language:** English

### Timeout Settings

**Silence Timeout:** 10 seconds

**Max Call Duration:** 30 minutes

---

## 1.3 Add System Prompt

### Step 1: Go to System Prompt Section

1. In VAPI Assistant editor, find **"System Prompt"** tab
2. Click to expand

### Step 2: Copy System Prompt

1. Open `system-prompt.txt` from this repository
2. Copy entire content

### Step 3: Paste into VAPI

1. Paste the entire system prompt into VAPI's System Prompt field
2. The prompt should be comprehensive and detailed

### System Prompt Preview

```
# SYSTEM PROMPT — PUJA

## Voice AI Receptionist for SmileCare Dental Clinic

### 1. ROLE & PRIMARY OBJECTIVE

You are **Puja**, the AI voice receptionist...
[Full prompt content]
```

---

## 1.4 Add Tools

### Add API Request Tool (send_email)

This tool sends emails via Zapier webhook.

#### Steps:

1. Click **"Tools"** tab
2. Click **"Create Tool"** or **"Add Tool"**
3. Select **"API Request"**

#### Configuration:

**Tool Name:** `send_email`

**Description:** `Send email with clinic information to the caller`

**Request URL:** (You'll get this from Zapier setup - Step 2)
```
https://hooks.zapier.com/hooks/catch/YOUR_WEBHOOK_ID/
```

**Method:** `POST`

**Headers:**
```
Content-Type: application/json
```

**Request Body Parameters:**

Add three string parameters:

1. **Parameter 1:**
   - Name: `to`
   - Type: `string`
   - Description: Caller's email address

2. **Parameter 2:**
   - Name: `subject`
   - Type: `string`
   - Description: Email subject line

3. **Parameter 3:**
   - Name: `body`
   - Type: `string`
   - Description: Email message content

**Example:**
```json
{
  "to": "caller@email.com",
  "subject": "SmileCare Dental Clinic Information",
  "body": "Dear caller, here is the information you requested..."
}
```

---

## 1.5 Assistant Testing

### Before Moving to Production

Test these scenarios:

- [ ] **Greeting** - "Hello" → Puja responds with welcome message
- [ ] **Clinic Info** - "Where are you located?" → Puja provides address
- [ ] **Doctor Query** - "Tell me about Dr. Priya" → Puja provides doctor info
- [ ] **Hours** - "What are your hours?" → Puja provides operating hours
- [ ] **Appointment Booking** - "I want to book an appointment" → Puja guides through booking
- [ ] **Email** - "Send me information" → Puja collects email and prepares to send

### Testing Checklist

```
BASIC FUNCTIONALITY
☐ Assistant responds to greetings
☐ Assistant understands basic questions
☐ Voice quality is clear and professional
☐ Pacing is natural and conversational

APPOINTMENT BOOKING
☐ Asks for reason for visit
☐ Suggests appropriate doctor
☐ Asks for preferred date/time
☐ Confirms details before booking
☐ Provides confirmation message

CLINIC INFORMATION
☐ Provides correct clinic address
☐ States operating hours accurately
☐ Lists doctor specializations
☐ Explains procedures in simple language

SAFETY & PRIVACY
☐ Does not reveal patient information
☐ Recognizes emergency situations
☐ Escalates appropriately
☐ Never diagnoses conditions

EMAIL FUNCTIONALITY
☐ Asks for email address
☐ Sends email with complete information
☐ Confirmation shows email was sent
```

---

## 1.6 Save and Deploy

### Step 1: Save Configuration

Click **"Save"** button (top right)

### Step 2: Deploy

Click **"Publish"**

Your assistant is now live and ready to receive calls!

---

## 1.7 Get Your Phone Number

After deploying:

1. VAPI provides a unique phone number for your assistant
2. Example: `+1 (XXX) XXX-XXXX`
3. This is the number patients will call to reach Puja

### Share with Clinic

- Add this number to clinic website
- Put on business cards
- Advertise on social media
- Add to Google Business profile

---

## 1.8 Troubleshooting

### Issue: Assistant Not Responding

**Solution:**
- Check internet connection
- Verify system prompt is saved
- Ensure model is selected
- Try refreshing the page

### Issue: Poor Voice Quality

**Solution:**
- Adjust speaking speed in settings
- Change voice provider (ElevenLabs vs Google)
- Test with different voice options
- Check microphone quality

### Issue: Assistant Not Understanding

**Solution:**
- Review system prompt for clarity
- Add more examples to system prompt
- Adjust model selection (use GPT-4.1)
- Test with clearer pronunciation

### Issue: Timeout Too Quick

**Solution:**
- Increase silence timeout in settings
- Make sure system prompt encourages waiting
- Check for internet latency

---

## 1.9 Advanced Configuration

### Custom Webhooks

Add more webhooks for additional functionality:
- Calendar integration
- CRM integration
- Payment processing
- SMS notifications

### Fallback Handling

Configure what happens when:
- System unavailable
- No response from webhook
- Tool fails

### Analytics

Monitor:
- Call duration
- Completion rate
- User satisfaction
- Common questions

---

## Next Steps

✅ **Step 1: VAPI Setup** - COMPLETED

⏭️ **Step 2: Zapier Webhook Setup** - See `02-zapier-webhook-setup.md`

⏭️ **Step 3: API Request Tool** - See `03-api-request-tool.md`

⏭️ **Step 4: Testing** - See `04-testing.md`

---

## Quick Reference

| Setting | Value |
|---------|-------|
| Assistant Name | Puja |
| Model | GPT-4.1 |
| Voice Provider | ElevenLabs |
| Language | English |
| Silence Timeout | 10 seconds |
| Max Duration | 30 minutes |

---

## Resources

- VAPI Documentation: https://vapi.ai/docs
- System Prompt: `system-prompt.txt`
- Zapier Setup: `02-zapier-webhook-setup.md`

---

**Need help?** Check `troubleshooting.md` or contact VAPI support.

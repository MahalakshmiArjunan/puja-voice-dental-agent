# Troubleshooting Guide

Common problems and solutions for Puja voice agent setup and operation.

---

## Email Not Sending

### Symptom
Puja doesn't send emails or emails come back empty.

### Diagnosis Checklist

- [ ] Is Zapier Zap published (toggle ON)?
- [ ] Is webhook URL correct in VAPI?
- [ ] Did Puja collect email address?
- [ ] Is email address in valid format?
- [ ] Did Puja compose full email body?

### Solutions

**Solution 1: Check Zapier Zap Status**

1. Go to Zapier Dashboard
2. Find "Webhooks to Gmail Email" Zap
3. Ensure toggle is ON (blue)
4. If OFF, click to turn ON

**Solution 2: Verify Webhook URL**

1. Go to VAPI → Tools → send_email
2. Copy the URL shown
3. Go to Zapier Zap → Step 1 (Catch Raw Hook)
4. Compare URLs - should match exactly
5. If different, update VAPI with correct URL

**Solution 3: Test Webhook Directly**

Using Postman or curl:

```bash
curl -X POST https://hooks.zapier.com/hooks/catch/YOUR_ID/ \
  -H "Content-Type: application/json" \
  -d '{
    "to": "test@gmail.com",
    "subject": "Test",
    "body": "Test email"
  }'
```

Check if test email arrives.

**Solution 4: Review System Prompt**

Ensure system prompt section includes:

```
MANDATORY: EMAIL SENDING PROTOCOL

CRITICAL INSTRUCTION: Before you EVER call the send_email tool, you MUST:

1. GET THE EMAIL ADDRESS
   - Ask: "What email address should I send this to?"
   - Wait for the caller to provide it

2. COMPOSE THE COMPLETE EMAIL
   - Write the full subject line
   - Write the complete body with all requested information

3. CALL THE TOOL WITH ALL VALUES POPULATED:
   You will call send_email with:
   - to: [THE ACTUAL EMAIL ADDRESS - NOT EMPTY]
   - subject: [THE ACTUAL SUBJECT LINE - NOT EMPTY]
   - body: [THE ACTUAL COMPLETE EMAIL MESSAGE - NOT EMPTY]
```

If missing, copy from `system-prompt.txt` and re-add.

**Solution 5: Check Gmail Authorization**

1. Go to Zapier
2. Go to "Webhooks to Gmail Email" Zap
3. Click on Gmail step
4. Check if Gmail account is authorized
5. If not, click "Connect" to re-authorize

**Solution 6: Review Zapier Field Mapping**

1. Go to Zapier Zap → Step 2 (Send Email)
2. Click "Configure" tab
3. Verify field mappings:
   - **To:** `{{1. Raw Body.to}}`
   - **Subject:** `{{1. Raw Body.subject}}`
   - **Body:** `{{1. Raw Body.body}}`
4. If different, update mappings

---

## Appointments Not Booking

### Symptom
Puja can't book appointments or says system unavailable.

### Diagnosis Checklist

- [ ] Is appointment system connected in VAPI?
- [ ] Are doctor schedules accurate?
- [ ] Are clinic hours set correctly?
- [ ] Is VAPI tool for appointments configured?

### Solutions

**Solution 1: Verify Appointment System Connection**

1. Go to VAPI Assistant
2. Check if appointment/calendar system is connected
3. If not connected:
   - Contact VAPI support for calendar integration
   - Or manually manage appointments for now

**Solution 2: Check Doctor Schedules**

Verify each doctor's schedule is correct:

**Dr. Ananya Rao:**
- Monday-Friday: 9 AM-1 PM, 4 PM-8 PM
- Saturday: 9 AM-1 PM
- Sunday: Not available

**Dr. Rohan Mehta:**
- Mon/Wed/Fri: 10 AM-1 PM, 3 PM-7 PM
- Tue/Thu: 2 PM-8 PM
- Saturday: 10 AM-2 PM
- Sunday: Not available

**Dr. Priya Nair:**
- Mon & Thu: 9 AM-1 PM, 3 PM-7 PM
- Tue/Wed/Fri: 11 AM-2 PM, 4 PM-8 PM
- Saturday: 9 AM-1 PM
- Sunday: Not available

**Solution 3: Update Clinic Hours**

Verify clinic hours in system prompt:

```
Monday – Saturday: 9:00 AM – 1:00 PM, 2:00 PM – 8:00 PM
Sunday: Closed
Lunch: 1:00 PM – 2:00 PM
```

**Solution 4: Manual Appointment Management**

If system integration unavailable:

1. Keep appointment list externally (Excel/Google Sheets)
2. Have Puja collect appointment details
3. Manually confirm via email/phone
4. Update appointment list daily

---

## Poor Voice Quality

### Symptom
Puja's voice sounds robotic, unclear, or hard to understand.

### Diagnosis Checklist

- [ ] Is VAPI voice provider working?
- [ ] Is speaking speed appropriate?
- [ ] Is audio equipment working?

### Solutions

**Solution 1: Adjust Speaking Speed**

1. Go to VAPI Assistant settings
2. Find "Speaking Speed" or "Pace"
3. Try different speeds (0.8-1.2)
4. Test to find natural speed

**Solution 2: Change Voice Provider**

1. Go to VAPI Voice settings
2. Current: ElevenLabs (default)
3. Try: Google Cloud or alternative
4. Compare voice quality
5. Select best option

**Solution 3: Select Different Voice**

1. Go to Voice selection in VAPI
2. Try different female voices
3. Test each with sample text
4. Choose most natural-sounding

**Solution 4: Test Audio Equipment**

1. Check microphone quality
2. Test speaker volume
3. Check internet connection
4. Ensure no background noise

---

## Assistant Not Understanding

### Symptom
Puja doesn't understand questions or frequently asks to repeat.

### Diagnosis Checklist

- [ ] Is system prompt clear and detailed?
- [ ] Is model set to GPT-4.1?
- [ ] Are instructions in prompt ambiguous?

### Solutions

**Solution 1: Upgrade to GPT-4.1**

1. Go to VAPI Assistant settings
2. Change model from GPT-3.5 to GPT-4.1
3. GPT-4.1 is more capable
4. Redeploy assistant

**Solution 2: Simplify System Prompt**

Add clearer instructions for common questions:

Example - Make appointment booking clearer:

```
APPOINTMENT BOOKING - STEP BY STEP

When a patient wants to book an appointment:

STEP 1: Ask about reason
"What would you like to visit the dentist for?"

STEP 2: Suggest doctor
Based on their answer, suggest most appropriate doctor.

STEP 3: Confirm doctor
"Would you like to see Dr. [Name]?"

STEP 4: Get preferred date
"What date would you prefer?"

STEP 5: Get preferred time
"What time works best?"

STEP 6: Confirm all details
"Let me confirm..."
```

**Solution 3: Add Examples to Prompt**

Add more examples of how to handle common scenarios:

```
EXAMPLE CONVERSATION 1:
Patient: "I need a root canal"
Puja: "I understand. Dr. Ananya Rao specializes in root canal treatment. 
Would you like to see her?"

EXAMPLE CONVERSATION 2:
Patient: "I have bleeding gums"
Puja: "That can be treated. Dr. Priya Nair specializes in gum disease. 
Would you like an appointment with her?"
```

**Solution 4: Test with Clearer Pronunciation**

When testing, speak clearly and slowly:
- Speak clearly without mumbling
- Don't use heavy accents
- Enunciate words properly
- Use standard English words

---

## Timeout Too Quick

### Symptom
Assistant hangs up or times out before patient finishes speaking.

### Diagnosis Checklist

- [ ] Is silence timeout too short?
- [ ] Is max call duration too short?

### Solutions

**Solution 1: Increase Silence Timeout**

1. Go to VAPI Assistant settings
2. Find "Silence Timeout"
3. Increase from 10s to 15-20s
4. This gives more time for patient response

**Solution 2: Increase Max Call Duration**

1. Go to VAPI settings
2. Find "Max Call Duration"
3. Increase from 30 min to 45-60 min
4. Accommodates longer conversations

**Solution 3: Update System Prompt**

Add instructions to encourage waiting:

```
If the patient is thinking or hasn't responded:
- Wait patiently (don't rush)
- Say: "Take your time, I'm here"
- Don't interrupt thinking time
```

---

## Privacy/Security Issues

### Symptom
Patient information is being disclosed or stored insecurely.

### Diagnosis Checklist

- [ ] Does system prompt include privacy rules?
- [ ] Are patient details being logged?
- [ ] Is webhook URL secure?

### Solutions

**Solution 1: Reinforce Privacy in Prompt**

Ensure this section is in system prompt:

```
# PRIVACY & CONFIDENTIALITY

Patient privacy is mandatory.

### Never disclose one patient's information to another patient.

Never reveal:
- Patient name
- Phone number
- Appointment details
- Treatment history
- Dental records
- Diagnosis
- Medical information
```

**Solution 2: Limit Data Retention**

1. Check VAPI data retention settings
2. Set to minimum necessary (7-14 days)
3. Regularly delete old call logs
4. Don't store sensitive medical details

**Solution 3: Secure Webhook**

1. Keep Zapier webhook URL private
2. Don't share with patients
3. Change URL if exposed
4. Monitor webhook usage

---

## Escalation Not Working

### Symptom
Puja doesn't escalate to human when needed.

### Diagnosis Checklist

- [ ] Is escalation procedure in system prompt?
- [ ] Are escalation triggers clear?
- [ ] Is human handoff configured in VAPI?

### Solutions

**Solution 1: Add Escalation Rules to Prompt**

Ensure system prompt includes:

```
# ESCALATION RULES

Puja must escalate to a human clinic staff member when:

### Situation 1 — Medical diagnosis requested
### Situation 2 — Prescription or medication advice
### Situation 3 — Appointment system unavailable
### Situation 4 — Patient record unavailable
### Situation 5 — Billing/payment dispute
### Situation 6 — Complaint requiring management
### Situation 7 — Complex medical situation
```

**Solution 2: Configure Handoff in VAPI**

1. Go to VAPI Assistant settings
2. Add "Handoff" or "Transfer" action
3. Connect to clinic phone number
4. Test transfer functionality

**Solution 3: Add Emergency Procedures**

Update system prompt with emergency handling:

```
# EMERGENCY HANDLING

If there is difficulty breathing, severe facial swelling, 
unconsciousness, or serious injury:

Say calmly:
"This sounds like a medical emergency. 
Please seek emergency medical care immediately 
or contact your local emergency service."

Do NOT attempt to book appointment.
```

---

## System Unavailable Errors

### Symptom
Puja says "system unavailable" for appointments or clinic info.

### Diagnosis Checklist

- [ ] Is VAPI connected to appointment system?
- [ ] Is clinic database up to date?
- [ ] Is internet connection stable?

### Solutions

**Solution 1: Check System Connections**

1. Go to VAPI Tools
2. Verify all tools are connected
3. Test each tool independently
4. Fix any broken connections

**Solution 2: Update Clinic Information**

Ensure all clinic details in system prompt are current:

```
Clinic Name: SmileCare Dental Clinic
Location: Indiranagar, Bengaluru
Address: 412, 2nd Floor, 12th Main Road
Phone: +91 80 4123 6789
Hours: Mon-Sat 9 AM-1 PM, 2 PM-8 PM
```

**Solution 3: Test Internet Connection**

1. Check clinic WiFi/internet
2. Ensure stable connection
3. Test with mobile data if WiFi unstable
4. Restart modem if needed

---

## Email Contains Wrong Information

### Symptom
Emails sent by Puja have incorrect clinic info or formatting issues.

### Diagnosis Checklist

- [ ] Is system prompt correct?
- [ ] Did Puja compose email body correctly?
- [ ] Is Zapier formatting set correctly?

### Solutions

**Solution 1: Update System Prompt**

Check clinic information in system prompt:
- Address (must be exact)
- Phone number (verify format)
- Hours (verify days/times)
- Doctor names and schedules

**Solution 2: Improve Email Composition**

Update system prompt with email templates:

```
# EMAIL TEMPLATES

## Template 1: Clinic Hours

Subject: SmileCare Dental Clinic - Operating Hours

Body:
Dear [Patient Name],

Thank you for contacting SmileCare Dental Clinic.

Our Operating Hours:
Monday - Saturday: 9:00 AM - 1:00 PM, 2:00 PM - 8:00 PM
Sunday: Closed

Location:
SmileCare Dental Clinic
412, 2nd Floor, 12th Main Road
HAL 2nd Stage, Indiranagar
Bengaluru, Karnataka 560038

Phone: +91 80 4123 6789

Best regards,
SmileCare Dental Clinic Team
```

**Solution 3: Set Zapier Email Format**

1. Go to Zapier Zap → Gmail step
2. Set "Body Type" to "Plain"
3. Verify field mappings
4. Test with sample data

---

## Call Drops/Disconnects

### Symptom
Calls are being dropped or disconnected unexpectedly.

### Diagnosis Checklist

- [ ] Is internet connection stable?
- [ ] Is max call duration too short?
- [ ] Are VAPI servers responding?

### Solutions

**Solution 1: Check Internet Connection**

1. Test connection speed
2. Ensure bandwidth available
3. Check for interference
4. Move closer to WiFi router

**Solution 2: Increase Max Duration**

1. Go to VAPI settings
2. Increase "Max Call Duration"
3. Change from 30 min to 60 min
4. Prevents artificial cutoff

**Solution 3: Monitor VAPI Status**

1. Check VAPI service status
2. Look for known issues
3. Try call again if outage reported
4. Contact VAPI support if persistent

---

## Can't Access VAPI Assistant

### Symptom
Phone number doesn't work or assistant isn't responding.

### Diagnosis Checklist

- [ ] Is assistant deployed?
- [ ] Is phone number correct?
- [ ] Is internet working?

### Solutions

**Solution 1: Verify Phone Number**

1. Go to VAPI Dashboard
2. Find assistant in list
3. Confirm phone number shown
4. Try calling that number

**Solution 2: Check Deployment Status**

1. Go to assistant settings
2. Look for "Status" or "Deployment"
3. Ensure it says "Active" or "Deployed"
4. If not, click "Deploy" button

**Solution 3: Restart Assistant**

1. Go to VAPI assistant
2. Click "Settings" or "Options"
3. Click "Restart" or "Redeploy"
4. Wait 30 seconds
5. Try calling again

---

## Zapier Quota Exceeded

### Symptom
Emails stop sending with "quota exceeded" error.

### Diagnosis Checklist

- [ ] How many emails sent today?
- [ ] What's your Zapier plan?

### Solutions

**Solution 1: Check Zapier Plan**

1. Go to Zapier account settings
2. Check current plan (Free/Professional/Premium)
3. Free plan has 100 tasks/month
4. Professional has more

**Solution 2: Upgrade Zapier Plan**

If approaching limit:
1. Go to Zapier billing
2. Select higher tier plan
3. Upgrade to Professional or Premium
4. Quotas reset monthly

**Solution 3: Monitor Usage**

1. Go to Zapier dashboard
2. Check "Task History"
3. Monitor daily email count
4. Plan accordingly for capacity

---

## Still Having Issues?

### Debug Checklist

Before contacting support:

- [ ] Tested all 4 setup steps?
- [ ] Verified all configurations?
- [ ] Checked system prompt?
- [ ] Tested email independently?
- [ ] Reviewed VAPI logs?
- [ ] Checked Zapier logs?

### Get Help

1. **VAPI Support:** https://vapi.ai/help
2. **Zapier Support:** https://zapier.com/help
3. **Gmail Support:** https://support.google.com/mail/
4. **GitHub Issues:** Create issue on repository

### Provide Information

When asking for help, provide:
- Exact error message
- Steps to reproduce
- What you've already tried
- Screenshots/logs if possible
- VAPI assistant ID
- Zapier Zap ID

---

## Prevention Tips

### Regular Maintenance

- [ ] Weekly: Check call logs
- [ ] Monthly: Update clinic info if changed
- [ ] Quarterly: Review and optimize prompts
- [ ] Annually: Plan for upgrades/improvements

### Monitoring

- [ ] Set up email alerts for failures
- [ ] Monitor call quality feedback
- [ ] Track patient satisfaction
- [ ] Log common issues

### Best Practices

- [ ] Keep system prompt updated
- [ ] Test changes before deploying
- [ ] Document all configurations
- [ ] Backup system prompt regularly
- [ ] Review and improve continuously

---

**Still stuck?** Check `README.md` for additional resources or reach out to the community!

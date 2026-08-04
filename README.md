# Puja - AI Voice Receptionist for Dental Clinic

An intelligent AI voice receptionist for dental clinic appointment booking, patient inquiries, and information delivery using **VAPI**, **Zapier**, and **Gmail**.

![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-Active-brightgreen)

## 🎯 Features

- 🎤 **Natural voice conversations** - Sounds like a real human receptionist
- 📅 **Appointment management** - Book, reschedule, and cancel appointments
- 📧 **Email delivery** - Send clinic information and appointment details via email
- 👨‍⚕️ **Multi-doctor scheduling** - Manage schedules for 3+ dentists
- 🏥 **Clinic information** - Answer questions about location, services, doctors
- 🚨 **Emergency handling** - Recognize and escalate urgent situations
- 🔒 **Privacy protection** - Never disclose patient information
- ✅ **Appointment verification** - Real-time availability checking

## 🛠 Tech Stack

| Component | Technology |
|-----------|------------|
| **Voice AI** | VAPI (vapi.ai) |
| **Email Integration** | Zapier + Gmail |
| **API** | REST (Webhook) |
| **Scheduling** | Appointment Management System |
| **LLM** | GPT-4.1 by OpenAI |

## 📋 Prerequisites

Before setting up, you'll need:

- ✅ VAPI Account (free tier available)
- ✅ Zapier Account (free tier available)
- ✅ Gmail Account (for email sending)
- ✅ Webhook URL capability
- ✅ Basic understanding of API integration

## 🚀 Quick Start

### 1. Create VAPI Assistant
```
1. Go to https://vapi.ai/
2. Click "Create Assistant"
3. Name: "Puja"
4. Select "Blank Template"
5. Choose GPT-4.1 model
6. Add system prompt (see docs/01-vapi-setup.md)
```

### 2. Set Up Zapier Webhook
```
1. Go to https://zapier.com/
2. Create new Zap
3. Trigger: Webhooks by Zapier → Catch Raw Hook
4. Action: Gmail → Send Email
5. Map fields: to, subject, body
6. Get webhook URL
```

### 3. Add API Request Tool to VAPI
```
1. Go to Tools → Create Tool → API Request
2. Name: send_email
3. URL: [Your Zapier webhook URL]
4. Method: POST
5. Add parameters: to, subject, body
```

### 4. Add System Prompt
```
1. Copy system-prompt.txt content
2. Paste into VAPI System Prompt field
3. Save and test
```

## 📚 Complete Setup Guides

- **[Step 1: VAPI Setup](docs/01-vapi-setup.md)** - Create and configure assistant
- **[Step 2: Zapier Webhook](docs/02-zapier-webhook-setup.md)** - Email integration
- **[Step 3: API Request Tool](docs/03-api-request-tool.md)** - Connect to VAPI
- **[Step 4: Testing](docs/04-testing.md)** - Test the full workflow
- **[Architecture Overview](docs/architecture.md)** - System design

## 📁 Project Structure

```
puja-voice-dental-agent/
├── README.md                          # This file
├── system-prompt.txt                  # Complete AI system prompt
│
├── docs/
│   ├── 01-vapi-setup.md              # VAPI configuration guide
│   ├── 02-zapier-webhook-setup.md    # Zapier integration guide
│   ├── 03-api-request-tool.md        # VAPI API tool setup
│   ├── 04-testing.md                 # Testing procedures
│   ├── architecture.md                # System architecture diagram
│   ├── troubleshooting.md            # Common issues & fixes
│   └── faq.md                        # Frequently asked questions
│
├── examples/
│   ├── sample-emails.md              # Email examples sent by Puja
│   ├── conversation-flows.md         # Example conversations
│   └── edge-cases.md                 # How to handle edge cases
│
├── configuration/
│   ├── clinic-info.json              # Clinic details (template)
│   ├── doctors-schedule.json          # Doctor schedules (template)
│   └── webhook-payload-example.json  # Sample webhook data
│
└── images/
    ├── architecture.png              # System architecture diagram
    ├── vapi-setup.png               # VAPI setup screenshot
    └── zapier-setup.png             # Zapier setup screenshot
```

## 🎓 Key Features Explained

### Appointment Booking
Puja guides patients through a 9-step appointment booking process:
1. Identify reason for visit
2. Determine preferred doctor
3. Ask for preferred date
4. Ask for preferred time
5. Check availability
6. Offer alternatives if needed
7. Collect patient details
8. Confirm appointment
9. Provide confirmation

### Privacy Protection
Puja **never**:
- Reveals another patient's appointment details
- Discloses medical information
- Confirms patient existence without verification
- Shares phone numbers or addresses

### Emergency Handling
Recognizes and escalates:
- Severe facial swelling
- Difficulty breathing/swallowing
- Severe uncontrolled bleeding
- Serious trauma
- Loss of consciousness

## 🔧 Configuration

### Clinic Information
Edit `configuration/clinic-info.json` with your clinic details:

```json
{
  "clinic_name": "SmileCare Dental Clinic",
  "address": "Your clinic address",
  "phone": "+91-XXXXXXXXXX",
  "email": "info@yourclinic.com",
  "timezone": "Asia/Kolkata"
}
```

### Doctor Schedules
Update `configuration/doctors-schedule.json`:

```json
{
  "doctors": [
    {
      "name": "Dr. Name",
      "specialization": "Specialization",
      "schedule": {
        "monday": "9:00 AM - 1:00 PM, 4:00 PM - 8:00 PM"
      }
    }
  ]
}
```

## 🧪 Testing Checklist

- [ ] Test appointment booking
- [ ] Test appointment rescheduling
- [ ] Test appointment cancellation
- [ ] Test clinic information queries
- [ ] Test doctor schedule queries
- [ ] Test email sending
- [ ] Test emergency escalation
- [ ] Test privacy protection
- [ ] Test after-hours responses
- [ ] Test with different clinic timings

See [04-testing.md](docs/04-testing.md) for detailed testing procedures.

## ⚠️ Important Rules

**Puja MUST NEVER:**
- Fabricate appointment availability
- Invent doctor schedules
- Fabricate prices or costs
- Diagnose medical conditions
- Prescribe medications
- Share patient information
- Make medical guarantees
- Request passwords or OTPs

## 🐛 Troubleshooting

### Email not sending?
- Check Zapier webhook URL is correct
- Verify Gmail authorization
- Check all email parameters are populated
- See [troubleshooting.md](docs/troubleshooting.md)

### Appointments not booking?
- Verify appointment system connection
- Check doctor schedules are accurate
- Ensure clinic hours are configured
- See [troubleshooting.md](docs/troubleshooting.md)

### Voice quality issues?
- Check VAPI model settings
- Adjust speaking pace in system prompt
- Test with different sample texts
- See [troubleshooting.md](docs/troubleshooting.md)

## 📖 System Prompt

The complete system prompt is in `system-prompt.txt`. It includes:

- Role definition and objectives
- Personality traits
- Communication rules
- Clinic information
- Operating hours
- Doctor schedules
- Appointment workflows
- Privacy rules
- Medical safety rules
- Emergency protocols
- Escalation procedures

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Test thoroughly
4. Submit a pull request

Areas for contribution:
- Additional language support
- New appointment features
- Enhanced emergency detection
- Additional integrations
- Documentation improvements

## 📝 License

This project is licensed under the **MIT License** - see LICENSE file for details.

## 🙋 FAQ

**Q: Can I use this for my own clinic?**
A: Yes! Follow the setup guides and customize the clinic information.

**Q: Is this HIPAA compliant?**
A: Review HIPAA requirements for your jurisdiction and ensure proper data handling.

**Q: Can Puja handle multiple languages?**
A: Yes, with appropriate configuration. See [faq.md](docs/faq.md).

**Q: What if the appointment system goes down?**
A: Puja will inform callers that the system is unavailable and ask them to call back later.

## 📞 Support

- 📚 See [docs/troubleshooting.md](docs/troubleshooting.md) for common issues
- ❓ Check [docs/faq.md](docs/faq.md) for frequently asked questions
- 🔗 VAPI Support: https://vapi.ai/docs
- 🔗 Zapier Support: https://zapier.com/help

## 🎯 Next Steps

1. **Review** the system prompt and customize for your clinic
2. **Set up** VAPI following the guides
3. **Configure** Zapier webhook
4. **Test** thoroughly using the testing checklist
5. **Deploy** and monitor performance
6. **Iterate** based on feedback

## 📈 Version History

- **v1.0** (Current) - Initial release with full functionality
  - Appointment management
  - Email integration
  - Emergency handling
  - Privacy protection

---

**Created with ❤️ for dental clinics everywhere**

*Last updated: August 2026*

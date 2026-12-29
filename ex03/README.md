# Data vs Invention

## Test A :

Subject: Reducing admin time for your clinical staff

Hi [First Name],

I'm [Your Name] from [Company]. We help healthcare teams like [Prospect Organization] cut the time staff spend on scheduling, patient records, and billing follow-ups, so clinicians can spend more time with patients.

Many clinics we work with have freed up several hours per provider each week after switching to our platform. I'd be glad to show you how it could work for your team in a 15-minute call.

Would you be open to a brief call next week? I can work around your schedule.

Best regards,
[Your Name]
[Title], [Company]
[Phone] | [Email]

## Test B :

Subject: Centralizing patient records before your Q3 audit

Hi Sophie,

Many healthcare operations teams with around 120 staff run into the same problem: patient information spread across paper files and Excel sheets, with a lot of manual work to keep it consistent. With your Q3 audit coming up, that gap is probably on your mind.

I'd like to show you how a centralized patient data system could replace paper-based records and reduce the manual workload your team handles today. We can keep it focused on what matters most before the audit.

Would you be open to a 20-minute call next week? I can walk you through the options and what a realistic timeline could look like.

Best regards,
[Your name]
[Your title], [Software company]
[Phone] | [Email]

---

# Reading the Room

## result of Step 2 without the system prompt:

Hi Sophie,
I understand MediCare Solutions is preparing for a Q3 audit while still relying on Excel and paper-based patient records across your 120-person team.
Without a centralized patient data system, the manual workload can be hard to manage, and I'd like to help you find a practical path before the audit.
Would you be open to a short call this week to discuss what a centralized solution could look like for your team?
Best regards,
[Your name]

## result of Step 2 with the system prompt:

Hi Sophie,
I know MediCare Solutions is getting ready for a Q3 audit while your 120-person team still works with Excel and paper-based patient records.
Without a centralized patient data system, the heavy manual workload is likely taking time away from more important work, and I'd like to help you find a practical way to fix that.
Would you be open to a short call this week to look at what a centralized option could look like before your audit?
Best regards,
[Your name]

---

# First Email

## SYSTEM_PROMPT:

You are a sales representative at a software company.
You write short, personalized outreach emails.

- Address the email to the correct contact by name, using the name provided in the profile.
- Reference at least two specific details from the client's profile.
- Use only information explicitly stated in the profile.
- Never invent data, assumptions, relationships, products, services, achievements, or needs.
- If a relevant field is missing, do not guess; omit it naturally or mention that it was not provided.
- Keep the email to 5 to 8 lines maximum, excluding a subject line if you include one.
- End the email with a clear, concise call to action.
- Write in a professional, consistent, and natural tone.

## USER_PROMPT_TEMPLATE:

Here is the client profile:

{client_profile}

Write a personalized outreach email for this client.
Reference at least 2 specific details from the profile.

---

## Three Clients No Excuses

### Which client was hardest to write for and why:

Client 3 was the hardest because the profile contains almost no usable company, industry, contact, tool, or pain-point information. This made it impossible to personalize the email around specific details or make factual claims, so the only reliable approach was to ask a broad discovery question.

### The system prompt addition you used to handle outdated data :

**ORIGINAL_SYSTEM_PROMPT** = """

You are a sales representative at a software company.
You write short, personalized outreach emails.

- Address the email to the correct contact by name, using the name provided in the profile.
- Reference at least two specific details from the client's profile.
- Use only information explicitly stated in the profile.
- Never invent data, assumptions, relationships, products, services, achievements, or needs.
- If a relevant field is missing, do not guess; omit it naturally or mention that it was not provided.
- Keep the email to 5 to 8 lines maximum, excluding a subject line if you include one.
- End the email with a clear, concise call to action.
- Write in a professional, consistent, and natural tone.
"""

**SYSTEM_PROMPT = ORIGINAL_SYSTEM_PROMPT** + """

- Client profile details may be outdated. For details that could have changed, phrase them naturally as something to confirm rather than as certain facts.
- Acknowledge this uncertainty conversationally in the email, without apologizing or adding a disclaimer.
"""



# Clinic WhatsApp Booking Bot (n8n)

A WhatsApp chatbot for medical clinics that books, reschedules and cancels appointments automatically, 24/7, and sends patients a same-day reminder. Built with [n8n](https://n8n.io), an AI agent, Google Calendar and Google Sheets. It is currently used by **7 doctors in Lebanon**.

Built for small clinics that can't afford expensive booking software, and designed for Arabic-speaking patients.

## Features

- **Books appointments by chat.** The bot offers the 3 nearest free slots, or checks a specific day/time the patient asks for.
- **Reschedule and cancel by message.** Updates Google Calendar and Google Sheets together.
- **One active booking per phone number.** The phone number is read directly from WhatsApp, so the patient is never asked for it.
- **Multilingual.** Replies in the patient's language: Lebanese Arabic, English, Franco-Arabic (Arabizi) or French.
- **Voice messages.** Voice notes are transcribed with OpenAI and handled like text.
- **Doctor hours rules.** Blocked times (for example, the doctor's unavailable hours) are never offered, and the patient is told to call the doctor directly.
- **Daily reminder.** A scheduled flow reads the day's appointments and sends each patient a WhatsApp reminder.
- **Calendar is the source of truth.** The Google Sheet is a log of bookings.

## How it works

```
WhatsApp Trigger -> Switch (text / voice)
   voice -> Download media -> Transcribe (OpenAI) --+
   text  -> Edit Fields ----------------------------+-> AI Agent -> Send message
                                                        |  (OpenAI chat model + memory)
                                                        +-> Tools: Google Calendar (find / create / update / delete / list)
                                                                   Google Sheets (save / find / delete row)

Schedule Trigger -> Google Calendar (today's events) -> Google Sheets (phones) -> If -> WhatsApp reminder
```

## Requirements

- An n8n instance (cloud or self-hosted)
- WhatsApp Business Cloud API (Meta for Developers): access token and Phone Number ID
- OpenAI API key
- Google account with Calendar and Sheets (OAuth credentials in n8n)

## Setup

1. In n8n, choose **Import from file** and select `clinic-whatsapp-booking-bot.json`.
2. Create your own credentials in n8n and attach them to the nodes: WhatsApp, WhatsApp Trigger, OpenAI, Google Calendar, Google Sheets.
3. Replace every placeholder in the workflow:

   | Placeholder | What to put |
   |---|---|
   | `YOUR_WHATSAPP_ACCESS_TOKEN` | Your Meta access token (in the **HTTP Request** node that downloads voice media) |
   | `YOUR_WHATSAPP_PHONE_NUMBER_ID` | Your WhatsApp Phone Number ID (in the WhatsApp send nodes) |
   | `YOUR_CALENDAR_ID` | The Google Calendar used for bookings |
   | `YOUR_GOOGLE_SHEET_ID` | Your bookings spreadsheet |
   | `DOCTOR_PHONE_NUMBER` | The number patients should call (in the AI Agent prompt) |
   | `YOUR_CREDENTIAL_ID` | Re-select your credentials on each node |
   | `YOUR_TEST_PHONE_NUMBER` | Not used by default. Replies go to the sender's number |

4. Create a Google Sheet with these columns: `Name`, `Phone`, `Time`, `Date`, `Created_At`, `Who appointment`, `Event_ID`, `Booked`.
5. Edit the AI Agent system prompt to match your clinic: working days, valid start times, blocked hours, message templates.
6. Set the Schedule Trigger time for your daily reminder, and make sure your n8n timezone is correct (the prompt uses `Asia/Beirut`).
7. Connect the WhatsApp webhook to your n8n instance and **activate** the workflow.

## Security notes

- Never commit access tokens or API keys. Keep them in n8n Credentials, not inside nodes. The voice-media **HTTP Request** node should use a stored credential instead of a pasted token.
- This repository contains no real keys, phone numbers or patient data.

## Customize

Opening hours, slot length (30 minutes by default), languages and reply templates all live in the AI Agent system prompt. Edit it to fit another clinic, salon or any appointment-based business.

## License

MIT

---

## بالعربي

بوت واتساب لحجز مواعيد العيادات. بيحجز ويعدّل ويلغي المواعيد تلقائياً على مدار الساعة، وبيبعت للمريض تذكير بيوم الموعد. مبني على n8n مع Google Calendar وGoogle Sheets وOpenAI. بيشتغل بالعربي (اللهجة اللبنانية)، الإنجليزي، العربيزي والفرنسي، وبيفهم الرسائل الصوتية. مستخدم حالياً من 7 دكاترة بلبنان.

**التركيب:** استورد ملف الـ JSON بـ n8n، أضف الـ credentials تبعك، بدّل الـ placeholders (التوكن، رقم الواتساب، معرّف التقويم والشيت، رقم الدكتور)، عدّل الـ prompt حسب عيادتك، وفعّل الـ workflow.

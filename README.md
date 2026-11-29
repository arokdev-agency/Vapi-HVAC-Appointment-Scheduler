# Voice AI Appointment Scheduler with Google & Airtable

A voice AI receptionist for HVAC and home-service companies, built on Vapi. It checks availability, books, reschedules and cancels appointments in Google Calendar, keeps every appointment in Airtable, and logs each call with its summary, transcript and recording link.

**Workflow file:** `voice-agents/vapi-hvac-appointment-scheduler.json`

## How it works

One webhook receives everything from Vapi and routes by request type:
- `check_availability`: finds free 1-hour slots for the requested day.
- `book_appointment`: creates the calendar event, saves the appointment in Airtable and confirms.
- `reschedule_appointment`: finds the caller's booked appointment by phone, moves the calendar event, updates Airtable.
- `cancel_appointment`: finds the appointment, deletes the event, marks it Cancelled.
- End-of-call report: saves the call log (summary, transcript, recording URL, duration) to Airtable.
If no booked appointment matches the phone number, the agent is told so and can offer to book a new one.

## Requires

Vapi, Google Calendar, Airtable

## Setup

1. Create four Vapi server tools using the webhook URL: `check_availability(date)`, `book_appointment(name, phone, address, service, start)`, `reschedule_appointment(phone, new_start)`, `cancel_appointment(phone)`.
2. Set the assistant Server URL to the same webhook and enable the end-of-call-report message.
3. Airtable tables: **Appointments** (Name, Phone, Address, Service, Start, Event ID, Status) and **Call Logs** (Call ID, Phone, Summary, Transcript, Recording URL, Ended Reason, Duration (s)).
4. Set the calendar ID, Airtable base ID and timezone, then assign credentials.

## Import

In n8n use Workflows > Add workflow > ... menu > Import from file, choose the JSON file, assign credentials, replace every `YOUR_...` placeholder, test, then activate.

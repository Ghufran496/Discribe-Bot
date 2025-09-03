# **DiScribe: Autonomous Meeting Transcription and Speaker Recognition Bot**

## Overview
DiScribe is an autonomous bot that can join scheduled phone or web meetings, record the session, transcribe speech to text, attribute utterances to speakers, and deliver formatted minutes to attendees via email — all with minimal manual intervention.

The solution integrates with common calendaring and web meeting platforms, dials into meetings on time, processes audio using Azure Cognitive Services, and sends the transcription results when recording completes.

## Key features
- Meeting scheduling integration: Cisco Webex, Microsoft Outlook via Microsoft Graph, and built‑in web scheduling.
- Automatic dial‑in and recording orchestration.
- Speech‑to‑text transcription using Azure Cognitive Services Speech SDK.
- Speaker recognition and labeling in the transcript.
- Email delivery of meeting minutes to attendees.
- Web portal for user registration (voice sample), meeting creation, and result management.

## Architecture at a glance
The solution is organized as multiple .NET Core 3.0 projects (see `DiScribe.sln`):
- `WebMVC/` — ASP.NET Core MVC web app for user registration and meeting creation. Controllers include `HomeController`, `UsersController`, and `MeetingsController`.
- `MeetingManager/` — Configuration loading and meeting orchestration, relying on `appsettings.json` (see `Configurations.cs`).
- `Dialer/` — Meeting dial‑in and call handling helpers.
- `AudioHandling/` — Audio utilities, including splitting audio into segments for sentence‑level processing.
- `Transcriber/` — Transcription and speaker attribution using Azure Speech SDK and Speaker Recognition (`SpeechTranscriber.cs`).
- `DatabaseManager/` — SQL Server data access for Users and Meetings via stored procedures (`DatabaseController.cs`).
- `Scheduler/` — Scheduling helpers for automated tasks.
- `Main/` — Orchestrator/runner that ties dialing, recording, transcription, and emailing together.

See also `Docs/` for design artifacts.

## Prerequisites
- .NET Core SDK 3.0 (targets `netcoreapp3.0` across projects).
- SQL Server (or Azure SQL) with required stored procedures for Users/Meetings.
- Azure resources and credentials:
  - Azure Cognitive Services Speech (Speech‑to‑Text)
  - Azure Speaker Recognition API
- Microsoft Graph app registration with delegated permissions for calendar and mail (see scopes in configuration).
- Twilio account (for phone dial‑in) and SendGrid account (for email delivery).
- Cisco Webex host account for meeting creation/host actions.

## Configuration
Populate `appsettings.json` at the repository root with the required values:
- `appId`, `tenantId`, `clientSecret` — Microsoft Graph application credentials.
- `scopes` — required Graph scopes (e.g., `User.Read`, `Calendars.Read`, `Mail.Read`).
- `BOT_Inbox`, `BOT_Inbox_Password` — bot mailbox credentials.
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` — Twilio credentials.
- `SENDGRID_API_KEY`, `BOT_Mail_Sender` — SendGrid email settings.
- `DEFAULT_REG_URL` — URL to the user voice registration page.
- `WEBEX_EMAIL`, `WEBEX_PW`, `WEBEX_ID`, `WEBEX_COMPANY` — Webex host credentials.
- `HOST_TIMEZONE` — host machine timezone.
- `DB_CONN_STR` — SQL Server connection string.
- `SPEECH_RECOGNITION_KEY`, `SPEECH_RECOGNITION_LOCALE` — Azure Speech SDK settings.
- `SPEAKER_RECOGNITION_ID_KEY` — Azure Speaker Recognition API key.

Note: `MeetingManager/Configurations.cs` reads from the root `appsettings.json` and validates required fields on startup.

## Build and run
- Restore and build the solution:
  - Open `DiScribe.sln` in Visual Studio 2019+; or
  - Use CLI: `dotnet restore` then `dotnet build DiScribe.sln`.
- Run the web portal:
  - `dotnet run --project WebMVC/WebMVC.csproj`
  - Navigate to the URL shown (see `Properties/launchSettings.json`).
- Run the orchestrator:
  - `dotnet run --project Main/Main.csproj`

Ensure `appsettings.json` is correctly populated and required external services are reachable before running.

## Typical flow
1) Register users and their voice samples via the web portal (`/Users/Create`).
2) Create/schedule meetings via the web portal or integrate with Outlook/Webex.
3) At meeting time, the bot dials in and records the session.
4) After recording completes, transcription and speaker labeling run automatically.
5) Attendees receive formatted minutes via email.

---

## Introduction
Hi, we are all **UBC** students who took CPSC 319 *Software Engineering Project* in 2019 Winter Term 1. This is the code repository for a proof of concept project sponsored by HSBC Canada.

We built a powerful bot that joins phone calls or web meetings, **record, transcribe, and send the meeting transcription texts** to your email.

The bot recognizes your content of speech and who you are correctly, with time stamps and name of the person.

**And YES.** This whole process runs **silently and autonomously**, handling multiple meetings concurrently with no issue.


### Possible Result
```
[Happy Tree]	  0:0:0	  We are the workplace futurists. We are happy to see you.

[Excited Duck]	  0:0:8	  Me too. What a great day.

[Amazed Cow]	  0:0:11  So am I. Good bye.
```

### Platforms we support for meeting scheduling
- Cisco Webex Meeting 
- MS Outlook
- DiScribe Web meeting scheduling.

## Main Components
### Website Component
* [x]    Allows unregistered users to **register in the voice print** database with their email
* [x]	 <span style="color:red">*(stretch goal)*</span> Able to save meeting informations into the Database
* [x]    <span style="color:red">*(stretch goal)*</span> Allows users to **manage** meeting recordings and their corresponding transcription results
* [ ]    <span style="color:red">*(stretch goal)*</span> Allows users to update voice print samples, their email addresses (or add alternative ones)
* [x]	 <span style="color:red">*(stretch goal)*</span> Warns users when audio input for voice registration isn't length sufficient
                                                      (We implemented with a count-down and a display of the length of audio recorded)

### Scheduling Component
* [x]    Able to retrieve meeting **attendees** email Lists
* [x]    Check if any attendees aren't **registered** in the **voice print database**
* [x]    Sends email to unregistered attendees with **link** to **voice print registration website**
* [x]    Bot automatically **Executes** the following processes when meeting time is near

### Call-in Component
* [x]   **Parses** meeting informations
* [x]   **Dials** into the meeting on time

### Recording Component
* [x]   Meeting finishes. **Saves** Recording into Cloud
* [x]   Downloads in correct Format

### Transcribing Component
* [x]   Starts the Transcribing process upon the recording **finishes downloading**
* [x]   **Transcribes** the meeting recording into text
* [x]   **Recognizes** the speakers and labelling them
* [x]   Outputs the formatted **text file**
* [ ]	 <span style="color:red">*(stretch goal)*</span> Speaker recognition with n > 10 meeting participants

### Emailing Component
* [x]    **Sends the Email** to meeting attendees upon transcription result is received

***unchecked boxes indicates incompleteness***



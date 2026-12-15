---
title: TaskToss privacy
---

# TaskToss privacy

TaskToss turns something you've selected on your PC into a task in the task manager you already use. Here's what it
does with your information.

## What TaskToss reads

TaskToss reads only when you press its shortcut, and only what's in front of you:

- **What you've selected:** text, files in File Explorer, or an email, chat message or calendar event you've
  selected or have open. For some apps (Outlook, Gmail, Slack, Teams, WhatsApp, Google Messages, Google Calendar
  and others), it reads the selected item's details too: for example a message's sender, subject, text and a link back
  to it, or an event's time and place.
- **Which app and window it came from**, so the task can say where it came from.

It never reads your inbox or watches your chats in the background, and it doesn't connect to those apps' services.
It reads what's on your screen through Windows itself (copying the selection and Windows' accessibility interface,
UI Automation) and, for classic Outlook, through Outlook on your PC.

To copy a selection, TaskToss uses the clipboard for a moment and then puts back what was there. If you've turned
on Windows clipboard history or sync, Windows may keep that copy too, as it does for anything you copy.

## Where it sends it

You see the suggested task first, and can change or cancel it. When you add it, the task goes **only to the task
manager you connected**: Microsoft To Do, Google Tasks, TickTick or Todoist. It's sent straight from your PC to that
service, using your own sign-in, and that service's own privacy policy applies to it there. There are no TaskToss
servers and no TaskToss account.

Your task manager sign-in is kept in Windows Credential Manager on this PC, never in TaskToss's own files. You can
disconnect in TaskToss's Settings (Manage…, then Disconnect), or remove it in Control Panel > Credential Manager.

## Google user data

If you connect Google Tasks, TaskToss asks Google for permission to manage your tasks (the Google Tasks scope). It
uses that permission for only two things:

- **reading the names of your task lists**, so you can choose which list a task goes to;
- **adding the task you confirm** to the list you chose.

It doesn't read, change or delete your existing tasks, and it uses no other Google data. On this PC, TaskToss
keeps which list you used last, and its history of tossed tasks records the name of the list each one went to (see
"What stays on this PC"). Nothing from your Google account is sent anywhere except back to Google, shared with anyone
else, or used for advertising, and no person reads it. Disconnecting in TaskToss's Settings removes TaskToss's access
from this PC; to revoke it at Google as well, remove TaskToss at
[myaccount.google.com/connections](https://myaccount.google.com/connections).

TaskToss's use and transfer of information received from Google APIs to any other app will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including
the Limited Use requirements.

## How your information is protected

TaskToss protects your information, including the Google user data described above, in these ways:

- **Encrypted in transit.** Every connection TaskToss makes, to Google, to your other task manager and to the
  feedback service, uses HTTPS (TLS). TaskToss makes no unencrypted connections over the internet.
- **No TaskToss servers.** Your tasks go straight from your PC to your task manager, and your Google data goes only
  to Google. Neither passes through, or is stored on, a server run by TaskToss.
- **Secure sign-in.** You sign in on Google's own page in your browser, so TaskToss never sees your Google password.
  TaskToss uses Google's recommended sign-in method for desktop apps (OAuth 2.0 with PKCE and a random "state" value
  that is checked when Google returns), so another app can't take over the sign-in. The sign-in returns only to
  TaskToss on your own PC.
- **Only the access it needs.** TaskToss asks for the Google Tasks permission alone. It never asks for access to
  your Gmail, contacts, calendar, Drive or any other Google data.
- **Sign-in tokens are encrypted.** The tokens that let TaskToss add tasks for you are kept in Windows Credential
  Manager, which encrypts them and ties them to your Windows user account. They're never written to TaskToss's own
  files or its log. Disconnecting deletes them from your PC.
- **Local files are private to you.** What TaskToss saves on your PC (see "What stays on this PC") is in your own user
  folder, which Windows lets only your account and the PC's administrators open. If your PC uses BitLocker or device
  encryption, those files are encrypted on disk too. You can delete them at any time.
- **Feedback is minimized and encrypted.** Before anything is sent, Send feedback replaces your user name, PC name,
  email addresses and other personal details with placeholders, and shows you what will be sent. It goes over
  HTTPS and is stored encrypted by Cloudflare, where only the developer can read it, and it's deleted after 365 days.
  It never includes your Google data or your tasks, unless you type them into your notes yourself.
- **No sale, no ads, no human reading.** Your information is never sold, shared, used for advertising or read by a
  person.

## Restarting Slack or WhatsApp

Slack and WhatsApp share their messages with Windows' accessibility interface only if they started while Windows
reported a screen reader. If you click **Restart Slack** (or WhatsApp) in TaskToss, it turns that Windows setting on,
restarts the app, and turns the setting back as it was once the app is ready. It does this only when you click.

## What stays on this PC

Everything TaskToss saves stays in one folder on this PC: **%LOCALAPPDATA%\TaskToss** for the version you download,
or the app's own folder for the Microsoft Store version, which Windows removes when you uninstall it. The
**Open** button next to "TaskToss folder" in Settings opens it. It holds:

- your settings;
- a history of the tasks you've tossed: the title, where it came from, the list and due date. A task's notes (such
  as an email's text) are kept only if it couldn't be added, so you don't lose it;
- a diagnostics log, with task titles and short error messages from your task manager;
- copies of feedback you've sent.

None of this leaves your PC unless you choose to send feedback.

## Send feedback

If you choose **Send feedback**, TaskToss shows you exactly what will be sent before anything goes. It sends:

- your notes, with your user name, PC name, email addresses and other personal details replaced by placeholders;
- your setup: Windows version, which task manager you use (not your account), your shortcut, whether TaskToss
  starts with Windows, and which apps you've tossed from recently and how often (app names only, never what you
  tossed);
- your email address, only if you typed one, so the developer can reply.

It goes to the developer's feedback service (a small Cloudflare Worker), where only the developer can read it. Your
IP address isn't stored, and each submission is deleted automatically after 365 days. To have it deleted sooner,
send feedback again asking for that, with the reference you were given. A copy of what you sent stays in TaskToss's
folder, in **sent**.

## Updates

The Microsoft Store version is updated by the Store. The version you download from GitHub checks GitHub for a new
version about once a day; you can turn that off in Settings. Neither sends anything about you.

## Deleting your information

- **On this PC:** delete TaskToss's folder (see above), or uninstall the Store version. Uninstalling doesn't remove
  your task manager sign-in: remove it with Disconnect (Settings > Manage…) or in Credential Manager.
- **Tasks you've added** are in your task manager, under your control there.
- **Feedback you sent** is deleted automatically after 365 days, or sooner if you ask (see Send feedback).

TaskToss is a free personal project. It has no ads, no accounts and no tracking.

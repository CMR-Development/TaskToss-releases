---
title: TaskToss support
---

# TaskToss support

TaskToss turns whatever you've selected (text, an email, a chat message, a calendar event, a file) into a task in the
task manager you already use: Microsoft To Do, Google Tasks, TickTick or Todoist. Select something, press
**Win+Ctrl+T**, check the suggested task, and add it.

TaskToss is a free Windows app by Chris Reid Development. It runs in the tray, reads only what you've selected and
only when you press its shortcut, and sends the task straight from your PC to your task manager: there are no TaskToss
servers and no TaskToss account.

## How TaskToss uses your task manager

You sign in to your task manager once, in your browser, and TaskToss uses that sign-in for only two things: reading
the names of your task lists, so you can pick one, and adding the tasks you confirm. It never reads, changes or
deletes your existing tasks.

**Google Tasks:** TaskToss asks for permission to manage your tasks, the only Google Tasks permission that can add
one. It uses it just for the two things above. Your Google data goes only between your PC and Google, and is never
shared, sold or used for advertising. See the [privacy policy](privacy) for the details, including how to revoke
access.

## Getting help

The best way to reach the developer is from inside the app:

1. Right-click the TaskToss icon in the tray (it may be in the **^** overflow area) and choose **Send feedback…**.
2. Describe what's wrong or what you'd like to ask. If you'd like a reply, type your email address; it's optional.
3. Review exactly what will be sent, then send it.

Your name, PC name and other personal details are removed from your notes before anything is sent, and you see the
whole submission first. The [privacy policy](privacy) explains what is sent and how long it's kept.

## Common questions

**The shortcut doesn't do anything.**
Another app may be using it. Click the TaskToss tray icon to open Settings, where you can see the shortcut TaskToss
has and choose another.

**TaskToss says Slack or WhatsApp isn't sharing its messages.**
Those apps only share their messages with Windows' accessibility features if they started while Windows reported a
screen reader. Click **Restart Slack** (or WhatsApp) in the TaskToss popup once; it restarts the app that way and then
puts the Windows setting back.

**How do I switch to a different task manager, or disconnect?**
Open Settings from the tray icon. Under Task manager, **Change** connects a different one (only one is connected at a
time), and **Manage…** lets you disconnect.

**How do I start TaskToss with Windows?**
Settings > General > **Start with Windows**.

**How do I uninstall it?**
Settings > Apps > Installed apps > TaskToss > Uninstall. To remove your task manager sign-in as well, disconnect it
first, or remove it in Control Panel > Credential Manager.

## Download

TaskToss is coming to the Microsoft Store. Until then, installers are on the
[releases page](https://github.com/CMR-Development/TaskToss-releases/releases/latest).

## Privacy

Read the [privacy policy](privacy).

TaskToss is a free personal project by Chris Reid Development. No ads, no accounts, no tracking.

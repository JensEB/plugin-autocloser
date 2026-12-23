# [osTicket](https://github.com/osTicket/) - Ticket Closer Plugin

Automatically changes the status of tickets based on their age, e.g. closes tickets that haven't been updated in a
while. Fork of [clonemeagain/plugin-autocloser](https://github.com/clonemeagain/plugin-autocloser).

## Preview of Ticket thread after plugin has run
![screenshot](https://user-images.githubusercontent.com/5077391/29966601-fe0eea4e-8f55-11e7-8b33-090b27d17460.png)

## Requirements

- osTicket 1.17 or newer
- PHP 8.0 or newer
- A configured cron job (see the [osTicket documentation](https://docs.osticket.com/)). Without cron, enable
  "Use Autocron" in the settings of the instance.

## Install the plugin

- Download the [zip](https://github.com/JensEB/plugin-autocloser/archive/refs/heads/master.zip) and extract it into
  `/include/plugins/plugin-autocloser`.
- Admin Panel → Manage → Plugins → "Add New Plugin", then "Install" next to "Ticket Closer".
- Open the plugin, add an instance, configure it and enable it.

## Instances

The plugin is multi-instance: every instance is one rule (from which status, after how long, to which status, with
which note and reply). Add as many instances as you need.

## Settings of an instance

### Global Config
- **Check Frequency**: how often the instance runs (every cron run up to once a year). Not used for "Day X of Month".
- **Use Autocron**: also run on Autocron (cron triggered by page requests). Keep the number of tickets per run small.
- **Tickets to process per run**: maximum number of tickets changed per run.

### Time of Execution
- **Calculate from date**: create date, last update, last message, last response, or "Day X of Month".
- **Max Ticket age in days**: tickets whose date is older than this match. Not used for "Day X of Month".
- **Day of Month** / **Time of Selected Day**: only for "Day X of Month". On that day, from that time on, every run
  changes up to "Tickets to process per run" matching tickets, regardless of their age, until the day is over.

### Filter Config
- **Only change tickets with an Agent Response** (answered flag), **Only change tickets past expiry date** (overdue
  flag or due date in the past).
- **Help Topics** and **Departments**: process or ignore tickets with the selected ones (empty = no filter).
- **From Status**: one or more statuses the tickets must have. The target status must not be one of them.

### Actions Config
- **To Status**: the new status.
- **Auto-Note**: internal note added to the ticket (not sent to the user).
- **Robot Account**: agent the reply is sent as, "SYSTEM", or "ONLY Send as Ticket's Assigned/Closing Agent" (the
  agent entered on the ticket: the assigned one, or the closing one if the ticket was already closed before the run;
  if nobody or only a team is entered, an internal note is added instead of the reply). The robot account may be
  locked.
- **Auto-Reply Canned Response**: reply sent to the user (requires a robot account setting). Ticket variables work as
  in other canned responses, plus `%{firstresponse}`, `%{lastresponse}` and `%{wholethread}` (client visible thread).

### Debug mode
- **Enable debug mode**: writes details of every run of this instance to the system log, and runs on every cron
  (except "Day X of Month", which still runs only on that day).

## Notes

- Status changes are made as SYSTEM, also on Autocron (not as the agent or user whose request triggered the cron).
- Tickets that cannot get a closed status (e.g. open tasks or missing required fields) get an internal note with an
  alert and are skipped for 7 days, so they don't block other tickets and the alert is not repeated on every run.
- To reset the configuration of an instance, delete the instance and add it again.

# Teams and administration

Use Misty to find your teams and see who belongs to them. If you administer
Misty, you can also add members, manage teams, and set up document access
for a channel.

## Find your teams and teammates

Start with `/my-teams` to see your active memberships. The reply is visible
only to you.

To find another team and its members:

1. Run `/team list` to see active teams.
2. Find the team's short name, called its **slug**, such as `robotics`.
3. Select `/team roster` and choose that slug in the `team` field.
4. Send the command to view the roster.

Team lists and rosters are posted in the channel. You need a linked
account to use them.

For example, `/team roster team:robotics` could show this fictional roster:

> **Misty — sample shared reply**
>
> **Robotics** (`robotics`)
>
> - **Alex Chen** — lead — team admin
> - **Sam Patel** — member

To include inactive teams, use `/team list active_only:false`. To view a
past roster, add an `as_of` date in `YYYY-MM-DD` format:

```text
/team roster team:robotics as_of:2026-09-01
```

## Administrator tasks

The remaining tasks require Misty's `admin` or `superuser` access level.
Check yours with `/whoami`. A Discord role, team role, or team-admin flag
does not automatically grant this access.

### Add a new member

1. Get the person's preferred name and the email they will use to link
   their account.
2. Choose `/seed` and fill in `email` and `name`.
3. Choose the appropriate `level`, usually `member`, and send the command.
4. After Misty confirms the record was added, send the person the
   [Getting started guide](https://github.com/UTMIST/Misty/wiki/Getting-started).

For example:

```text
/seed email:alex@example.com name:Alex level:member
```

You can assign `member`, `admin`, or `superuser`, up to your own access
level. If the person already exists, `/seed` rejects the request; it does
not change an existing person's access level.

### Create a team

1. Choose `/team create`.
2. Enter a short identifier in `slug`, such as `robotics`.
3. Enter the name members should see in `label`, such as `Robotics`.
4. Optionally add a `description`, then send the command.
5. Check `/team list` to confirm the team appears.

To change the display name later, use:

```text
/team rename slug:robotics new_label:Robotics team
```

Renaming changes the label; keep using the team's slug in commands.

### Add or remove a team member

The person must link their account before you add them to a team.

1. Choose `/team add`.
2. Select the person's Discord account in `user` and the team in `team`.
3. Choose their `role`: `executive`, `director`, `lead`, or `member`. If you
   leave it out, the role is `member`.
4. Set the optional `team_admin` flag if they should be recorded as a team
   administrator, then send the command.
5. Run `/team roster` for that team to check the membership.

For example:

```text
/team add user:@Alex team:robotics role:member
```

To end a membership, use `/team remove user:@Alex team:robotics`, selecting
the actual account in Discord. Then check the roster. This ends the team
membership while preserving the person's record and membership history.

<details>
<summary>Example: bring a new member onto an existing team</summary>

An admin is adding Sam to an existing robotics team:

1. The admin runs `/seed email:sam@example.com name:Sam Patel level:member`.
2. Sam completes `/link` and `/verify-code` using that email.
3. The admin runs `/team add user:@Sam team:robotics role:member`, selecting
   Sam's actual Discord account in the `user` field.
4. Misty confirms: “Added **Sam Patel** to **Robotics**.”
5. Sam uses `/my-teams` to check the new membership privately.

If Sam already has a member record, start with linking or checking the
existing link; do not create a second record.

</details>

### Check your team's Google Group

When the Google Groups integration is available, Misty keeps a managed
Group in sync with the team's members. File owners can share Google files
with that Group to give the team access.

1. Run `/team google-status team:robotics` to inspect the current status.
2. If a sync needs retrying, run `/team google-sync team:robotics`.
3. Check the status again and follow any recovery instructions in the reply.

A new team's Group may still be provisioning. If the reply reports an
authorization or organization-policy problem, contact UTMIST's Google
administrator. Syncing the Group updates its membership; the file owner
still needs to share the intended files with it.

### Set up document answers for a channel

Choose the teams whose information is appropriate for everyone who can
read the channel. Misty may include text from those teams' documents in
its shared answers.

1. Open the text channel you want to configure.
2. Run `/channel-access show` to inspect its current teams.
3. To add a team while keeping the others, use
   `/channel-access append team:robotics`.
4. To replace the list, use `/channel-access set team:robotics`. Add
   `team2` through `team5` in the same command if needed.
5. Run `/channel-access show` again to check the result.

Both `set` and `append` accept up to five team options per command. To
remove all team document access from the channel, use `/channel-access clear`.
In a thread, these commands change the parent channel's settings.

This determines which documents Misty can use in the channel. Members
still need their own Google access to open the source links. Saved meeting
Docs use the voice channel's team setup, which your Misty operator manages
separately.

<details>
<summary>Example: add a second team's documents to a channel</summary>

Suppose `#robotics-planning` already has the `robotics` team configured.
An admin wants it to include `infrastructure` documents too:

```text
/channel-access append team:infrastructure
/channel-access show
```

The resulting list should include both teams. Using
`/channel-access set team:infrastructure` instead would replace the list
and leave only `infrastructure`. Check the channel's audience before
making either change.

</details>

### Remove a document from the catalog

1. Run `/doc list` in an appropriate channel and find the entry. The list
   is posted publicly in that channel and shows document IDs to admins.
2. Copy the entry's ID.
3. Choose `/doc remove`, enter the ID, and send the command.
4. Check Misty's confirmation that the entry was removed.

This retires the catalog entry while leaving the original source file in
place. To remove saved meeting content, follow the
[meeting removal process](https://github.com/UTMIST/Misty/wiki/Meetings#request-removal).

### Adjust how many requests members can make

1. Run `/helper-limits show` to check the current allowance.
2. Choose `/helper-limits set` and enter the intended `max_requests`,
   `window_seconds`, or both.
3. Send the command and check the new values in the reply.

For example, this sets an allowance of ten requests per one-hour window:

```text
/helper-limits set max_requests:10 window_seconds:3600
```

Use positive whole numbers. Changes apply immediately and retain each
person's existing usage. They return to the configured startup values
after a bot restart; ask the operator to make a lasting change.

For supported admin changes through chat, follow
[Ask Misty to perform an action](https://github.com/UTMIST/Misty/wiki/Talking-to-Misty#ask-misty-to-perform-an-action).
Misty will show a private preview for you to confirm.

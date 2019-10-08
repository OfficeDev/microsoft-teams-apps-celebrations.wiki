The app uses the following data stores:

1. Azure Cosmos DB
2. Application Insights

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

# Azure Cosmos DB

## Events collection

The **Events** collection stores data about the events created by each user.

| Columm | Description|
-----------|---------
id | Generated GUID for each event
ownerAadObjectId | (Partition Key) AAD object ID of the event owner
type | Kind of event (`0` = Other, `1` = Birthday, `2` = Anniversary)
title | Event title
message | Event message
imageURL | Path to the event image
date | Reference date for the recurrence. The event will occur on the day and month of this date, every year.
eventMonth | Month component of `date`
eventDay | Day component of `date`
teams | List of teams to which the event will be shared

## Occurrences collection

The **Occurrences** collection stores data about upcoming events in the next 72 hours (window is controlled by the `DaysInAdvanceToSendEventPreview` app service setting).

| Columm | Description|
-----------|---------
id | Generated GUID for each event
eventId | (Partition key) Event ID
ownerAadObjectId | AAD object ID of the event owner
date | Date and time of the occurrence, including the time zone offset
status | Event status (`0` = Active, `1` = Skipped, `2` = Delivered)

## EventMessages collection

The **EventMessages** collection stores event previews and notifications that the bot is sending to users and teams.

| Columm | Description|
-----------|---------
id | Generated GUID for each event
eventId | (Partition key) Event ID
occurrenceId | Occurrence ID
occurrenceDateTime | Date and time of the occurrence, including the time zone offset
activity | Message activity that was sent
messageType | Kind of message (`1` = Preview, `2` = Event notification)
messageSendResult | Outcome of the message send
expireAt | Date and time when the message will expire

## Teams collection

The **Teams** collection stores the teams that have the app installed.

| Columm | Description|
-----------|---------
id | Generated GUID for each event
name | Team display name
serviceUrl | Service URL for the team
tenantId | Tenant ID
installerName | Team display name

## Users collection

The **Users** collection stores the users that have the app installed, either personally or because they are members of teams that have the app installed.

| Columm | Description|
-----------|---------
id | Generated GUID for each event
aadObjectId | (Partition key) AAD object ID of the user
teamsId | Teams ID (29:xxx) of the user
conversationId | Thread ID of the 1:1 conversation between the bot and the user
tenantId | Tenant ID
installationMethod | How the user installed the app (`0` = Personal, `1` = Team)
userName | User's display name

## UserTeamMembership collection

The **UserTeamMembership** collection stores information about which users belong to which teams. A record exists for each (user, team) pair.

| Columm | Description|
-----------|---------
id | Generated GUID for each record
userTeamsId | (Partition key) Teams ID (29:xxx) of the user
teamId | ID of the team

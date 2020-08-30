# UI Guidelines

This guide aims to provide a basic UI roadmap of the project. The app would have 3 basic screens
1) Login Screen
2) Event Screen
3) Event Detail Screen

## Login Screen

The login screen would be the first screen visible when the user opens the app. This screen would consist of the following elements
1) A centre aligned club logo
2) A sign-in button

## Event Screen

The event screen lists the upcoming events of the club. The list of events would be fetched from [Firebase](https://firebase.google.com/) and displayed as a vertically scrollable list of tile elements similar to [scheduled view](https://calendar.google.com/calendar/b/0/r/agenda) on Google Calender but a lot simpler.

This screen would also contain a side drawer for providing accessibility to features like 
- Past and archived events
- Switching theme
- Send Feedbacks
- Logout button

## Event Details Page

This screen opens when the user taps on the events from the event screen. It would provide more details about the event like
- Time
- Date with duration
- Venue
- Guest Speaker
- Prerequisites (if applicable)
- Prizes (if applicable)
- Special notes (if applicable)
- Feedback (after the event concludes)
- Winners (after the event concludes)
- Special Notes etc
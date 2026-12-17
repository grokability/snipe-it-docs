---
title: Calendar
excerpt: View asset deadlines, maintenance, pending checkout requests, license dates, and employment dates in Snipe-IT.
deprecated: false
hidden: false
---

Open **Calendar** in the left sidebar to see upcoming deadlines, scheduled work, and recent asset checkouts in one place. Snipe-IT creates calendar entries from dates on your records. To add or change an entry, update the corresponding record.

## Find events

- Use **Month**, **Week**, **Day**, or **List** to change the view. **List** shows a week of events in date order.
- Use the arrows to move backward or forward, or select **Today** to return to the current date.
- Select one or more event filters above the calendar. For example, select **Audit due** and **Expected checkin** to plan the week’s asset work. Clear all selected filters to show every event you have permission to see.
- Select an event to open the related record or checkout screen when a link is available. You can bookmark or share the calendar URL to keep the current date, view, and filters. Each person still sees the events their account can access.

If the calendar tells you it’s showing only some events in the selected range, switch to a shorter view or select fewer event types.

## What appears on the calendar

| Event | Where the date comes from |
| --- | --- |
| **Maintenance** | The maintenance start date. If an expected completion date is set, the entry spans through that date. |
| **Audit due** | The asset’s next audit date. |
| **Expected checkin** | The asset’s expected return date. |
| **Checked out** | The asset’s most recent checkout timestamp. Use the asset’s history to see earlier checkouts. |
| **Asset EOL** | The asset’s end-of-life date. |
| **Warranty expires** | The date calculated from the asset’s purchase date and warranty length. |
| **License expires** and **License terminates** | The license’s expiration and termination dates, respectively. |
| **Employment start** and **Employment end** | The start and end dates on the user’s record. |
| **Pending checkout request** | The dates requested for a checkout. The event leaves the calendar when the request is fulfilled or canceled. |

Date-only entries appear as all-day events. **Checked out** shows the recorded checkout time.

## See what’s coming up from the dashboard

**Today & Up Next** shows up to 10 events for the next seven days, including today. If more events are available, follow the link below the list to open the full calendar.

## If you can’t see an event

1. Check that the calendar is showing the right date and clear any event filters.
2. Open the source record and check that its date is filled in. For a checkout request, check that it’s still pending.
3. Check your access. The sidebar, available filters, and visible events depend on your permissions. If Full Multiple Companies Support is enabled, company restrictions apply to calendar events too.

If dates are still missing after a database restore or direct database changes, a self-hosted administrator can rebuild the calendar from the source records. From your Snipe-IT installation directory, run `php artisan snipeit:reconcile-calendar-events`. Add `--dry-run` to scan the records without writing changes.

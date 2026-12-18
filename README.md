# UVU Sales Club schedule

One page (`index.html`) showing the Sales Club meeting schedule, embedded in Canvas.
Edit it here and every Canvas course that embeds it updates automatically.

## Updating the schedule

Open `index.html` and edit the section marked `EDIT HERE`:

- `SPRING`: one line per meeting. Use `type:"tbd"` for an unconfirmed guest and `type:"off"` for no meeting.
  Add a logo with `logo:"podium"` (any name from `LOGOS`) and a second line with `sub:"..."`.
- `LOGOS`: add a new company as `name: '<img class="lg" style="width:120px" src="IMAGE-URL" alt="Company">'`.
- `FALL`: the past-guests cards.
- `UPDATED`: the date shown at the bottom.

Commit the change on GitHub and Vercel redeploys in about a minute.

The highlighted "NEXT UP" meeting and the faded past meetings change automatically with the date (Mountain time).

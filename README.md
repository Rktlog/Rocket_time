# Rocket Time

Staff rostering and time clock. Employees clock in and out with a GPS check at their site, managers build the roster and approve timesheets, and admins manage people, sites and departments.

Built with React, Vite and Supabase.

## Run it

```
npm install
npm run dev
```

Create `.env.local` in the project root:

```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Other commands: `npm run build`, `npm run lint`.

## Roles

- **Employee:** clock in and out, see the roster, set availability, view timesheets, ask for time off, hand a shift to a colleague.
- **Manager:** everything above, plus roster, staff in their department, approvals, team timesheets, add employees.
- **Admin:** all timesheets, approvals, people and roles, sites and departments, reports.

## Clock rules

- Shifts end at 4:30 PM. A shift still open at 4:35 PM is closed with a clock-out of 4:30 PM and flagged for a manager.
- Shifts that start after 4:30 PM are never auto-closed. The employee clocks out, and a manager is warned after 12 hours.
- Paid hours: 30 minutes unpaid break unless "I did not take a break" is ticked (then +40 minutes). A 20 ft container adds 10 minutes and a 40 ft container adds 20.
- Managers can edit any clock time. An edit needs a reason, is saved in the shift history, and sends the shift back for approval.

The rules live in `src/lib/hours.js` and `src/components/TimeClock.jsx`. A scheduled job in the database (`close_forgotten_shifts`) applies the same rule on the server, so it works even if nobody opens the app.

## Code layout

- `src/App.jsx`: sign-in and routing by role
- `src/components/`: one file per screen, plus `Shell.jsx` (navigation) and the three dashboards
- `src/lib/`: Supabase client, shared styles, date and hours helpers

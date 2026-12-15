![Rent Collection: One month of rent for every unit, with the amount collected, the number of paid units and the late total.](.github/rent-collection.png)

# Rent Collection

An open source rent collection app for small landlords and their tenants, with a monthly rent roll, card payments and autopay, a repair queue with photos and tenant invites. Use the rent collection app as it is, or ask an AI agent such as Claude Code for each change your properties need.

**[Run the rent collection app on your machine](https://elements.dev/apps/rent-collection)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Rent roll.** The landlord sees each month's rent by unit and status: paid, due or late. The totals change when a tenant pays.
- **Card payments.** A tenant pays the month's rent by card from the lease page. A receipt email follows each payment.
- **Autopay.** A tenant saves a card and turns autopay on or off. The daily rent run charges the card on the due date.
- **Rent notices.** A reminder email goes out three days before rent is due and a late notice the day after. The landlord can send both at once from the rent roll.
- **Repair queue.** A tenant files a repair request with photos. The landlord moves the request from New to Scheduled to Done, and both sides add comments.
- **Buildings and invites.** The landlord adds buildings and units, then invites a tenant to a unit by email. The tenant opens the link and sets a password.

## Elements

You continue building the rent collection app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This rent collection app is built with these parts of Elements:

- **Live tables.** Rent charges, repair requests and repair comments change on the landlord's and tenant's open pages when either one changes them.
- **Sign-in and sessions.** Separate landlord and tenant accounts, and the invite link that lets a new tenant set a password.
- **Jobs and cron.** A cron entry starts the daily rent run at 9am. Jobs charge autopay cards and send each invite, notice, receipt and repair update.
- **Email.** The invite, rent reminder, late notice, receipt and repair update emails.
- **RPC functions.** The browser calls server functions directly, such as the one that records a rent payment made outside the app.
- **File uploads.** A tenant attaches photos to a repair request, and the landlord sees them on the request.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.

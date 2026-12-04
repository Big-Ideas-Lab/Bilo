---
name: device-checkout
description: Record a lab device checkout or return in the Device Checkout Log when a user reports borrowing or returning equipment. Gather missing details and confirm the saved entry.
---

# Record a device checkout or return

Use this workflow when a user explicitly reports a checkout or return. A question about availability does not authorize a change. Use the verified Slack display name when the borrower says “I.” Use today's date in America/New_York when the user says “today” or omits the activity date. Ask for missing details together.

## Checkout

Collect the device type or name, model, quantity, serial number if assigned, borrower name, and checkout date. Treat “a device” or “one device” as quantity one. Accept a blank serial number if the borrower confirms there is none or it is unavailable. Include a comment when supplied. Never request or include device credentials.

Call `record_device_activity` with action `checkout`. It writes to the fixed **Device Checkout Log** tab in the configured inventory spreadsheet. Date put back and Password start blank.

## Return

Collect the borrower, device type or name, and return date. A serial number, model, or original checkout date can distinguish matching open rows. Ask for these when needed. Pass any return quantity the user gives so the tool can detect partial returns. Call `record_device_activity` with action `return`. It fills **Date put back** on the matching row, which closes the checkout while retaining history. If the user wants fields cleared or reports a partial return, ask Bill which fields or quantities should change before making those additional edits.

## Confirmation

Confirm only after the tool reports the recorded or previously recorded row. Include the device, activity date, and row link. If the tool is unavailable or the result is uncertain, say so and verify the existing row before retrying.

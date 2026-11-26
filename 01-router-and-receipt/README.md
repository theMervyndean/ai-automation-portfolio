# 01 - Form to Sheet, Gmail and Tracking ID (TS Logistics)

## The problem
A customer fills a form on the TS Logistics site. Without automation, someone
has to copy the details into a sheet, notify the owner, and give the customer
a tracking ID by hand.

## Tools
Website form (Netlify), Make (webhook), Google Sheets, Gmail.

## The flow
Trigger: website form submits JSON to a Make webhook.
Step 1: Make adds a row to the Google Sheet.
Step 2: Make sends the owner a Gmail with the form details.
Step 3: The customer sees a tracking ID on the page straight away.
Step 4: The tracking ID is created on the website and saved in the same
        sheet row, so the page and the sheet match.
        Verified: the ID on the page equals the ID in the sheet.

## Before and after
Before: the first version of this automation did not return the receipt to
the page, showed wrong messages, and did not accept international phone
numbers. Without any automation, each request would be handled by hand
(about __ minutes each: add measured time here).
After: the receipt with the tracking ID appears on the page about 3 seconds
after submitting, the sheet row and the Gmail arrive automatically, and the
form accepts international numbers.

## What broke
### Build history (first version)
- Make did not return the receipt to the page after submission.
- Confirmation messages showed the wrong text.
- The form was not fully built and did not accept phone numbers from other
  countries.
All three are fixed.

### Failure tests on the live site
1. Two forms in a row: different tracking IDs. Pass.
2. Blank email: form refuses to submit and shows an alert. Pass.
3. Very long or unusual text: row saved correctly. Pass.
4. Fast double-click: blocked, because the button waits for the response
   (about 3 seconds). Pass.

### Known weakness
Validation happens only in the browser. Anyone who has the webhook URL could
send data directly to Make and skip those checks.
Next improvement: add a filter in the Make scenario that rejects messages
with an empty email or a missing formType.

## Screenshots
![Make scenario](ai%20-floe.PNG)
![Sheet with a test row](ai-automation%20-sheet.PNG)


# Worked example: turn a service-page visit into a quote inquiry

Fictional business: Cedar Studio, a home-service company. Goal: more reachable, qualified project inquiries, not more button clicks. The team replies by email; it needs service type and postal code to route a lead. All copy and input examples below are fictional.

## Mobile layout

**Request a project quote**

Tell us what you're planning and where the project is. We'll email you about fit and next steps.

| Field | Required? | Why now? | Helper or error text |
|---|---|---|---|
| Email address | Yes | The team replies by email. | Error: Enter an email address like name@example.test. |
| Service you need | Yes | Determines which team handles the request. | Error: Choose the service that best matches your project. |
| Project postal code | Yes | Determines whether the service area is a match. | Helper: Enter the postal code where the work will take place. |
| Project details | Optional | Helps the team prepare a more useful reply. | Helper: A sentence or two is enough. Don't include payment or confidential details. |

**CTA:** Request a quote  
**Accept:** Thanks. We received your request and will email you about next steps.  
**Service error:** We couldn't send your request. Your answers are still here. Please try again.  
**Unknown result:** We can't confirm whether your request went through. Please use the contact option on this page before trying again.

This is a service inquiry, not permission to subscribe the visitor. A separate newsletter checkbox, if added, starts unchecked and is not needed to submit the quote request. Do not claim another contact channel or response deadline without verification.

## QA and test

Check invalid email, keyboard-only use, narrow mobile, no matching service area, duplicate submit after slow response, provider acceptance and correct receipt by the authorized test destination. Add a server-side idempotency key per request without sending that key or any form value to analytics. Track accepted, reachable and qualified leads per eligible visitor. Test making project details optional against the current form only if it was previously required. Decide using qualified leads and time to first reply, not the raw form count.

## Two alternate scenarios

| Scenario | First draft choice | Actual success |
|---|---|---|
| Creator newsletter | Email only, clearly describe what readers will receive. If double opt-in is enabled: “Check your inbox to confirm.” | Recipient confirms, not when the submit button is clicked. |
| Workshop booking | Available session, email and accessibility contact. Use a booking flow that can enforce real capacity. | Booking system confirms a seat; a request or waitlist is not a reservation. |

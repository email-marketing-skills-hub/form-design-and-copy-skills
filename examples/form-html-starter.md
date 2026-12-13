# HTML starter: clearly labeled, offline-only preview

Copy this into a sandbox or static preview. It does not submit or store data. The non-submitting sample button is deliberate; do not use it as the production submission button. In production, connect a real handler only after the owner authorizes the change. Add server-side validation, accessible error states and destination tests.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; form-action 'none'; base-uri 'none'">
  <title>Request a project quote | Offline preview</title>
  <style>
    body { font: 1rem/1.55 system-ui, sans-serif; color: #16273b; background: #f2f8fc; margin: 0; padding: 1rem; }
    main { max-width: 35rem; margin: 1rem auto; background: #fff; padding: clamp(1rem, 4vw, 2rem); border: 1px solid #d7e2e9; border-radius: 1rem; }
    form { display: grid; gap: 1rem; }
    label { display: block; font-weight: 650; }
    small { display: block; }
    input, select, textarea, button { box-sizing: border-box; width: 100%; font: inherit; min-height: 2.75rem; border: 1px solid #62788a; border-radius: .45rem; padding: .6rem .75rem; }
    button { background: #124d5b; color: white; font-weight: 700; }
    :focus-visible { outline: 3px solid #155a97; outline-offset: 3px; }
  </style>
</head>
<body>
  <main>
    <h1>Request a project quote</h1>
    <p>Tell us what you're planning. We'll email you about fit and next steps.</p>
    <p id="preview">Offline preview. This form doesn't send or save anything.</p>
    <form method="post" aria-describedby="preview">
      <div>
        <label for="email">Email address (required)</label>
        <small id="email-help">This is where we'll reply.</small>
        <input id="email" name="email" type="email" autocomplete="email" required aria-describedby="email-help">
      </div>
      <div>
        <label for="service">Service you need (required)</label>
        <select id="service" name="service" required>
          <option value="">Choose a service</option>
          <option value="repair">Repair</option>
          <option value="installation">Installation</option>
        </select>
      </div>
      <div>
        <label for="postal">Project postal code (required)</label>
        <small id="postal-help">Enter the postal code where the work will take place.</small>
        <input id="postal" name="postal" type="text" autocomplete="postal-code" required aria-describedby="postal-help">
      </div>
      <div>
        <label for="details">Project details (optional)</label>
        <small id="details-help">A sentence or two is enough. Don't include confidential details.</small>
        <textarea id="details" name="details" rows="3" aria-describedby="details-help"></textarea>
      </div>
      <button type="button">Request a quote (preview only)</button>
    </form>
  </main>
</body>
</html>
```

For a real form, show errors only when warranted. Associate an inline error with the field via `aria-describedby` and set `aria-invalid` while it is invalid; remove it when corrected. Give a concise error summary for unsuccessful submission and guide focus appropriately. A confirmed acceptance message can be announced using an appropriate status region. Render the corresponding state only after the server responds.

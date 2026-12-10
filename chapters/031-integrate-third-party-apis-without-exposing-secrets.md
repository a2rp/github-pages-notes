# Integrate Third-Party APIs Without Exposing Secrets

## Learning goals

Call public APIs from browser code safely, recognize when a private key requires a backend, and handle errors and rate limits.

## Browser code is public

A Pages site downloads its HTML and JavaScript to visitors. Anyone can inspect the source and network requests. If you place a private API key in client-side JavaScript, a build variable, or a generated file, the key becomes public.

Some services issue public client identifiers intended for browser use. These keys may still need domain restrictions, quotas, and minimal privileges. Read the provider's security documentation; do not assume a key is safe just because its name says API key.

## Call a public API

A browser can request data that the API intentionally exposes without a secret:

~~~javascript
async function loadData() {
  const response = await fetch("https://api.example.com/public-items");

  if (!response.ok) {
    throw new Error("The service returned an error");
  }

  return response.json();
}
~~~

Handle network failures, non-success status codes, and rate limits in the UI. The browser can make requests only if the API allows cross-origin browser access. CORS is a browser policy, not a way to hide a key.

## When a secret is required

Use a server-side backend or a trusted serverless function to store and use private credentials. The static site calls your backend; the backend validates the request and talks to the provider. Restrict endpoints, validate input, rate-limit requests, and avoid turning a proxy into an open relay.

Build-time environment variables do not make secrets safe if their values are inserted into the final public bundle. Only values that are deliberately public should be compiled into a static site.

## Exercises

1. Can visitors inspect JavaScript bundled into a Pages site?
2. Does CORS protect a secret key?
3. What should handle a private credential?
4. Name two controls for a backend endpoint used by a static site.

## Challenge

Create a mock page that fetches a public sample endpoint and displays loading, success, and error states. Then draw the architecture needed to use a private provider key without putting it in the browser bundle.

## Answers

1. Yes. Browser-delivered source and network requests are visible.
2. No. CORS controls browser cross-origin access; it does not hide credentials.
3. A server-side backend or a properly secured serverless function.
4. Validate inputs, restrict permissions, rate-limit, authenticate where needed, and log safely.
5. The demo can call a public API directly; private keys belong only in a server-side service that validates and limits requests.

## Further reading

- [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [GitHub Pages documentation](https://docs.github.com/en/pages)

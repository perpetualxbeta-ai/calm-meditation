# Calm breathing

A minimalist breathing app: one circle that grows as you breathe in and shrinks as you breathe out,
and a gratitude screen with one prompt a day and your past entries.
An installable, offline web app for Android Chrome, hosted on Cloudflare.

```sh
npm run dev      # try it on this computer
npm run deploy   # publish it to Cloudflare
```

There is no build step. The whole app is `public/index.html`; rhythms, lengths and gratitude prompts are at the top of its script.

The address is public, but sessions and gratitude entries are saved only on the phone, in
that browser. Clearing the browser's data for this address deletes them. **Copy all** on the gratitude screen
copies every entry, to paste somewhere safe. Renaming the project in
`wrangler.jsonc` changes the address, which means installing again and starting a new history.

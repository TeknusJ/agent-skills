# Job Posting Liveness Verification

## Verify on the employer own site before you build

- Verify each job posting on the employer own careers page before you build an application pack for it.

- Read the posting title, location, posted date, requisition number when shown, and the apply link from that page, and record the date and time you checked it.

- Treat search results, job boards, aggregators, and mirrors as leads only, and never treat a lead as proof that a posting is live.

- Build the pack only for postings the employer own page confirms as open, and keep unverified postings out of the send queue.

## Treat a blocked read as unverified

- Treat a Cloudflare block, robot check, sign-in wall, error page, or wrong posting as unverified, and never report the posting as live from such a read.

- Treat corroboration from two board mirrors as still unverified when no direct read of the employer own page exists, and label the posting mirrors only.

- Put a mirrors only posting last in any send order, and warn that applying through a mirror carries its own risk.

## Mark dead postings do not send

- Mark a posting dead and do not send when the employer own page removes it, closes it, returns an error for it, or no longer lists it.

- Reverify a posting on the employer own page close to the send time when days have passed since the first check, because postings close without notice.

- Keep the dead list with the check date beside each entry, so a later round does not rebuild a pack for a posting already found dead.



- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Prefer a live posting on the employer own site over a mirrors only posting with a similar title.

- Recheck the send queue the morning of a send batch, and drop any posting that has closed since the pack was built.

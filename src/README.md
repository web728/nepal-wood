# Nepal Wood: visitor registration update

Five complete replacement files reconstructed from the source supplied in chat. Copy each file over the corresponding existing project file (actual component and app directory locations may vary). Do not copy this folder as a new project.

- forms/VisitorForm.tsx: replaces the existing VisitorForm.tsx.
- api/forms/[form]/route.ts: replaces the existing POST API route, normally under app/ or src/app/.
- lib/db.ts, lib/leads.ts, lib/lead-content.ts: replace the corresponding lib files.

Leave useLeadForm.ts, forms.ts, lead-delivery.ts, sheets.ts, next.config.ts, and all other forms unchanged.

## Deployment / MongoDB migration (one time)

1. Back up the current source and database; use a short maintenance window so visitor submissions are paused during migration/deployment.
2. In Atlas Cluster0 > nepalwood > visitor_registrations > Indexes, confirm the existing email_1 index is unique. Keep _id_, token_1, badgeId_1, and createdAt_-1.
3. Drop ONLY the email_1 unique index. Create a regular ascending index on email with Unique disabled, named email_1. This does not delete any documents. Alternatively use these mongosh commands after verifying the cluster and database:

```js
use nepalwood
db.visitor_registrations.getIndexes()
db.visitor_registrations.dropIndex("email_1") // only after verifying it is the unique email index
db.visitor_registrations.createIndex({ email: 1 }, { name: "email_1" })
db.visitor_registrations.getIndexes()
```

4. Deploy all five files together. Do not run the old create-indexes script with the old db.ts.
5. Confirm email_1 is Ready and NOT unique, with the other four indexes unchanged. Resume visitor submissions.
6. Test two visitor submissions with the same authorized test email and phone, each with fresh CAPTCHA, via /wv and /ev. Confirm the same success message, two separate documents with distinct _id values, and two separate rows with different Lead IDs in column U. Check Ad Source in V and delivery status. Test an exhibitor form too. Do not mistake a success response for completed background sheet delivery: inspect deliveries.sheet.status and the sheet itself.

## Behavior / compatibility

Badge IDs and tokens are still generated privately to keep existing check-in/admin integrations and unique indexes compatible. No new visitor badge URL is returned by the form API, no badge redirect or badge information is shown in the visitor success UI, and new sheet rows and emails omit badge details. Existing badge URLs, historical rows and sent emails are not changed. Public copy elsewhere on the site was not supplied, so check it for old badge promises.

Every accepted repeat registration creates a new record and separate sheet delivery, and counts as another visitor conversion event. Existing rate limiting, CAPTCHA and submission-in-flight protection remain. Sheet deduplication uses MongoDB Lead ID, not email. Delivery uses the existing asynchronous retry mechanism and is not guaranteed to have finished when success appears. Source attribution logic is unchanged; it still needs live testing.

If rolling back after accepting repeat registrations, do not recreate a unique email index without a separately reviewed data migration: repeated emails will conflict. Do not delete registrations to restore uniqueness.

No production access, deployment, real database, Sheets or mail tests were performed. Full project dependencies and repository were not provided.

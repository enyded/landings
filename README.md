# Application policy site

Public repository: `https://github.com/enyded/landings.git`

This standalone repository publishes policy pages for Apps Net Manager and future projects from
`site/`. The workflow at `.github/workflows/publish-pages.yml` uploads only that directory. Each app
must keep its documents under a stable, app-specific path.

## Required before publication

1. Confirm that `REACCEPT` exactly matches the developer or entity shown on the Google Play store
   listing.
2. Keep `support@re-accept.com` monitored for privacy and account-deletion requests.
3. Implement and verify the in-app `Settings > Account & Privacy > Delete account` path before an
   app build creates anonymous accounts. The app must also show or securely pass an account reference
   that support can use when a user requests deletion after uninstalling.
4. Reconcile the policy with the exact release build and Play Data safety answers. Remove disclosures
   for SDKs or services that are not shipped, and add any collection performed by new SDKs.
5. Add a Privacy Policy link inside the app before release.
6. Have the final wording reviewed for the countries where the app is distributed. This repository
   draft is product documentation, not legal advice.

Find unresolved publication markers with:

```powershell
rg -n "DEVELOPER_NAME|CONTACT_EMAIL|Publication draft" site
```

## Publish with GitHub Pages

1. Add the public GitHub remote and push the default branch.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, select **GitHub Actions** as the source.
4. Run the `Publish GitHub Pages` workflow, or push a change under `site/`.
5. Verify that the site is public over HTTPS and works without signing in.

Apps Net Manager URLs:

- Policy center: `https://enyded.github.io/landings/apps-net-manager/`
- Privacy Policy: `https://enyded.github.io/landings/apps-net-manager/privacy/`
- Account deletion: `https://enyded.github.io/landings/apps-net-manager/data-deletion/`

The pages use relative navigation links so repository-path hosting remains portable. Add a new
top-level directory under `site/` and a root-index card for each future project.

## Play Console follow-up

- Enter the `/privacy/` URL in the app's Privacy policy field.
- If anonymous accounts are enabled, enter the `/data-deletion/` URL in the account-deletion web
  resource field.
- Ensure the Data safety form matches package inventory access, optional Usage Access, Firebase,
  Billing, backend verification, analytics, advertising, and every SDK in the release artifact.
- Complete the `QUERY_ALL_PACKAGES` declaration for the per-app firewall use case.
- Keep the policy page active, globally accessible, non-editable by visitors, and available as HTML
  rather than a PDF.

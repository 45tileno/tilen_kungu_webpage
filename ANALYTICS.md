# Analytics integration guide

This project already emits analytics events from `app.js` and includes a standalone reporting scaffold in [`analytics-dashboard-template.html`](analytics-dashboard-template.html). The site does **not** currently contain a provider measurement ID or an analytics vendor account, so this guide explains how to connect the existing event bridge to the provider you choose.

## Events already implemented

The browser calls `trackEvent(name, params)` for the following events:

| Event | When it fires | Parameters | Do not add |
| --- | --- | --- | --- |
| `consultation_form_submitted` | A consultation form passes client-side validation and prepares the secure contact form | `focus_area`, `timeline`, `page_path` | Name, email, project details |
| `contact_form_submitted` | The authenticated `/api/contact` request succeeds | `form_type`, `page_path` | Name, email, subject, message |
| `workflow_card_interaction` | A visitor clicks one of the four “How I Work” cards | `step`, `page_path` | Free-text content or identifiers |

The consultation event represents **consultation intent/preparation**. The secure-send event represents the completed authenticated send. The dashboard calculates the send-through rate from those two events.

## Existing event bridge

`app.js` does three things for every event:

1. Calls `window.gtag('event', name, params)` when a `gtag` function is available.
2. Pushes `{ event: name, ...params }` into `window.dataLayer`.
3. Dispatches a browser `analytics:event` `CustomEvent` for provider-neutral integrations.

This means the application event code does not need to change when adding GA4 or Google Tag Manager. Add the provider bootstrap once, then configure the provider to consume these events.

## Option A: Google Analytics 4 direct integration

Use this when you have a GA4 Measurement ID such as `G-XXXXXXXXXX` and do not need Google Tag Manager.

### 1. Add the GA4 bootstrap to `index.html`

Place this in the `<head>` before the existing deferred `app.js` script. Replace the placeholder with the real Measurement ID from the GA4 web data stream.

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX', {
    anonymize_ip: true,
    send_page_view: true
  });
</script>
```

The existing `trackEvent` function will detect `window.gtag` and forward the three application events to GA4 automatically.

### 2. Register useful custom dimensions

In GA4, create event-scoped custom dimensions for the low-cardinality parameters that you want to report:

- `focus_area`
- `timeline`
- `form_type`
- `step`

Do not register or send a custom dimension for names, email addresses, project descriptions, session IDs, or contact-message text.

### 3. Build the GA4 exploration

Create an Exploration or Looker Studio data source with these metrics:

- Consultation intent: event count where `event_name = consultation_form_submitted`
- Secure consultation sends: event count where `event_name = contact_form_submitted` and `form_type = consultation`
- Send-through rate: secure consultation sends divided by consultation intent
- Workflow engagement: event count where `event_name = workflow_card_interaction`, grouped by `step`

The local dashboard template mirrors these definitions so the numbers remain consistent across reports.

## Option B: Google Tag Manager / dataLayer integration

Use this when the team manages tags centrally through a GTM Web container.

### 1. Use the consent-gated loader

Use the consent-gated loader already integrated in `app.js`; do not add a static GTM `<script>` or `<noscript>` snippet, because that could load analytics before the visitor makes a choice. Set the approved container ID in the homepage `data-gtm-container-id` attribute as described in [Consent-gated GTM integration now included](#consent-gated-gtm-integration-now-included).

The existing application code already initializes `window.dataLayer` and pushes events in this shape:

```js
{
  event: 'consultation_form_submitted',
  focus_area: 'Website or web application',
  timeline: 'Within the next month',
  page_path: '/'
}
```

### 2. Create GTM variables

Create Data Layer Variables for:

- `focus_area`
- `timeline`
- `form_type`
- `step`
- `page_path`

### 3. Create custom-event triggers

Create one Custom Event trigger per application event:

- `consultation_form_submitted`
- `contact_form_submitted`
- `workflow_card_interaction`

### 4. Create the GA4 Event tags

For each trigger, create a GA4 Event tag using the same event name. Pass only the approved low-cardinality parameters listed above. Test in GTM Preview and GA4 DebugView before publishing the container.

## Provider-neutral integration

If the chosen provider does not use `gtag` or `dataLayer`, subscribe to the custom browser event after `app.js` loads:

```js
window.addEventListener('analytics:event', event => {
  const { name, params } = event.detail;
  // Adapt to the provider SDK here.
  provider.track(name, params);
});
```

Keep the provider adapter outside the form and workflow business logic. The adapter must reject or strip personal fields before forwarding data.

## Connecting the dashboard template

The dashboard template uses this input contract:

```js
window.analyticsDashboardData = {
  events: [
    {
      name: 'workflow_card_interaction',
      timestamp: '2026-12-03T09:10:00Z',
      params: {
        step: 'weekly-updates',
        page_path: '/'
      }
    }
  ]
};
```

To connect a provider export:

1. Export event rows from GA4, BigQuery, the provider API, or the approved reporting warehouse.
2. Map each row to `name`, ISO `timestamp`, and a `params` object.
3. Replace the sample `window.analyticsDashboardData.events` array in `analytics-dashboard-template.html` with the transformed data, or generate the page from the same schema.
4. Keep the event names and parameter names unchanged so the KPI and funnel calculations remain valid.

For a live dashboard, do not expose provider credentials or API tokens in this static HTML file. Fetch data through an authenticated server-side route or generate the dashboard privately from an approved reporting environment.

## Validation checklist

### Browser checks

Open the site with DevTools and run:

```js
window.dataLayer.filter(item => item.event === 'workflow_card_interaction')
```

Then submit a test consultation with non-real data and confirm that the following appear in the data layer:

```js
window.dataLayer.filter(item => [
  'consultation_form_submitted',
  'contact_form_submitted'
].includes(item.event))
```

For the provider-neutral hook:

```js
window.addEventListener('analytics:event', event => console.log(event.detail));
```

### Provider checks

- GA4: use DebugView and confirm the event names and dimensions.
- GTM: use Preview mode, confirm the Custom Event trigger, then verify the GA4 tag fires.
- Production: test one valid consultation intent, one successful authenticated send, and one workflow-card click.
- Confirm that validation failures do not create consultation events.
- Confirm that failed API requests do not create `contact_form_submitted` events.

## Privacy and consent requirements

- Do not send names, email addresses, project details, contact-message text, session IDs, or authentication state to analytics.
- If the deployment uses a consent-management platform, load or enable the provider only after the visitor grants the required analytics consent.
- Keep the dashboard template marked `noindex`; it contains sample data and is a reporting scaffold, not a public analytics product.
- Use provider retention, access-control, and deletion settings appropriate for the business and applicable law.
- Treat `focus_area`, `timeline`, `form_type`, and `step` as reporting dimensions, not user identifiers.

## Deployment notes

The provider measurement ID, GTM container ID, or provider credentials should be supplied by the analytics owner through the deployment configuration or a reviewed code change. Never commit secret API keys to this repository. After adding the provider bootstrap, run the normal JavaScript checks and verify the production response before publishing the configuration.

## Consent-gated GTM integration now included

The homepage now starts with analytics disabled. It stores the visitor’s choice under the local-storage key `tilenAnalyticsConsent` and loads GTM only after the visitor chooses **Accept analytics**. Choosing **Reject analytics** keeps essential site functions available but prevents analytics events from being forwarded. The footer’s **Privacy settings** control reopens the choice.

The implementation also initializes Google Consent Mode with `analytics_storage`, `ad_storage`, `ad_user_data`, and `ad_personalization` set to `denied`. Accepting analytics updates only `analytics_storage` to `granted`; advertising storage and advertising personalization remain denied. Rejecting or withdrawing consent sends a denied update, removes the dynamic GTM script, clears common analytics cookies, and blocks future application events.

To connect the live container, replace the empty value in the homepage root element:

```html
<html lang="en" data-gtm-container-id="GTM-XXXXXXX">
```

Do not add the GTM snippet separately when using this loader. The loader creates the GTM start event and script only after consent. If the container ID remains empty, no provider script is loaded and the site remains in provider-unconfigured mode.

This implementation follows the practical pattern described by the [ICO cookies guidance](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/cookies-and-similar-technologies/): explain optional analytics, obtain a clear positive choice before non-essential storage/access, and keep essential functions available. The [ICO consent-mechanism guidance](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/how-do-we-manage-consent-in-practice/) also emphasizes equally easy accept/reject choices, granular controls where needed, and an easy way to withdraw consent. Review the final implementation with the applicable local adviser; this code and policy are templates, not legal advice.

## Importing the GTM JSON template

The file [`gtm-container-template.json`](gtm-container-template.json) contains three Custom Event triggers, six data-layer variables, and three GA4 event tags. It is intentionally parameterized with `ACCOUNT_ID`, `CONTAINER_ID`, `GTM-XXXXXXX`, and `G-XXXXXXXXXX` placeholders.

Before importing:

1. Create or open the destination web container and record its GTM container ID.
2. Open the JSON file and replace the placeholder account/container identifiers and the GA4 Measurement ID with the values for the approved analytics property.
3. In GTM, use **Admin → Import Container**, select the JSON file, and choose a new workspace or an existing workspace. Google documents the import and merge/overwrite choices in [Container export and import](https://support.google.com/tagmanager/answer/6106997?hl=en).
4. Prefer **Merge** into a new workspace for the first review. Do not overwrite an existing production workspace without reviewing the import preview.
5. Confirm the imported tag names, Custom Event triggers, data-layer variables, and GA4 Measurement ID. Publish only after Preview mode and GA4 DebugView checks pass.
6. Replace the homepage `data-gtm-container-id` value with the approved container ID and deploy the site.

The JSON template assumes the site’s consent gate controls whether GTM is loaded. If your organization uses a separate CMP, keep the loader disabled until that CMP reports analytics consent and map its withdrawal behavior to the same `tilenAnalyticsConsent` decision.

## Testing GTM Preview and GA4 DebugView

Use a test browser window and non-real form data. The site does not load GTM until the visitor selects **Accept analytics** in the consent banner. If analytics is rejected or consent has not been granted, no GTM or GA4 events should appear; this is expected behavior.

### 1. Start GTM Preview mode

1. Sign in to [Google Tag Manager](https://tagmanager.google.com/) and open the web container.
2. Open the workspace containing the imported tags and triggers.
3. Click **Preview**.
4. Enter `https://kungutech.vercel.app/` and click **Connect**. Keep the debug parameter enabled unless it breaks the page.
5. In the previewed site, click **Accept analytics**. Confirm that Tag Assistant reports the container as connected.
6. Return to Tag Assistant and inspect the event timeline, tags, triggers, and variables. Google’s official instructions are in [Preview and debug containers](https://support.google.com/tagmanager/answer/6107056?hl=en).

### 2. Test the three site events

In the previewed site, perform these actions one at a time:

- Click each “How I Work” card. Confirm `workflow_card_interaction` appears and that `step` and `page_path` have values.
- Complete the consultation form with test data. Confirm `consultation_form_submitted` appears with `focus_area`, `timeline`, and `page_path`.
- Complete the authenticated contact send with test data. Confirm `contact_form_submitted` appears with `form_type` and `page_path` only after the API request succeeds.

For each event, confirm that the matching Custom Event trigger fires the matching GA4 Event tag. Open the tag details and verify that the Measurement ID is the real `G-...` value, not `G-XXXXXXXXXX`. Also confirm that names, email addresses, project details, and message text are not sent as analytics parameters.

### 3. Check GA4 DebugView

1. Open the same GA4 property connected to the imported GTM tags.
2. Go to **Admin → Data display → DebugView**.
3. Use the device selector if more than one test device is active.
4. Re-run the three actions above. Events should appear in the Seconds stream shortly after they fire.
5. Select each event to inspect its parameters. Confirm the event names and low-cardinality parameters match the application schema.

Google states that Tag Assistant or GTM Preview enables debug mode for the personal test device, and that privacy controls or missing analytics consent can prevent events from appearing in DebugView. See [Monitor events in DebugView](https://support.google.com/analytics/answer/7201382?hl=en).

### 4. Consent and failure tests

- Reload in a clean or private window and do not choose Accept. GTM should not load and DebugView should remain empty.
- Choose **Reject analytics**, then click a workflow card. No GA4 tag should fire.
- Choose **Accept analytics**, verify events, then use the footer’s **Privacy settings** control to reject analytics. Future events should stop and the dynamic GTM script should be removed.
- Submit an invalid consultation form. It should not create `consultation_form_submitted`.
- Cause a failed contact API request. It should not create `contact_form_submitted`.

### 5. If Preview does not connect

Check that the real GTM container ID is present in `index.html`, that the container has been imported into the correct workspace, and that the site is deployed with the change. Temporarily disable ad blockers for the test domain. If the debug URL disrupts the page, reconnect with **Include debug signal in the URL** disabled. Google’s troubleshooting guidance is in [Troubleshoot with Tag Assistant](https://support.google.com/tagmanager/answer/10039345?hl=en).

Do not treat a successful Preview or DebugView test as a substitute for reviewing consent, privacy copy, data retention, and production access controls before publishing.

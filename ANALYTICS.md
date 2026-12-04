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

### 1. Install the GTM container snippet

Add the official GTM `<script>` snippet to the `<head>` and the official `<noscript>` iframe immediately after the opening `<body>` tag. Replace `GTM-XXXXXXX` with the container ID supplied by the analytics owner. Use the exact snippet from the GTM workspace because the container configuration is account-specific.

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

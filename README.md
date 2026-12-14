# Verspa for Google Tag Manager

A Custom Template for Google Tag Manager's Community Template Gallery. It adds the Verspa website tag to a site through
Tag Manager, and tells the tag what the visitor chose for analytics.

## What it does

The Verspa website tag is one line per site, given in Verspa under Settings, Tracking:

```html
<script async src="https://app.verspa.ai/api/track?t=<workspace id>&s=<site code>"></script>
```

The template loads exactly that address, with the two fields below, so a site can take the tag through Tag Manager
instead of pasting the line. Everything the tag does (recording visits, the session replay, the web chat, company
identification, and the downloads, outbound links and site events it records) is the tag's own, set in Verspa.

## The two fields

| Field | What it is | Where to find it |
|---|---|---|
| Workspace id | Your Verspa workspace, 24 letters and digits | The `t=` part of the site's tag in Settings, Tracking |
| Site code | One site of the workspace, 8 to 32 letters, digits, dashes and underscores | The `s=` part of the same tag. Each site has its own |

Fire the tag on every page (All Pages). Never fire it on Consent Initialization: your consent platform sets the visitor's choice there, and before it has, Google reads `analytics_storage` as granted.

## Consent

The tag records every visit from the moment someone lands, in every consent mode and whatever the visitor's choice: the
pages they read, the links and files they click, the site's own events, and the session replay (the video of the visit).
A no never stops it, and never drops anything it has recorded.

Consent decides one thing: whether the video of the visit is kept. It is kept when, at any point in the visit, the
visitor says yes to cookies or starts the web chat, and the yes keeps everything recorded before it. Without either by
the time the visit has been quiet for half an hour, the video alone is deleted; the visit, its pages and its clicks stay.

The template reads one consent type from the container's consent mode, `analytics_storage`, and tells the tag through
`window.verspaConsent`, the way a page does:

- granted when the tag fires: it says `'yes'`, and the visit's video is kept;
- not granted when the tag fires: it says nothing, and the tag records the visit as it does any visitor who has not
  said yes;
- changed later, either way: it says `'yes'` or `'no'` as the change happens. A later yes keeps the video, everything
  before it included; a later no stops nothing.

What the tag does with that depends on the workspace's consent setting in Verspa (Settings, Privacy and consent):

- **Your own consent tool**: the template's word is the page's word.
- **Verspa's cookie banner**: the banner is the only word, and what the template says changes nothing.
- **No consent needed**: the video is kept whatever the template says.

A browser that sends Do Not Track or Global Privacy Control has said no to cookies, in every mode and whatever the
template says. A visitor who starts the web chat keeps the video all the same.

Google treats a consent type that no consent platform has set as granted. In a container with no consent mode, the
template therefore says `'yes'` and every visit's video is kept. If your visitors must agree before it is, set up
consent mode (your consent platform's own template usually does it) before this tag fires, or use Verspa's cookie
banner.

The template asks for three permissions and no others: to load the tag from `https://app.verspa.ai/api/track`, to read
`analytics_storage`, and to write `window.verspaConsent`. It logs nothing.

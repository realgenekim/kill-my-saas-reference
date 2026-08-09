# Kill My SaaS — organized reference for swyx's contest

**Kill My SaaS** is a remote hackathon run by [swyx](https://x.com/swyx) (AI.Engineer /
latent.space): build an open-source replacement for
[Sessionboard](https://www.sessionboard.com/), the speaker- and content-management
SaaS the [AI.Engineer](https://www.ai.engineer/) conference team currently pays
more than $40k a year for. Participants build and keep their own open-source
clone; the AI.Engineer team (not swyx) independently evaluates submissions, and
the winner gets **$10,000 cash** plus a walkthrough/interview writeup on
latent.space. Valid submissions can request reimbursement of up to $500 in token
costs.

Everything you need lives in swyx's materials: the
[competition brief](https://docs.google.com/document/d/1rBHJtiNKHv4i43tdf2Rm0sDEYuIcajhmAPoBKR_Az-A/)
(mirrored in this repo as [brief.md](brief.md)), his
[walkthrough video](https://youtu.be/vUuK4Knl7oc)
(transcribed in [video-walkthrough.md](video-walkthrough.md)), 40 Sessionboard
screenshots (organized below), and his ongoing Q&A in the
[contest Discord](https://discord.gg/XYXaapF4q) (collected in
[swyx-clarifications.md](swyx-clarifications.md)). This repo simply organizes
those materials for participants — see [ATTRIBUTION.md](ATTRIBUTION.md).

## Deadlines

- **Submissions due: Wednesday, August 12, 10PM PT.**
- swyx will post follow-up videos Saturday and Sunday clarifying requirements
  based on feedback — **after Sunday's video, requirements FREEZE** (no more
  additions), so you can polish with certainty.
- Questions go to the [Discord](https://discord.gg/XYXaapF4q); swyx's
  spec-bearing answers so far are collected in
  [swyx-clarifications.md](swyx-clarifications.md).

## The required features (verbatim from the brief)

Primary features swyx is looking for from "an open source clone that YOU make
(and keep)":

1. **Custom call-for-speakers submission forms** with conditional logic and category-based routing
2. **Self-service speaker portal** for bios, headshots, slides, and supporting documents
3. **Automated, templated speaker communications**, including reminders and calendar invites delivered directly to each speaker's own calendar (Gmail, Outlook, iCal)
4. **Submission evaluation and scoring workflows**, ~~including optional AI-assisted review across multiple rounds~~
5. **Drag-and-drop schedule and agenda building**, with automatic conflict detection across rooms and tracks, viewable by list, day, week, track, or room
6. **Real-time dashboard** showing which speakers still have outstanding onboarding tasks

Struck from the original list (crossed out by swyx in the brief):

7. ~~Native, one-way integration with Accelevents (our existing registration platform) to eliminate manual data in re-entry~~
8. ~~Resource and wiki pages within the speaker portal, including HTML embed support for existing reference material~~
9. ~~Embeddable, mobile-friendly speaker gallery and schedule itinerary we can post to our website~~

And the framing: "Cloning the exact design is not a requirement; the point is to
make a good-enough open source alternative that we never have to pay for this
closed source SaaS if we can help it."

## Rules and prizes (summary — see [brief.md](brief.md) for the full text)

- **Submit by Wed Aug 12, 10PM PT**: fill out the submission form (sent out via
  Discord), an open-source repo with your code, and a deployed site the AIE team
  can test against the walkthrough.
- **Winner**: passes independent AIE-team evaluation; tiebreaker goes to
  subjective product judgment calls they would actually use/buy. $10,000 cash +
  latent.space writeup/interview.
- **Token reimbursement**: up to $500 for valid submitted attempts (proof
  required; includes codex pro / claude max subscriptions).
- **Tech stack**: your choice of agents, languages, frameworks. Bonus points:
  Cloudflare infra (mild), Airtable persistence, speed/performance, an API.
  Very teeny bonus for hosting on [Forge](https://forge.smol.ai/) instead of
  GitHub.

## Screenshot gallery

All 40 Sessionboard screenshots from the brief, grouped the way the brief groups
them. Click any thumbnail for the full-resolution screenshot.

### Context

| | |
|---|---|
| [![Sessionboard marketing site](thumbnails/00-sessionboard-marketing-site.png)](screenshots/00-sessionboard-marketing-site.png) | **Sessionboard's public marketing site** — the product-line menu, cited in the brief for the ">$40k a year" price point. |

### Basic event config

| | |
|---|---|
| [![Settings hub](thumbnails/01-event-config-settings-hub.png)](screenshots/01-event-config-settings-hub.png) | **Event Settings hub** — the settings landing page with its list of sections. |
| [![Event details](thumbnails/01-event-config-event-details.png)](screenshots/01-event-config-event-details.png) | **Event Settings → Event Details** — name, slug, type, website, location, timezone, start/end dates, theme. |
| [![Exhibitors and sponsors](thumbnails/01-event-config-exhibitors-sponsors.png)](screenshots/01-event-config-exhibitors-sponsors.png) | **Exhibitors/sponsors settings** — sponsor entries with image uploads. |

### Program → Submission Forms → Create

| | |
|---|---|
| [![Forms list](thumbnails/02-form-builder-forms-list.png)](screenshots/02-form-builder-forms-list.png) | **Submission Forms list** — existing forms with copy-link and management actions. |
| [![Setup steps](thumbnails/02-form-builder-setup-steps.png)](screenshots/02-form-builder-setup-steps.png) | **Form creation** — first step of the multi-step form setup. |
| [![Welcome screen](thumbnails/02-form-builder-welcome-screen.png)](screenshots/02-form-builder-welcome-screen.png) | **Welcome screen editor** — form naming fields plus a rich-text intro for submitters. |
| [![Abstract section](thumbnails/02-form-builder-abstract-section.png)](screenshots/02-form-builder-abstract-section.png) | **Abstract section** — adding fields to the abstract portion of the form. |
| [![Abstract field list](thumbnails/02-form-builder-abstract-field-list.png)](screenshots/02-form-builder-abstract-field-list.png) | **Abstract field list** — field rows with drag-reorder, required and locked flags. |
| [![Participant roles](thumbnails/02-form-builder-participant-roles.png)](screenshots/02-form-builder-participant-roles.png) | **Participant roles** — role types with min/max counts per submission. |
| [![Participant fields](thumbnails/02-form-builder-participant-fields.png)](screenshots/02-form-builder-participant-fields.png) | **Participant fields** — name, email, biography, and other per-person fields. |
| [![Payments](thumbnails/02-form-builder-payments.png)](screenshots/02-form-builder-payments.png) | **Payments step** — swyx marked this NOT NEEDED. |
| [![Close date and limits](thumbnails/02-form-builder-close-date-limits.png)](screenshots/02-form-builder-close-date-limits.png) | **Close date & limits** — submission close date, reminder email, submission limit, draft settings. |
| [![Success page](thumbnails/02-form-builder-success-page.png)](screenshots/02-form-builder-success-page.png) | **Success page & character limits** — post-submit message plus combined character limits across fields. |
| [![Notifications](thumbnails/02-form-builder-notifications.png)](screenshots/02-form-builder-notifications.png) | **Notifications** — confirmation/notification email settings for the form. |

### Public CFP page

The live sandbox: <https://appv2.sessionboard.com/submit/ai-engineer-sandbox-event/b7d4d7cd-3012-45c2-9c08-a8ee9185182f>

| | |
|---|---|
| [![Public CFP page](thumbnails/03-public-cfp-submission-page.png)](screenshots/03-public-cfp-submission-page.png) | **The public call-for-speakers page** — the multi-step submission flow a speaker sees. |

### Speaker portal after submission

| | |
|---|---|
| [![Portal home](thumbnails/04-speaker-portal-home.png)](screenshots/04-speaker-portal-home.png) | **Speaker portal home** — the speaker's view of their submissions, status, and tasks. |
| [![Portal profile](thumbnails/04-speaker-portal-profile.png)](screenshots/04-speaker-portal-profile.png) | **Speaker portal profile** — bio, headshot, pronouns, and social links the speaker self-manages. |

### Program → Abstracts

| | |
|---|---|
| [![Abstracts board](thumbnails/05-abstracts-review-board.png)](screenshots/05-abstracts-review-board.png) | **Abstracts board** — the submissions grid with status tabs and a ratings column. |
| [![Status editor](thumbnails/05-abstracts-review-status-editor.png)](screenshots/05-abstracts-review-status-editor.png) | **Inline status editor** — changing a submission's status directly from the grid. |
| [![Column chooser](thumbnails/05-abstracts-review-column-chooser.png)](screenshots/05-abstracts-review-column-chooser.png) | **Column chooser** — picking which fields show as columns on the abstracts grid. |
| [![Import/export](thumbnails/05-abstracts-review-import-export.png)](screenshots/05-abstracts-review-import-export.png) | **Options menu** — import, CSV/XLSX export, and a download-files bundle. |
| [![Add abstract](thumbnails/05-abstracts-review-add-abstract.png)](screenshots/05-abstracts-review-add-abstract.png) | **Add-abstract drawer** — manually entering a submission from the admin side. |

### Program → Agenda

| | |
|---|---|
| [![Agenda views](thumbnails/06-agenda-calendar-views.png)](screenshots/06-agenda-calendar-views.png) | **Agenda builder** — schedule with List/Day/Week/Month/Rooms/Conflicts views. |

### Portal → Tasks

"For speakers to complete after admission."

| | |
|---|---|
| [![Tasks admin](thumbnails/07-portal-tasks-admin.png)](screenshots/07-portal-tasks-admin.png) | **Tasks admin** — defining tasks by contact type or submission type. |

### Portal → Forms

"For speakers to fill out a form in a Task."

| | |
|---|---|
| [![Portal forms list](thumbnails/08-portal-forms-list.png)](screenshots/08-portal-forms-list.png) | **Portal forms list** — forms assigned to speakers through tasks. |
| [![Create form](thumbnails/08-portal-forms-create-form.png)](screenshots/08-portal-forms-create-form.png) | **Create form** — form-type selection cards. |
| [![Questions and field library](thumbnails/08-portal-forms-questions-library.png)](screenshots/08-portal-forms-questions-library.png) | **Form questions** — question editor with a reusable field library. |
| [![Confirmation email](thumbnails/08-portal-forms-confirmation-email.png)](screenshots/08-portal-forms-confirmation-email.png) | **Form confirmation email** — the email sent when a portal form is completed. |
| [![File requests](thumbnails/08-portal-forms-file-requests.png)](screenshots/08-portal-forms-file-requests.png) | **File requests list** — requesting uploads (slides, headshots, documents) from speakers. |
| [![Add file request](thumbnails/08-portal-forms-add-file-request.png)](screenshots/08-portal-forms-add-file-request.png) | **Add file request** — creating a new file request. |

### CMS → Embeds (OPTIONAL)

| | |
|---|---|
| [![Embeds list](thumbnails/09-cms-embeds-list.png)](screenshots/09-cms-embeds-list.png) | **Embeds list** — embeddable widgets for publishing content to an external site. |
| [![Embed editor](thumbnails/09-cms-embeds-editor.png)](screenshots/09-cms-embeds-editor.png) | **Embed editor** — building the styled HTML output for an embed. |

### Dashboard (optional but nice to have, best efforts)

| | |
|---|---|
| [![Dashboard Today](thumbnails/10-dashboard-today.png)](screenshots/10-dashboard-today.png) | **Today view** — KPI tiles and event countdown. |
| [![Pacing and recents](thumbnails/10-dashboard-pacing-recents.png)](screenshots/10-dashboard-pacing-recents.png) | **Submission pacing** — pacing chart plus recent submissions. |
| [![Alert rows](thumbnails/10-dashboard-alerts.png)](screenshots/10-dashboard-alerts.png) | **Alert rows** — deep-linked notices such as submissions awaiting a decision and accepted speakers missing a bio or headshot. |
| [![Evaluations dashboard](thumbnails/10-dashboard-evaluations.png)](screenshots/10-dashboard-evaluations.png) | **Evaluations dashboard** — evaluation plans and reviewer progress. |
| [![Speaker tracking](thumbnails/10-dashboard-speaker-tracking.png)](screenshots/10-dashboard-speaker-tracking.png) | **Speaker tracking** — onboarding-task progress across speakers. |
| [![Submissions pipeline](thumbnails/10-dashboard-submissions-pipeline.png)](screenshots/10-dashboard-submissions-pipeline.png) | **Submissions pipeline** — submissions by status across the funnel. |
| [![New dashboard modal](thumbnails/10-dashboard-new-dashboard-modal.png)](screenshots/10-dashboard-new-dashboard-modal.png) | **New-dashboard modal** — creating additional dashboards, including AI-prompt options. |

## Links

- **The brief (Google Doc, authoritative)**: <https://docs.google.com/document/d/1rBHJtiNKHv4i43tdf2Rm0sDEYuIcajhmAPoBKR_Az-A/>
- **Contest Discord** (all updates, questions, communication): <https://discord.gg/XYXaapF4q>
- **Walkthrough video**: <https://youtu.be/vUuK4Knl7oc> ([transcript](video-walkthrough.md))
- **Sessionboard** (the product being replaced): <https://www.sessionboard.com/>
- **Sessionboard API docs**: <https://sessionboard.mintlify.app/introduction> — LLM-friendly index at <https://apidocs.sessionboard.com/llms.txt>
- **AI.Engineer** (the customer's public site): <https://www.ai.engineer/>
- **Public CFP sandbox** (from the brief): <https://appv2.sessionboard.com/submit/ai-engineer-sandbox-event/b7d4d7cd-3012-45c2-9c08-a8ee9185182f>
- **Forge** (swyx's side project; teeny bonus points for hosting there): <https://forge.smol.ai/>

## What's in this repo

| File | Contents |
|---|---|
| [brief.md](brief.md) | swyx's competition brief, verbatim, with cleaned formatting and repo-local image links |
| [video-walkthrough.md](video-walkthrough.md) | The walkthrough video link + timecoded auto-generated transcript |
| [swyx-clarifications.md](swyx-clarifications.md) | swyx's spec-bearing Q&A answers from the contest Discord |
| [screenshots/](screenshots/) | All 40 brief screenshots, descriptively named and grouped |
| [thumbnails/](thumbnails/) | 200px thumbnails of the same |
| [ATTRIBUTION.md](ATTRIBUTION.md) | Whose content this is (swyx's / AI.Engineer's) and repo licensing |

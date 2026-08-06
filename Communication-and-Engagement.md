# Communication & Engagement

This domain covers how the public and logged-in users get in touch with the site, and how coordinators respond. It's five resources that look similar on the surface (all have "submit a form, coordinator reviews it" energy) but split into two real groups:

- **Threaded, coordinator-routed submissions**: `Contact`, `Feedback`, `Message` — these three share one reply/threading mechanism and a lot of copy-pasted behavior.
- **Write-once lead capture**: `DonateCtaFeedback`, `ReminderToDonate` — simple forms, no reply workflow, no archive/keep state.

## Architecture at a glance

```
 Public visitor                 Logged-in user
      │                               │
      ▼                               ▼
  Contact (contacts#create)      Feedback (feedbacks#create)
      │                               │
      │  routed by contact_type/role  │  routed by feedback_type/role
      ▼                               ▼
      UseridDetail (coordinator lookup, with fallback chain)
      │                               │
      ▼                               ▼
  UserMailer.contact_action_request   UserMailer (feedback equivalent)
      │                               │
      └───────────────┬───────────────┘
                       ▼
              Coordinator replies via Message
        (nature: 'contact' / 'feedback', source_*_id set)
                       │
                       ▼
              Message can itself be replied to
           (source_message_id — self-referential thread)
```

`DonateCtaFeedback` and `ReminderToDonate` sit outside this diagram entirely: they're standalone forms that just email someone and stop. No `Message` thread, no archive/keep, no coordinator routing table.

## Contact

**Model:** `app/models/contact.rb` · **Controller:** `app/controllers/contacts_controller.rb`

The general "Contact Us" form — public, no login required (`skip_before_action :require_login`). Used for data problems on a specific record, general questions, volunteering enquiries, website problems, etc., and (FreeCEN only) gazetteer place enquiries.

### How it works

```mermaid
flowchart TD
    A[Public visitor submits Contact form] --> B{contact_name field filled in?}
    B -- "yes: bot hit the honeypot" --> Z[Silently dropped - spam trap]
    B -- "no: real submission" --> C[Set previous_page_url, session_data]
    C --> D{Valid?<br/>name, email_address, body present<br/>FreeCEN: selected_county required for<br/>Data/Volunteering Question}
    D -- no --> E["flash: 'There was a problem with<br/>your submission please review'"]
    E --> F{contact_type == 'Data Problem'?}
    F -- yes --> G[Redirect back to previous_page_url]
    F -- no --> H[Re-render new form with errors]
    D -- yes --> I[Save Contact]
    I --> J["flash: 'Thank you for contacting us!'"]
    J --> K[communicate_initial_contact]
    K --> L[acknowledge_communication:<br/>email the submitter]
    K --> M[contact_action_communication]
    M --> N[action_recipient_userid:<br/>role looked up from contact_type,<br/>e.g. Data Problem to county coordinator,<br/>Volunteering Question to volunteer_coordinator]
    N --> O{Coordinator found?}
    O -- no --> P[obtain_manager fallback:<br/>contacts_coordinator to REGManager to<br/>any system_administrator]
    O -- yes --> Q[UserMailer.contact_action_request<br/>to coordinator + cc copies]
    P --> Q
    J --> R[Redirect to search results]

    Q --> S[Coordinator opens the contact: #show]
    S --> T[reply_contact / forward_contact]
    T --> U[MessagesController#create<br/>dispatched by submit button label]
    U --> V[New Message saved<br/>nature: 'contact', source_contact_id set]
    V --> W[UserMailer delivers the reply/forward]
    S --> X[archive / restore / keep / unkeep]
    X --> Y[Cascades to every reply Message<br/>up to 12 levels deep - see Known technical debt]
    S --> AA[convert_to_issue]
    AA --> AB[Octokit creates a GitHub issue;<br/>github_issue_url stored, further<br/>in-app editing disabled]
```

**Key fields:**
- Content: `body`, `name`, `email_address`, `contact_type` (drives routing — see below), `contact_name` (spam honeypot, must stay blank)
- Record context (when contacting about a specific search result): `record_id`, `entry_id`, `line_id`, `county`
- FreeCEN-specific: `selected_county`, `routed_syndicate_code`, plus a cluster of census fields (`census_year`, `piece`, `folio`, `page`, etc.)
- GitHub sync: `github_issue_url`, `github_comment_url`, `github_number`
- Workflow state: `archived`, `keep`, `identifier` (a sequential-ish int: `Time.now.to_i - Time.gm(2015).to_i`, not a real timestamp)
- Diagnostics: `session_data` (Hash — a deliberately-curated subset of session keys, see `safe_session_data` in the controller), `screenshot`/`screenshots` (CarrierWave)

**Routing logic** (`Contact#role_from_contact` → `action_recipient_userid`): `contact_type` maps to a coordinator role (e.g. `'Data Problem'` → looked up via the record's county coordinator, `'Volunteering Question'` → `volunteer_coordinator`, `'Website Problem'` → `website_coordinator`). FreeCEN has extra routing paths for gazetteer-originated "Data Question" / "Volunteering Question" contacts, resolved by chapman code → county/syndicate coordinator, with a hardcoded fallback userid (`Freecen::CONTACT_FALLBACK_COORDINATOR_USERID`) if no coordinator is found. If nobody at all is found, it falls all the way back to `obtain_manager` (contacts_coordinator → `REGManager` → any `system_administrator`).

**GitHub integration:** `convert_to_issue` (controller) / `github_issue` (model) files the contact as a GitHub issue via Octokit, gated on `Rails.application.config.github_issues_access_token` being configured. Once converted, the contact can no longer be edited in-app (`edit` redirects with a notice to edit on GitHub instead).

**Routes:** `resources :contacts` plus custom routes for list variants (`list_by_type`, `list_by_name`, `list_by_date`, `list_by_most_recent`, `list_by_identifier`, `list_archived`, `select_by_identifier`), `report_error` (pre-fills a Data Problem contact from a search result), `reply_contact`/`forward_contact`/`send_forward_contact`, `contact_reply_messages`, `archive`/`restore`/`keep`/`unkeep`/`force_destroy`, `convert_to_issue`.

## Feedback

**Model:** `app/models/feedback.rb` · **Controller:** `app/controllers/feedbacks_controller.rb`

Structurally `Feedback` is `Contact`'s twin — same archive/restore/keep/unkeep/convert_to_issue/reply-via-`Message` shape, same routing-with-fallback pattern, same `identifier` scheme. The practical difference is intent: `Feedback` is general site feedback/bug reports/handbook comments rather than a specific "I have a question about this record" contact.

**Key fields:** `title`, `body` (validation requires at least one, not both — `title_or_body_exist`), `feedback_type`, `name`, `email_address`, `user_id`, plus the same archive/keep/identifier/GitHub-sync/diagnostics field groups as `Contact`.

**Notable behavior:**
- `add_email` (before_create) looks up the submitter's `UseridDetail` by `user_id` and can silently override the form's `name`/`email_address` with the logged-in user's profile data.
- FreeCEN handbook feedback (`feedback_type == 'freecen handbook feedback'`) is a special case: it skips the normal role-routing and goes straight to a hardcoded userid (`'GeoffJ'`) via `handbook_feedback_communication`.
- `self.github_issue_status_closed` is a class method (rake/cron-invoked) that polls GitHub for feedback with an open issue and notifies + flags when it closes.
- `member_can_reply?` gates who can reply, checked against `ReplyUseridRole::FEEDBACK_REPLY_ROLE`.

**Routes:** `resources :feedbacks` plus the same shape of custom routes as `Contact` (`list_by_userid`, `list_by_name`, `list_by_date`, `list_by_most_recent`, `list_by_identifier` — routed but no matching controller action, likely dead — `list_archived`, `select_by_identifier`, `convert_to_issue`, `userid_feedbacks`, `userid_feedbacks_with_replies`, `reply_feedback`, `feedback_reply_messages`, `keep`/`unkeep`/`archive`/`restore`/`force_destroy`, `new_handbook_feedback`).

## Message (+ SentMessage)

**Models:** `app/models/message.rb`, `app/models/sent_message.rb` · **Controller:** `app/controllers/messages_controller.rb`

The shared substrate underneath both `Contact` and `Feedback` replies, *and* a standalone internal messaging system for transcribers/coordinators. One collection, four workflows distinguished by `nature`/`sub_nature`:

| `nature` | `sub_nature` | Meaning |
|---|---|---|
| `contact` | (reply) / `comment` / `forward` | Coordinator reply, internal comment, or forward on a `Contact` (`source_contact_id` set) |
| `feedback` | (reply) / `comment` | Coordinator reply or internal comment on a `Feedback` (`source_feedback_id` set) |
| `general` / `syndicate` | — | Peer-to-peer messages between users, optionally scoped to a `syndicate` |
| `communication` | (reply) / `comment` | Broadcast-style "Communicate Action" message to a role (e.g. county/syndicate coordinator) — also used by the FreeCEN Gazetteer "contact this coordinator" flow |

A `Message` can itself be replied to (`source_message_id`, self-referential), so replies-to-replies all live in the same collection and share the archive/keep/thread machinery.

**`SentMessage`** is embedded in `Message` (`embeds_many :sent_messages`) and represents one actual delivery event: `recipients`, `other_recipients`, `sender`, `sent_time`, `active`, `inactive_reason`, `open_data_status`. A message can have more than one `SentMessage` (e.g. a syndicate broadcast sent in batches, or a resend). "Sent" is defined structurally (`sent_time` + `recipients` both present), not by any real delivery confirmation from the mailer.

**Controller — `create` dispatches on the submit button's literal label** (`params[:commit]`: `'Save Message'`, `'Save & Send'`, `'Reply Feedback'`, `'Feedback Comment'`, `'Reply Contact'`, `'Contact Comment'`, `'Reply Message'`, `'Message Comment'`, `'Save Communication'`, `'Reply Communication'`, `'Communication Comment'`), each routing to a differently-named private method that sets `nature`/`sub_nature` and saves. **This couples controller logic to exact view button text** — renaming a button in a view silently breaks that flow.

Other things worth knowing before you touch this controller:
- The many `list_*` actions (`list_by_name`, `list_by_date`, `list_by_most_recent`, `list_archived`, `list_syndicate_messages`, `list_unsent_messages`, …) are near-duplicates differing only in the `order` string passed to `Message.list_messages`.
- `select_recipients`/`select_individual`/`select_role` implement a 3-step recipient-picking wizard for Communicate Action / Gazetteer flows.
- `extract_coordinators`/`extract_others` (model) recover recipient identity by **string-parsing display labels** like `"Bedfordshire (USERID) [Forename Surname]"` (`.split('(')`/`.split('[')`) rather than carrying id/label as separate values — fragile if the label format ever changes.
- `return_after_*`/`return_for_create` branch on `session[:message_base]` (a stringy session flag like `'general'`/`'syndicate'`/`'communication'`) to decide the redirect target — a stale session value can send you to the wrong page.

**Routes:** `resources :messages` plus ~20 custom routes (`config/routes.rb:196-225`) for list variants, reply/forward flows, archive/restore/keep/unkeep, recipient selection, and `gazetteer_county_coordinator`.

## DonateCtaFeedback

**Model:** `app/models/donate_cta_feedback.rb` · **Controller:** `app/controllers/donate_cta_feedback_controller.rb`

Feedback captured from a donate call-to-action prompt. Public, write-once: `create` emails an acknowledgement to the submitter and a separate notification to admins, then redirects to search. No archive, no keep, no reply thread, no GitHub sync — it's the simplest resource in this domain.

**Fields:** `body`, `name`, `email_address`, `identifier` (same seconds-since-2015 scheme as `Contact`/`Feedback`).

**Worth knowing:** the controller's strong params are still keyed `params.require(:feedback)` even though the resource is `DonateCtaFeedback` — the form field namespace is `feedback[...]`, not `donate_cta_feedback[...]`. `index` is an unfiltered, unpaginated `DonateCtaFeedback.all`.

**Routes:** `resources :donate_cta_feedback` — plain CRUD, no custom routes.

## ReminderToDonate

**Model:** `app/models/reminder_to_donate.rb` · **Controller:** `app/controllers/reminder_to_donate_controller.rb`

The simplest resource here: a lead-capture form (name + email) for a "remind me to donate later" prompt. Completely unrelated to the `Contact`/`Feedback`/`Message` cluster — no routing, no reply, no coordinator involvement.

**Fields:** `name`, `email` only, validated by a custom `reminder_form` validator plus a `Devise::email_regexp` format check.

**Worth knowing:** `index` assigns results to `@feedbacks` instead of `@reminder_to_donates` — a copy-paste leftover from a `Feedback`-based controller. Harmless as long as the view (`app/views/reminder_to_donate/index.html.erb`) also uses `@feedbacks`, but a footgun for anyone renaming things.

**Routes:** `resources :reminder_to_donate` — plain CRUD only.

## Known technical debt (cross-cutting)

- **The 12-level nested cascade.** `archive`, `restore`, `update_keep`, and `update_unkeep` on `Contact`, `Feedback`, and `Message` are all implemented as an identical, manually-unrolled 12-level-deep `each` block walking reply-of-reply-of-reply chains (`Contact.message_replies(id).each do |r1| ... Contact.message_replies(r1.id).each do |r2| ... ` twelve levels deep). It's clearly meant to recurse through an arbitrarily deep thread but is hardcoded to exactly 12 levels — a reply thread deeper than that won't be fully archived/restored/kept. Copy-pasted across all three models rather than shared. A real recursive method (or a shared `Threaded`/`Archivable` concern) would fix this properly and is a good first refactor if you're looking for one.
- **Button-label-driven control flow.** `MessagesController#create` dispatches on the literal text of the submit button (`params[:commit]`). Renaming a button in a view silently breaks its handler.
- **String-parsed recipient identity.** `Message#extract_coordinators`/`extract_others` parse structured data back out of a human-readable label string rather than carrying id and label separately.
- **Session-driven redirects.** Several `return_after_*` methods across these controllers branch on session state (`session[:message_base]`, `session[:archived_contacts]`) rather than request params, which can cause navigation to land somewhere unexpected if the session is stale.
- **Naming/param mismatches**: `DonateCtaFeedbackController` uses `params.require(:feedback)`; `ReminderToDonateController#index` sets `@feedbacks`. Neither is a bug per se, but both are traps if you go looking for the "obviously right" variable/param name.

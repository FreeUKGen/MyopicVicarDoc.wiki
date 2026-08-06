# Communication & Engagement

This domain covers how the public and logged-in users get in touch with the site, and how coordinators respond. It's five resources that look similar on the surface (all have "submit a form, coordinator reviews it" energy) but split into two real groups:

- **Threaded, coordinator-routed submissions**: [[Contact-System|Contact]], [[Feedback-System|Feedback]], [[Message-System|Message]] — these three share one reply/threading mechanism and a lot of copy-pasted behavior.
- **Write-once lead capture**: [[Donate-Cta-Feedback|DonateCtaFeedback]], [[Reminder-To-Donate|ReminderToDonate]] — simple forms, no reply workflow, no archive/keep state.

## Pages

- [[Contact-System]] — the public "Contact Us" form, with a full submission-to-reply flowchart
- [[Feedback-System]] — general site feedback / bug reports, `Contact`'s structural twin
- [[Message-System]] — the shared reply/thread substrate behind Contact and Feedback, plus internal coordinator messaging
- [[Donate-Cta-Feedback]] — donate call-to-action feedback (write-once, no reply workflow)
- [[Reminder-To-Donate]] — "remind me later" lead capture (write-once, no reply workflow)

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

## Known technical debt (cross-cutting)

- **The 12-level nested cascade.** `archive`, `restore`, `update_keep`, and `update_unkeep` on `Contact`, `Feedback`, and `Message` are all implemented as an identical, manually-unrolled 12-level-deep `each` block walking reply-of-reply-of-reply chains (`Contact.message_replies(id).each do |r1| ... Contact.message_replies(r1.id).each do |r2| ... ` twelve levels deep). It's clearly meant to recurse through an arbitrarily deep thread but is hardcoded to exactly 12 levels — a reply thread deeper than that won't be fully archived/restored/kept. Copy-pasted across all three models rather than shared. A real recursive method (or a shared `Threaded`/`Archivable` concern) would fix this properly and is a good first refactor if you're looking for one.
- **Button-label-driven control flow.** `MessagesController#create` dispatches on the literal text of the submit button (`params[:commit]`). Renaming a button in a view silently breaks its handler.
- **String-parsed recipient identity.** `Message#extract_coordinators`/`extract_others` parse structured data back out of a human-readable label string rather than carrying id and label separately.
- **Session-driven redirects.** Several `return_after_*` methods across these controllers branch on session state (`session[:message_base]`, `session[:archived_contacts]`) rather than request params, which can cause navigation to land somewhere unexpected if the session is stale.
- **Naming/param mismatches**: `DonateCtaFeedbackController` uses `params.require(:feedback)`; `ReminderToDonateController#index` sets `@feedbacks`. Neither is a bug per se, but both are traps if you go looking for the "obviously right" variable/param name.

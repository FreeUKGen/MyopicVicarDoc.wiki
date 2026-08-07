# Architecture

## Stack

- **Rails 6.1** (`~> 6.1.7`), Ruby 2.7.8.
- **MongoDB via Mongoid** is the primary datastore for everything — registers, places, userid_details, csvfiles, search_records, etc.
- **MySQL is present but effectively unused.** `config/database.yml` has to exist because `config/application.rb` loads `rails/all`, which pulls in `ActiveRecord::Railtie`, and Rails won't boot without *a* database.yml — even a placeholder one. Nothing in normal development connects to a real MySQL server. The `refinerycms` gems that would have used it are commented out of the `Gemfile` entirely; that CMS path is legacy and effectively dead.
- **Auth**: Devise + `devise-encryptable`, with a legacy wrinkle — the app-specific `UseridDetail` model (role, syndicate membership, etc.) is mirrored by a separate Devise `User` model that actually handles login. See [[UseridDetail-System]] for how the two stay in sync (and how they can drift).
- **Authorization** is not gem-based (no CanCanCan/Pundit) — it's ad hoc, driven by string-valued `role` fields checked directly in controllers/helpers (e.g. `role == 'Manage Image Server'`). There's no central policy object; permission logic is wherever a given controller happens to check it.
- **No background job queue** (no Sidekiq/Resque/DelayedJob). Long-running work — rebuilding `freereg_contents`, importing collections, creating search indexes — runs as one-off rake tasks a developer or mentor invokes directly (`bin/dev-load-csv-data`, `freereg:calculate_freereg_content`, etc. — see [[Development-Setup]]), not as an async job a web request enqueues.
- **Testing**: RSpec (`rspec-rails`).
- Scale: 109 models, 88 controllers as of this writing (`app/models`, `app/controllers`) — most of it undocumented outside this wiki.

## Multi-skin system: one codebase, three sites

`config.template_set` (set once at boot in `config/application.rb` from `config/freeukgen_application.yml`, valid values `freereg` / `freecen` / `freebmd`) is the single switch that turns this codebase into one of three public sites:

- **FreeREG** — parish register transcriptions (`README.md`'s primary description; most actively developed).
- **FreeCEN** — census transcriptions (`freecen1_*`/`freecen2_*`/`freecen_*` models — ~35 of the 109 models belong to this cluster alone).
- **FreeBMD2** — birth/marriage/death records (smallest footprint in this codebase — only 4 skin-specific views vs. 20 for FreeREG and 31 for FreeCEN).

This is **not per-request multi-tenancy** — it's a single config value baked in when the process boots, so in practice each site is a separate deployment (own `freeukgen_application.yml`, own server process) of the same repo, not one running app serving all three. `README.md` also notes FreeCEN's release notes live on a separate `freecen_parsing` branch, so the two projects aren't always even developed in lockstep on `master`, despite sharing this codebase.

Once set, `template_set` fans out through the app in three different mechanisms — worth knowing before you touch any view or shared helper:

1. **Asset paths** — `config/application.rb` appends a skin-specific directory (`app/assets_freereg`, `app/assets_freecen`, or `app/assets_freebmd`) to `config.assets.paths` at boot, based on `template_set`. Each skin has its own images/stylesheets/javascripts tree alongside the shared `app/assets`.
2. **View partial naming convention** — `ApplicationHelper#app_specific_partial`/`#app_partial` append `_#{template_set}` (or `_search_records_#{template_set}`) to a partial's base name, so a view can call a "generic" partial name and silently get the skin-specific file instead (e.g. `_freereg_userid_details.html.erb` vs. `_form_freecen.html.erb`). Renaming a partial without checking for its `_freereg`/`_freecen`/`_freebmd` siblings will break the other two skins invisibly.
3. **Inline conditionals** — scattered directly in views, helpers, and even a few models (`case MyopicVicar::Application.config.template_set` / `if template_set == 'freecen'`), rather than being confined to the partial-selection mechanism above. There's no single place that owns "what's different between the skins" — it's distributed across the codebase.

## Domain glossary

A brief map of FreeREG's core vocabulary — the full breakdown of these models (fields, relationships, controllers) is a separate wiki domain, not yet written:

- **Register** — a specific parish record book (e.g. baptisms 1813–1850 for one church) that gets transcribed.
- **Church** — belongs to a **Place**; owns the **Registers** transcribed from it.
- **Place** — a location in the UK gazetteer; has a `place_cache` for fast lookups and a `master_place_name`/`toponym` history of historical name variants.
- **Source** — the scanned-image source a transcription **Assignment** is drawn from (see the model chain in [[Transcriber-and-Coordinator-Workflow]]'s diagram: `Source → Register → Church → Place`).
- **Syndicate** — a volunteer transcription group; see [[Syndicate-System]].
- **UseridDetail** — the account/role model for everyone (transcriber, syndicate/county coordinator, etc.); see [[UseridDetail-System]].

FreeCEN has its own parallel vocabulary (`freecen2_place`, `freecen2_civil_parish`, `freecen_individual`, `freecen_dwelling`, etc.) that isn't covered here.

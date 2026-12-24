# WhoCue External Generation Workflow

> **You can adapt these instructions.** Download a copy of this file to your
> computer or phone and adapt it for your own use in creating WhoCue import
> files. Keep changes to your own copy; see the [`LICENSE`](../LICENSE) for what
> is permitted.

Use this workflow when an external LLM, a human author, or a mixed
research-and-review process creates a WhoCue v1 import file. It keeps research
and shortlist decisions separate from the final import JSON so the finished file
can validate cleanly and be imported on the phone.

WhoCue does not research people, call an LLM, or sync data. This import
workflow is for bringing data into WhoCue. For processing updated event state
exported back out of the app, use `handoff-export-processing.md`. The app
imports a user-selected `.json` file or `.zip` package through the phone
document picker, or JSON text copied to the clipboard through its Paste JSON
action.

## Source Files To Use

- `../PROTOCOL.md` - concise v1 field and validation protocol.
- `people-selection-guide.md` - public-source and shortlist guidance.
- `llm-generator-instructions.md` - final JSON generation rules.
- `human-authoring-guide.md` - human review and validation reference.
- `../schema/whocue-import-v1.schema.json` - machine-readable schema.
- `../examples/valid/` - synthetic valid output models.
- [Invalid examples](https://github.com/mherschberg/whocue-import-spec/tree/main/examples/invalid) in the import-spec
  repository - examples of rejected shapes.

## Workflow

### 1. Gather Event And Source Inputs

Collect only the inputs needed for a focused event-day list. In community mode,
an ongoing list of people from a community the user belongs to with no event,
the event inputs change; see "Community mode" at the end of this step.

- Event name, date, timezone, location, and public event URL when available.
- The user's goal for the event.
- Desired list size from the Event Prep Brief. If it is missing and the choice
  would materially change the work, ask the user before building the shortlist.
- If the Brief requests everyone and more than 30 people are in scope, state the
  approximate count, warn that the work may use substantially more AI tokens,
  and ask whether to continue, use a broad shortlist, or process the people in
  batches before beginning person-by-person research.
- Must-include and must-exclude people, organizations, roles, or topics.
- Public event sources, pasted lists, screenshots, or user-supplied notes.
- Whether to spend extra effort looking for email addresses for selected
  people. Default to no lookup unless the user asks for it or opts in.
- Image preference: no images, public HTTPS image URLs, embedded small images,
  or a ZIP package with image files. If the user's sources do not already
  include photos, tell the user you will search public sources for headshots and
  proceed unless they decline (see Step 6).
- Research depth. By default, research each selected person (see Step 4); the
  user may opt out, for example "just names, fast".

The `.zip` import file is the end goal of this workflow unless the user
explicitly says otherwise. No stopping point along the way changes that goal:
questions you ask, a missing input such as the attendee list, clarifications,
discussion, side questions, extra sources or references the user adds, or the
shortlist review. When the conversation picks back up, carry on through to the
file. A list of people in the chat is a step toward the file, not the result.

Surface the working choices explicitly — do not apply them silently. Early on
(and again at shortlist confirmation if they have not come up), tell the user
your planned defaults and invite changes or objections before you act on them:

- Research depth: research each selected person — **on by default**.
- Image search when the sources lack photos: search public sources — **on by
  default**.
- Email lookup: **off by default** (opt-in only).
- Logins that would improve research (LinkedIn, the event site, the user's CRM,
  or similar): offer them and ask whether the user can provide access.
- Deliverable: a `.zip` import file that the assistant creates, holding the
  manifest JSON and any images — **on by default**. The user may ask for a
  plain `.json` file or JSON to paste instead.

State each default and let the user change any of them. "Proceed unless the user
declines" is only valid when you actually stated the choice first.

**Community mode.** When the Brief asks for an ongoing list of people from a
community the user belongs to, such as coworkers or fellow alumni, rather than
for an event, gather these instead of the event details:

- The community and the user's place in it.
- The source: a directory or workplace tool the user has connected and asked
  you to use, public LinkedIn and web search, or a list the user supplies. If
  none is named, ask which to use; do not stop because there is no event.
- People already met or listed in earlier rounds, to leave out.
- List size for the round: focused (about 10) or broad (20-25). "Everyone"
  does not apply.
- A label for the round, such as `Meet coworkers – round 2`, for `event.name`.
  Give each round a different label so WhoCue does not merge it into an earlier
  one.
  Omit dates and location unless the user supplies them.

The other inputs and defaults above still apply, except that you do not offer
to sign in to a site to gather names. See "Coworkers, Alumni, And
Other Communities" in `people-selection-guide.md` for sources, rounds, privacy
rules, and directory photos; those privacy and photo rules also apply to
internal events.

If the user asks for a demo or sample, use synthetic people and organizations.
Do not research or invent real people for demos.

### 2. Build A Candidate List

Use public, event-relevant sources first: official agenda, speaker page,
sponsor or exhibitor page, awards page, attendee directory supplied by the user,
organization pages, and public professional profiles. Do not bypass logins,
paywalls, privacy settings, robots restrictions, or private attendee systems.
In community mode, use the source the user chose in Step 1.

Some of the most useful sources are login-gated. LinkedIn is one example, but the
event's own website, other sites, or the user's own systems such as a CRM may
also be worth signing into. When access to any of these would materially improve
research, ask the user whether they can provide it, and suggest options such as
logging in within the browser the assistant controls or giving the assistant
access to a browser on the user's device where they are already signed in. Use
only access the user provides; do not bypass logins or violate site terms.

Select from these sources; do not copy them whole. An event's attendee list,
whether 5 people or several hundred, is where candidates come from, not the
WhoCue list itself. Keep only the people who fit the user's goal, unless the
user explicitly asks for everyone.

Keep research notes outside the final JSON. They can help decide who belongs on
the list, but WhoCue v1 does not support research metadata fields.

### 3. Confirm The Shortlist Before Final JSON

Before producing the import file, show the user a concise shortlist for review.
For each candidate, include:

- Name.
- Public role or organization when known.
- Why this person is relevant to the user's event goal.
- Any uncertainty that needs user confirmation.
- Proposed priority or tags when helpful.

Ask the user to confirm additions, removals, and corrections. Also propose the
event's tag vocabulary — the small shared set of tags you plan to use — for the
user to approve or adjust before applying it; see the tag budget in
`people-selection-guide.md`. Keep the final list within the user's requested size
and the v1 limit of 250 people.

### 4. Research And Enrich Each Selected Person

After shortlist confirmation, research every selected person with public or
user-supplied facts that help recognition and conversation. Do not simply copy
names, titles, and companies from the source list. Confirm identity and current
role, and find event-relevant context to capture as concise `notes` and a
`connection_topic` for each person. This baseline per-person research is the
default whenever the user supplies their own chosen list or approves the
shortlist; it is not optional. The user may opt out, for example "just names, fast"; honor that but
note that notes and topics will be thin.

A deeper pass over recent public activity (posts, talks, articles, company
announcements) further improves notes and topics. Confirm scope with the user
when the list is large or the pass may be costly, but default to enough research
that every person has a real, specific reason to talk rather than a generic
placeholder. When the list is large, split it into groups of about 10 people and
use parallel research workers if your environment supports them.

Keep each person's research separate. Research each person as an independent unit
and never carry a fact, link, quote, or photo from one person to another. Tie
every detail to the specific person and the source it came from. People with
common names or the same employer are easy to conflate — verify the name and
company match before attributing anything, and set `identity_uncertain: true`
when unsure rather than borrowing details. When subagents or parallel workers are
available, isolating each person (or a small group) in its own context is the
cleanest way to prevent cross-attribution; if you research several people in one
context, re-check attribution before writing each record.

Good enrichment targets are current title, company, affiliation, public profile
links, short event-relevant notes, and a concise connection topic.

Try to find each person's LinkedIn profile for `links.linkedin`, matching by
company, title, field, and location rather than by name alone. A profile on the
platform the list came from, such as Luma, Eventbrite, or Meetup, is not the
person's website; use it only for clues, such as the links it lists. When
several profiles could be the person, show the user the top few in the chat and
let them pick before you create the file. See "Find Each Person's LinkedIn
Profile" in `people-selection-guide.md`.

Email lookup is optional: ask the user before doing it because it may add
cost, may fail, and may be unwanted if the user already has the contact
information. If the user opts in,
include only email addresses actually found from sources the user wants
represented. Never fabricate, pattern-match, or guess an email address. Never
look up phone numbers ahead of the event; include `phone` only when the user
supplied it.

Omit uncertain ordinary fields rather than guessing. Use
`identity_uncertain: true` only when the selected profile may not identify the
intended person. Do not use it as a general confidence score.

Do not include guessed private contact details, sensitive personal data,
inferred protected traits, rumors, copied private profile content, personal
photos, or private notes unless the user explicitly supplied the data for their
own local import.

### 5. Map Details Into V1 Fields

Map the confirmed details into supported WhoCue v1 fields only:

- Event: `name`, `source_id`, `start_at`, `end_at`, `timezone`, `location`,
  `description`.
- Person: `name`, `source_id`, `title`, `company`, `affiliation`, `notes`,
  `email`, `phone`, `connection_topic`, `identity_uncertain`, `priority`,
  `status`, `tags`, `links`, `image`.
- Links: `linkedin`, `x`, `instagram`, `facebook`, `website`, `blog`.
- Images: `none`, `embedded`, `package_file`, or `remote_url`.

Do not guess or infer `email` or `phone`; phone numbers are user-supplied only.
Do not add unsupported fields, including `citation`, `confidence`,
`speaker_session`, `reason`, `source`, raw `local_file`, activity summaries,
research notes, ranking rationale, citations, or evidence lists. The v1 schema
rejects unknown fields.

### 6. Choose The Image Mode

If the user's provided sources do not already include photos, follow the image
preference from Step 1: by default, search public sources for an appropriate
headshot and proceed unless the user declined. Use only public, appropriate
images; never copy photos from private or login-gated pages, and skip anyone
whose image cannot be sourced appropriately rather than guessing or misattributing.
The one exception is photos from a directory the user has authorized, which go
in the ZIP as `package_file` images only, never as `remote_url`.

Choose one image approach per person:

| Situation | Recommended v1 representation |
|-----------|-------------------------------|
| No reliable image | Omit `image` or use `{ "mode": "none" }`. |
| Small image should live inside the JSON | Use `embedded` with canonical padded base64 and a supported MIME type. |
| Local image files should travel with the import | Create a ZIP package and use `package_file` paths inside the package. |
| Public HTTPS image should be fetched during import | Use `remote_url` with `storage_preference: "save_locally"`, or omit it (the default). `remote_reference` keeps only the link, and WhoCue then shows no photo. |

Do not use raw local filesystem paths. A path such as
`/Users/name/Desktop/headshot.jpg` or `C:\Users\name\headshot.jpg` cannot be
resolved reliably by mobile document pickers and is unsupported in v1.

### 7. Create The ZIP Import File

When the user says the shortlist is final, and any open LinkedIn matches are
settled (see Step 4), create the import file without waiting to be asked again.
Unless the user asked for something else, it is a `.zip` package: the manifest
JSON plus any `package_file` images, with the manifest and its image folder at
the ZIP's root rather than inside an enclosing folder. A ZIP holding only the
manifest is valid. If your environment cannot create files, say so and output
the manifest JSON instead, so the user can save it (Step 9).

The manifest is JSON only: no Markdown fence, comments, explanation, citations,
or text before or after the JSON. The root object must contain only
`schema_version`, `event`, and `people`.

If facts are missing, omit optional fields. Do not output `null`, blank strings,
or placeholder values for unknown real data.

### 8. Validate And Repair

These commands work in a clone of the import-spec repository
(https://github.com/mherschberg/whocue-import-spec), not in the testers' package, which carries no validator. Install
the dependencies once:

```bash
npm ci
```

Validate your own file:

```bash
npm run validate -- path/to/my-event.json
```

It prints `ok` or the file's errors for each file named, as an import v1 file,
or as a handoff export when the file is one. It checks the JSON only: for a ZIP
package, validate the manifest JSON before zipping. The app itself enforces the
ZIP rules, file sizes, and image checks (`PROTOCOL.md`, "ZIP Packages").

Use `../schema/whocue-import-v1.schema.json`, `../PROTOCOL.md`, and the valid
fixtures as the contract while reviewing a generated file. WhoCue also
validates the selected `.json` or `.zip` during import and reports grouped
repair guidance.

If WhoCue reports a validation group, repair the smallest relevant part of the
file. Fix structure and version first, then required content, field formats,
limits, duplicates, and image references. Do not paste private records, notes,
URLs, or image data into diagnostics or bug reports.

### 9. Transfer The File To The Phone

The final import is the `.zip` package from Step 7, or a standalone `.json`
file when the user asked for one or your environment could not create a ZIP. If
the user has to zip a manifest and its images themselves, tell them to compress
the manifest and its image folder, not the folder that holds them.

Move that `.json` or `.zip` file to a location visible from the phone, such as
Google Drive, OneDrive, Dropbox, iCloud Drive, AirDrop, or another ordinary file
transfer route. On the phone, open WhoCue, choose Import, and select the file
through the document picker.

When the JSON was generated on the phone itself and has no `package_file`
images, the user can skip the file: copy the JSON (a single fenced
```` ```json ```` block is fine, but not the surrounding chat prose) and tap
**Paste JSON** on WhoCue's Events tab. It goes through the same validation and
preview-before-import step as a picked file.

Do not tell users to import sibling image files next to a JSON file. If local
images are needed, put the JSON manifest and image files in a ZIP package and
reference paths relative to the ZIP's root. Compress the manifest and its image
folder themselves, not the folder that holds them (`PROTOCOL.md`, "ZIP
Packages").

## Reusable Prompt Template

Use this prompt with an external LLM when the user wants help creating a real
WhoCue import file for an event. For community mode, replace the event inputs
with the community, source, round label, and people already met from Step 1.

```text
You are helping me create a WhoCue v1 import file for one event.

Goal:
- Build a focused event-day list of people I may want to recognize and meet.
- Include only people who fit my goal, not everyone at the event, unless I ask
  for everyone.
- Keep research and shortlist discussion separate from the final import JSON.
- The end result is a WhoCue .zip import file that you create (manifest JSON
  plus any images), unless I explicitly say otherwise. A list of people in the
  chat is not the end result, and questions, clarifications, discussion, or
  extra sources I add along the way do not change that.

Inputs:
- Event:
- Event date/time/timezone:
- Location:
- My goal for the event:
- Desired list size:
- Must include:
- Must exclude:
- Sources I provide:
- Image preference: no images / public HTTPS URLs / embedded small images / ZIP package images
- Image search (if photos are not in my sources): yes, search public sources / no
- Email lookup: no / yes, try to find email addresses for selected people
- Research depth: research each person (default) / just names, fast
- Logins I can provide (e.g. LinkedIn, the event site, my CRM): none / I will log in in your browser / I have a browser on my device where I am signed in

Workflow:
1. Ask concise questions if required event or goal details are missing. After
   any pause (my answers, clarifications, discussion, or extra sources I add),
   carry on through to the .zip file.
2. Use only public sources or data I provide. If signing into a useful site would
   help (LinkedIn, the event site, my CRM, or similar), ask me to log in in your
   browser or give access to a browser on my device where I am already signed in.
3. Propose a focused shortlist with name, role or organization, relevance reason,
   uncertainty, and a proposed priority plus a small tag set for my approval.
   Research each selected person by default (unless I opt out) so notes and
   topics are specific, not copied from the roster.
4. Wait for my confirmation before final JSON.
5. Map only to WhoCue v1 fields from PROTOCOL.md.
6. Omit unknown optional fields. Do not use nulls.
7. Use identity_uncertain only when the selected profile may not identify the intended person.
8. Ask before trying to find email addresses. If I approve email lookup, include only found
   addresses and never make up or guess an email.
9. Never look up phone numbers ahead of time. Include phone only when I provide it.
10. Do not include guessed private contact details, sensitive personal data, copied private
   profile data, or unsupported fields such as citation, confidence, speaker_session,
   reason, source, local_file, activity summaries, research notes, or evidence lists.
11. For each person, find their LinkedIn profile, matching by company, title, and field, not
   name alone. Do not use their Luma, Eventbrite, or other event-platform profile as their
   website. If several profiles could be the person, show me the top few and let me pick.
12. For local images, use a ZIP package with package_file paths. Do not use raw local paths.
   If my sources lack photos, search public sources for headshots unless I decline, using
   only public, appropriate images.
13. After I approve the shortlist, create the .zip import file with the manifest and any
   images at its root. If you cannot create files, say so and output the JSON only, with no
   Markdown fence or explanation.
```

## Final Checklist

Before import, confirm:

- The shortlist was reviewed or intentionally skipped by the user.
- The working defaults (research depth, image search, email lookup, logins) were
  stated to the user and any changes or objections applied — not assumed silently.
- Each selected person has researched, event-specific context, not just their
  roster title, unless the user opted out of research.
- No fact, link, or photo is attributed to the wrong person (watch common names
  and shared employers).
- Each person's `links.linkedin` matches them by company, title, or field, not
  just name, or is omitted because no clear match was found; ambiguous matches
  were put to the user, and no event-platform profile is used as `website`.
- The tag vocabulary is a small shared set the user approved, roughly following
  the tag budget (approximate guidance, not hard limits): around 3-4 tags beyond
  `priority` for under 30 people; around 6-8 for 30-100; confirmed with the user
  above that.
- Images were searched for and included per the user's preference, using only
  public, appropriate photos, or directory photos the user authorized as
  `package_file` images.
- In community mode, people from earlier rounds are left out, `event.name`
  labels the round, and dates and location are omitted unless supplied.
- The deliverable is a `.zip` import file the assistant created, unless the
  user asked for something else, and its manifest is JSON only.
- The root object has only `schema_version`, `event`, and `people`.
- All objects use only supported v1 fields.
- Required names are present, non-blank, and unique within the event.
- Optional unknowns are omitted, not `null`.
- Date-times use an uppercase `T`, include seconds, and end in `Z` or a
  `±HH:MM` offset, and `end_at` is not before `start_at`.
- URLs use HTTPS.
- Images use only `none`, `embedded`, `package_file`, or `remote_url`.
- Raw `local_file` paths and sibling image-file workflows are absent.
- Email addresses are user-supplied or were found only after explicit user
  approval; no email address is guessed.
- Phone numbers are user-supplied only; no phone number was researched ahead of
  the event.
- Guessed private contact details, sensitive personal data, citations,
  confidence scores, research metadata, and unsupported fields are absent.
- The file or ZIP package has been reviewed against the v1 schema and is ready
  for WhoCue import validation.
- The user has a path to transfer the `.json` or `.zip` to the phone document
  picker, or, for a JSON-only import produced on the phone, to copy it and use
  Paste JSON.

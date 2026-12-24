# WhoCue People Selection Guide For LLMs

Use this guide before generating a WhoCue v1 import file when the user wants an
LLM to identify people worth meeting at an event (event mode), or people from a
community they belong to, with no event (community mode; see "Coworkers,
Alumni, And Other Communities").

For the full external workflow, including shortlist confirmation, the final
`.zip` import file, validation, and phone transfer, start with
`generation-workflow.md`.

WhoCue is not a contact database. It is a recognition and conversation aid
for an event or for a round of meetings. Select a focused set of people the
user can realistically notice, remember, and approach during one event or one
round.

Do not list everyone at the event. Events may have anywhere from 5 to 250
attendees, sometimes more, and the user wants to meet the ones who fit their
goal, such as investors, customers, or potential hires. Select only those
people, even when the user supplies the full attendee list, unless the user
explicitly asks for everyone.

## Inputs To Ask For

If the user has not already provided them, ask concise questions for:

- Event name and date, or a public event page.
- The user's goal for the event: customers, partners, investors, hiring,
  press, mentors, peers, speakers, community leaders, or another goal.
- The user's role, company, industry, and constraints that affect relevance.
- Desired list size from the Event Prep Brief. If it is missing and the choice
  would materially change the work, ask the user before building the shortlist.
- If the Brief requests everyone and more than 30 people are in scope, state the
  approximate count, warn that the work may use substantially more AI tokens,
  and ask whether to continue, use a broad shortlist, or process the people in
  batches before beginning person-by-person research.
- Any must-include or must-exclude people, organizations, roles, or topics.

In community mode, ask instead for the inputs listed under "Coworkers, Alumni,
And Other Communities".

If the user asks for a demo, use clearly synthetic people instead of researching
real people.

## How To Find Candidate People

Use public, event-relevant sources when available:

- Official event agenda, speaker page, sponsor page, exhibitor list, awards
  page, attendee directory, or networking app export supplied by the user.
- Public organization pages for speakers, sponsors, exhibitors, and partners.
- Public professional profiles or personal websites when needed to clarify a
  person's current role or relevance.
- Recent public talks, articles, projects, or company announcements that relate
  to the event topic.

In event mode, if you cannot find a candidate list from public event-relevant
sources, stop and ask the user to provide one of the following before selecting
real people:

- A pasted list of names.
- A saved HTML page that contains the event people, speakers, attendees,
  sponsors, exhibitors, or nominees.
- A screenshot that shows a list of names.

In community mode, do not stop for lack of a public list; ask which source to
use instead (see "Coworkers, Alumni, And Other Communities").

Prefer primary or event-owned sources over scraped lists, stale profile pages,
or guesses. When public sources conflict, prefer the event page for event role
and the person's or organization's official page for current title.

Do not bypass logins, paywalls, private attendee systems, robots restrictions,
or privacy settings. Do not infer private attendance from social media unless
the user supplied it or the person publicly announced it.

Some of the most useful sources are login-gated. LinkedIn is one example, but the
event's own website, other sites, or the user's own systems such as a CRM may
also be worth signing into. When access to any of these would materially improve
research, ask the user whether they can provide it, and suggest options such as
logging in within the browser the assistant controls or giving the assistant
access to a browser on the user's device where they are already signed in. Use
only access the user provides; never bypass logins or violate site terms.

If the user supplies a long list or the event has many candidate people,
consider splitting the review into groups of about 10 people. If your
environment supports subagents or parallel research workers, assign one group to
each worker and have each return only the strongest event-relevant candidates,
with uncertainty flags and concise rationale. Combine the group results, remove
duplicates, then rank the combined shortlist against the user's goal. Keep the
final WhoCue list within the user's requested size and the v1 schema limit of
250 people.

If the available list contains names but no companies, titles, affiliations, or
event roles, do a limited public identity check before deciding:

- Search LinkedIn, the person's public website, the event site, and ordinary
  web search results for a person with that name.
- Prefer matches connected to companies, topics, communities, sponsors,
  speakers, exhibitors, or partners that are likely to be present at the event.
- Treat the match as uncertain unless the event context clearly disambiguates
  the person.
- If you include the person, set `identity_uncertain: true` when the selected
  profile may not refer to the intended person, and add a neutral caveat in
  `notes` such as `Likely profile based on public search; confirm before the
  event.`
- Do not invent a title, company, affiliation, or link when the public match is
  weak or ambiguous.

## Coworkers, Alumni, And Other Communities

Community mode builds an ongoing list of people from a community the user
belongs to, such as their employer, the alumni network of a school or former
employer, a professional association, or a club, when there is no event. Use it
when the Brief asks for that kind of list rather than for an event, for example
"this is an ongoing list, not an event". If you cannot tell, ask. Community mode
is not for prospecting or lead generation outside the user's own communities.

An internal event, such as an offsite, all-hands, or internal conference, is an
ordinary event in event mode, but the privacy and photo rules below apply to it
too.

### Inputs

Ask for what the Brief does not already say:

- The community and the user's place in it.
- The source to use (see "Sources").
- People the user has already met or listed in earlier rounds.
- The list size for this round: focused (about 10) or broad (20-25).

### Sources

Find people only through a directory or workplace tool the user has connected
to the AI and asked it to use, public LinkedIn and web search, or a list the
user supplies. If no source is named, ask which to use; do not stop because
there is no event or no public list.

Never collect a list of members or employees by driving the user's signed-in
LinkedIn, or any other signed-in site, in a way that breaks that site's terms,
such as automated browsing or scraping search results, member pages, or
directory listings. If the user wants people from such a site, ask them to copy
or export the list themselves, within its terms, and treat it as a list they
supplied. Do not offer to sign in to such a site to gather names. Matching a
selected person to their LinkedIn profile works as in "Find Each Person's
LinkedIn Profile".

### Scale

The "everyone" list size does not apply, and a directory is never exported
whole. If the Brief asks for everyone, explain that and ask for a focused or
broad list for the round. Large directories can still be split into groups of
about 10 for parallel review, as above.

### Rounds

Each import is one round. Leave out people the user has met or listed in
earlier rounds. Rank by work or goal fit, then proximity (same office, city, or
time zone), then add a few variety picks, such as people from unrelated teams
or fields, when the Brief asks for them. Check that each person's role is
current, and leave out people who have left the community.

Label the round in `event.name`, for example `Meet coworkers – round 2`. Give
each round a different label, because WhoCue merges a file into an event that
already has the same name; if you do not know the round number, use the month
and year. Also omit `start_at`, `end_at`, `timezone`, and `location` unless the
user supplies them.

### Privacy

These rules apply in community mode and to internal events. The Brief cannot
override them. The limits on what to take cover data from a directory or
workplace tool, including an export or copied list the user supplies. Public
professional work, such as talks or articles, may also inform
`connection_topic` and `notes`.

- Follow the directory's or tool's terms of use, take only professional facts,
  and never infer sensitive or private facts. Do not use an excluded fact to
  choose or rank people either.
- WhoCue has no field for team, office, or city; put them in `notes`.
- Coworkers: take only name, title, team, and office. No HR data (pay,
  performance, leave, personal contact details, or demographic fields), no
  guesses about reorganizations, performance, departures, or office politics,
  and current employees only. Look up a work email only after the user approves
  that lookup.
- Alumni and members: take only class year, program, current role, company, and
  city. No home address, personal phone number, birthday, or donation history.
  If the goal is commercial, such as sales or fundraising, and the directory's
  terms forbid solicitation, tell the user instead of proceeding.

### Photos

Photos from a directory the user has authorized are allowed, within its terms,
but only as `package_file` images inside the `.zip`. Never link them with
`remote_url` or `remote_reference`: the links need the user's login, so WhoCue
cannot fetch them, and they should not leave the directory. Without a `.zip`,
leave directory photos out.

## Who To Include

Rank candidates by practical event value for this user:

- Direct fit to the user's stated goal.
- Event role that makes the person likely to be visible or approachable:
  speaker, moderator, organizer, sponsor representative, exhibitor, workshop
  lead, award finalist, or public attendee.
- Organization relevance: customer prospect, partner, investor, employer,
  press outlet, community group, or domain expert.
- Conversation surface: a concrete talk, project, article, product, hiring
  need, investment thesis, shared community, or recent announcement.
- Uniqueness: include people who add distinct value rather than many near
  duplicates from the same organization.

For a small list, prioritize high-confidence relevance over breadth. For a large
list, group tags by reason such as `speaker`, `sponsor`, `partner`, `press`,
`hiring`, `customer`, or `investor`. Keep the tag set small and shared across the
event; see the tag budget under "Mapping Research To WhoCue JSON".

## What Information Is Relevant

WhoCue fields should help the user recognize the person and start a useful
conversation.

Good fields to preserve:

- `name`: full public name.
- `title`: current public role, if known.
- `company` or `affiliation`: organization most relevant to the event.
- `connection_topic`: one concise reason to talk, phrased as a conversation
  starter rather than a biography.
- `notes`: short public context that helps the user remember why this person
  matters for this event.
- `priority`: `high` for must-meet, `medium` for useful, `low` for optional.
- `tags`: short grouping labels based on event role or user goal.
- `links`: HTTPS links that help verify identity, usually LinkedIn first, then
  a personal website, company bio, speaker page, or relevant project page. A
  profile on the platform the list came from, such as Luma, Eventbrite, Meetup,
  or an event app, is not the person's `website`; see "Find Each Person's
  LinkedIn Profile" below.
- `image`: use a public, appropriate photo. If the user's sources do not already
  include photos, tell the user you will search public sources for headshots and
  proceed unless they decline; never use images from private or login-gated pages,
  except directory photos as described under "Coworkers, Alumni, And Other
  Communities".

Research each selected person by default before generating JSON — do not rely on
only the roster's name, title, and company. The user may opt out, for example
"just names, fast"; honor that but note that notes and topics will be thin. A
deeper pass over recent public online activity can further tailor notes and
topics; confirm scope with the user when the list is large or costly. For each
selected person:

- Try to find public social media profiles, a personal website, and a blog.
- Review the website and the last few publicly visible social media posts or
  blog entries that are relevant to the event, the user's goal, or a practical
  conversation starter.
- Update `connection_topic` and `notes` with concise, public, event-useful
  context. Phrase suggestions naturally; avoid quoting long passages.
- Add supported HTTPS profile links under `links` when they help verify identity
  or follow up.
- Treat online activity as stale or uncertain when dates, authorship, or identity
  are unclear, and mark identity uncertainty when applicable.
- Skip private, login-gated, sensitive, personal, inflammatory, or unrelated
  material.

Keep each person's research separate. Research each person as an independent unit
and never carry a fact, link, quote, or photo from one person to another. Tie
every detail to the specific person and the source it came from. People with
common names or the same employer are easy to conflate — verify the name and
company match before attributing anything, and set `identity_uncertain: true`
when unsure rather than borrowing details. When subagents or parallel workers are
available, isolating each person (or a small group) in its own context is the
cleanest way to prevent cross-attribution; if you research several people in one
context, re-check attribution before writing each record.

### Find Each Person's LinkedIn Profile

For every selected person, try to find their LinkedIn profile and put it in
`links.linkedin`. It is usually the link the user most wants for recognition and
follow-up.

A profile on the platform the list came from, such as Luma, Eventbrite, Meetup,
or an event app, is not the person's website and does not replace LinkedIn. Do
not put it in `website` or any other `links` key. It is often the best clue,
though: many such profiles show the person's company or title, or link to their
own LinkedIn, X, Instagram, or website, and those links can go in `links`.

Names collide, so resolve the match by content, not by name alone. Search for
the name together with what you know: company, title, field, location, and the
event's topic or community. Prefer the profile whose company, title, field, and
location fit the event source, or, when the source gives only a name, fit the
event and the user's goal.

- One profile clearly fits: use it.
- Several plausible profiles remain: show the user the top few, about three at
  most, in the chat, each with the name, headline or title, company, location,
  and URL, and ask which is right, or whether none is. Gather these questions
  and ask them together, for example with the shortlist, rather than one person
  at a time.
- No profile fits, or the user cannot tell: omit `links.linkedin` rather than
  guess. If you still include the person and their identity is in doubt, set
  `identity_uncertain: true`.

Never build a LinkedIn URL from the person's name. Use only public search
results, or LinkedIn pages the user gives you access to (see the login guidance
under "How To Find Candidate People").

Avoid fields that do not help event-day recognition or conversation, such as
long biographies, exhaustive publication lists, unrelated career history,
personal trivia, sensitive traits, home locations, private contact details, or
speculative relationship notes.

## Source And Privacy Rules

Use only public information, information supplied by the user, or a directory
or workplace tool the user connected and asked you to use. Do not include:

- Private attendee lists unless the user explicitly provides them for their own
  local import.
- Guessed personal email addresses, phone numbers, home addresses, birthdays,
  family details, or sensitive personal data.
- Unverified claims, rumors, inferred demographics, or protected traits.
- Images copied from private accounts or pages that are not meant for public
  reuse, other than directory photos the user authorized (see "Coworkers,
  Alumni, And Other Communities").

If ordinary field information is uncertain, either omit it or write a neutral
note such as `Public role needs confirmation before the event.` If the profile
may not refer to the intended person, set `identity_uncertain: true`. Do not
fabricate titles, companies, links, or photos to make a record look complete.

## Mapping Research To WhoCue JSON

Map relevance into the existing v1 fields:

- Put the user's main reason to meet the person in `connection_topic`.
- Put short supporting context in `notes`.
- Use `priority` for event-day triage, not social status.
- Use `tags` for scan-friendly categories; keep them short, non-duplicative, and
  drawn from a small shared vocabulary (see "Tag Budget" below).
- Use `links` for identity verification and follow-up context.
- Ask before trying to find email addresses. If the user opts in, include only
  email addresses actually found from sources the user wants represented; never
  fabricate, pattern-match, or guess an email.
- Never look up phone numbers ahead of the event. Use `phone` only when the user
  supplied the number.
- Use `identity_uncertain: true` only when the selected profile may not be the
  intended person; do not use it as a general confidence score.
- Use `image.mode: "remote_url"` only for HTTPS image URLs that are public and
  likely to be stable, with `storage_preference: "save_locally"` or none;
  otherwise omit `image` or use `{ "mode": "none" }`. Directory photos the user
  authorized go in the `.zip` as `package_file` images, never as `remote_url`.
- When recent online activity was reviewed, fold useful public findings into
  `notes`, `connection_topic`, `tags`, and supported `links`; do not add
  unsupported fields for activity summaries, citations, or research metadata.

Do not guess or infer `email` or `phone`. Do not add unsupported fields such as
`source`, `reason`, `confidence`, `speaker_session`, or `citation`. The v1
schema rejects unknown fields. Put compact relevant context into `notes` or
`connection_topic`.

### Tag Budget

Tags are for fast visual scanning, so use a small shared vocabulary per event
rather than many one-off labels. Too many tags is poor event-day UX. The counts
below are approximate guidance, not hard limits. Beyond the `priority` field,
which is separate and does not count toward this budget, aim roughly for:

- Fewer than 30 people: around 3-4 distinct tags.
- 30-100 people: around 6-8 distinct tags.
- More than 100 people: confirm the tagging scheme with the user.

Propose the event's tag list to the user for approval or feedback before applying
it. Prefer tags tied to the user's goal or event role (for example, `speaker`,
`sponsor`, `target`, `gatekeeper`) and avoid near-duplicates. The v1 schema
permits up to 12 tags per person, but that is a hard cap, not a target.

## Final Selection Check

Before generating the import JSON, confirm:

- The list size matches the user's request or a realistic event-day scope.
- Every person has a clear relevance reason.
- Every person has researched, event-specific context, not just their roster
  title, unless the user opted out of research.
- No fact, link, or photo is attributed to the wrong person (watch common names
  and shared employers).
- Tags come from a small shared vocabulary the user approved and roughly follow
  the tag budget for the list size (approximate guidance, not a hard limit).
- The list is not dominated by one organization unless the user asked for that.
- Names are unique after case-insensitive comparison and whitespace cleanup.
- No private or sensitive personal data is included.
- Uncertain facts were omitted or clearly marked as needing confirmation.
- Name-only matches found through LinkedIn or web search are flagged with
  `identity_uncertain: true` when the identity may not be the intended person.
- Each person's `links.linkedin` matches them by company, title, or field, not
  just name, or is omitted; ambiguous matches were shown to the user to pick.
- No event-platform profile, such as Luma or Eventbrite, is used as `website`.
- If recent online activity was used, it came only from public, relevant sources
  and was compressed into schema-supported fields.
- In community mode: people from earlier rounds are left out, every role is
  current, `event.name` labels the round, and dates and location are omitted
  unless the user supplied them.
- For communities and internal events: only the facts the privacy rules allow
  are included, and directory photos are `package_file` images only.
- The selected details fit the v1 schema in
  `schema/whocue-import-v1.schema.json`.

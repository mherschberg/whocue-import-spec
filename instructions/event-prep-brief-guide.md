# Writing a WhoCue Event Prep Brief

An Event Prep **Brief** tells an external AI which people would be useful to you at a particular
kind of event, or in a community you belong to, such as your employer or an alumni network. WhoCue stores Briefs locally and adds the selected Brief to its fixed Event Prep
prompt. The Brief's title is only an app label and is not sent to the AI.

## A useful starting structure

Briefs are free-form prose. These five labels make a short Brief easier to edit, but none is
required:

```text
Goal: What outcome do you want from meeting people at this event?
My context: What should the AI know about your role, organization, product, hiring need, or search?
Prioritize: What makes a person or organization a strong fit?
Deprioritize: What looks superficially relevant but is not useful?
List size: Focused (~10), broad (20-25), or everyone at the event (up to 250; potentially high token usage)?
```

Choose the list size that matches how the event will be used. **Focused** favors a short list
that is practical to recognize and approach, **broad** preserves more plausible matches, and
**everyone at the event** requests a comprehensive list while remaining subject to WhoCue's
250-person import limit and may use substantially more AI tokens. Without an event, choose focused
or broad; "everyone" is not available. If the Brief omits list size and
the choice would materially change the work, the AI should ask before building the shortlist.

Aim for a few specific lines. Explain the context that a title alone cannot carry. For example,
“Customers” is weak; the product, customer type, problem, buying role, market, and exclusions make
the selection useful.

## Examples of useful detail

- **Customers:** product or service, ideal customer, organization size, buyer/user roles, market,
  geography, buying signal, and exclusions.
- **Investors:** company, stage, market, amount or kind of help sought, thesis fit, geography, and
  conflicting investments.
- **Partners:** desired partnership type, complementary capability, audience, distribution,
  technology, referral value, and conflicts.
- **Candidates:** role, responsibilities, seniority, essential skills, location/work arrangement,
  and whether useful referrers should also be included.
- **Employers:** target roles, level, skills, industries, location/work arrangement, and people who
  may know relevant teams or hiring needs at their companies.
- **General networking:** current work, professional interests, topics worth discussing, kinds of
  complementary experience, and people unlikely to be useful.
- **Internal event:** your role and team, how long you have been there, current projects, teams you
  depend on or that depend on you, and people you already work with.
- **Meet coworkers:** the source the AI should use, your office or time zone, what you want from the
  meetings, whether to include a few unrelated teams, and people you have already met.
- **Alumni network:** the school, program, or former employer; your years there; the source the AI
  should use; your goal; your city if you want to meet in person; and people you already know.

Avoid sensitive personal criteria, inferred protected traits, private data, and instructions to
guess facts. Focus on professional relevance that can be supported by the event material or public
sources the user chooses.

## Communities and internal events

The **Meet coworkers** and **Alumni network** templates build an ongoing list with no event. You can
write a similar Brief for a professional association or club you belong to. **Internal event** is
for an event inside your organization.

- **Name the source.** Say whether the AI should use a directory you have connected to it, public
  LinkedIn search, or a list you provide. If you don't, it should ask.
- **Follow your employer's AI policy.** Before connecting a company directory or pasting a list of
  coworkers, check that your employer allows it, and use an AI tool it has approved.
- **Leave out HR data.** Don't supply pay, performance, leave, demographic, or personal contact
  details. Name, title, team, and office are enough.
- **Follow the directory's terms.** Many alumni and member directories forbid sales, fundraising, or
  bulk copying.
- **Use LinkedIn through public search, or copy a list yourself.** The AI should not collect names by
  browsing LinkedIn while signed in as you.
- **Work in rounds.** Ask for a focused or broad list, meet those people, then ask for another. Add
  everyone you have met or already listed to **Deprioritize** so they aren't suggested again.
- **Name your city for alumni.** Large alumni networks are easier to narrow by location, and it helps
  if you want to meet in person.

## Asking an AI to help write a Brief

You can give an AI this request and then edit its result:

```text
Help me write a concise WhoCue Event Prep Brief. Ask only the questions needed to understand my
goal, relevant context, strong-fit criteria, exclusions, and desired list size. Then return plain
text using Goal, My context, Prioritize, Deprioritize, and List size. Keep it under 1,500
characters. Do not invent details.
```

## Custom full instructions

Advanced users may download or copy WhoCue's public Event Prep instructions and maintain a
personal version outside the app. A custom version is the user's responsibility and is not stored,
validated, fetched, or executed by WhoCue. See [`event-prep-v1.2.0.md`](event-prep-v1.2.0.md) for
the current published instructions.

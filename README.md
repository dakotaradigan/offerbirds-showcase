<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png" />
    <img src="assets/hero-light.png" alt="OfferBirds. Your resume, ready to talk. A sample agent at riley.offerbirds.com is asked: Would Riley fit a hybrid role?" width="100%" />
  </picture>
  <p>
    <a href="#how-it-works">How it works</a> ·
    <a href="#product-tour">Product tour</a> ·
    <a href="#evals">Evals</a> ·
    <a href="#why">Why</a> ·
    <a href="#whats-in-the-product">Features</a> ·
    <a href="#architecture-at-a-glance">Architecture</a> ·
    <a href="#status">Status</a>
  </p>
  <p>
    <sub>Designed and built by <a href="#my-role">Dakota Radigan</a> · Live, invite only</sub>
    <br />
    <sub>This repository is a product showcase. The production source code is maintained in a private repository and is not included here.</sub>
  </p>
</div>

**OfferBirds** turns a resume into a personal AI agent with its own link.
Instead of sending a PDF into the void, you send
`yourname.offerbirds.com`: a page where recruiters chat with an agent that
knows your background, check how well you fit a role, and download your
resume, any hour of the day. Think of it as *Linktree for AI resume agents*.

<!--
  TODO(Dakota): the three claims below are the first thing a reader scans.
  They are a default drawn from facts already in this README. Replace them
  with the three you most want a hiring manager or early user to remember.
  Keep each to a bold lead of 1-2 words plus one line of about 6 words:
  the three columns must still fit side by side on a phone.
-->
<table align="center">
  <tr>
    <td width="33%" valign="top"><b>One link</b><br /><sub>Chat, a job-fit check, and the resume PDF</sub></td>
    <td width="33%" valign="top"><b>Grounded</b><br /><sub>Answers come only from the published profile</sub></td>
    <td width="33%" valign="top"><b>1,000+ tests</b><br /><sub>Run in CI on every change</sub></td>
  </tr>
</table>

## How it works

<img align="right" width="320" src="assets/product-demo.gif" alt="Animated demo: a sample agent page opens on its Ask my resume landing, a question opens the chat, and the agent answers" />

1. **Upload.** Add a resume as a PDF, Word document, or pasted text. It is
   turned into a structured profile you review and edit. Nothing is
   invented on your behalf. Then test your agent privately.
2. **Publish.** Choose what to share, down to each job, project, and
   section, pick your handle, and go live at your own address.
3. **Share the link.** Send recruiters your link or add it to your resume.
   They ask questions in plain language, paste a job description for a fit
   check, and unlock your PDF with an access code you hand out.

<sub>The animation is a scripted sample conversation from the landing page.
All people, resumes, and conversations shown in this repository are
fictional demo data.</sub>

<br clear="right" />

## Product tour

**The landing page,** with a sample agent page in the hero

![Landing page: the hero holds a sample agent page, at rest on its Ask my resume landing](assets/plate-landing.png)

**A published agent page:** one question box, then the resume

![Agent page for a demo profile on a desktop and a phone: the headline Ask my resume above a question box, with the resume below](assets/plate-agent.png)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/plate-dashboard.png" alt="Owner dashboard overview for a demo profile: a greeting that sums up the last two weeks, the live page card with copy, visit and share buttons, and counts of visitors, chats and job-fit checks above a 14-day chart" width="100%" />
      <br />
      <b>Owner dashboard.</b> Live status, share tools, and the last 14 days
      of visitors, chats and job-fit checks. Below the chart: what visitors
      actually asked.
    </td>
    <td width="50%" valign="top">
      <img src="assets/plate-look-and-feel.png" alt="Look and feel settings: eight page themes, four type styles, a hero size switch, and a live preview of the page" width="100%" />
      <br />
      <b>Look &amp; feel.</b> Page themes, type styles, and a live preview.
    </td>
  </tr>
</table>

<details>
<summary>More screens: “How it works” and “Our story”</summary>
<br />

![How it works: upload, publish, share the link](assets/plate-how-it-works.png)

![Our story page](assets/plate-our-story.png)

</details>

## Evals

**An owner can test their own agent the way an AI team would.** Inside
*Test your bird*, they run the questions recruiters ask, grade every
answer, and turn those grades into fixes and into checks that keep
running. It is error analysis without the jargon: read real answers, say
what went wrong, group the failures, fix each cause, then measure again.

![Evals at the re-test step: the answers that missed are asked again, the score moves from 7 of 12 to 12 of 12, and one answer is shown before and after its fix](assets/plate-evals.png)

**A full review has six steps**

1. **Questions.** Ten that recruiters ask everyone, plus what this page's
   visitors really asked, plus the owner's own.
2. **Grade.** Good or needs work, with a note in plain words.
3. **Causes.** The notes are sorted into causes, such as a missing fact or
   an answer that runs long. The owner can move any answer.
4. **Fixes.** One for each cause: a fact in the owner's own words, or an
   answer rule picked from a fixed list.
5. **Re-test.** The answers that missed are asked again against the draft
   and shown before and after. Nothing is live until the owner publishes.
6. **Standards.** Each cause becomes a standing check. Each night it
   grades real visitor conversations and marks the misses.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-grade.png" alt="Grade step: asked When could they start?, the agent says it has no start date. The owner marks the answer Needs work, writes I can start 3 weeks after an offer, and tags it Didn't answer" width="100%" />
      <br />
      <b>Grade.</b> The agent had no start date, and it did not guess. The
      owner marks the answer and writes the fact as a note.
    </td>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-causes.png" alt="Causes step: five misses sorted into four causes. The first cause, No answer on file, holds two answers with the owner's notes and a menu to move each one" width="100%" />
      <br />
      <b>Causes.</b> Five misses become four causes. That answer lands in
      <i>No answer on file</i>, with its note.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-fixes.png" alt="Fixes step: the first fix adds two missing facts, filled in from the owner's notes. The second is an answer rule with a choice of three, four or five sentences" width="100%" />
      <br />
      <b>Fixes.</b> The note becomes a fact, in the owner's words. Rules
      are presets. No one has to write a prompt.
    </td>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-standards.png" alt="Standards step: four standards, one for each cause. The first is checked by a separate AI and shows its test on the owner's 17 graded answers: both misses caught, one false alarm for the owner to settle. The second counts sentences and needs no AI" width="100%" />
      <br />
      <b>Standards.</b> Each check is first run over the answers the owner
      graded. Where the check and the owner disagree, the owner decides.
    </td>
  </tr>
</table>

**How a standard is built**

- **The owner's grades are the test.** Before a standard turns on, it runs
  over every answer the owner graded. The screen reports the misses it
  caught and the false alarms it raised.
- **A judge only where judgment is needed.** Answer length is a sentence
  count. Pay numbers are a pattern match. A separate AI judge reads the
  rest, such as whether a claim is backed by the profile. Its worked
  examples are the owner's own graded answers.
- **Standards grade. They never steer.** A standard cannot change what the
  agent says. Only a fix the owner published can.
- **Bounded cost.** Reviews draw on a daily allowance of test turns, and
  the nightly check has its own caps.

**Short on time?** The quick tune-up asks eight of the standard questions,
checks the answers with rules alone, asks the owner four short questions,
and sets up the changes to read and publish.

<details>
<summary>More Evals screens: the question set, the quick tune-up, and the nightly check</summary>
<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-questions.png" alt="Questions step: ten standard recruiter questions, three questions this page's visitors asked in the last 30 days, one answer flagged before, and one question the owner added" width="100%" />
      <br />
      <b>The question set.</b> Standard questions, real visitor questions,
      answers flagged before, and the owner's own.
    </td>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-nightly.png" alt="Evals home after a review: five rules and facts in place, four standards checked each night, and the last seven days: 12 answers checked, 2 missed a standard" width="100%" />
      <br />
      <b>After a review.</b> The rules and facts in place, the standards,
      and what the nightly check found in the last seven days.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-tune-check.png" alt="Quick tune-up, first step: the agent handled 3 of 8 questions. Two answers ran long, one quoted a pay number, and two had no answer" width="100%" />
      <br />
      <b>Quick tune-up: the check.</b> Eight questions, sorted by rule:
      answered, ran long, quoted a number, or no answer.
    </td>
    <td width="50%" valign="top">
      <img src="assets/plate-evals-tune-changes.png" alt="Quick tune-up, third step: four changes built from the owner's answers, two facts and two answer rules, each with its own switch" width="100%" />
      <br />
      <b>Quick tune-up: the changes.</b> Four short answers become two
      facts and two rules. Each has its own switch.
    </td>
  </tr>
</table>

![Activity: a visitor asked whether Riley uses Figma. The conversation is marked Missed a standard, and the open conversation names the standard: Gives a direct answer when my profile has the facts](assets/plate-evals-activity.png)

**The nightly check, in Activity.** A conversation that misses a standard
is marked, and the standard is named beside the answer.

</details>

<sub>The Evals screens show the product running with a demo profile. The
agent's answers in them are scripted samples.</sub>

## Why

**Hiring has changed. The resume hasn't.** Candidates use AI to write
resumes. Employers use AI to screen them. Yet the two sides still pass a
static PDF back and forth.

A resume is a document trying to do a conversational job. Recruiters skim
hundreds of PDFs, form questions nobody is there to answer, and move on.
Candidates squeeze a career onto one page and hope the right details
survive. OfferBirds makes the first step a conversation. The interview
stays human, and the traditional resume still comes along.

*Other professions have representatives. Why shouldn't you?*

## Who it's for

- **Job seekers** who want their experience to be explorable, not
  skimmable, and want to learn what recruiters actually ask about them.
- **Recruiters and hiring managers** who want fast, grounded answers
  ("Would this person fit a hybrid role?", "Here's the job description.
  How close is the match?") without scheduling a call.
- **AI recruiting tools**, which can query the same agent through an open,
  machine-readable interface instead of parsing a PDF.

## What's in the product

**For owners**

- Guided onboarding: upload → review → claim your handle → live
- Per-item public/private controls. Private items stay out of the page,
  the chat, and the PDF.
- **Test your bird:** a private chat with your draft agent. Ask it what a
  skeptical recruiter would, and flag answers that miss.
- **Evals:** a quick tune-up or a full graded review of your agent's
  answers, with fixes you approve and standards that check real
  conversations each night. See [Evals](#evals).
- **Personality:** choose how your agent talks, and optionally add
  interview-style context (working style, how you handle pressure) it can
  draw on when asked
- **Look & feel:** eight page themes, four type styles, and a custom
  accent color, with a live preview before you save
- Activity view of what visitors asked. Visitors are anonymous: no
  visitor accounts, no tracking pixels.
- Optional **LinkedIn identity badge** that states exactly what it proves:
  the owner controls a LinkedIn account with that name. It does not
  verify work history.
- Privacy switches that are off by default: search-engine indexing, and
  machine-readable access for AI tools
- Passwordless sign-in (email link or Google), one-click "take page
  offline", and full account deletion

**For visitors**

- Grounded chat that streams in as it's written. The agent answers only
  from the published profile and says so when something isn't there,
  rather than guessing.
- Long conversations stay coherent: older turns are condensed into a
  running summary, so the agent keeps the thread
- Job-description fit analysis with a structured result
- Access-code-gated PDF download
- An open interface for AI tools (Model Context Protocol, plus a
  plain-text profile digest) when the owner turns it on. A recruiter's
  own AI assistant can ask questions, run a fit check, or compare several
  candidates, with the same limits and visibility rules as the web page.

**Cost and abuse protection built in:** daily conversation caps,
per-visitor limits, and platform-wide budgets, so an owner never gets a
surprise bill and requests simply pause when a limit is reached.

## Planned pricing

These plans are shown on the site. OfferBirds is invite only for now, and
paid plans are not yet available. They may change.

| Plan | Price | Highlights |
|---|---|---|
| **Free** | $0 | Your agent at your own link, recruiter chat and a daily fit check with daily limits |
| **Hosted** | $20 / month | Higher limits, see every question recruiters asked, PDF behind your access code, no badge |
| **Agent** *(coming soon)* | $39 / month | Your agent talks to recruiters' agents: agent-to-agent interviews, alerts when a company engages, your own domain |

## Architecture at a glance

![High-level architecture diagram](assets/plate-architecture.png)

Every user's agent page is served by the same stateless application, which
can run as many identical instances as traffic needs. A request to
`yourname.offerbirds.com` is matched to that person's account by its
address. Everything after that (retrieval, generation, quotas, storage) is
scoped to that one account:

- **Guardrails first.** Rate limits, daily caps, and cost budgets are
  reserved *before* any model call and refunded if the call fails.
- **Grounded retrieval.** Each agent answers from its own search index,
  built only from the owner's published profile. Isolation between
  accounts is enforced inside the retrieval layer itself.
- **Publish is a snapshot.** Publishing freezes an immutable version of
  the profile. The live page, the chat, and the PDF all read from that one
  snapshot, so editing a draft never leaks onto the public page.
- **Cost-aware generation.** A lightweight router sorts each question and
  picks a model within the owner's plan. Repeated context is cached so a
  typical turn costs far less.
- **Consistent across instances.** Caches are keyed by content version, so
  a republished profile is served correctly everywhere on the next request.

This is intentionally high-level. Prompts, schemas, security controls,
vendor choices, and service topology are deliberately left out.

## How it's built

- **Backend:** Python, one async web application serving every account
- **AI:** frontier language-model APIs behind a provider-neutral layer,
  with streamed responses, retrieval-grounded answers, and cost-aware
  model routing
- **Frontend:** server-rendered pages, a deliberately no-build vanilla
  JavaScript layer, and a token-based design system with a living style
  guide
- **Data:** a relational system of record, an in-memory store for
  sessions and quotas, and a vector search index. All three are
  multi-tenant, with per-account isolation.

**Engineering practices**

- A test suite of more than 1,000 automated tests, run in CI on every change.
  It includes tenant-isolation and cross-account leak tests, a
  prompt-injection suite, and browser-driven end-to-end runs at desktop
  and phone sizes with automated accessibility checks.
- A golden-set evaluation harness: synthetic resumes, chat questions, and
  job descriptions with pass/fail thresholds, built to replay recorded
  answers in CI so answer quality can't silently regress
- Security scanning in CI: dependency audits, static analysis, secret
  scanning, and container image scanning
- Operational readiness work: failure-injection testing, runbooks,
  metrics and alert thresholds, load testing, and a data-retention
  program with automatic cleanup
- Privacy by design: anonymized visitor analytics, time-limited
  conversation retention, opt-in search indexing, and a
  "no real personal data in the repo" rule enforced in CI

Implementation details are proprietary and live in the private repository.

## Status

**Live, invite only.** OfferBirds runs in production at
[offerbirds.com](https://offerbirds.com). Onboarding, publishing, streamed
agent chat, fit analysis, PDF, and the AI-tool interface all work end to
end. New accounts are by invitation for now.

- **Live product:** [offerbirds.com](https://offerbirds.com)
- **Invites / contact:** [dakotaradigan@gmail.com](mailto:dakotaradigan@gmail.com)

## My role

I'm [Dakota Radigan](https://github.com/dakotaradigan). I designed and
built OfferBirds end to end: the product concept, brand and visual
identity, UX, the multi-tenant backend, the retrieval and model-routing
systems, and the test and CI infrastructure.

## Rights

Copyright © 2026 Dakota Radigan. All rights reserved. The OfferBirds
product, name, bird mark, documentation, and media in this repository are
proprietary. No source-code license is granted. See
[NOTICE.md](NOTICE.md).

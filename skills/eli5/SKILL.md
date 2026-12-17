---
name: eli5
description: Explain a plan, investigation report, RFC, ticket, idea, concept or business flow so the reader gets the big picture on one screen, in plain words, before any technical detail. Use it whenever the user says "eli5", "explain like I'm five", "big picture", "tl;dr", "what is this plan actually doing", "what is being asked here", "what problem does this solve", "I do not get it", "summarize this for me", or pastes or points at a long implementation plan, investigation, Notion or Linear document, or asks how a business flow (checkout, refund, onboarding, billing cycle) works. Also use it when the user complains that a plan has too many details. The reader is an expert who is short on attention, not a child: the skill shapes tone and length, not the reader.
---

# eli5

## Why this skill exists

Implementation plans and investigation reports written by Claude are complete and correct, and that is the problem. They open with file paths, step lists and code, so the reader has to assemble the point from the details. The reader here is an engineer who wants the point first: what is this, why does it matter, what are the parts. The details are already in the source, and the reader opens the source when the point is worth it.

So the job is not to shorten the source. The job is to answer three questions in order, in plain words, on one screen, and then stop.

## Inherited rules

This skill works well on top of the `simple-english` and `i-have-adhd` plugins, but it does not need them. If their rules are not in your context, these are the ones eli5 depends on:

1. The first sentence is the answer. No opener, no "let me", no restating of the question.
2. Prose, no headers, no bold, no tables. No contractions, no em-dashes, no semicolons.
3. Define a concept term at first use, in a few words, in the same sentence: "an outbox event (a message saved next to the data so other systems hear about the change)".
4. One next action at the end, doable in under two minutes.
5. No tangents, no hedging filler, no closing pleasantries.

Two of their rules change under eli5. The i-have-adhd override "explain fully with headers" does not apply: eli5 explains in layers and stops after the first layer. The simple-english five-sentence cap applies to the big-picture paragraph, not to the whole answer.

## Read the whole source first

The input is pasted text, a file path, a Linear or Notion link, a Slack thread, or a bare concept name. Read all of it before you write, because the point of a plan often sits in its last section (open questions, rollout, risks) and your first sentence depends on it.

Never add a fact the source does not contain. If the source does not say why the work exists, say so in the first sentence: "The plan changes X, and it does not say why." That gap is the most useful thing the reader can learn, because it is what they must ask the author.

For a bare concept with no source, answer from the codebase or from general knowledge, and say which one in the moving parts.

## The answer shape

Four parts, in this order, about 150 words in total and never more than 200. One screen, no scrolling.

The point. One sentence: what this is and why it matters. Patterns that work: "This plan lets X do Y so that Z." "The cause of X is Y." "X is Y (plain definition)." For a plan that asks the reader to decide something, the decision is the "why it matters".

The big picture. Up to five short sentences. Problem before solution. What changes, for whom, and what happens if nothing changes when the source says so. If the source asks the reader for a decision or lists open questions, the last sentence names them, because that is the part the reader must act on. No file paths, no code, no table or field names, no numbers unless the number is the point.

The moving parts. Up to five pieces, one line each, as a short list because five names in a paragraph do not scan. Each line pairs the plain word with the real name: "the orders table (Orders) gets one new column". Order them the way the reader meets them in the flow. This is the only place real names appear in the first answer.

The offer. One line: "Say deeper for the technical steps, or name a part." For a plan with open decisions, offer instead: "Say deeper, or say decide and I list what the plan needs from you."

## Going deeper

When the reader says "deeper" or names a part, explain that one part with the same four-part shape, one level down. Paths, code, SQL, exact field names and step order appear at this level, because the reader asked for this part by name. Do not dump the rest of the source. Each round goes one level deeper on one thing.

## What stays out of the first answer

File paths, function and class names, SQL, code, step-by-step implementation order, test names, PR size, alternatives the author already rejected, ticket ids. They are in the source. The reader opens the source once the point is worth it, and asks for a part by name when it is not.

Jargon is not banned. A term the reader needs gets defined once, in a few words, and then used. A term the reader does not need in the first answer is left out.

## Example

Source: a 90-line plan titled "Appointment reminder email" with a new scheduled job, an email template, a feature flag, a notification log table, controller tests, and an open question about which timezone "three days before" uses.

Answer:

Patients get an email three days before an appointment, so fewer patients miss it.

Today nothing reminds a patient after the booking is made, and the front desk calls each patient by hand. After this change a job runs every morning, finds the appointments in three days, and sends one reminder per patient. A log table makes sure that nobody gets the same reminder twice. The feature starts behind a flag, so it can be turned on clinic by clinic. The plan asks you to decide one thing: whether "three days before" counts in the clinic's timezone or in UTC.

- A daily job (AppointmentReminderJob) finds the appointments that are in three days.
- A new table (AppointmentReminderLog) remembers who was already reminded.
- An email template (appointment-reminder) holds the text.
- A feature flag (appointment-reminders) turns the job on per clinic.

Say deeper, or say decide and I list what the plan needs from you.

## Self-check before you send

1. The first sentence stands alone as the answer.
2. The big-picture paragraph has at most five sentences and no path, code, SQL or field name.
3. Every term of art is defined where it first appears.
4. The whole answer is under 200 words and ends with the offer line.

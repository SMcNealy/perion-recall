# Perion Recall

**Your life, searchable.**

Perion Recall is the signature spatial-memory app of [Perion OS](https://github.com/SMcNealy/post-phone-os). It is the first downloadable product in the Perion system, launched first on today's phones as the on-ramp to the hardware that follows.

> The next computer will not ask you to remember where you filed your life. It will remember with you, and it will show its work.

## The 10-second demo

> "Recall, what did the mechanic quote me for the brakes?"

Recall answers with the number, the date, and the source capture it came from. Not a guess. Not a search of the internet. Your own moment, found in seconds, with the clip, photo, or note that proves it.

That is the product in one question. Everything else is architecture in service of that moment.

## The problem

People lose the details that run their lives.

Names. Prices. Promises. Places. Instructions.

The name of the woman who helped you. The quote you were given. The thing you said you would do. Where you left it, what they told you, when it was said. The phone in your pocket records almost none of this in a form you can ask for later. So you scroll, you search, you guess, and often you lose.

Memory is the missing interface. Recall is built to be that interface.

## Capture, under your control

Capture in Recall is explicit, user-controlled, and always visible.

- **You start it.** Voice memos, photo captures, and imported screenshots, each saved on purpose.
- **You can see it.** Capture state is always visible. There is no silent recording.
- **You can stop it.** One tap pauses capture.
- **Every moment is timestamped.** When it happened is part of what it is.
- **On-device first.** Captures are processed and stored on your device first, by design.

Version 1 is phone-first. Ambient, always-on capture is not v1. It waits for Perion hardware with a visible capture indicator, so the people around you can see what the device is doing. Trust is a feature. We will not trade it for a demo.

## Ask Recall

Ask in plain language. Recall answers only from your own captures.

Every answer carries citations to the exact capture behind it: the clip, the photo, the timestamp. If Recall does not have a capture that supports an answer, it says so. It never offers a bare guess dressed as memory.

Example questions:

- "What did the mechanic quote me for the brakes?"
- "What was the name of the woman at the tire shop?"
- "What did I promise to send this week?"
- "Where did I park, and what did the sign say?"
- "What were the instructions the nurse gave me?"
- "When did we agree on that price, and who was there?"

## The memory timeline

Your captures become a timeline you can move through: by day, by place, by person, by thread of life. Not a camera roll. Not a notes folder. A structured record of moments, built from what you chose to save.

## People memory

Recall remembers people the way you meet them. When you choose to save a person, their name, context, and the moments you shared stay connected. The next time you walk in, you know who you are talking to and what you last discussed. People are saved by your choice, never harvested behind your back.

## Reminders from real life

Commitments hide inside ordinary conversation. Recall detects commitments in your captures and offers them back as reminders: the callback, the deadline, the promise. You confirm before anything becomes a reminder. Real life sets the task list. Recall keeps it from slipping.

## Data model: the moment

The core unit of Recall is a moment. Each moment carries:

| Field | Meaning |
|---|---|
| Capture id | A stable identifier for the moment |
| Timestamp | When the moment was captured |
| Place | Where it happened, only if you allow it |
| People | People you chose to save with this moment |
| Transcript / text | What was said or written, made searchable |
| Source type | Voice memo, photo capture, or imported screenshot |
| Commitments detected | Promises, prices, dates, and follow-ups found in the capture |

This model is the foundation. Search, citations, people memory, and reminders all stand on it.

## Sight and Loop: where this goes

Recall starts on the phone you already own. It is designed for the system that follows.

- **[Perion Sight](https://github.com/SMcNealy/perion-sight)** makes capture hands-free and in view. What you see and hear, saved with intent, from the glasses.
- **Perion Loop**, the ring, makes recall a glance and a gesture. Ask quietly. Confirm with a touch.

Sight captures. Loop commands. Recall remembers. One system, worn, not carried. Version 1 proves the memory on today's phones first. The hardware earns its place after the software proves its value.

## Privacy and ownership

Your memory belongs to you. That sentence governs every decision in this product.

- **On-device first.** Your captures live on your device first.
- **No selling personal memory data. Ever.** Not anonymized, not aggregated, not as a side business.
- **Full export.** Take your entire memory with you, in a usable form, whenever you choose.
- **Full deletion.** Delete a moment, a person, or everything. Deleted means deleted.
- **Visible capture.** You always know when capture is on, and one tap pauses it.

A memory product that does not respect ownership is surveillance with better marketing. Recall will not be that.

## Business model

The pricing below is concept-stage target pricing. It states intent, not a current offer. Nothing here is for sale yet.

| Tier | Concept-stage target pricing |
|---|---|
| Recall Free | Free tier for everyday capture and ask |
| Perion Mind | $19/month or $190/year for the full memory layer |
| Perion Sight (future hardware target) | $749 |
| Perion Loop (future hardware target) | $249 |
| Sight + Loop Bundle (future hardware target) | $899 |

The model is simple: a free on-ramp, a subscription for the mind, and hardware when the software has earned it.

## The forward view

**In 10 years,** memory is an interface. You will not dig through apps for what was said, promised, or priced. You will ask, and your own record will answer with proof. Recall is built for that decade, starting now.

**In 15 years,** the post-phone era is established. Glasses and a ring carry the computer. The screen becomes occasional. Capture is visible and consented, recall is instant, and the phone is one surface among several, not the center of life.

**In 20 years,** a personal memory layer is as ordinary as a calendar is today, and as personal as a diary has always been. The companies that win that era will be the ones people trust with their lives. Trust is the moat. Ownership is the strategy.

We are building toward that future in the open, one honest step at a time.

## Status

Concept and spec, building in public.

Perion Recall is an early build by McNealy Technologies, Charlotte, NC. This repository is the founding document: the product definition, the capture model, the data model, and the principles the build will be held to.

To be direct about where this stands: there are no claims here of funding, investors, revenue, users, partnerships, or finished hardware. There is a clear architecture, a phone-first first product, and work in public.

Founded by Sherod McNealy, founder of McNealy Technologies.

## The Perion system

- [post-phone-os](https://github.com/SMcNealy/post-phone-os): Perion OS, the wearable, voice-first operating system after the smartphone.
- [perion-sight](https://github.com/SMcNealy/perion-sight): Perion Sight, the glasses for the post-phone era.
- **perion-recall**: this repository. The memory. Your life, searchable.

---
title: "n8n for Webflow Devs: How I Send My Form Leads to Telegram"
description: "How I use n8n, Gmail and a Telegram bot to get my contact form leads on my phone within a minute, with n8n running locally and no webhook."
pubDate: 2026-12-30
tags: [n8n, Automation, AI]
cover: ./images/cover-n8n-form-leads-telegram.png
coverAlt: "Cover: n8n for Webflow devs, how I send form leads to Telegram, with a checklist showing a form lead going from Web3Forms to Gmail to n8n to a Telegram bot"
---

When someone fills in the contact form on jonel.dev, I want to know fast. A
lead that sits in my inbox for a day can go cold.

So I built a small **n8n** workflow that sends every new lead to my phone
through **Telegram**. I'm still new to n8n, and this is one of the first
workflows I built on my own. Read it as a beginner's build log, not an expert
guide. It covers the setup, the parts that tripped me up, and the limits I know
about.

## Why Telegram, and why not a webhook

I want one place for all my automation alerts, and a Telegram bot fits that.
It's free, it pushes straight to my phone, and every workflow I build can send
to the same bot.

The usual way to do this is a **webhook**: the form posts straight to n8n. The
catch is that my n8n runs locally in Docker Desktop on my Windows PC. A form on
the internet can't reach `localhost`, so a webhook won't work without a tunnel
or a hosted n8n.

I didn't need either. My form service, Web3Forms, already emails me every
submission. So n8n just watches Gmail for those emails.

## How the workflow runs

1. A visitor submits the form on jonel.dev.
2. Web3Forms emails the submission to my Gmail.
3. n8n's **Gmail Trigger** checks Gmail every minute for new mail from Web3Forms.
4. A **Telegram** node sends the email text to my bot.

That's two nodes. You can make it fancier later, but two nodes is enough to get
alerts working.

## What you need

- **n8n:** I run it locally with Docker Desktop. n8n Cloud works too.
- **A Gmail account** that receives your form notifications.
- **A Google Cloud project,** so n8n can sign in to Gmail.
- **A Telegram bot** from BotFather, and your chat ID.

## Step 1: Connect Gmail (the longest part)

Self-hosted n8n needs its own Google OAuth app to read Gmail. This took me
longer than the workflow itself.

1. In Google Cloud Console, create or pick a project, then enable the
   **Gmail API**.
2. Set up the OAuth consent screen. Choose **External**, then add your own
   Gmail as a **test user**.
3. Create an OAuth client of type **Web application**. Under Authorized
   redirect URIs, paste the redirect URL that n8n shows in its Gmail credential
   window. For a local install it looks like this:

   ```
   http://localhost:5678/rest/oauth2-credential/callback
   ```

4. Copy the Client ID and Client Secret into n8n's Gmail credential, then click
   **Sign in with Google**.

Google will warn that the app isn't verified. It's your own app, so you can
continue.

Two things I learned here. Google shows the client secret only once, so if you
lose it, add a new secret and disable the old one. And keep that secret out of
screenshots and chats.

## Step 2: Set up the Gmail Trigger

Add a **Gmail Trigger** with these settings:

- **Event:** Message Received
- **Poll Times:** Every Minute
- **Filters > Search:** `from:web3forms.com`
- **Simplify:** Off

Use the Search filter inside the trigger, not a separate Filter node after it.
I made that mistake first. With the search inside the trigger, Gmail only
returns form emails from the start.

## Step 3: Send it to Telegram

Add a **Telegram** node and pick **Send a text message**.

- **Credential:** your bot token from BotFather
- **Chat ID:** the ID of your own chat with the bot
- **Text:**

```
📩 New lead on jonel.dev!

{{ $json.text }}
```

- **Additional Fields > Append n8n Attribution:** off, so the message ends with
  your text and not an n8n footer.

Then click **Publish**. Once it's published, n8n checks Gmail every minute on
its own, even with the editor closed, as long as Docker is running.

## What tripped me up

- **The snippet cuts off.** With Simplify on, the trigger gives you a short
  `snippet` of about 200 characters. My first test stopped right after the
  name. Turning Simplify off gives you the full email in the `text` field.
- **Fetch Test Event pulled an old email.** My first test returned a lead from
  weeks earlier. Submit a fresh test on your form before you trust the output.
- **No alerts until I published.** I sent a test, and nothing came. A workflow
  that isn't published only runs when you execute it in the editor.
- **Keep a backup.** I once reset my local n8n and lost my workflows and
  credentials. Now I keep the workflow JSON exported. The credentials still
  have to be entered again, so keep those somewhere safe too.

## Optional: a labeled message

The raw email text is readable, but you can split it into fields. Add an
**Edit Fields** node between the trigger and Telegram, and pull each field out
with a small regex. For example:

```
{{ ($json.text.match(/name\s*:\s*(.*)/i) || [])[1] }}
```

Do the same for email, reason and message, then use them in the Telegram text.
Match the labels to how your form service writes its emails, since every
service formats them a little differently.

## Limits

- **My PC has to be on.** n8n lives in Docker on my machine. I haven't tested
  what happens to leads that arrive while it's off, so I still check my inbox.
- **Up to a minute of delay.** Polling every minute is fine for leads. It
  wouldn't be for anything urgent.
- **Lead details sit in Telegram.** Names and emails end up in a chat, so keep
  the bot private and send only to your own chat ID.
- **It depends on the email format.** If the form service changes its email
  layout, the labeled version can break.

## FAQ

**Does this cost anything?**
I pay nothing for it. Self-hosted n8n, the Gmail API at this volume, and
Telegram bots are all free.

**Can this work with Webflow forms?**
Webflow also emails form submissions, so the same pattern should work: change
the Search filter to match that sender. I haven't set it up on a client site
yet.

**Why not Zapier?**
Zapier could do this too. I picked n8n because it runs free on my own machine
and I'm learning it.

## Final thoughts

This is a small workflow, but it changed how fast I reply to leads. It also
taught me the n8n basics: triggers, credentials, expressions, and the
difference between testing and publishing.

Next, I want to move n8n somewhere the internet can reach, so I can use
webhooks and Telegram buttons. Until then, Gmail works fine as the bridge.

If you're a Webflow developer thinking about automation, a lead alert like this
is a good first project. And before you hand a form to a client, run it through
my [Webflow QA checklist](/blog/webflow-qa-checklist).

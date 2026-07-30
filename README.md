# InstaLead — Instagram Comment and Story Reply Lead Capture

Turn Instagram comments and story replies into real leads, automatically, without anyone on your team sitting around copying and pasting DMs all day.

## Why this exists

If you've ever run a "comment GUIDE below" post or told your followers to "reply to this story for the link," you already know the problem. The first hour is fine. You can keep up. Then the comments keep coming in overnight, or while you're filming the next post, or just while you're living your life, and suddenly you've got forty people who commented a trigger word and never got a reply. Some of them followed up asking why nothing happened. Most of them just moved on.

This project fixes that by watching for comments and story replies in real time, replying publicly right away, and following up with a private message that actually delivers what was promised — a guide, a discount code, a booking link, whatever the offer is. Every one of those interactions gets logged so you know exactly who came in, from which post or story, and whether they were followed up with.

Under the hood, the private messaging part is handled through instantDM, which takes care of actually getting the message into the person's inbox reliably and within Instagram's messaging rules, so you're not stuck reinventing that piece from scratch.

## What it actually does

- Watches comments on your posts and replies on your stories for specific trigger words
- Posts a public reply right away so the person knows something is happening
- Sends the real content — link, PDF, code, whatever — as a private message through instantDM
- Keeps track of every lead: who they are, what they replied to, when, and what they were sent
- Avoids sending the same person the same DM twice for the same campaign
- Pushes leads out to wherever you actually work — a spreadsheet, Airtable, a CRM, or a plain webhook
- Handles Instagram's rate limits and the 24-hour messaging window without you having to think about it

## How the flow actually works

Someone comments "GUIDE" under one of your posts. Instagram sends that event to the bot through a webhook. The bot checks the comment text against your list of trigger words — it's not picky about capitalization, stray punctuation, or the odd emoji tacked on the end, so "guide!!" or "Guide 🙌" still counts as "GUIDE."

Once it matches, two things happen almost immediately. First, a public reply goes out under the comment itself, something like "Sent, check your DMs." That does two jobs at once: it tells the commenter their trigger worked, and it's a visible engagement signal on the post. Second, the bot hands off to instantDM to deliver the actual private message — the guide link, the code, the qualifying question, whatever the campaign calls for.

Story replies work a little differently on the backend, since Instagram sends them through the regular messaging webhook rather than the comments one, with a reference back to the story itself. The bot checks for that story reference, matches it against your triggers the same way, and can respond conversationally if you've set up a short back-and-forth — asking whether someone's a beginner or advanced, for example, before sending the right link.

Every one of these interactions, whether it came from a comment or a story reply, gets written down with the username, the source post or story, the trigger word, the timestamp, and whether the DM through instantDM actually went out or hit the 24-hour window limit. That record is what gets pushed on to your spreadsheet, CRM, or webhook.

```mermaid
flowchart TD
    A[Comment on a post or reply to a story] --> B[Webhook event received]
    B --> C[Check text against trigger list]
    C -->|No match| D[Log as a normal interaction, no lead]
    C -->|Match found| E[Post public reply]
    E --> F{Within the 24-hour messaging window?}
    F -->|Yes| G[Send private message via instantDM]
    F -->|No| H[Queue a message request instead]
    G --> I[Record the lead: user, source, trigger, time]
    H --> I
    I --> J{Integration configured?}
    J -->|Yes| K[Push to spreadsheet, CRM, or webhook]
    J -->|No| L[Store locally]
    K --> M[Optional Slack or email alert]
    L --> M
    M --> N[Lead shows up ready for follow-up]
```

## Where the pieces sit

```mermaid
flowchart LR
    subgraph Instagram
        A1[Comments]
        A2[Story replies]
    end

    subgraph Backend
        B1[Webhook listener]
        B2[Trigger matching]
        B3[Send queue]
        B4[instantDM delivery]
        B5[Lead logging]
    end

    subgraph Where leads land
        C1[Spreadsheet or Airtable]
        C2[CRM]
        C3[Slack or email alert]
        C4[Custom webhook]
    end

    A1 --> B1
    A2 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> C1
    B5 --> C2
    B5 --> C3
    B5 --> C4
```

## A note on the messaging layer

Instagram's rules around messaging are strict, and honestly they should be — nobody wants their DMs flooded by bots. You generally can only message someone freely within 24 hours of them interacting with you, and there are rate limits on how fast you can send. This project doesn't try to work around any of that. It queues messages so they go out at a reasonable pace, checks the timestamp of the original comment or reply before attempting a DM, and falls back to a message request if the window has already closed. instantDM handles the actual delivery mechanics on top of that, so the messaging stays compliant without extra work on your end.

## Tech stack

| Layer | What's used |
|---|---|
| Backend | Node.js, Express |
| Messaging delivery | instantDM, on top of the Instagram Graph API |
| Queueing | Redis with BullMQ |
| Storage | PostgreSQL or MongoDB, whichever you prefer |
| Integrations | Google Sheets, Airtable, Slack, custom webhooks |
| Hosting | Docker-ready, works fine on Render, Railway, or your own server |

## Getting it running

```bash
git clone https://github.com/your-username/instalead.git
cd instalead
npm install
cp .env.example .env
```

Fill in your `.env` file:

```env
IG_ACCESS_TOKEN=your_long_lived_access_token
IG_BUSINESS_ACCOUNT_ID=your_ig_business_id
WEBHOOK_VERIFY_TOKEN=your_custom_verify_token
APP_SECRET=your_meta_app_secret

INSTANTDM_API_KEY=your_instantdm_api_key

GOOGLE_SHEETS_ID=
AIRTABLE_API_KEY=
SLACK_WEBHOOK_URL=
CUSTOM_LEAD_WEBHOOK_URL=

TRIGGER_KEYWORDS=GUIDE,PDF,PRICE,INFO
DM_COOLDOWN_HOURS=24
```

Then start it up:

```bash
npm run dev
```

In your Meta App dashboard, go to Webhooks and subscribe to `comments`, `messages`, and `messaging_postbacks`, then point the callback URL at:

```
https://your-domain.com/webhooks/instagram
```

## Setting up trigger rules

Each trigger word gets its own public reply and its own private message, so different campaigns can run side by side without stepping on each other.

```json
{
  "triggers": [
    {
      "keyword": "GUIDE",
      "publicReply": "Sent, check your DMs",
      "dmMessage": "Here's your free guide: https://yourlink.com/guide",
      "tag": "lead-magnet-guide"
    },
    {
      "keyword": "PRICE",
      "publicReply": "Just sent you the details",
      "dmMessage": "Here's our pricing sheet: https://yourlink.com/pricing",
      "tag": "pricing-inquiry"
    }
  ]
}
```

## Who this is actually useful for

A coach running "comment GUIDE for my free challenge" doesn't have to babysit the post anymore. An online store offering "reply to this story for ten percent off" can run that promotion at any hour without a person manually sending codes. A local restaurant taking bookings through comments gets a consistent, immediate response instead of a delayed one that loses the customer's interest. A course launch can run a short qualifying conversation through story replies before sending the checkout link, so the people who get that link are actually warm.

## What's still being worked on

There's more that could go into this over time — better intent detection so it's not purely keyword matching, support for triggers in more than one language, an actual dashboard instead of raw log exports, and testing different public reply wording against each other to see what performs better. None of that is required to run the core system today, but it's on the list.

## Contributing

Open an issue first if you're planning a bigger change, just so the direction makes sense before anyone spends time on it. Otherwise, fork the repo, branch off, and open a pull request when it's ready.

## A note on compliance

This uses the official Instagram Graph API and relies on instantDM for the messaging layer, both of which operate within Meta's platform terms and Instagram's messaging policies. That means respecting the 24-hour window and not sending anything to someone who hasn't actually interacted with you first. Worth keeping in mind if you're extending this for your own use case.

## License

MIT. See the LICENSE file for the full text.

<div align="center">

<a href="https://t.me/duofield_chat_bot?start=github"><img src="assets/banner.png" alt="Duofield: anonymous chat on Telegram. Free, no signup, 7 languages." width="100%"></a>

# Duofield — anonymous chat on Telegram

**Talk one-on-one with random people from all over the world.<br>Free, no signup, no app to install.**

[![Open @duofield_chat_bot in Telegram](https://img.shields.io/badge/Telegram-%40duofield__chat__bot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/duofield_chat_bot?start=github)
[![Website: duofield.com](https://img.shields.io/badge/Website-duofield.com-0B5F96?style=for-the-badge)](https://duofield.com/)

[![Free to chat](https://img.shields.io/badge/cost-free%20to%20chat-2ea44f)](#-whats-free-whats-paid)
[![No signup](https://img.shields.io/badge/signup-none-2ea44f)](#-get-started-in-30-seconds)
[![7 languages](https://img.shields.io/badge/languages-7-0088cc)](#-languages)
[![Adults only: 18+](https://img.shields.io/badge/age-18%2B-c0392b)](#-safety)

</div>

> Remember striking up a conversation with a stranger on a long train ride? Duofield brings that to Telegram. Tap one button and you're chatting one-on-one with someone new, and neither of you has to say who you are.

---

## 📖 Contents

- [What is Duofield?](#-what-is-duofield)
- [Why Duofield](#-why-duofield)
- [Features](#-features)
- [How matching works](#-how-matching-works)
- [Get started in 30 seconds](#-get-started-in-30-seconds)
- [Commands](#-commands)
- [What's free, what's paid](#-whats-free-whats-paid)
- [Privacy](#-privacy)
- [Safety](#-safety)
- [Languages](#-languages)
- [Under the hood](#-under-the-hood)
- [FAQ](#-faq)
- [Links](#-links)
- [About this repository](#-about-this-repository)

## 🎭 What is Duofield?

Duofield is a free Telegram bot for anonymous one-on-one chat. Open [@duofield_chat_bot](https://t.me/duofield_chat_bot?start=github), tap **🔎 Find a chat**, and you're talking to a random person as soon as someone compatible is searching too. There's no signup and no app to install, and you only fill in a profile if you want one.

The bot sits between you and your partner and relays every message, so each of you only ever sees what the other sends. Your Telegram name, @username and phone number are never shown. Type `/next` for someone new or `/stop` to leave, and the connection is gone.

```mermaid
sequenceDiagram
    actor You
    participant Bot as Duofield bot
    actor Partner as Stranger
    You->>Bot: Hi! Where are you from?
    Bot->>Partner: Hi! Where are you from?
    Partner->>Bot: Hey! Italy, and you?
    Bot->>You: Hey! Italy, and you?
    Note over You,Partner: Each side sees only the messages, never a name, username or phone number
```

It's the "talk to a stranger right now" idea of Omegle (which closed in 2023), rebuilt for Telegram: text first, photos and voice when you're ready, and moderation on every message.

**Who it's for:**

- People who want a quick, low-stakes conversation without building a profile
- Language learners who want real practice with native speakers
- Night owls and travellers looking for someone awake on the other side of the world
- Anyone who misses the serendipity of meeting a stranger online

Duofield is for adults only: you must be 18 or older to use it.

## 💡 Why Duofield

| You want… | Duofield gives you… |
|---|---|
| To chat **right now** | Instant matching when someone compatible is online, plus Mixer evenings when everyone searches at once |
| **No signup** | It runs inside Telegram, which you already have. No app, no email, no password |
| To **stay anonymous** | Your partner never sees your Telegram name, @username or phone number |
| To **choose who you meet** | Chat with a girl or a guy on any search, for 2 Coins or two short ads |
| To **feel safe** | Filters for spam, links and phone numbers, a first-minute hold on photos and videos, `/report` and `/block` |
| To chat **in your language** | The bot speaks English, French, Indonesian, Italian, Turkish, Persian and Russian |
| **No surprise bills** | Chatting is free. Extras are one-time Telegram Stars purchases, never a subscription |

## ✨ Features

### 🎯 Matching

- **One tap to chat.** Tap 🔎 Find a chat and you're paired as soon as someone compatible is searching too.
- **Chat with a girl or a guy.** Add a gender filter to any search for 2 Coins, charged only once someone is found, or watch two short ads instead.
- **Your language first.** The matcher prefers someone who uses the bot in your language, but never makes anyone wait more than 30 seconds for it.
- **A good first chat.** If you're new, the bot tries to pair you with someone who has had real conversations recently, under the same 30-second rule.
- **No instant rematches.** You won't meet the same person again within 30 minutes, unless they're the only one around.
- **A waiting list for quiet hours.** Tap 🔔 and the bot messages you the moment someone compatible shows up, for the next 12 hours.
- **Reconnect.** Had a great chat? `/reconnect` invites your last partner back for another one.

### 🎉 Mixer evenings

At announced times, everyone is invited to look for a chat at the same moment, so matches happen in seconds. The bot announces each Mixer 30 minutes before it starts. You can turn the announcements off with 🔔 Notifications in your profile.

### 🔭 Discover

Browse other people's profiles, like the ones you enjoy and send a chat request. If they accept, a chat opens. Every profile shows how many likes it has, and you get 2 free chat requests a day. Turn on **Discoverable** in your profile so others can find you too.

### 💬 What you can send

| Message type | Relayed to your partner? |
|---|---|
| Text and emoji | ✅ |
| Stickers | ✅ |
| Voice messages | ✅ |
| Photos, videos, video notes and GIFs | ✅ after the chat's first minute (right away for VIP) |
| Files, music, polls, locations and contacts | ❌ never, because a location or a contact card could give away who you are |

If something can't be sent, the bot tells you instead of silently dropping it.

## 🔄 How matching works

```mermaid
flowchart LR
    A(["🔎 Find a chat"]) --> B["You join the queue"]
    B --> C{"Someone compatible<br>is searching?"}
    C -->|yes| D["You're paired and both<br>leave the queue at once"]
    C -->|not yet| E["You wait. The longest<br>waiting is matched first"]
    E --> C
    D --> F["Chat: the bot relays<br>every message"]
    F -->|"/next"| A
    F -->|"/stop"| G(["Chat over"])
```

1. **You join a queue.** Everyone who wants a partner right now waits in the same line.
2. **The matcher looks for a partner.** If someone compatible is waiting, you're paired at once. If not, you wait for the next compatible person to tap the button. Whoever has waited longest goes first.
3. **Filters are mutual.** A filtered search only matches people who fit both sides' filters, so a narrow filter can mean a slightly longer wait.
4. **Messages are relayed, not connected.** You never connect to your partner directly. The bot forwards each message, which keeps you both anonymous and lets moderation check every message. Ending a chat simply means the bot forgets the pairing.

At busy times a match takes seconds. At quiet hours it can take a few minutes: after 45 seconds the bot tells you how many people are online and suggests [Discover](#-discover), and a search stops on its own after 4 minutes, so you're never left waiting without knowing it. VIP members go to the front of the queue.

📝 More detail: [How random chat matching actually works](https://duofield.com/blog/how-random-chat-works/)

## 🚀 Get started in 30 seconds

1. Open **[@duofield_chat_bot](https://t.me/duofield_chat_bot?start=github)** in Telegram, on your phone, computer or the web.
2. Tap **Start**. The bot asks once whether you're a guy or a girl, so filtered searches can find you.
3. Tap **🔎 Find a chat** and say hi 👋
4. Use `/next` to meet someone new, or `/stop` to leave.
5. *Optional:* set up your **👤 Profile** (name, photo, city) to unlock 🔭 Discover and get better matches.

## 📟 Commands

| Command | What it does |
|---|---|
| `/start` | Open the main menu |
| `/search` | Find a chat with anyone, or with a girl or a guy |
| `/next` | Skip to someone new |
| `/stop` | End the chat |
| `/report` | Report your partner (this also blocks them). Works during a chat and up to 10 minutes after it |
| `/block` | Never be matched with your partner again |
| `/whois` | See your partner's profile: only what they chose to share |
| `/reconnect` | Invite your last partner back for another chat |
| `/discover` | Browse profiles, like them and send chat requests |
| `/profile` | Your profile and settings: name, photo, age, language, Discover, notifications |
| `/mystats` | Your stats |
| `/coins` | Your Coins balance and Coins packs |
| `/mypoints` | Your Points balance |
| `/getad` | Watch a short ad to earn Points |
| `/vip` | VIP and the 24-hour pass |
| `/invite` | Your invite link: every 3 friends who chat earn you 3 days of VIP |
| `/help` | How it works, plus the full command list |
| `/forgetme` | Delete your data (once a month) |
| `/terms` | Terms of Service |
| `/support` | Account and safety help |
| `/paysupport` | Help with a Telegram Stars payment |

## 🪙 What's free, what's paid

**Always free:** matching, chatting, photos, voice and videos, `/next`, `/stop`, `/report`, `/block`, and 2 Discover chat requests a day.

A few **extras** cost Coins, or Points that you earn by watching short ads:

| Extra | With Coins | Or with ads |
|---|---|---|
| Chat with a girl or a guy (per search, charged only once someone is found) | 2 Coins | 2 short ads |
| Another Discover chat request (after your 2 free ones) | from 3 Coins | 3 short ads, up to 6 requests a day |
| Invite your last partner back (`/reconnect`) | 5 Coins | — |
| Swap @usernames, only if you both agree | 5 Coins | — |

**Getting Coins and Points for free:**

- 🎁 4 free Coins to start, plus 1 more every day (up to 6)
- 📺 10 Points for every short ad you choose to watch (`/getad`)
- 👥 3 days of VIP for every 3 friends who join with your link and complete a chat (`/invite`)

**Optional purchases** with Telegram Stars are one-time, never a subscription, so there's nothing to cancel:

| Purchase | Price |
|---|---|
| Coins packs | from 15 ⭐ |
| 24-hour pass (all VIP perks) | 25 ⭐ |
| VIP for 1 week | 100 ⭐ |
| VIP for 1 month | 300 ⭐ |
| VIP for 1 year | 2,400 ⭐ |

**VIP includes:** a gender filter and a language filter (any of the 7 languages) on every search at no extra cost, first place in the queue, instant skips, photos and videos from the first second, and free Discover requests, reconnects and @username swaps.

<sub>Prices as of November 2026. The [FAQ](https://duofield.com/faq/#vip) always has the current ones.</sub>

## 🔐 Privacy

**What your partner sees:** only the messages you send and the profile details you choose to fill in. Never your Telegram name, @username, phone number or Telegram ID.

**What Duofield keeps, and for how long:**

| Data | What happens to it |
|---|---|
| What you say in a chat | **Not saved.** Messages are relayed in real time. The bot briefly holds a chat's last 5 messages (up to 30 minutes) in case someone reports it, then discards them |
| The last 5 messages of a **reported** chat | Saved with the report so a moderator can review it, then deleted 30 days later |
| A message the anti-spam filter blocks | The rule it broke and an excerpt of up to 200 characters, deleted after 90 days |
| Chat records | Who you were matched with, when, for how long and how many messages were sent, but never what was said. Deleted after 90 days |
| Your profile | Kept until you delete it |
| Purchases, Coins and Points | Kept for accounting |
| Phone number, IP address, device identifiers | **Not stored** |

- **Delete your data at any time:** send `/forgetme` to the bot (once a month). Purchases stay on record for accounting. Blocking the bot doesn't delete anything.
- **Your data is never sold** or shared for advertising. When you choose to watch an ad, the ad provider (AdsGram) receives your Telegram user ID and language so it can show and verify the ad. Nothing is sent to it otherwise.
- **The website** sets no cookies and runs no analytics or third-party scripts.
- **Good to know:** like every Telegram bot chat, Duofield chats are not end-to-end encrypted. Messages travel through Telegram and the bot to reach your partner.

Full details: [Privacy policy](https://duofield.com/privacy/)

## 🛟 Safety

**Built in:**

- Automatic filters on every message for spam, links and phone numbers
- No photos, videos, video notes or GIFs in a chat's first minute, except from VIP members
- Files, locations and contact cards are never relayed, so they can't give you away
- `/report` flags abuse and blocks the person. Anyone reported by several people is banned automatically
- `/block` makes sure you're never matched with someone again
- Adults only (18+)

**Your part:**

- Keep personal details to yourself: real name, address, school or workplace, other social accounts.
- Never click links or send money to someone you met in a chat.
- Leave the moment something feels off: `/next`, then `/report` or `/block`.
- If someone is in immediate danger, or you come across content involving a minor, contact your local emergency services first, then tell us through the [contact page](https://duofield.com/contact/).

📝 Read the full guide: [Is anonymous chat safe? A practical safety guide](https://duofield.com/blog/anonymous-chat-safety/)

## 🌍 Languages

The bot speaks **English, Français, Bahasa Indonesia, Italiano, Türkçe, فارسی and Русский**. It starts in your Telegram app's language when it's one of these, and you can switch at any time in 👤 Profile. You can chat with your partner in any language: they see exactly what you type.

The website is available in all seven:

| Language | Website |
|---|---|
| English | [duofield.com](https://duofield.com/) |
| Français | [duofield.com/fr](https://duofield.com/fr/) |
| Bahasa Indonesia | [duofield.com/id](https://duofield.com/id/) |
| Italiano | [duofield.com/it](https://duofield.com/it/) |
| Türkçe | [duofield.com/tr](https://duofield.com/tr/) |
| فارسی | [duofield.com/fa](https://duofield.com/fa/) |
| Русский | [duofield.com/ru](https://duofield.com/ru/) |

## 🔧 Under the hood

For the curious:

- **Python and aiogram 3** on the Telegram Bot API, with **PostgreSQL** for accounts and **Redis** for the live matchmaking queue.
- **Race-free matching.** Two people are claimed in one atomic step, so nobody gets double-booked when two people tap at the same instant.
- **Relay, not connect.** Every message goes through the bot, which is what keeps both sides anonymous and lets moderation check each one.
- **Stateless workers.** Webhook workers keep no state of their own, so several can run side by side.
- **Safe payments.** Telegram Stars purchases are recorded before they're credited, and a reconciler finishes any that were interrupted, so a crash can't lose or double a purchase.
- **Server-verified ad rewards.** Points are credited only when the ad network confirms the view.
- **A plain website.** [duofield.com](https://duofield.com/) is static HTML with no cookies, analytics or third-party scripts.

## ❓ FAQ

<details>
<summary><b>Is Duofield really free?</b></summary>

Yes. Finding partners, chatting and sending media are free. A few extras cost Coins (4 free to start, 1 more every day) or short ads. Coins packs, the 24-hour pass and VIP are optional one-time purchases with Telegram Stars. There's no subscription.

</details>

<details>
<summary><b>Will my partner know who I am?</b></summary>

No. Your partner only sees the messages you send and the profile details you choose to share. The bot never shows your Telegram name, username or phone number.

</details>

<details>
<summary><b>Do you store my messages?</b></summary>

No, with two exceptions. If someone reports a chat, its last 5 messages are saved with the report so a moderator can review it, and deleted after 30 days. A short excerpt of a message the anti-spam filter blocks is also kept for review. See [Privacy](#-privacy).

</details>

<details>
<summary><b>Do I need to install an app?</b></summary>

No. Duofield runs entirely inside Telegram, on Android, iOS, desktop and the web.

</details>

<details>
<summary><b>How fast is matching?</b></summary>

Instant when someone compatible is already searching. At quiet hours it can take a few minutes. Tap 🔔 to join the waiting list, or come back for a Mixer, when everyone searches at once.

</details>

<details>
<summary><b>What if someone bothers me?</b></summary>

Type `/next` to move on, `/report` to report them (this also blocks them) or `/block` so you never meet again. People reported by several users are banned automatically.

</details>

<details>
<summary><b>Is Duofield an Omegle alternative?</b></summary>

For text, yes. Omegle closed in 2023. Duofield keeps its "talk to a random stranger right now" idea inside Telegram, with moderation on every message. See [the best Omegle alternatives](https://duofield.com/blog/omegle-alternatives/).

</details>

<details>
<summary><b>How old do I have to be?</b></summary>

18 or older.

</details>

<details>
<summary><b>How do I delete my data?</b></summary>

Send `/forgetme` to the bot. It erases your profile, chat history, likes, blocks and reports (you can do this once a month). Purchases stay on record for accounting.

</details>

<details>
<summary><b>How do I cancel VIP?</b></summary>

There's nothing to cancel. VIP is a one-time purchase for a fixed period (24 hours, 1 week, 1 month or 1 year), never a subscription.

</details>

<details>
<summary><b>Is Duofield open source?</b></summary>

No. This repository holds documentation only. Duofield runs as a hosted service at [@duofield_chat_bot](https://t.me/duofield_chat_bot?start=github).

</details>

More answers in the [full FAQ](https://duofield.com/faq/).

## 🔗 Links

- 🤖 **Bot:** [@duofield_chat_bot](https://t.me/duofield_chat_bot?start=github)
- 🌐 **Website:** [duofield.com](https://duofield.com/)
- ℹ️ [About Duofield](https://duofield.com/about/) · ❓ [FAQ](https://duofield.com/faq/) · 📝 [Blog](https://duofield.com/blog/)
- 📚 [How random chat matching works](https://duofield.com/blog/how-random-chat-works/) · [Is anonymous chat safe?](https://duofield.com/blog/anonymous-chat-safety/) · [The best Omegle alternatives](https://duofield.com/blog/omegle-alternatives/)
- 🔒 [Privacy policy](https://duofield.com/privacy/) · 📄 [Terms of Service](https://duofield.com/terms)
- ✉️ [Contact](https://duofield.com/contact/)

## 📦 About this repository

This is Duofield's home on GitHub: what the bot does, how it works and where to find it. It holds documentation only, no source code. Duofield itself runs as a hosted service on Telegram.

- **Need help with your account or a purchase?** Use `/support` or `/paysupport` in the bot, or the [contact page](https://duofield.com/contact/). Please never post account or payment details in a public issue.
- **Like Duofield?** Star this repository. It helps other people find it.

---

<div align="center">

### Ready to meet someone new?

[![Open Duofield in Telegram](https://img.shields.io/badge/Open%20Duofield%20in%20Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/duofield_chat_bot?start=github)

<sub>Duofield is for adults (18+) · Not affiliated with Telegram · © 2026 Duofield</sub>

</div>

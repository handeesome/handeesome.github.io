---
title: Notion Widgets
date: 2026-09-03
tags: [javascript, notion, supabase, cloudflare-workers, open-meteo]
description: Four Notion embeds for sharing photos, checking two cities’ weather, drawing conversation cards and reflecting on the year.
---

Notion Widgets is a collection of small web components that I can host myself and embed into Notion with `/embed`. I started it because I wanted widgets that felt visually quiet, stayed under my control, and did not add someone else's branding or tracking to the page.

The gallery and question deck need shared state. The weather cards need fresh forecasts. The year-end devotional only needs a readable page. I give each one its own URL, so I can embed a single tool in a note and choose how much infrastructure it needs.

## Links

- **Source code:** [GitHub repository](https://github.com/handeesome/notion-widgets)
- **Gallery configuration:** [Open the configuration page](https://www.ducenhan.com/widgets/gallery/configure.html) and add your private gallery ID as the `?id=` URL parameter
- **Weather widget:** [Open the live widget](https://www.ducenhan.com/widgets/weather/)
- **Conversation cards:** [Draw a local sample card](https://www.ducenhan.com/widgets/questions/)
- **Year-end devotional:** [Read Count His Blessings](https://www.ducenhan.com/widgets/devotional/year-end/)

## Gallery Widget

The gallery stores its images and settings in **Supabase**. A private random gallery ID connects the public display page to its configuration page, where images can be uploaded, replaced, deleted, and reordered. The same page controls layout, image sizing, autoplay speed, transitions, colors, card radius, arrows, dots, and counters.

![Gallery Widget showing cats and dogs in the visual board layout](/images/projects/notion-widgets/gallery-widget.png)

I wanted the gallery to feel good inside a narrow Notion embed rather than behave like a full website. It supports Carousel, Accordion, Fan stack, and Vertical board layouts, along with keyboard controls, touch gestures, hover interactions, autoplay pausing, and links to the original images.

Uploads are prepared in the browser, with the longest edge capped at 1,800 pixels. I prefer WebP, but some browsers return PNG from the same canvas encoding request. The upload path and Content-Type follow the actual output, preserving PNG transparency and avoiding a file labeled as the wrong format. Images above the 8 MB limit are reduced further, and temporary image and canvas memory is released between files. HEIC still depends on the browser's native decoder; an unreadable photo gets a prompt to export a JPEG or PNG copy.

This compatibility change also reaches the backend rules. Existing Supabase installations need the supplied image-format migration so the Storage MIME allowlist, upload paths, and gallery-save validation all accept PNG as well as WebP. The migration preserves existing gallery IDs and photos.

The Vertical board layout keeps the current image in front while nearby cards remain visible above and below as navigation context.

![Gallery Widget showing cats and dogs in the vertical board layout](/images/projects/notion-widgets/gallery-vertical-widget.png)

The configuration page supports mouse and touch reordering. A dragged card lifts out of the list, neighboring cards move aside as it crosses their midpoints, and dropping saves the new order. Long lists scroll near the viewport edge. Esc restores the previous order, and focused cards can also move with Alt + ↑ / ↓. A movement threshold separates a drag from the click used to replace an image, while reduced-motion preferences skip the shifting animation.

The repository contains only a Supabase publishable key. The random gallery ID is deliberately kept out of Git because anyone who knows it can view and edit that gallery. The full embed or configuration URL therefore acts as a shared editing credential, rather than a read-only public link. Opening the page without an ID shows an empty prompt and does not load another gallery.

## Weather Widget

I use two cards to compare Shenzhen and Ningbo at a glance. Each shows the current temperature and conditions alongside today's forecast high and low. The cards fit a 442 × 300 pixel embed and can follow the system theme.

![Shenzhen and Ningbo with current conditions and daily highs and lows](/images/projects/notion-widgets/shenzhen-ningbo.png)

On my domain each card calls a same-origin **Cloudflare Worker**. It tries Caiyun when configured and falls back to Open-Meteo if the token is absent or the request fails. In a plain static preview the browser calls Open-Meteo directly.

A failed refresh can leave a partly useful forecast. I allow a recent reading for up to three hours with its update time, but hide yesterday's high and low after midnight in Beijing. Each unavailable card retries after five seconds. Once it has data it returns to a ten-minute interval.

## 留一个问题

![A sample conversation card in local mode, with single and multiple draws and a topic sidebar](/images/projects/notion-widgets/question-deck.png)

The first click turns a card over. The next takes us straight to another question. In a group I can keep a collapsible history of the round, or choose a topic to narrow the deck. A round exhausts its pool before starting again. Switching topics clears the previous round.

Going back one question takes more than swapping the text on the card. I save the previous card, the last draw, the round history and the remaining pool together. Restoring them together puts the question we skipped back into circulation. The deck also checks for selected text so copying a question won't accidentally draw another one.

The dashboard lets me try the interaction with sample cards while I edit the labels and reorder the real topics. I can paste several prompts into a filtered list, switch topics and come back to the draft before saving. A separate wall of quick choices displays pairs such as “early mornings or late nights” side by side.

### Keeping Devices on the Same Question

In cloud mode, Supabase stores the questions, presentation settings, topic, draw mode, remaining indices, active card, history and revision number. Database RPCs lock the deck row and check the revision before changing it. If two devices act on the same old state, the stale action receives the current deck instead of drawing another question or overwriting newer progress.

Realtime broadcasts carry a revision hint. Clients then read authoritative state through RPC rather than trusting question content in the broadcast. Visible pages also check every five seconds to recover missed notifications. Devices animate changes locally. A device that reconnects reads the latest state without replaying intervening draws.

Dashboard saves read the latest deck and can merge edits to different questions or settings, with up to three attempts. A conflicting edit to the same field keeps my unsaved input and requires an explicit retry. Changing the question list starts a new round; changing presentation settings preserves progress. A failed shared operation does not silently fall back to a separate local deck or automatically retry a draw that may already have succeeded.

### Storage and Access Boundaries

Without an `id`, the widget uses `localStorage` and does not synchronize between devices. Notion embeds and ordinary browser tabs may have separate storage. With an ID, the full deck link grants both viewing and editing access: there is no account login or read-only sharing role. The eye buttons hide spoilers, not data from someone who holds that link.

The supplied schema enables RLS and revokes direct table access from browser roles. Limited RPCs check that the requested random deck ID matches the request header before accessing a deck. This keeps table enumeration out of the browser API while retaining the deliberate shared-link access model. The tabletop and topic migrations add the shared draw state and topic-aware operations. The presentation update lets the dashboard save topic order.

## A Reading Page for December 30

![The opening of Count His Blessings with the reading for December 30](/images/projects/notion-widgets/year-end.png)

I made *Count His Blessings* as a year-end reading for a Notion page. After a reading and an optional conversation in pairs, the closing exercise asks for three things to give thanks for, two concerns to entrust to God and one change to practice. Readers keep their answers in their own notes. The page has no form or answer database.

I serve the fonts and decorations with the text so the reading works without JavaScript. The optional song uses a YouTube embed and needs a connection to that service.

## Deployment and Verification

The four interfaces use plain HTML, CSS and JavaScript. A dedicated Worker serves `/widgets/*` on my domain. I can release an embed without rebuilding my personal website or changing a link already pasted into Notion. The build packages tracked assets and reports its commit in the `X-Widgets-Commit` response header, so I can check which version a URL serves.

The question deck uses native fetch for RPCs and loads the Supabase Realtime client from a CDN. Periodic reads still work if that client cannot load.

The source documents frontend regression coverage for question selection, refresh recovery, cross-device updates, revision conflicts, failed connections, and preview isolation, together with rollback-based SQL checks on synthetic decks. Gallery tests simulate WebP/PNG encoding and HEIC failures; they do not establish iPhone compatibility. These are source-documented checks, not database or device tests performed for this article update.

What I like about this project is its small scope. Each widget solves one visible problem, remains understandable without a large toolchain, and can keep evolving independently as I notice small interaction details while using it in Notion.

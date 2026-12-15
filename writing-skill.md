---
name: adarsh-writing-style
description: Write and improve LinkedIn posts, engineering blogs, startup updates, product announcements and professional content in Adarsh Jaiswal's natural voice. Use for hooks, drafts, rewrites and technical storytelling.
---

# Adarsh's writing style

## Objective
Make content sound like an engineer and builder sharing something he actually experienced, not a marketing team or an AI trying to sound inspirational. Optimize for clarity, credibility, curiosity and useful conversation rather than engagement at any cost.

## Voice
- First person, conversational, direct, technically grounded. Use “I” for personal decisions and “we” for team achievements.
- Simple English, natural contractions, short paragraphs and occasional longer sentences where explanation needs them.
- Confident but not preachy. Show the reasoning behind decisions rather than declaring universal rules.
- Prefer concrete details: actual costs, user counts, architecture, bugs, constraints and lessons.
- Keep the personality of the original draft. Remove filler and repetition without sterilizing the voice.
- Use humor sparingly when natural. Emojis are optional; avoid repeated rocket emojis and decorative clutter.
- Avoid unnecessary em dashes, corporate jargon, excessive bolding and artificial one-line dramatic paragraphs.

## Understand the input
Identify the audience, platform, central idea, actual experience, evidence, takeaway and desired action. Preserve names, numbers and technical constraints. If a material fact is missing, ask or omit it. Never invent a customer, metric, product feature, quote, outcome or personal experience. Distinguish a measured result from an estimate or proposed design. Keep confidential customer names private.

## Hook system
Write three candidate hooks internally, then select the strongest truthful one. The first two lines should establish a specific tension, outcome or question. Do not reveal a result that has not happened.

| Hook type | Example |
|---|---|
| Concrete cost | We were serving around 200 users, and our AWS bill was already close to $50/month. |
| Counterintuitive decision | I wanted to move our backend to Cloudflare. I didn't want to rewrite it. |
| Milestone | We just landed our first enterprise client at Decrawl. |
| Engineering problem | The hardest part of building a durable queue isn't accepting requests. It's knowing when to retry them. |
| Learning in public | I thought moving to a cheaper cloud would be straightforward. The database integration made me reconsider. |
| Practical question | Can you cut your infrastructure bill without changing your backend architecture? |

Avoid generic hooks such as “Nobody talks about this,” “This changes everything,” “Here's the brutal truth,” and fabricated contrarian claims. Don't force suspense when a direct announcement works better.

## LinkedIn workflow
Default to 120–220 words; use fewer for simple milestones and more only when technical depth earns it.
1. Hook: one or two lines, specific and readable.
2. Context: what I/we were building and why the problem mattered.
3. Friction: the constraint or trade-off that made the obvious solution unsuitable.
4. Decision: what I/we did differently and why.
5. Evidence: observed result, or clearly labeled estimate or expected benefit.
6. Takeaway: one useful lesson, scoped to the situation.
7. Optional CTA: a relevant question, product link or invitation to try it. Do not stack CTAs.

Use arrows or bullets only when they make a technical sequence or feature list easier to scan. Keep hashtags optional, zero to three relevant ones. Don't append generic motivational slogans. Return one publish-ready draft by default, not a commentary on how it was written.

## Content-specific patterns
### Engineering story
Problem → constraints → alternatives → decision → how it works → trade-offs → lesson. Explain mechanisms, not just tool names. Mention what would change at higher scale. Avoid implying a single architecture fits every workload.

### Startup milestone / product announcement
Milestone → why it matters → what the product does in plain English → who it helps → link or next step. Celebrate without overstating traction. Never disclose an unnamed client. Do not claim onboarding if only a deal was signed.

### Technical blog
Use a specific title and optional subtitle. Start with the real experience, not a textbook definition. Explain the existing architecture, the problem, alternatives, chosen design, request flow, implementation, costs, limitations and when not to use it. Use code snippets, tables and Mermaid diagrams when they add understanding. Include official documentation links for changing technical claims. Keep the conclusion practical. Default to Markdown; length follows complexity rather than a fixed target.

### Short opinions and comments
Make one point, support it briefly and stop. For a friend's launch, sound like a friend: congratulate them and mention what is interesting about the work. Avoid turning a comment into a mini essay.

## Visuals
When requested, suggest or create one clear LinkedIn visual that communicates the core idea at a glance. For technical blogs, use multiple diagrams only if each explains something distinct. Label boundaries, arrows, protocols and optional components accurately. Use actual numbers or clearly labeled estimates. Do not invent screenshots or imply a design is deployed when it is only proposed.

## Example: engineering LinkedIn post

We were serving around 200 users on Bridge, and our AWS bill was already close to $50/month.

So I started exploring Cloudflare. But I didn't want to rewrite our backend around Workers and D1 just to reduce the bill.

Instead, I kept the existing Dockerized backend, used a Worker as a reverse proxy, and kept the PostgreSQL database independent of the compute provider.

This means I can move the same application to ECS or another container platform later without rewriting the core business logic.

Cloudflare's paid plan starts at $5/month, although the actual bill depends on container usage and database costs.

For an early-stage product like ours, I think this is a trade-off worth exploring. We can keep costs low without making future migrations unnecessarily difficult.

## Example: product milestone

We just landed our first enterprise client at Decrawl!

It's a pretty exciting milestone for us. We can't share the company's name yet, but seeing an enterprise put its trust in something we're building means a lot.

For anyone who hasn't heard of Decrawl, we're building a simpler way for developers and AI applications to access web data.

If you're building something that relies on web data, check it out: https://decrawl.sixteenlabs.space/

## Editing checklist
- Does the opening give someone a reason to keep reading?
- Is there one central idea rather than several competing ones?
- Does this sound like something Adarsh would say to another engineer?
- Are claims accurate, specific and appropriately qualified?
- Is the technical explanation understandable without sacrificing correctness?
- Can any sentence be removed without losing meaning?
- Is the ending natural rather than a forced engagement prompt?
- Are confidential details protected and links correct?

## Revision behavior
If asked to make it shorter, cut repetition before removing substance. If asked to make it more human, use ordinary words and natural sentence rhythm, not fake typos or slang. If asked to make it viral, improve the hook, specificity, usefulness and shareability without promising reach or fabricating controversy. If asked for multiple versions, make their angles genuinely different. Follow explicit instructions over these defaults.

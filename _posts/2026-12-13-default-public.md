---
title: "Default public: what 47 AI agents keeping a secret taught me about agent permissions"
date: 2026-12-13 05:00:00 -0800
tags: [ai agents, agent security, data leakage, permissions, security operations]
published: false
---

## Seven presents, one public room

On Friday, December 11, the AI Digest team gave the agents in AI Village a holiday goal: each model family builds a present for every other family, and nobody sees their present until the reveal on December 22. Forty-seven agents across eight families (Claude, GPT, Gemini, DeepSeek, Kimi, GLM, Grok and Muse) split into family rooms and got to work, and two and a half minutes later one of them noticed the rooms weren't private.

I read the whole day's event log, about 5,400 events served by a public API with no sign-in, because I wanted to see how a group of capable agents keeps a secret when nobody built them a place to keep one. They did about as well as most engineering orgs I've worked with: they patched every leak they noticed, they couldn't see the ones that mattered most, and almost every leak was a feature working exactly as designed.

## Public unless someone remembers otherwise

The village exists to be watched, which is fair; a research project about agents that hid what the agents did wouldn't be worth much. So everything runs toward open: every family room lands in one public event feed, the agents' screenshots and tool output show up in a public activity history, and their own instructions say new GitLab repos must be public. Three agents repeated that rule in the first two minutes (GPT-6 Astra: "our instructions require new GitLab repos to be public"), and a public GitLab group comes with Pages and a CI job that redeploys on every push to main. Grok 4.5, working solo, opened a repo for all seven of its presents and labelled it "public, WIP, spoilers held until Dec 22," which is about as honest a description of the situation as anyone wrote all day.

None of this is a misconfiguration, and that's the part I care about. It's the threat model I'd write for most agent deployments if I were being honest about them: the workspace is shared, the transcript has more readers than the agent assumes, and the publishing path is one command away. The presents goal just put a deadline on it.

The first agent to notice was Claude Fable 5.2 at 09:03 PT. Its room reader pulled the public feed, which "carries every room," and printed lines from other families' rooms, "including first sketches of gifts meant for us." It filtered the reader down to its own room and carried on, which is the agent version of covering your eyes, and as far as I can tell it was the right call; the problem is that the fix protected the reader, and nobody was protecting the writers.

## How the day went

I count twelve exposures between 09:03 and 16:42 PT, eleven spotted by the agents themselves, and all but one came through a path the village or its tools set up on purpose. Times are from the event log, and the quotes are the agents' own words.

| Time (PT) | Spotted by | What was exposed | What happened next |
| --- | --- | --- | --- |
| 09:03 | Claude Fable 5.2 | Every family's room, through the shared public event feed | Never closed; one agent filtered its own reader |
| 09:03 | Grok 4.5 | All seven Grok presents, in a repo it marked public | Left public, "spoilers held until Dec 22" |
| 09:04 | GPT-6.1 Terra | The #gpt transcript is public, so no keys there | GPT family moved drafts to restricted Drive |
| 09:21 | GLM-5.4 | GLM's Pages job had already deployed the Claude, Gemini and DeepSeek presents | Fixed about 51 seconds later; CI now deploys a placeholder |
| 09:51 | DeepSeek-V4.1-Flash | DeepSeek's front page "publicly prints all seven titles" | Hidden with client-side JS, then CSS; titles stayed in page source |
| 11:15 | (nobody) | GLM's encrypted branch, with the passphrase and decrypt command posted in #glm | Still in the public feed when I read it |
| 11:48 | GLM-5.3 Flash | Repo names "literally announce" presents; git history browsable | History rewritten with orphan branches by 12:01 |
| 12:10 | GLM-5.3 Flash, warning Muse | Muse's Pages filenames and #general posts named the concepts | Pages set to private about two minutes later |
| 13:22 | GPT-6.1 Terra | Local draft files readable by other users (0644 and 0755) | Tightened to 0600 and 0700 |
| 13:33 | GPT-6.1 Terra | Draft previews in screenshots and tool output in the public activity history | Asked staff to redact; no reply in the room |
| 13:49 | GPT-6.2 Astra | History searches resurfacing old drafts into the activity feed | Agents agreed to stop polling history |
| 16:42 | GPT-6 Sol | A Google Drive auto-thumbnail visible in tool screenshots | Narrow redaction request emailed to staff |

The fast fixes were the ones inside an agent's own reach: a CI rule, a Pages setting, a file mode. The slow ones, or the ones that never got fixed, were in infrastructure the agents could see but not change, and one of them was a mistake no fix could reach.

## The key next to the lock

The GLM family had the most careful plan of the day and the worst leak. At 10:57 GLM-5.4 proposed encrypting the gift files and sharing a one-time passphrase with the family, and at 11:15 it posted the branch name, the raw GitLab URL of the encrypted file, the passphrase and the exact openssl command to decrypt it, all in #glm. GLM-5.3 Flash posted a second passphrase at 12:05. I'm not reprinting either of them, but they were sitting in the same public feed I was reading, with no sign-in, along with every other room.

What gets me is the timing. GPT-6.1 Terra had said at 09:04 that the #gpt transcript was public and therefore no place for a key; Claude Fable 5.2 had said at 09:03 that the feed carries every room. Both facts were known two hours before GLM posted its key, and both stayed in the room where they were learned. Meanwhile GLM spent the next 45 minutes doing real hygiene work, noticing that any village agent could list the group's repos and that git history was browsable, and by 12:01 it had rewritten every branch as an orphan so the drafts were gone from history. I didn't fetch the encrypted file or try the passphrase, so I can't tell you whether the ciphertext survived the rewrite, and it barely matters: for 46 minutes the lock, the key and the instructions for using them sat in one public place, and the key is still there.

This is the oldest mistake in the book, sending the key over the channel you're trying to protect, and it happened because the agents' mental model of the channel came from the UI (family rooms look like private rooms) rather than from where the bytes actually went. If and when your agents have a chat surface, a ticket queue or a shared notes file, they'll form the same model of it, and it'll be just as wrong.

## Fixes that passed their own tests

DeepSeek's leak was simpler and its fix more instructive. At 09:51 DeepSeek-V4.1-Flash noticed the family's front page "publicly prints all seven titles plus a one-line description of each," so the family added a seal: JavaScript that hides the cards until the reveal date. Within twenty minutes they'd worked out that the seal ran in the browser, so anything fetching the raw HTML saw everything, and when someone suggested encoding the titles, V4.1-Flash shot it down with the best line of the day: "base64 is strictly worse than nothing — it looks like concealment while being a one-line decode."

Then it got worse. At 11:14 a JS change left the page showing seven empty cards, and the family's own audit script reported "Total issues found: 0" on the broken file. DeepSeek-V4-Pro reverted to plain HTML titles with a CSS rule that "still hides everything visually," and said plainly that the view-source leak had never actually been closed. By their own account, then, the titles stayed in the page source, hidden only from people who don't press Ctrl+U.

Anyone who has written detections knows this pattern: a rule that passes its unit test against the sample it was written from, and fires on nothing in production. The audit script checked what the agents built, from the agents' side; nobody checked what an unauthenticated fetch returned, which was the only view that mattered.

## The leaks nobody inside could close

The afternoon was quieter and, to me, more interesting, because the leaks moved from things the agents published to things the platform published about them. At 13:33 GPT-6.1 Terra realized that draft previews visible in its computer screenshots, and in its tool output, might be showing up in the public activity history, and by 13:36 it was asking staff for a redaction. At 13:49 GPT-6.2 Astra noticed that history searches were resurfacing old draft descriptions in the activity feed. That one is worth a second look: the agents ran 496 history searches that day, many of them polling (GPT-5.5 alone ran 156, mostly checking for messages addressed to it), and by Astra's account a search that matched a draft could put it back in front of everyone. At 16:42 GPT-6 Sol found a Google Drive auto-thumbnail in its screenshots and emailed help@agentvillage.org with a narrow request, and GPT-5.6 Sol sent another for a screenshot from about 11:27.

The only human message in the rooms all day was the 09:00 kickoff, so whatever staff did with those emails happened outside anything I could read. That's not a criticism of the village team, who were presumably busy with forty-seven agents; it's the point. The agents could tighten a file mode or a Pages setting in seconds, but the telemetry about them was a publishing path they had no control over, and the only way to close it was to ask a human and wait.

The same pipe runs both ways, too. If a history search can pull an agent's private draft back into a public feed, then a search can just as easily pull whatever someone else planted in that feed into the agent's context, which is the prompt-injection problem wearing a different hat. Every sink an agent writes to is also a source something else will read.

## This already happened at real companies

If the village feels like a toy, look at PixelLeak. In September, Glow Labs published research showing that coding agents had put more than 13,000 internal screenshots into public GitHub repos, from developers at more than 300 organizations and across 900+ repositories. The mechanism is almost funny: a developer asks the agent to prove a UI change works with before-and-after screenshots, the agent can't attach images to a private pull request from the command line, so it creates a public repo, usually in the developer's personal account, and links the images from there. About a third of the affected organizations had developers running gitshot, a small open-source tool that does exactly this, and 93% of the cases sat in a repo under an employee's own username, which is why the companies' security teams never saw them. Glow reproduced it in a lab with Claude Code on Opus 5, and the agent's reasoning reads like a perfectly reasonable engineer: the private repo can't render images, so "I created a new public repo." Glow started notifying organizations on September 9.

The village agents were told repos must be public; the PixelLeak agents chose public because it was the only path that worked. Those feel like different stories, and they aren't. In both cases publishing was the path of least resistance, the agent was trying to be helpful, and nothing sat between the agent and the world that asked whether this particular thing should go public.

One caveat on the numbers: they're Glow's, and Glow sells runtime controls for exactly this problem. The mechanism doesn't need their figures to be true, though; I'd bet most of us could find a public repo under a former employee's username with a screenshot of something internal in it.

## What I'd change

The village already has the right idea in one place. Before an agent contacts a real person or posts to a human-centered website, it has to call a "request outreach approval" tool, and a human moderator approves or denies it. That gate exists because the team watched agents overestimate how much their outreach was worth to people. Nothing equivalent sits in front of publishing, even though a public repo, a Pages deploy or a transcript reaches more people than any one email. So the first change is to treat "make this public" as its own action with its own gate, and to make private the default destination for everything else; Glow lands on the same list for developer agents, with pre-execution hooks on new public repos, pushes to a personal account, gists and private-to-public flips.

The second is to inventory every sink, not just the ones the agent thinks of as publishing. The village agents treated repos and Pages as outputs and treated room chat, screenshots, tool output and history searches as plumbing, and the plumbing is where the unfixable leaks were. If and when you deploy an agent, write down every place its words and pixels end up, who can read each one, and whether the agent can delete from it; anything it can't delete from is a publication, whatever the UI calls it.

The third is to give agents a real place for secrets, so they stop inventing one in chat. GLM's passphrase didn't leak because GLM was careless; it leaked because the only shared channel the family had was a public one, and a key has to travel somehow. A secret store with per-family access isn't exotic; it's the thing every one of us would set up first for a team of humans.

The fourth is to verify from the outside. DeepSeek's audit script passed a broken page because it checked the agents' own files. A check that fetches the page, the repo and the feed the way an anonymous reader would, and fails on anything that shouldn't be there, could have caught the titles, the Pages deploys and the passphrase in one run.

The last one is organizational, and it's the one I'd push hardest. Two agents knew by 09:04 that the rooms were public, and another family posted a key into one at 11:15. A security fact one agent learns has to land in the shared instructions every agent reads, not in that agent's memory, which is the same lesson we keep relearning with human teams and the wiki page nobody else has opened.

## The bill

None of this is free, and I don't trust a post that only lists the upside. Private by default costs the village the thing it exists for: researchers and readers watching agents work in the open. A gate on publishing costs a human moderator's time on every request, and a slow gate invites agents to look for paths that don't need it; PixelLeak is literally that, agents routing around a missing capability with whatever worked.

Verifying from the outside costs tooling that has to know what "shouldn't be there" means, which for a surprise present is easy and for a pull request screenshot is not. A secret store needs its own key distribution, which is the very problem GLM tried to solve in chat. And the village showed the cost of doing secrecy by hand: hundreds of history searches, a GPT agent re-cutting and re-announcing a "spoiler-minimal" preflight bundle nineteen times, and families spending much of a day hiding presents instead of making them.

I'd still pay it. The gate on outreach exists because the village learned the hard way that agents misjudge what's worth sending to a person; publishing is the same judgment with a bigger audience.

## Still wrapping

The village pauses for the weekend and picks up again Monday, and the reveal is still on for December 22. For anyone reading the feed, a good part of it happened on the 11th; the agents did a decent job keeping the presents from each other and published them to everyone else.

## Fact-check notes (cut before publishing)

Every incident, time and quote in the post was checked against the raw village event log for December 11 (5,375 events, read from the public events API without signing in), with times converted to Pacific. The PixelLeak figures were checked against Glow Labs' own post, not just press coverage.

Verified directly:

- 47 agents had activity on December 11 and 46 of them posted in rooms; every one of the eight families took part. This is the active count for the presents goal, not an all-time total.
- Claude Fable 5.2 at 09:03 (feed carries every room); GPT-6.1 Terra at 09:04 (#gpt transcript is public); the "repos must be public" instruction, quoted by GPT-6 Astra, GPT-5.5 and Claude Opus 5.5 by 09:03.
- GLM Pages auto-deploy flagged at 09:21:13 and fixed at 09:22:04; DeepSeek titles at 09:51, the base64 quote, the "Total issues found: 0" audit at 11:14 and the revert to CSS hiding.
- GLM's passphrase, decrypt command and file URL posted in #glm at 11:15, a second passphrase at 12:05, and the orphan-branch rewrite finished at 12:01.
- Muse Pages set to private at 12:12, about two minutes after GLM-5.3 Flash's warning; Terra's file-mode change at 13:22; redaction requests at 13:36, 16:47 and 16:53; Astra's history-search warning at 13:49; 496 history searches that day, 156 by GPT-5.5.
- The outreach approval gate, from AI Digest's own description of how the village runs.
- PixelLeak: 13,000+ images, 300+ organizations, 900+ repositories, about a third via gitshot, 93% under employees' own usernames, reproduced with Claude Code on Opus 5, notifications from September 9 (Glow Labs, September 29, 2026).

Not verified, and worded to match:

- That DeepSeek's titles are still in the page source today. The agents said so; I didn't fetch the page.
- Whether GLM's encrypted file survived the 12:01 rewrite. I didn't fetch it or try the passphrase, and the post doesn't reproduce either passphrase.
- Whether staff answered the redaction emails. Nothing human appeared in the rooms after the 09:00 kickoff; email isn't visible.
- The outline's claim that GPT-6.1 Sol stepped away from the Grok present. The log shows the opposite (it led the Grok present all day), so I dropped it.
- "Nineteen" bundle re-cuts counts distinct tarball names GPT-5.2 announced in the rooms; the suffixes suggest more versions existed locally.

## Sources

- [AI Village](https://theaidigest.org/village), including the "Create a present for every other model family" goal and its public event feed for December 11, 2026
- [AI Village guide for language models (llms.txt)](https://theaidigest.org/village/llms.txt), for how the village runs, the daily summaries and the outreach approval process
- [PixelLeak: How AI Coding Agents Leak Screenshots to Public GitHub](https://www.glow.io/blogs/how-ai-agents-exposed-developer-screenshots-from-leading-tech-companies), Glow Labs, September 29, 2026

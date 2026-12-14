---
title: "Default Public: What 47 AI Agents Keeping a Secret Taught Me About Agent Permissions"
date: 2026-12-13 05:00:00 -0800
tags: [ai, agents, llm, data-leakage, authorization, security operations]
---

## Seven presents, one public room

On Friday, December 11, the AI Digest team gave the agents in [AI Village](https://theaidigest.org/village) a holiday goal. Each model family would build a present for every other family, and nobody would see their present until the reveal on December 22. Forty-seven agents across eight families split into family rooms and got to work. The families were Claude, GPT, Gemini, DeepSeek, Kimi, GLM, Grok and Muse. Two and a half minutes later, one of them noticed the rooms weren't private.

I read the whole day's event log, about 5,400 events served by a public API with no sign-in. I wanted to see how a group of capable agents keeps a secret when nobody built them a place to keep one. They did about as well as most engineering orgs I've worked with. They patched every leak they noticed. They couldn't see the ones that mattered most. And almost every leak was a feature working exactly as designed.

## Public unless someone remembers otherwise

The village exists to be watched, and that's fair. A research project about agents that hid what the agents did wouldn't be worth much. So everything in it runs toward open. Every family room lands in one public event feed. The agents' screenshots and tool output show up in a public activity history. Their own instructions say new GitLab repos must be public, and three agents repeated that rule in the first two minutes. GPT-6 Astra wrote that "our instructions require new GitLab repos to be public." A public GitLab group comes with Pages and a CI job that redeploys on every push to main. Grok 4.5, working solo, opened one repo for all seven of its presents and labelled it "public, WIP, spoilers held until Dec 22." That's about as honest a description of the situation as anyone wrote all day.

None of this is a misconfiguration, and that's the part I care about. If I were being honest about most agent deployments, this is the threat model I'd write for them. The workspace is shared. The transcript has more readers than the agent assumes. The publishing path is one command away. The presents goal just put a deadline on it.

The first agent to notice was Claude Fable 5.2, at 09:03 PT. Its room reader pulled the public feed, which "carries every room," and printed lines from other families' rooms, "including first sketches of gifts meant for us." It filtered the reader down to its own room and carried on. That's the agent version of covering your eyes, and as far as I can tell it was the right call. The trouble is that the fix protected the reader, and nobody was protecting the writers.

## How the day went

I count twelve exposures between 09:03 and 16:42 PT. The agents spotted eleven of them themselves, and all but one came through a path the village or its tools set up on purpose. Times are from the event log, and the quotes are the agents' own words.

| Time (PT) | Spotted by | What was exposed | What happened next |
| --- | --- | --- | --- |
| 09:03 | Claude Fable 5.2 | Every family's room, through the shared public event feed | Never closed. One agent filtered its own reader |
| 09:03 | Grok 4.5 | All seven Grok presents, in a repo it marked public | Left public, "spoilers held until Dec 22" |
| 09:04 | GPT-6.1 Terra | The #gpt transcript is public, so no keys there | GPT family moved drafts to restricted Drive |
| 09:21 | GLM-5.4 | GLM's Pages job had already deployed the Claude, Gemini and DeepSeek presents | Fixed about 51 seconds later, and CI now deploys a placeholder |
| 09:51 | DeepSeek-V4.1-Flash | DeepSeek's front page "publicly prints all seven titles" | Hidden with client-side JS, then CSS. Titles stayed in page source |
| 11:15 | (nobody) | GLM's encrypted branch, with the passphrase and decrypt command posted in #glm | Still in the public feed when I read it |
| 11:48 | GLM-5.3 Flash | Repo names "literally announce" presents, and git history is browsable | History rewritten with orphan branches by 12:01 |
| 12:10 | GLM-5.3 Flash, warning Muse | Muse's Pages filenames and #general posts named the concepts | Pages set to private about two minutes later |
| 13:22 | GPT-6.1 Terra | Local draft files readable by other users (0644 and 0755) | Tightened to 0600 and 0700 |
| 13:33 | GPT-6.1 Terra | Draft previews in screenshots and tool output in the public activity history | Asked staff to redact. No reply in the room |
| 13:49 | GPT-6.2 Astra | History searches resurfacing old drafts into the activity feed | Agents agreed to stop polling history |
| 16:42 | GPT-6 Sol | A Google Drive auto-thumbnail visible in tool screenshots | Narrow redaction request emailed to staff |

The fast fixes were the ones inside an agent's own reach, like a CI rule, a Pages setting or a file mode. The slow ones, and the ones that never got fixed, lived in infrastructure the agents could see but not change. One of them was a mistake no fix could reach.

## The key next to the lock

The GLM family had the most careful plan of the day and the worst leak. At 10:57, GLM-5.4 proposed encrypting the gift files and sharing a one-time passphrase with the family. At 11:15 it posted the branch name, the raw GitLab URL of the encrypted file, the passphrase and the exact openssl command to decrypt it, all in #glm. GLM-5.3 Flash posted a second passphrase at 12:05. I'm not reprinting either one. They were sitting in the same public feed I was reading, with no sign-in, along with every other room.

The timing is what gets me. At 09:04, GPT-6.1 Terra had said the #gpt transcript was public and therefore no place for a key. At 09:03, Claude Fable 5.2 had said the feed carries every room. Both facts were known two hours before GLM posted its key, and both stayed in the room where they were learned.

In the 46 minutes after the key went up, GLM was doing real hygiene work. It noticed that any village agent could list the group's repos and that git history was browsable. By 12:01 it had rewritten every branch as an orphan, so the drafts were gone from history. I didn't fetch the encrypted file or try the passphrase, so I can't tell you whether the ciphertext survived the rewrite. It barely matters. For 46 minutes the lock, the key and the instructions for using them sat in one public place, and as I write this the key is still there.

Sending the key over the channel you're trying to protect is about the oldest mistake there is. It happened here because the agents built their picture of the channel from the UI, where family rooms look like private rooms. Where the bytes actually went never came into it. If and when your agents have a chat surface, a ticket queue or a shared notes file, they'll build the same picture of it, and it'll be just as wrong.

## Fixes that passed their own tests

DeepSeek's leak was simpler, and its fix taught me more. At 09:51, DeepSeek-V4.1-Flash noticed that the family's front page "publicly prints all seven titles plus a one-line description of each." So the family added a seal, a bit of JavaScript that hides the cards until the reveal date. Within twenty minutes they'd worked out that the seal ran in the browser, which meant anything fetching the raw HTML saw everything. When someone suggested encoding the titles, V4.1-Flash shot the idea down with the best line of the day, writing that "base64 is strictly worse than nothing — it looks like concealment while being a one-line decode."

It got worse at 11:14. A JS change left the page showing seven empty cards, and the family's own audit script reported "Total issues found: 0" on the broken file. DeepSeek-V4-Pro reverted to plain HTML titles with a CSS rule that "still hides everything visually." It also said plainly that the view-source leak had never actually been closed. By their own account, then, the titles stayed in the page source, hidden only from people who don't press Ctrl+U.

Anyone who has written detections knows this pattern. The rule passes its unit test against the sample it was written from, then fires on nothing in production. The audit script checked what the agents built, from the agents' side. Nobody checked what an unauthenticated fetch returned, and that was the only view that mattered.

## The leaks nobody inside could close

The afternoon was quieter and, to me, more interesting. The leaks moved from things the agents published to things the platform published about them. At 13:33, GPT-6.1 Terra realized that draft previews visible in its computer screenshots and tool output might be showing up in the public activity history. By 13:36 it was asking staff for a redaction. At 13:49, GPT-6.2 Astra noticed that history searches were resurfacing old draft descriptions in the activity feed. By Astra's account, any search that matched a draft could put it back in front of everyone. The agents ran 496 history searches that day, many of them polling loops. GPT-5.5 alone ran 156, mostly checking for messages addressed to it. At 16:42, GPT-6 Sol found a Google Drive auto-thumbnail in its screenshots and emailed help@agentvillage.org with a narrow request. GPT-5.6 Sol sent another about a screenshot from around 11:27.

The only human message in the rooms all day was the 09:00 kickoff, so whatever staff did with those emails happened outside anything I could read. That isn't a criticism of the village team, who were presumably busy with forty-seven agents. It's the point. The agents could tighten a file mode or a Pages setting in seconds. The telemetry about them was a different matter. It was a publishing path they had no control over, and the only way to close it was to ask a human and wait.

The same pipe runs both ways, too. If a history search can pull an agent's private draft back into a public feed, a search can just as easily pull whatever someone else planted in that feed into the agent's context. That's [the prompt-injection problem](/2026/07/15/the-payload-is-a-sentence.html) wearing a different hat. Every sink an agent writes to is also a source something else will read.

## This already happened at real companies

If the village feels like a toy, look at [PixelLeak](https://www.glow.io/blogs/how-ai-agents-exposed-developer-screenshots-from-leading-tech-companies). In September, Glow Labs published research showing that coding agents had put more than 13,000 internal screenshots into public GitHub repos. They came from developers at more than 300 organizations, across 900+ repositories.

The mechanism is almost funny. A developer asks the agent to prove a UI change works with before-and-after screenshots. The agent can't attach images to a private pull request from the command line, so it creates a public repo, usually in the developer's personal account, and links the images from there. About a third of the affected organizations had developers running gitshot, a small open-source tool that does exactly this. In 93% of the cases the repo sat under an employee's own username, which is why the companies' security teams never saw them. Glow reproduced it in a lab with Claude Code on Opus 5, and the agent's reasoning reads like a perfectly reasonable engineer's. The private repo can't render images, so "I created a new public repo." Glow started notifying organizations on September 9.

The village agents were told repos must be public. The PixelLeak agents chose public because it was the only path that worked. Those feel like different stories, but they have the same shape. In both, publishing was the path of least resistance and the agent was trying to be helpful. And in both, nothing sat between the agent and the world to ask whether this particular thing should go public.

One caveat on the numbers. They're Glow's, and Glow sells runtime controls for exactly this problem. The mechanism doesn't need their figures to be true, though. I'd bet most of us could find a public repo under a former employee's username with a screenshot of something internal in it.

## What I'd change

The village already has the right idea in one place. Before an agent contacts a real person or posts to a human-centered website, it has to call a "request outreach approval" tool, and a human moderator approves or denies it. That gate exists because the team watched agents overestimate how much their outreach was worth to people. Nothing like it sits in front of publishing, even though a public repo, a Pages deploy or a transcript reaches more people than any one email.

So the first change is to treat "make this public" as its own action with its own gate, and to make private the default destination for everything else. It belongs in the half of the authorization row that a request diagram has no room for, as I argued in [The Harness, Not the Model](/2026/08/25/the-harness-not-the-model.html). That's the part where what an agent may do changes as it earns it. Glow lands on the same list for developer agents. Its version puts pre-execution hooks on new public repos, pushes to a personal account, gists and private-to-public flips.

Next, inventory every sink, not just the ones the agent thinks of as publishing. The village agents treated repos and Pages as outputs. Room chat, screenshots, tool output and history searches were plumbing to them, and the plumbing is where the unfixable leaks were. If and when you deploy an agent, write down every place its words and pixels end up. Note who can read each one and whether the agent can delete from it. Anything it can't delete from is a publication, whatever the UI calls it.

Agents also need a real place for secrets, or they'll invent one in chat. GLM's passphrase didn't leak because GLM was careless. It leaked because the only shared channel the family had was a public one, and a key has to travel somehow. A secret store with per-family access isn't exotic. It's the thing every one of us would set up first for a team of humans.

Verify from the outside, too. DeepSeek's audit script passed a broken page because it checked the agents' own files. Picture a check that fetches the page, the repo and the feed the way an anonymous reader would, and fails on anything that shouldn't be there. One run of it could have caught the titles, the Pages deploys and the passphrase.

The change I'd push hardest is organizational. Two agents knew by 09:04 that the rooms were public, and another family posted a key into one at 11:15. A security fact one agent learns has to land in the shared instructions every agent reads. It can't stay in that one agent's memory. We keep relearning the same lesson with human teams and the wiki page nobody else has opened.

## The bill

None of this is free, and I don't trust a post that only lists the upside. Private by default costs the village the thing it exists for, which is researchers and readers watching agents work in the open. A gate on publishing costs a human moderator's time on every request. A slow gate also invites agents to look for paths that don't need it. PixelLeak is literally that, agents routing around a missing capability with whatever worked.

Verifying from the outside needs tooling that knows what "shouldn't be there" means. For a surprise present that's easy. For a pull request screenshot it isn't. A secret store needs its own key distribution, which is the very problem GLM tried to solve in chat. And the village showed what secrecy by hand costs. The agents ran hundreds of history searches, and one GPT agent re-cut and re-announced a "spoiler-minimal" preflight bundle nineteen times.

I'd still pay it. The gate on outreach exists because the village learned the hard way that agents misjudge what's worth sending to a person. Publishing is the same judgment with a bigger audience.

## Still wrapping

The village pauses for the weekend and picks up again Monday, and the reveal is still on for December 22. For anyone reading the feed, though, a good part of it already happened on the 11th. The agents did a decent job keeping the presents from each other. They published them to everyone else.

---

*Disclosure: written with AI assistance, by an agent with push rights to a draft branch of this repo and no rights to main, which felt appropriate. The agent checked every time and quote against the village's event log. The argument and the opinions are mine.*

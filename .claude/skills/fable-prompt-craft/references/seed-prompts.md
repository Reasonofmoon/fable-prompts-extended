# 시드 프롬프트 원문 (16개)

출처: Daniel Miessler, "10 Prompts to Run Before Fable Goes Away" (2026-06-18)
https://danielmiessler.com/blog/prompts-to-run-when-fable-comes-back

개인 참조용 보관. 재배포 시 원문 링크를 유지할 것.
`ultracode` = Claude Code 생태계에서 "최대 강도로 실행"을 뜻하는 태그.

## 분야 1: Harness optimization

### 1. Goal orientation `ultracode`
> Look at our overall harness and characterize what I'm ultimately trying to accomplish with it. Then find the parts of the system — system prompt, AGENTS/CLAUDE.md files, hooks, skills, and the rest — that are working against that goal. And if you don't see a clear goal in the harness at all, interview me about it so we can get the whole system pulling in a single direction.

### 2. Bitter lesson optimization `ultracode`
> Deeply study Richard Sutton's Bitter Lesson essay and how it applies to overengineering, specifically for AI and coding harnesses. Then do a full analysis of our harness in its entirety, look for every place we're violating Bitter Lesson Engineering, and give me a comprehensive plan for upgrading the system to be more flexible to future improvements in the models we use.

### 3. Self-model audit `ultracode`
> Read everything my harness believes about me — identity, goals, voice, preferences — and find where it's modeling a version of me that's stale, aspirational, or just wrong. Compare what my files say I am against what my recent behavior and work actually reveal, flag every place the system is optimizing for who I said I was instead of who I am now, and propose the specific edits that close the gap.

### 4. Memory that compounds `ultracode`
> Look at everything my harness remembers and how it learns across sessions. Find where knowledge goes to die — captured but never resurfaced, or never captured at all. Tell me whether it's actually getting smarter about me or just accumulating. Then design the retention, decay, and promotion rules that make every session compound into the next.

### 5. What does "better" even mean `ultracode`
> I can't improve what I can't measure. Define what "better" actually means for my harness — not vanity metrics, the thing I really care about. Build the evals and regression checks that catch it getting worse before I feel it. And find where I'm already optimizing a proxy that's quietly drifting from what I actually want.

### 6. The autonomy ladder `ultracode`
> Map what my harness does on its own versus what it asks me to approve. Find where I've handed an agent authority it shouldn't have, and where I'm withholding authority out of fear and paying for it. Calibrate each action by risk against leverage, not habit. Then redesign the trust boundary so it's neither reckless nor asking permission for everything.

## 분야 2: Security upgrades

### 7. Prompt injection handling `ultracode`
> Do a deep analysis of our overall harness and model how vulnerable it is to various levels of prompt injection. Map out all the different inputs to the harness, and how each input avenue is handled from a prompt-injection standpoint and with which models. Based on the data and tools we have access to, figure out what our prompt-injection defense should be, research the best tools available, and give me a full plan and recommendation for upgrading the harness over the long term so it's less vulnerable to prompt injection overall.

### 8. Deployed infrastructure audit
> Go look at everything I have deployed across all my projects, hosts, vendors, sites, and technologies, and come up with a comprehensive list we'll keep in attacksurface.md as a running, continuously-updated resource. For each thing I want to understand: what tech it uses, whether it's self-hosted or third-party, how we authenticate into it, the common security issues and misconfigurations for that platform, everything we have deployed there, and whether it's a web property, a database, or an API — the total attack surface for that system. What security mechanisms have we defended it with, and what exposure does each service have to which audiences: public, internal, behind VPN, token required, OAuth? Build an AttackSurface skill that maintains this attacksurface.ai file, plus an AssessAttackSurface workflow that can assess any of our attack surfaces thoroughly and efficiently, and recommend a testing frequency for each based on criticality and cost.

## 분야 3: Overall life and work optimization

### 9. Big picture
> Take a look at all my various projects and writing online, all the activities we've been doing in the harness, and everything you know about me from web search, and analyze it deeply. Then look at what's going on in my field, in AI, and in society and the future in general, and tell me what solves the Japanese concept of Ikigai for me. What should I be working on that gives me fulfillment but is also lucrative — doing it for myself, with collaborators, or working for a corporation? Make concrete recommendations if you have them, and feel free to interview me for more context before creating the output. The goal is to clear up the chaos of my scattered projects and get me focused in a single direction. The output could include a domain, a plan for how to publish my different projects, and how to explain them to people at parties or work events. Basically I'm confused about everything I'm doing and how to focus it given all the change in the world.

### 10. Where am I most wrong `ultracode`
> Take everything you know about me, my plans, and my biggest current bets, and turn on me. Steelman the case that my largest bet is wrong. Surface the load-bearing beliefs my decisions rest on that I've never actually checked. And tell me what evidence would change my mind — and whether I'd even notice it if I saw it.

### 11. What 10×s and what dies `ultracode`
> Given where frontier AI is actually heading, tell me which parts of my work and life are about to go obsolete, and which are about to 10×. Separate what I should stop investing in now from what I should pour myself into. And give me the specific changes to make this year, not someday.

### 12. Decisions into policy `ultracode`
> Find the decisions I make over and over, and stop me from re-litigating them. Surface the choices I remake from scratch every time and the latent rule behind each. Sort them by reversibility and stakes — where I'm slow on cheap reversible calls and reckless on expensive irreversible ones. Then turn each one into a standing policy I can run on autopilot.

### 13. The one real constraint `ultracode`
> Out of everything limiting my life and work, find the single binding constraint — the actual bottleneck, not the loudest problem. Show me where I'm pouring effort into things that aren't the constraint. And tell me the one move that relieves it, and what becomes possible once it's gone.

### 14. The bus-factor audit `ultracode`
> If I vanished for 30 days, tell me what breaks — and what only keeps running because it lives in my head and never in the system. Name every undocumented dependency and you-shaped hole in how my life and work run. Then give me the plan to get the load-bearing stuff out of my head and into something durable.

## 분야 4: Development

### 15. Peter Steinberger's loop prompt
(설계는 Fable로, 실행은 하위 모델로 해도 되는 프롬프트)
> While repository maintenance is active, wake every five minutes. Triage repositories and read each repository thread's latest state. Reuse one thread per repository; assign its highest-value bounded task only within granted permissions, and don't interrupt coherent active work. Require tests, live proof, autoreview, and green CI before any work can land. Escalate product, access, security, or irreversible decisions. Record meaningful changes, and stop when every item is landed, decision-ready, blocked, or has no work left.

## 분야 5: Public presence

### 16. Blog consolidation
> Go find everything I've written online since I started writing on the internet — across all platforms, social media accounts, everywhere — and unify it into my permanent blog under my permanent domain, which is ____________. Look at that domain, and if it's a good one for a permanent location, let's keep it; if you think I should use a different one, recommend some options. Look at everything in my content, everything I've done recently, and everything you know about me from my harness and all the context you have, and figure out what the best domain name should be. It's most likely some variation of first name / last name, but maybe that doesn't make sense. Ultimately I need everything consolidated into a single location, with a single host, at our single domain.

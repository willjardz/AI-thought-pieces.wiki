# TLDR

We've accrued so much knowledge of cyber basics in the past, but are currently repeating basic mistakes in AI usage. This includes affording more leniency to attack success rates for prompt injection than we ever would for attacks like SQL injection; giving agents more permissions than are necessary, in pursuit of autonomy/efficiency; and forgetting to limit or properly catalogue the blast radius. We're publicly exposing systems we inherently cannot adequately secure, not properly segmenting them off, and doing so without fully understanding this reality. But we can learn basics again quickly - below, I try to outline a few examples of old meets new, and offer some suggestions.

# Intro

Through decades of cyber security progress, we as an industry have learnt some major lessons - these have mostly carried over from one new technological evolution to the next. Concepts like input validation, the principle of least privilege, authentication / authorization, zero trust, tight/continuous asset inventories, supply chain risk, etc... These mostly carried over from on-premise pentesting to cloud-native, from a Perimeter focus to an Identity one, from traditional AppSec to Mobile to Secure SDLC... new frontiers; same principles. So why does AI so far feel a bit different then?

The one thing we shouldn't do is peddle FUD. The existential fear that AI will change everything, displace jobs, break software engineering/X industry, etc. is (IMO) a bit OTT. It's a technological innovation like others, and there are lessons we have already learnt that can lend us enormous benefits in adopting it securely. So why are we often not?

Bluntly, the pace of technological improvement, speed of new features, and applicability to large quantities of businesses (look at the impact of agents on software engineering in the last 6 months) means orgs are tripping over themselves to use AI. And somewhat forgetting the basics: putting inherently insecure systems on the public Internet...

So where we can we see this historical parallels of mistakes, and what can we do differently?

**[Note: I've got a quick agent-coded app (h/t Claude Code!) to compare "old" attack types & defences to the new, to help visualise this, and will show some screenshots from that throughout. Not shared the code for that yet, but probs will in future]**

# Examples of where we're going wrong

First, probably important to frame some concrete examples of where we're forgetting ourselves at the moment. I'll try and keep this quite simple and surface-level - there are complex, interesting comparisons to dig into, all of which could probably be much longer, mult-faceted debates, but I think it's best illustrated with the really basic ones; if we think about things we would not accept in traditional systems, then we should question why we are doing so with AI ones.

## 1% prompt injection success rate is supposedly industry-leading... 1% SQL injection success rate would be catastrophic.

Frontier AI companies have made huge progress on making prompt injection harder... things like Anthropic's constitutional classifiers (training resistance  into the model) & other such safeguards. The % success rate of prompt injection attacks has gone to (in some circumstances, for some systems...) as low as 1%, from 70%+ in the past (ref: [Anthropic](https://www.anthropic.com/research/prompt-injection-defenses)). This is huge progress, but a) still bad, b) still able to be bypassed (universal jailbreaks still get found - ref: [AISI](https://www.aisi.gov.uk/blog/5-key-findings-from-our-first-frontier-ai-trends-report)), and c) not the whole picture.

It's not constant, linear progress... recent models from various AI companies show far higher % rates in some areas - i.e. it's not always going to improve, and it may be different depending on whether you're using a chat app (ChatGPT or Claude or similar), coding agents, a browser plugin, etc. Ref: [Anthropic](https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf) & [VentureBeat](https://venturebeat.com/security/prompt-injection-measurable-security-metric-one-ai-developer-publishes-numbers). In fact, while 1% is the "best" (Claude's browser use specifically), both Anthropic & OpenAI (and independent researchers) have shown the success % can still be as high as 78% often. Also worth noting not all the frontier orgs are super transparent with their % rates here (e.g. hard to find much public for how Gemini holds up).

Now - think of that with a SQLi lens... a web app developer would not proudly state "my app can be SQLi'd 1 in 100 times!". Again, further the comparison, if that was a web app we _knew_ had a SQLi vulnerability, we would not willingly put it on the Internet. The risk would be too great - automated scanners, malicious attackers, opportunistic script kiddies - and it would get targeted eventually. And yet that same hesitance does not seem to be afforded to systems using much newer technology, tested for far less time, and with a (currently) unsolved vulnerability class...

As here it is worth stating an important distinction - SQLi (and most AppSec injection classes) is fundamentally different to prompt injection. The core issue with SQLi (and code injection, XSS, etc etc) is separation of code and data - i.e. where the app expects data (strings, integers, etc.) but gets commands & instructions with specific meaning in the underlying language -- allowing the attacker to break out of the intended context and steal data/get RCE, etc. But prompts do not have that distinction - it's NLP; it's all text - and the goal is instead to _trick_ the system into doing something it isn't supposed to do, with unexpected types of prompt, obfuscation, etc, rather than a hard code vs. data delineation. (There's a good read about this on the NCSC website [here](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection))

For that reason, prompt injection will likely forever prove very hard to "solve" - there is not (currently) a neat tool/framerwork a la parameterised queries, output encoding, etc. that prevents the issue. Indeed, resolutions seem currently focused on training the AI to resist / spot known-bad. We know spotting known-bad (denylists) is not a resilient defence, and at the very least defensive progress here is still emerging.

Actually, a more apt comparison than SQLi may be Citrix breakouts or phone jailbreaks - i.e. it's not about code vs. data, but about being in a restricted environment and trying to break out of it, with whatever means available to the attacker. OpenAI also just released an interesting article comparing prompt injection instead to social engineering (ref: [OpenAI](https://openai.com/index/designing-agents-to-resist-prompt-injection/)).

So the short answer is: for right now, if you have a system using AI, it likely will be vulnerable to prompt injection. That goes for apps you're developing which use it for back-end logic, agents used in areas like email/Slack, or indeed personal agents. You cannot completely resist the fundamental issue - so lean on other known lessons (below), e.g. input validation, output sanitisation, sandboxing, least privilege, etc. And questioning how widely you need to expose that system?

![Chord view of old attacks mapped to prompt injection](https://github.com/willjardz/AI-thought-pieces/blob/main/Images/PromptInj_chord.png)
![Matrix view of old attacks mapped to prompt injection](https://github.com/willjardz/AI-thought-pieces/blob/main/Images/PromptInj_matrix.png)

## The principle of least privilege (permissions, sandboxing, etc). Limit the damage.

Following on from the above then, if the attack vector is (currently) kinda unsolvable... then we need to do what we've always known to do in cyber: limit the blast radius.

By which I mean kind of 3 different things:
1. Run your AI workflows in appropriately sandboxed environments... that means minimal network access, restrict file-system access if you can. This will depend heavily on how you intend to use e.g. coding agents. Personally, I've so far preferred to run asynchronously / in e.g. Claude's restricted cloud environment, vs. on my local machine. But, while that works for my personal use, that's probably too locked down for many enterprise uses.
2. Be very selective with what permissions/autonomy you give. I forget where I saw it, but someone on Twitter described it well as: if you hired a new human employee as your assistant tomorrow, you would not immediately give them full access to all your emails, calendar, bank accounts, etc... you'd ease them in and see if you can trust them. So be very careful being more permissive with personal agents that you don't really understand the capability of. There is an interesting new bit of terminology ("least agency") introduced by the OWASP top 10 for agentic use (ref: [OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)).
3. Probably apply different risk models to business or personal use... for example, the use of Claude Code/Codex etc at this point is fairly ubiquitous and well understood in very mature engineering teams - their integrations are mature and well designed, their methods of sharing skills relatively sensible, etc. But I would be very very wary of being trigger-happy with personal agent use - i.e. giving OpenClaw or similar unfettered access to your local system, browser sessions, email, bank accounts, crypto wallets, etc... A few good references on some of the nightmare scenarios possible here: [X/Twitter](https://x.com/rahulsood/status/2015397582105969106) & [1Password](https://1password.com/blog/from-magic-to-malware-how-openclaws-agent-skills-become-an-attack-surface).

Again, this is not something new. This is something we've attempted to do for decades in cyber - build systemic defences / protections based on an assumption that an initial compromise probably will happen. So give no more permission than you need to, run in isolated / restricted environments, separate high-trust components from low-trust ones (DMZs etc - more below), detect/respond to failures... be mistrustful.

## What happened to zero trust? The importance of inter-agent AuthN/Z.

Let's not forget lessons we've learnt from years of micro-service API architectures, containerisation, and the whole cloud-native/identity push for "zero trust". i.e. the basic idea that we should always validate identity, and never assume that something is trusted just because it's inside a corporate boundary - not least because that concept of a boundary has been heavily eroded in a post-perimeter and increasingly BYOD world of cloud-native/SaaS-reliant orgs.

And it has seemed to become an annoyingly increasing design pattern to allow inter-agent communication in an unauthenticated manner. i.e. for 1 agent to be in a completely privileged position to request services from another... this may sometimes bypass guardrails and safeguards designed to restrict harmful actions. i.e. if all the focus is at the "perimeter" / entry-point (trying to prevent prompt injection), then if/when it happens anyway, is it just internal free rein? This is exactly the sort of internal-smugness that led to years of SSRF attacks - an exact class of issue that e.g. AWS had to wrangle with for years due to an early lack of authentication on their IMDS endpoint (ref: [Hacking the Cloud](https://hackingthe.cloud/aws/exploitation/ec2-metadata-ssrf/) & [AWS](https://aws.amazon.com/blogs/security/get-the-full-benefits-of-imdsv2-and-disable-imdsv1-across-your-aws-infrastructure/)). Those AWS posts are from 2020 & 2023... we should not be re-learning the same lesson in 2026.

Agents' increasing ability to use external tools (whether via MCP servers or directly) also introduces an additional risk here - so we likewise need to insist on authentication and a suitably minimal set of capabilities for those agents' outbound comms. 

There are various means of introducing authentication into agent-to-agent comms, including [Google's A2A protocol](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/), your own extant IdP, etc. All of which have their own pros & cons, of course. Some interesting posts about the options and some flaws in specific configs: [Auth0](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) & [Unit42](https://unit42.paloaltonetworks.com/agent-session-smuggling-in-agent2agent-systems/).

## The importance of restricting inbound comms from untrusterd domains... old school: phishing delivery; now: indirect prompt injection.

With the awareness that prompt injection as a vulnerability class is very hard to solve, and with the awareness that agents usually have very heightened / autonomous permissions... then arguably the debate should focus not just on limiting the success of the attack, but the ability of the payload to reach the vulnerable system. For years, this has been a key control against phishing - we know phishing is eventually going to work against some users, so let's make it harder to reach those users. This has included controls such as email filtering & controls, flagging known-bad domains, etc.

More recently, phishing controls have shifted to browser-based protections, as phishing methods have become multi-modal and not just email - i.e. Slack, Teams, etc. - and targets have become identity/credentials rather than endpoints. And evolving categories of techniques, such as consent phishing, ClickFix, etc. (ref: [Push](https://github.com/pushsecurity/saas-attacks)), have meant defences have needed to evolve accordingly.

The comparison here is salient in an AI world too - where prompt injection is hard to solve, we cannot really afford to have the exposed attack surface for delivering that to be unlimited. This is a key issue with systems like OpenClaw - where the attack surface could be _any_ inbound message, defence is very hard. Similarly, consider the use of AI agents in email clients - then some hidden HTML text smuggling an indirect prompt injection payload could convince the agent to exfiltrate sensitive data, leverage integrations to O365 more broadly, or more.

Restricting down inbound email traffic with all the good controls we've explored for years helps reduce that attack surface. But largely does not touch delivery via other methods - so browser-based protections (plugins etc), browser isolation, and running the agent in a least-privilegd/sandboxed mode should help further.

It is also worth re-considering the most legacy of legacy restrictions: air-gapping. Do we need a hard network segmentation restriction between low-trust systems that can receive arbitrary comms in from the Internet, and high-trust internal systems such as those that host production dev systems. Similarly, worth ensuring we've done the basics right re: concepts like DMZs.

## Supply chain risks - both direct and second-order. It's still SaaS companies, but new types.

The industry has been through an evolution with better understanding supply chain risk posed by a whole new tranche of suppliers - SaaS companies. The threat model moved from a small number of trusted 3rd parties, whose on-premise data centres we understood/reviewed, to a huge list of cloud-native SaaS companies that we need for everyday business tasks (AWS/Microsoft/Google, Slack, Twilio, Salesforce, Workday, etc etc). The lessons here - over many years - included:
* Understanding if the vendors support our preferred enterprise-level AuthZ mechanisms
* Encryption between systems
* Private connectivity e.g. with VPCs
* Expectations around log sources
* Whether the vendor was single-tenanted or multi- (i.e. our data munged in with other companies')
* Prior pentest reports
* More trusted vendors (i.e. the big boys like our cloud providers) and smaller/riskier ones
* How to do vendor security reviews in general in a SaaS age
* That supplier's suppliers... 4th party risks etc.

That isn't to say everything is perfect with SaaS security - there's still frequent breaches (ref: [Snowflake breach, Wikipedia](https://en.wikipedia.org/wiki/Snowflake_data_breach)). But we have learnt a lot of crucial lessons and the area has matured a lot - we would be daft to ignore those.

AI is a new technological evolution, but for a vast vast majority of enterprise usage, it is still effectively us dealing with a SaaS business. While the application/use-case is hugely different from e.g. a Salesforce to an OpenAI... we should still feel comfortable we're checking the basics we would check with any SaaS company, to properly understand the risk.

[Obviously orgs could run open weight models like Qwen, DeepSeek, etc, but I'm assuming here most big enterprises probably aren't]

You're giving all your data to a 3rd party company. Are you comfortable with their security posture? Is your data / code being used to train models or not? Can you layer in additional restrictions that are important to your org's security (integration with existing vulnerability / asset management tooling, your own IdP, etc.)? It may be the answer to some of these is no and you take a business decision to accept that risk because of the upside... but you should at least be doing so knowingly.

## The ever-increasing difficulty of asset inventory: shadow AI infrastructure, MCP servers, and use of un-approved methods.

The one thing we cannot do is just block/deny access to AI tools for our teams. We know from experience that this drives the wrong effect - people instead spin up unapproved shadow infrastructure, and they often do so in an insecure way, but host company data on it nonetheless. This happened ad nauseam in the early days of cloud adoption. The solution is to have approved, easy-to-access, properly safeguarded methods of using these systems - i.e. we as an org use Claude for coding agents, MS CoPilot for chat/search, XYZ for image generation, ABC for deep research, etc.

It's also worth reckoning with new infrastructure categories like MCP servers. Are we comfortable the core principles (least privilege, logging, encryption, network segmentation) are still being applied to them? Are we able to still track them in our existing asset inventory systems? Are we pentesting / reviewing them as we would with other systems? Are they facing the Internet & in-scope of efforts like ASM?

Irrespective of the category of the asset - whether an app we produce with AI, 3rd party SaaS tools the team use (OpenAI, Anthropic, etc.), 3rd/4th party integrations/tools, or those emerging infrastructure categories such as MCP servers - teams need a defined runbook to evaluate the risk of each and improve protections. Our infrastructure inventory has exploded - more so than even it did with the cloud and SaaS evolution - and we cannot overlook these new touch-points. This is a policy and governance gap at the moment, but there's plenty of cyber case studies to lean on for how to do this the right way.

## Detection engineering. Failures will happen, blast radiuses will be exceeded... so how do we detect & respond?

A primary factor we've learnt over years of endpoint compromise (and more recently in the cloud) is that breaches will happen - the right approach is not to eliminate the chances of breach completely, but to plan how we best detect & respond to those breaches when they happen. This means different things depending on the system - different log sources, different maturity of systems, different means of collecting and aggregating logs, different certainty of malicious intent (ref: [excellent early content on cloud detection](https://www.nojones.net/assets/slides/fsecure_labs-defcon-2020-cloud-native-attack-detection-and-simulation.pdf)), different automation of triage and response. But the core principles should remain - for example:
* We should be reviewing logs
* We should know what bad could look like
* We should leverage sensible automation where we can
* We need human intelligence in the loop
* We should be _quick_ to respond and isolate
* We should have these runbooks and disaster recovery plans documented long before we ever need to use them (and should review them frequently)

So in an AI context - what are the log sources we get? For example, these could be:
* Those specifically from frontier companies (malicious behaviour that's been flagged?)
* From our own systems
* From specific agents we've designated to monitor the system's usage
* And from traditional sources (container/OS-level telemetry, network logs, etc.)

Can we fully trust the data sources from AI models? Is it just a black box that we don't quite understand - i.e. we get what OpenAI/Anthropic/Google give us, but don't really know if it's sufficient or if it's everything. Is there a risk of hallucination or unintended obliviousness to malicious intent, if we're relying on AI systems itself to flag malicious behaviour? Or even, is there a risk the AI itself might be sabotaging our efforts and obfuscating malicious intent? That sounds dystopian, but there's been interesting analysis of this sabotage & subversion case (ref: [Anthropic summary](https://www.anthropic.com/research/shade-arena-sabotage-monitoring) & [full report - see, section 4.3.3](https://www-cdn.anthropic.com/f21d93f21602ead5cdbecb8c8e1c765759d9e232.pdf)).

It's important also that we use AI systems as a force-multiplier for defensive work in the same way attackers are using it as one for offensive work. For example, I mentioned above deploying a specifically trained/prompted agent to monitor/check for malicious activity. Another common/sensible use-case would be use of agents for triaging logs. In these scenarios though, it is important our defences are not solely reliant on this... i.e. we must have a human-in-the-loop, and in a meaningful way (rubber-stamp oversight is worse than nothing, and breeds false confidence).

# Why is this an issue?

So - we know the solutions; we've been here before; so why are these somewhat basic mistakes happening? My pottered summary of the root causes would likely be:
* Over keenness to adopt the new shiny tech. Fear of getting left behind.
* Huge efficiency gains from doing so... i.e. you can't afford not to. Business competitiveness.
* Pace of tech advancement > pace of regulation/governance. Focus is on innovation, not security/safety.

It's my hope that by taking a beat and pausing to look backwards at what we've done in the past, we can learn from history rather than repeat its mistakes.
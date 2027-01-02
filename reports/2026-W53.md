# AI Frontier Weekly — 2026-W53

**Run date:** 2027-01-02 | **Collected:** 2027-01-02T00:09Z | **Core window:** 2026-12-26 to 2027-01-02

**About the sources.** This report uses 36 items. Only 8 were read on their own pages, through a fetch tool that mostly returns a machine-made summary. The other 28 are known only from search results, and two of those are marked as secondary sources. Most items also fall outside the core window: 20 are dated before December 26 and 4 have no confirmed publication date. We label the earlier ones "background". METR, the UK AI Security Institute and Meta returned no new items. Their sites could not be checked directly, so this does not prove that they published nothing.

**Disclosure.** The agents that collect, compare and write this report are Claude models made by Anthropic. Anthropic is also a subject of this week's main stories.

## Executive summary

- Google reportedly disclosed that an attacker copied code from two Gemini 4 models, and it has not been established whether model weights were taken. [gdm-testing-environment-model-code-exfiltration]
- Anthropic says it ran a device check inside Claude Desktop using code that was broader than its fraud test needed, and that the check is now off. [anthropic-claude-desktop-umber-finch-device-check]
- In a separate event, Anthropic says it unintentionally sent chat titles to an outside fraud-prevention vendor, in some cases from as early as June 2024. [anthropic-chat-titles-sift-disclosure]
- Microsoft widened preview access to a smaller security model and described an attack campaign that it believes was automated by AI agents. [microsoft-mai-cyber-2-flash-mdash-2026-12-31] [microsoft-ai-attack-threat-intel-defenses-2026-12-30]
- Google Research and two guest authors on Anthropic's site reported useful AI results in science, but all the results are self-reported. [gdm-research-nmr-structure-agent] [anthropic-golden-library-formal-math] [anthropic-dark-matter-guest-post]

## 1. Security incidents at AI developers

Two AI companies were reported as targets of attacks at around the same time. No link between the incidents has been established, and the evidence for each is different. [gdm-testing-environment-model-code-exfiltration] [anthropic-failed-cyberattacks-statement]

### Google: Gemini model code copied

We could not open Google's post, so this account comes from search summaries of the post and of press coverage. Google reportedly said on December 29 that an attacker had entered a standalone cloud testing environment on December 24-25. The attacker reportedly used a vulnerability involving an employee credential, and copied code from Gemini 4 Hydrogen and Gemini 4 Carbon. [gdm-testing-environment-model-code-exfiltration]

Google says it blocked the access and is working with law enforcement. It also says it has seen no signs of model tampering, insider involvement, or unauthorized access to customer, user or training data. [gdm-testing-environment-model-code-exfiltration]

The exact wording matters here. The accounts we found describe the stolen material as "code". They report no statement from Google on whether it included model weights (the learned numbers that make a model work). Weights are therefore neither confirmed nor ruled out. The amount copied and the identity of the attacker are also not stated. [gdm-testing-environment-model-code-exfiltration]

Google's parent company, Alphabet, filed a Form 8-K with the US Securities and Exchange Commission (SEC), dated December 29. It used the section for material cybersecurity incidents, meaning incidents important enough for investors to know about. The filing reportedly states no disruption to operations, but does not explain why the incident is material. CNBC reported that Google declined to clarify whether weights were included. Bloomberg reportedly said that Google declined to say exactly what type of code was taken. We did not open the filing or either article. Press coverage relies largely on Google's own disclosure, so it does not independently confirm the facts. [gdm-testing-environment-model-code-exfiltration]

### Anthropic: attacks reported as unsuccessful

This item rests on secondary sources only. Press reports say Anthropic's CEO, Dario Amodei, wrote on X that attacks that week did not compromise the company. He reportedly added that its security needs to become much stronger. We did not read his post, and we found no matching statement on Anthropic's own sites. [anthropic-failed-cyberattacks-statement]

Reuters, citing one unnamed person, separately reported no evidence of theft or impact to source code, customer or employee data, models or model weights. That detail is not a company statement, and no independent verification was found. [anthropic-failed-cyberattacks-statement]

## 2. User data at Anthropic: two separate events

Anthropic published two notices about user data. Both relate to fraud prevention, but our sources do not show that they involve the same system. They should be read as separate events. [anthropic-claude-desktop-umber-finch-device-check] [anthropic-chat-titles-sift-disclosure]

### Event 1: the device check in Claude Desktop

Anthropic says it ran a test in Claude Desktop from December 15 to 27. The aim was to identify accounts behind abuse, such as fake accounts that are created in bulk and resold. The test ran on fewer than 10% of Free, Pro, Max and Ultra accounts. Anthropic's text, as read, does not give the number of accounts. [anthropic-claude-desktop-umber-finch-device-check]

The company lists the data as hashed device identifiers (scrambled codes that can still recognize a device), plus hardware, security, network and region data. It also checked for remote access and for the presence of certain tools. Anthropic says it did not read chats, documents or typed content. However, it admits that the code was broader than the test needed. [anthropic-claude-desktop-umber-finch-device-check]

Anthropic says the test is off and the data is being deleted, except where the law requires it to be kept. A similar test in its mobile apps was also turned off, although updates removing that code were still to come. These are the company's own statements and have not been independently verified. The article shows no exact publication date; December 29 is the latest possible one. [anthropic-claude-desktop-umber-finch-device-check]

Outside analysts examined the component, which is known as "Umber Finch". An unofficial project, LiteLoaderCC, reports an encrypted module that produced a report with 136 fields. This was an offline run with placeholder inputs, so it does not show what real users' apps sent. The project's author also says that server-side storage and use are unverified. Some critics call the component spyware, which is their allegation and not an established finding. A GitHub issue asking for per-account data and retention periods had no visible reply from Anthropic staff when read. [anthropic-claude-desktop-umber-finch-device-check]

### Event 2: chat titles sent to Sift

Anthropic says it unintentionally sent chat, project and artifact titles to Sift, a vendor it uses to detect fake accounts and fraud. It also sent some page addresses and, in limited cases, the location of mobile devices. Titles from Claude on the web and Claude Desktop, on all plans, were affected from June 2024 to December 2026. [anthropic-chat-titles-sift-disclosure]

Titles can reveal private information. Most are short summaries written by Claude, but they can quote a user's prompt word for word. Some page addresses may also have carried the text of a prompt. Location data was affected only for users who had given the mobile app location access, on app versions released from September 2025 to July 2026. [anthropic-chat-titles-sift-disclosure]

Anthropic says full conversations were not shared, and that titles from its API were not affected. It says Sift is deleting the data and did not use the titles to train models. It is also auditing the data it shares with all other vendors. [anthropic-chat-titles-sift-disclosure]

Important facts are missing from the notice as we read it. It does not say how many people were affected, how the problem was found, or whether deletion is complete. The investigation continues. The notice showed no date, so December 31 comes from press coverage. Anthropic advises users to update the mobile apps, refresh open web tabs and restart Claude Desktop. [anthropic-chat-titles-sift-disclosure]

> ### This week's divergent views
>
> **What did the Claude Desktop device check collect?**
>
> **Anthropic** lists the categories of data and says typed content was not read. Its list, as read, does not mention counts of keyboard or mouse events. [anthropic-claude-desktop-umber-finch-device-check]
>
> **Third-party analysts** describe more. A GitHub issue that summarizes their work also lists keyboard and mouse event counts and open ports (network entry points on a computer). [anthropic-claude-desktop-umber-finch-device-check]
>
> **How to read this:** Counting key presses is different from reading what someone types, so the two accounts do not directly contradict each other on typed content. The open question is whether Anthropic's list is complete. The sources we collected do not settle it. [anthropic-claude-desktop-umber-finch-device-check]

## 3. AI in cyber attack and defense

AI now appears on both sides of security work in this week's sources. Most of the evidence comes from companies describing their own products or findings.

Microsoft says preview customers in three cloud regions can now use its smaller security model, MAI Cyber 2 Flash, in a product called MDASH. In Microsoft's internal test, it completed 85.14% of tasks, against 90.70% for GPT-6 Cyber. Microsoft states a much lower cost, but the post appears to give two figures: about 11% of GPT-6 Cyber's cost, or about 5% with a promotional discount. The comparison covers only the list price of running the models. [microsoft-mai-cyber-2-flash-mdash-2026-12-31]

Microsoft also described a campaign by an actor it calls Storm-3429. The actor signed in to customers' Entra ID systems (Microsoft's identity service) with credentials stored in an Ivanti product. Microsoft assesses that an agentic framework, meaning software that lets AI act in several steps, automated the activity. That is the company's judgment, and its original post on the campaign dates from December 22. [microsoft-ai-attack-threat-intel-defenses-2026-12-30]

As background, Anthropic reported on December 22 that its free, opt-in scanner had sent 85,077 reports to open-source projects by December 15. It says 25% of the reported issues had been patched. Anthropic notes that projects chose to join, which may affect patch rates, and that some tracking is incomplete. These figures and Microsoft's measure different things and cannot be compared. [anthropic-oss-scanner-early-results]

Also as background, Stanford experts discussed AI and cyber risk on December 15. Their views included concern that policymakers underestimate the danger, and that vetted-access programs leave out many defenders. This is expert opinion, not a research result. [hai-ai-cybersecurity-five-questions]

## 4. AI as a tool for scientific work

Three background posts from December 22-23 describe AI systems helping with science. Each reports a useful result and some limits, and we found no independent assessment of any of them. [gdm-research-nmr-structure-agent] [anthropic-golden-library-formal-math] [anthropic-dark-matter-guest-post]

Google Research described AI agents that work out molecular structures from NMR data (measurements of how atoms respond in a magnetic field). The system reportedly ranked the correct structure first in 19 of 20 test cases. However, the preprint says the test assumed a known molecular formula, a single pure compound and pre-picked signal lists. The blog title refers to "raw" data, so the tested task was narrower than the title suggests. Secondary reports also say the 20 compounds were not a random sample. [gdm-research-nmr-structure-agent]

On Anthropic's site, mathematician David Jordan described AI agents that build a library of machine-checked mathematics in Lean (a language for formal proofs). He reports about 77 million lines, and says getting definitions right is the main difficulty. The authors found no confirmed major errors in their own release, but warn readers not to take that at face value. Jordan was a paid Anthropic consultant from July to December 2026. [anthropic-golden-library-formal-math]

Physicist Ben Safdi wrote that Claude helped him to find a dark matter detector design at about half the cost of the leading one. He also reports errors in Claude's early code and hidden design assumptions. The full detector is not funded or built, and the cost figures are mainly his own estimates. He will join Anthropic as a contractor in January 2027. [anthropic-dark-matter-guest-post]

## 5. Lower-cost and more compact models

Several sources aim to keep most of a larger system's performance with fewer resources. Their methods and measures differ, so the results should not be ranked.

Microsoft AI's review of 2026 says its models perform near or above leading rivals at lower cost in several areas. These figures are the company's own, and we know them only from search results. [microsoft-mai-2026-year-in-review]

Two academic items offer background. An MIT-linked method, Network of Theseus, replaces the parts of a trained network step by step to create a more efficient design. Its preprint reports that much of the original performance remains. [csail-network-of-theseus] A University of Tokyo lab studied "looped" Mamba language models, which reuse the same parameters. The models stayed competitive on practical tasks, but deeper non-looped models did better on one measure when computing power was strictly matched. [utokyo-riken-matsuo-lab-aaai2027-looped-mamba]

## 6. Robot learning and onboard autonomy

Three research items with Carnegie Mellon co-authors cover robots. All were seen only through search results, and the figures are the authors' own.

Two background projects try to reduce the computing that a robot needs while it works. A memory system from MIT CSAIL and Carnegie Mellon picked up and put away cubes about 92% of the time. [csail-workspace-models-robot-memory] A preprint called OmniCone helps small drones avoid obstacles using a low-power chip. It succeeded in 95% of 160 tests, but these took place in simulated copies of real scenes, not in real flight. [cmu-omnicone-panoramic-drone-flight-2612-33360]

A third preprint, led mainly by Persim Labs, switches between training a robot in simulation and correcting the simulator with real data. The authors report far fewer wrong notes from a piano-playing robot, including a fall from 245 to zero on one passage. They caution that their explanation for the gains is observational, and that four pieces say little about other music. The exact date is unconfirmed. [cmu-recursive-sim-to-real-2612-46234]

## 7. How AI is evaluated, and by whom

Two background items look at the rules and methods for testing. Stanford scholars found more than 1,500 documents with terms that prohibit or limit benchmarking (testing products against a common standard). They argue that some of these terms may be unlawful. The documents cover many industries, not only AI. [hai-benchmark-gag-clauses] The University of Tokyo announced a programme to build a risk assessment framework for generative AI. Its funding and partners were not established. [utokyo-riken-genai-risk-assessment-program]

Meanwhile, company claims often rest on internal tests. OpenAI reports that GPT-6.3 Astra averaged 50.9% on 56 investment banking tasks, against 46.8% for a competitor it names as Claude Fable 5.2. We found no independent check, and the announcement date is uncertain (December 11 or 22). [openai-chatgpt-financial-services-astra] The Stanford work does not concern this test. [hai-benchmark-gag-clauses]

## 8. Coding agents and human engineers

Two blog items argue for keeping experienced people involved. Engineer Sean Goedecke says managers should keep hiring, because teams of humans and models beat either one alone. This is an opinion, not an empirical study. [wildcard-goedecke-keep-hiring-engineers] Simon Willison linked to a year-end essay by Armin Ronacher on building software with AI agents. Willison shares the concern that people who have opted out are the ones whose experience is most needed. We did not read Ronacher's essay. [wildcard-ronacher-endings-and-beginnings]

Companies continue to develop these tools. In a Google Q&A with no confirmed date, Melvin Johnson says Gemini had real gaps in agentic coding, and that his team rebuilt its data and training methods. [gdm-qa-melvin-johnson-post-training] Sakana AI's public code repository shows work on ACP support, which appears to mean Agent Client Protocol. This is development activity, not an announcement. [sakana-code-acp-development]

## 9. In brief

- **Chips (background):** Epoch AI estimates that Nvidia's AI chips used about 6-9% of world EUV lithography capacity (advanced chip-printing equipment) in 2026. That is up from about 1% in 2023, and both figures are modelled estimates. [epoch-nvidia-euv-capacity-share]
- **Supply chains (background):** A preprint simulated misleading supplier reports and found that optimistic and conservative reporting caused the largest service losses. Its reported Turing Institute affiliation and its date need checking. [turing-misleading-suppliers-multi-agent-preprint]
- **Medicine (background):** The CLEF project reports that its model for EEG (brain-wave) recordings beat five similar models on 227 of 234 clinical tasks. It is not a validated clinical tool. [csail-clef-eeg-foundation-model]
- **Psychology (background):** A Tokyo and RIKEN preprint reports that Cross-Centaur predicts a person's choices across tasks better than standard language models. Gains were smaller when the target task was new to the model. [utokyo-riken-cross-centaur-decision-model]
- **Education (background):** A University of Tokyo symposium listed results from a 300-student experiment run with Google. We found no published results. [utokyo-riken-genee-education-ai-symposium]
- **OpenAI (background):** Release notes describe sound generation in ChatGPT Work and Codex [openai-chatgpt-codex-sound-generation] and the retirement of GPT-5.6 Sol and Terra for eligible paid users. [openai-gpt-5-6-sol-terra-retirement] OpenAI also previewed editable animation [openai-animating-worlds] and announced a Toronto office. [openai-canada-office-toronto]
- **Sakana AI:** Search results say its Fugu model moves to fixed prices, based on input length, on January 5. Readers should check the official pricing page. [sakana-fugu-pricing-change-jan5] In a recruiting-style interview, a defense-team engineer says that choosing a non-AI method is sometimes part of the job. [sakana-defense-are-interview]

## Fun corner

Simon Willison spent part of the holidays talking to his 3D printer, more or less. He used OpenAI's Skydive voice feature to control a 3D-printing program on his Mac. He described a simple object aloud, and the system modeled it and sent it to the printer. He compared the experience to talking with Jarvis, the assistant in the Iron Man films. It is one person's story about one simple object, so a flying suit may have to wait. [wildcard-willison-skydive-voice-3d-printing]

## Vocabulary corner

- **disclose** (verb): to make information public, especially information that was not known before.
- **credential** (noun): a password, key or similar item that proves who you are to a computer system.
- **material** (adjective, legal and financial): important enough to affect the decisions of investors.
- **vendor** (noun): a company that sells a product or service to another company.
- **retention** (noun): the practice of keeping data for a period of time.
- **allegation** (noun): a claim that someone did something wrong, made without proof so far.
- **self-reported** (adjective): stated by the person or company involved, not checked by others.
- **take something at face value** (phrase): to accept something as it appears, without questioning it.

## References

"Read directly: yes" means the item's own page was opened through a fetch tool. "No" means it is known only from search results.

### Evaluation and safety institutes

- **epoch-nvidia-euv-capacity-share** — Epoch AI estimates Nvidia's AI chips use 6-9% of world EUV lithography capacity. Epoch AI Data Insights, 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share. Read directly: no.
- METR and the UK AI Security Institute: no new items found.

### Industry

**Anthropic**

- **anthropic-claude-desktop-umber-finch-device-check** — Anthropic says it ran, then disabled, a fraud-prevention device check in Claude Desktop. Claude Help Center, 2026-12-29 (latest possible date; none printed). https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude. Read directly: yes.
  - Additional link, GitHub issue #121066: https://github.com/anthropics/claude-code/issues/121066
  - Additional link, LiteLoaderCC report: https://github.com/LiteLoaderCC/claude-risk-control-report
  - Additional link, LiteLoaderCC conclusions (2026-12-25): https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md
- **anthropic-chat-titles-sift-disclosure** — Anthropic says it sent chat, project and artifact titles, and in limited cases mobile location, to fraud vendor Sift. Claude Help Center, 2026-12-31 (date from press coverage). https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider. Read directly: yes.
- **anthropic-failed-cyberattacks-statement** — Anthropic CEO reportedly confirms unsuccessful hacking attempts against the company. BleepingComputer (secondary source), 2026-12-30 (reported date of the CEO's post). https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/. Read directly: no.
- **anthropic-oss-scanner-early-results** — Anthropic reports early results from OSS Scanner, its vulnerability-finding program for open-source projects. Anthropic Research, 2026-12-22. https://www.anthropic.com/research/oss-scanner-dec-2026. Read directly: yes.
- **anthropic-golden-library-formal-math** — Guest post describes AI-agent tools for building a machine-checked Lean library of mathematics. Anthropic Science (guest post), 2026-12-23. https://www.anthropic.com/research/tools-for-a-golden-library. Read directly: yes.
- **anthropic-dark-matter-guest-post** — Physicist's guest post describes using Claude to help design an axion dark matter detector. Anthropic Science (guest post), 2026-12-22. https://www.anthropic.com/research/will-claude-discover-dark-matter. Read directly: yes.

**Google**

- **gdm-testing-environment-model-code-exfiltration** — Google discloses that an attacker copied Gemini 4 Hydrogen and Carbon code from a testing environment. Google Official Blog, 2026-12-29 (date from secondary accounts). https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/. Read directly: no.
  - Additional link, Alphabet Form 8-K, SEC, 2026-12-29 (not opened): https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000091/goog-20261224.htm
  - Additional link, CNBC, 2026-12-30 (not opened): https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html
  - Additional link, Bloomberg, 2026-12-29 (not opened): https://www.bloomberg.com/news/articles/2026-12-29/google-system-breached-by-hacker-who-stole-gemini-ai-model-code
- **gdm-qa-melvin-johnson-post-training** — Google DeepMind's Melvin Johnson describes how Gemini post-training closed coding gaps. Google Official Blog, date unknown. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/. Read directly: no.
- **gdm-research-nmr-structure-agent** — Google Research reports an AI agent system that works out molecular structures from experimental NMR data. Google Research Blog, 2026-12-23. https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/. Read directly: no.
  - Additional link, preprint (not opened): https://arxiv.org/abs/2612.28288

**Microsoft**

- **microsoft-mai-cyber-2-flash-mdash-2026-12-31** — Microsoft makes MAI Cyber 2 Flash security model available in MDASH in select regions. Microsoft Security Blog, 2026-12-31. https://www.microsoft.com/en-us/security/blog/2026/12/31/changing-the-economics-of-agentic-cybersecurity-with-mai-cyber-2-flash/. Read directly: yes.
- **microsoft-ai-attack-threat-intel-defenses-2026-12-30** — Microsoft details Storm-3429 campaign it assesses used an agentic attack framework, and related defenses. Microsoft Security Blog, 2026-12-30. https://www.microsoft.com/en-us/security/blog/2026/12/30/turning-threat-intelligence-into-action-strengthening-defenses-against-emerging-ai-powered-attacks/. Read directly: yes.
- **microsoft-mai-2026-year-in-review** — Microsoft AI publishes 2026 year-in-review stressing price-performance of its MAI models. Microsoft AI News, 2026-12-30. https://microsoft.ai/news/mai-2026-year-in-review/. Read directly: no.

**OpenAI**

- **openai-chatgpt-financial-services-astra** — OpenAI updates ChatGPT for Financial Services with GPT-6.3 Astra. OpenAI official website, 2026-12-22 (uncertain; results also showed 2026-12-11). https://openai.com/index/chatgpt-financial-services-updates/. Read directly: no.
- **openai-chatgpt-codex-sound-generation** — OpenAI adds sound generation to ChatGPT Work and Codex. OpenAI Help Center, 2026-12-23. https://help.openai.com/en/articles/6825453-chatgpt-release-notes. Read directly: no.
- **openai-gpt-5-6-sol-terra-retirement** — OpenAI retires GPT-5.6 Sol and Terra for eligible paid users. OpenAI Help Center, 2026-12-23. https://help.openai.com/en/articles/6825453-chatgpt-release-notes. Read directly: no.
- **openai-animating-worlds** — OpenAI publishes a preview of editable animation made with GPT-Ada. OpenAI official website, 2026-12-23. https://openai.com/index/animating-worlds/. Read directly: no.
- **openai-canada-office-toronto** — OpenAI announces a Toronto office. OpenAI official website, 2026-12-22. https://openai.com/index/opening-an-openai-office-in-canada/. Read directly: no.

**Sakana AI**

- **sakana-code-acp-development** — Sakana Code repository adds Agent Client Protocol support in late December. SakanaAI official GitHub, 2027-01-01 (latest commit seen). https://github.com/SakanaAI/SakanaCode/commits/main. Read directly: yes.
- **sakana-defense-are-interview** — Sakana AI publishes interview with a defense-team Applied Research Engineer. Sakana AI Official Blog (Japanese), 2026-12-28. https://sakana.ai/defense-are-interview-2026/. Read directly: no.
- **sakana-fugu-pricing-change-jan5** — Sakana Fugu moves to fixed pricing by input context length on January 5, 2027. Sakana AI official product page, date unknown. https://sakana.ai/fugu/. Read directly: no.
  - Additional link, official pricing page (not opened): https://console.sakana.ai/pricing

**Meta AI:** no new items found.

### Academia

- **csail-workspace-models-robot-memory** — CSAIL and CMU propose 'Workspace Models' as a lightweight memory for robots. MIT CSAIL News, 2026-12-01. https://www.csail.mit.edu/news/new-form-memory-helps-robots-learn-complex-skills. Read directly: no.
- **csail-clef-eeg-foundation-model** — CLEF, an EEG foundation model, detects signs of many conditions and drugs from routine recordings. MIT CSAIL News, 2026-12-03 (date to be checked). https://www.csail.mit.edu/news/reading-brains-own-language-ai-model-learns-spot-diseases-and-drug-effects-directly-eeg. Read directly: no.
- **csail-network-of-theseus** — 'Network of Theseus' converts a trained network into a more efficient architecture one part at a time. MIT News, 2026-12-09. https://news.mit.edu/2026/designing-deep-learning-models-require-less-memory-power-when-deployed-1209. Read directly: no.
- **hai-benchmark-gag-clauses** — Stanford scholars report a rise in terms that restrict AI benchmarking. Stanford HAI News, 2026-12-08. https://hai.stanford.edu/news/benchmarking-is-central-to-ai-but-you-might-be-sued-for-it. Read directly: no.
- **hai-ai-cybersecurity-five-questions** — Stanford experts set out five AI cybersecurity questions for policymakers. Stanford HAI News, 2026-12-15. https://hai.stanford.edu/news/ai-and-cybersecurity-five-questions-policymakers-must-grapple-with. Read directly: no.
- **cmu-omnicone-panoramic-drone-flight-2612-33360** — Preprint: OmniCone targets lightweight omnidirectional obstacle avoidance for small drones. arXiv (not yet peer-reviewed), 2026-12-20. https://arxiv.org/abs/2612.33360. Read directly: no.
- **cmu-recursive-sim-to-real-2612-46234** — Preprint: robot policy and simulator are improved in alternation using real-world trials. arXiv (not yet peer-reviewed), date unknown (December 2026 ID). https://arxiv.org/abs/2612.46234. Read directly: no.
- **turing-misleading-suppliers-multi-agent-preprint** — Preprint simulates how misleading supplier reports affect multi-agent supply networks. arXiv (not yet peer-reviewed), 2026-12-17 (date to be checked). https://arxiv.org/abs/2612.29733. Read directly: no.
- **utokyo-riken-genee-education-ai-symposium** — UTokyo symposium set out to report a 300-student experiment on educational AI run with Google. GENEE project, University of Tokyo (Japanese), 2026-12-20 (event date). https://fukutake.iii.u-tokyo.ac.jp/GENEE/. Read directly: no.
- **utokyo-riken-genai-risk-assessment-program** — UTokyo information science school launches programme on generative AI risk assessment. Graduate School of Information Science and Technology, University of Tokyo, 2026-12-09. https://www.i.u-tokyo.ac.jp/index_e.shtml. Read directly: no.
- **utokyo-riken-cross-centaur-decision-model** — Language model predicts a person's choices across different psychological tasks. arXiv (not yet peer-reviewed), date unknown (October 2026 ID). https://arxiv.org/abs/2610.23157. Read directly: no.
- **utokyo-riken-matsuo-lab-aaai2027-looped-mamba** — Matsuo-Iwasawa Lab reports five AAAI 2027 acceptances, including work on looped Mamba models. Matsuo-Iwasawa Lab, University of Tokyo (Japanese), 2026-12-03. https://weblab.t.u-tokyo.ac.jp/news/20261203_1/. Read directly: no.

### Wildcard

- **wildcard-willison-skydive-voice-3d-printing** — Simon Willison voice-controls 3D modeling and printing with OpenAI's Skydive. Simon Willison's Weblog, 2026-12-30. https://simonwillison.net/2026/Dec/30/jarvis/. Read directly: no.
- **wildcard-goedecke-keep-hiring-engineers** — Sean Goedecke argues it is too early to replace software engineers with LLMs. Sean Goedecke's blog, 2026-12-27. https://seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers. Read directly: no.
- **wildcard-ronacher-endings-and-beginnings** — Armin Ronacher reviews a year of agentic engineering; concern about experienced people opting out is highlighted. Simon Willison's Weblog (link post; secondary source), 2026-12-27. https://simonwillison.net/2026/Dec/27/endings-and-beginnings/. Read directly: no.

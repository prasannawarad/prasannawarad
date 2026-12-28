<a href="https://prasannawarad.com"><img src="./assets/hero.svg" width="100%" alt="Prasanna Warad. I build software, data pipelines, and the AI that runs on them."></a>

**I'm a software developer at FPL (Florida Power & Light), and a data and AI engineer.** I build new power delivery apps around a lot of electrical data. I learned how power moves, then how data moves, then how to put AI to work, and now I use all three. That's as much as I can share about the job publicly.

Before FPL, I built the first version of an AI hiring system at Cloud BC Labs, and worked on the pipelines behind Dollar General's retail analytics at HCLTech.

**I'm open to new full-time roles in data and AI.** If your team needs software, data and AI to work together, [I'd like to help build it](mailto:waradprasanna@gmail.com?subject=A%20data%20or%20AI%20role).

[LinkedIn](https://www.linkedin.com/in/prasannawarad) · [Resume](https://prasannawarad.com/resume/) · [Email](mailto:waradprasanna@gmail.com)

## The AI is one box of six

Messy data comes in. I clean it, store it, and do the math and search in ordinary code. Then a model reads and writes, something checks the model, and a person gets an answer they can use. Five of those six boxes aren't AI. I build those too.

<a href="#this-meeting-could-have-been-a-readme"><picture><source media="(max-width: 1011px)" srcset="./assets/map-narrow.svg"><img src="./assets/map-wide.svg" width="100%" alt="One system in six boxes: clean, store, compute, AI, check, app. Only the AI box is gold. Seven of my projects are listed underneath, showing which boxes each one has and what it uses there."></picture></a>

## This meeting could have been a README

Things people say in meetings, and what I'd say back. **Open any line** for what I did, and the catch.

<details>
<summary><code>CLEAN</code> <b>"The report is slow and the numbers look off."</b><br>I worked on both, in pipelines serving Dollar General's 19,000+ stores.</summary>

<br>

I tuned Spark and Airflow pipelines with partition pruning and query caching. I also checked 2M+ transaction records and fixed the gaps that were skewing inventory forecasts. Reporting latency fell 28%. That was a team result, and my work contributed to it.

**The catch:** that code is private. For the same habit in public, [this check](https://github.com/prasannawarad/sec-rag-intel/blob/46b38928ee096d3f2fd10ddda18ce870a6811001/src/ingest/quality.py#L33-L55) stops a pipeline when an annual report parses into almost nothing.

</details>

<details>
<summary><code>STORE</code> <b>"How did that even get into the database?"</b><br>It can't, if the database is the one saying no.</summary>

<br>

In [Lakebase Support Desk](https://github.com/prasannawarad/databricks-support-desk-prasanna), the rules live in [the table itself](https://github.com/prasannawarad/databricks-support-desk-prasanna/blob/cee47943bfae365893a1b7b80992702e283ff3c1/schema.sql#L4-L14). A bad status is rejected even when the app has a bug:

```sql
CHECK (status IN ('open', 'in_progress', 'resolved'))
```

**The catch:** it's a small bootcamp project, and adding a status now means changing the database, not just the app.

</details>

<details>
<summary><code>COMPUTE</code> <b>"Search only works if you know the exact words."</b><br>Search by words and by meaning, then merge the two lists.</summary>

<br>

[RAGBase](https://github.com/prasannawarad/RAGbase) answers questions across your own documents and links each answer to the exact passage. Whatever ranks high on either list [rises to the top](https://github.com/prasannawarad/RAGbase/blob/1c60090f10915579cd7d2a7c8a66473b0c480539/src/lib/search.ts#L151-L157).

**The catch:** the released version pulls every chunk's text to the server on each question, which is wrong for a big library. A rewrite on a public branch moves that work into Postgres.

</details>

<details>
<summary><code>COMPUTE</code> <b>"Can we trust the AI with the math?"</b><br>We didn't. Ordinary code does the math, and the AI only explains it.</summary>

<br>

[InvestIQ](https://github.com/prasannawarad/InvestIQ) helps beginners rebalance a portfolio. [The engine](https://github.com/prasannawarad/InvestIQ/tree/1c29fd5880b36ff615366c5649f36ee70d341312/packages/engine) works out every trade, and an AI called Kuber puts it in plain words. It took 5th place at a Goldman Sachs / UTD hackathon.

**The catch:** it was a team project. My part was the Chrome extension, and helping plan the features and how Kuber talks to people.

</details>

<details>
<summary><code>AI</code> <b>"What is this going to cost us?"</b><br>Less, if the model only sees what changed.</summary>

<br>

[CodeLens AI](https://github.com/prasannawarad/codelens-ai) scores a codebase from 0 to 100. It [hashes every file](https://github.com/prasannawarad/codelens-ai/blob/72124adc32479051f7a96dd987c9795ac0d99758/server/src/services/incremental.js#L8-L21), and a re-audit sends only the changed ones to the model. If nothing changed, it doesn't call the model at all.

**The catch:** after a partial audit the AI's scores cover only the changed files, so two totals aren't strictly comparable. I also labeled 13 defects by hand to test it, and I haven't published the AI's score on them yet.

</details>

<details open>
<summary><code>CHECK</code> <b>"How do we know the answers are any good?"</b><br>Test them, and publish the bad score too.</summary>

<br>

[SEC Filing Intelligence](https://github.com/prasannawarad/sec-rag-intel) answers questions about eight companies' annual reports, and cites the filing each answer came from. I put together [20 questions](https://github.com/prasannawarad/sec-rag-intel/blob/46b38928ee096d3f2fd10ddda18ce870a6811001/README.md?plain=1#L114-L133) and had a second AI check how much of each answer the filings backed up. It managed to score 18 of them:

```text
one company  ██████████████░  0.92
several      ████████░░░░░░░  0.52
```

The problem was the search, not the AI. One search picked five passages from all eight reports at once, so whichever companies ranked highest took the slots. Now [each company you name gets its own search](https://github.com/prasannawarad/sec-rag-intel/blob/46b38928ee096d3f2fd10ddda18ce870a6811001/src/retrieval/retriever.py#L89-L97).

**The catch:** I haven't rerun the whole test since the fix, so I can show you better searches, but not a better score yet. [The full story](https://prasannawarad.com/work/sec-filing-intelligence/) has the rest of what's wrong with it.

</details>

<details>
<summary><code>CHECK</code> <b>"It cited a source that doesn't exist."</b><br>Check every citation against the real list. Drop the fakes before anything is saved.</summary>

<br>

In [Incident Room](https://github.com/prasannawarad/incident-room), everyone in an outage writes to one live timeline, and an AI drafts the postmortem from it. If no real citation survives [this check](https://github.com/prasannawarad/incident-room/blob/6c1b2357b80185823d1448bdaf5617ecf579e8ea/src/actions/generate-postmortem.ts#L207-L213), the draft is thrown out:

```ts
const survivors = candidate.sourceEntryIds.filter((entryId) => validEntryIds.has(entryId))
if (survivors.length === 0) continue
```

**The catch:** it proves the source is real, not that the AI read it correctly. [Try it live](https://incident-room-pw.app.space) (needs a sign-in).

</details>

<details>
<summary><code>CHECK</code> <b>"The model is 88% accurate!"</b><br>So is guessing "no" every time.</summary>

<br>

In [Credit Risk Modeling](https://github.com/prasannawarad/credit-risk-default-prediction), about 88% of the 255K+ loans never defaulted, so accuracy says almost nothing. I compared five models on ROC-AUC instead, which asks whether risky loans rank above safe ones. XGBoost led at 0.74.

**The catch:** at its default cutoff, that winning model catches only about 9% of the defaults. Someone still has to decide how many false alarms are worth it.

</details>

<details>
<summary><code>APP</code> <b>"Someone still copies this between four tools."</b><br>I connected four AI services so nobody has to.</summary>

<br>

At Cloud BC Labs, a new job description writes its own screening questions and emails the candidates in under 2 minutes. Then four services check identity, transcribe, watch and score, and every decision can be traced in Postgres.

**The catch:** it's a first version, no real candidates have used it, and there's no public code to link.

</details>

Got one I missed? [Send it over](mailto:waradprasanna@gmail.com).

## Pick a door

- **Running a company?** [Ask eight companies' annual reports a question](https://sec-rag-intel.streamlit.app) in plain English. If the app is asleep, press its button to wake it.
- **Leading a team?** [Read how RAGBase works](https://prasannawarad.com/work/ragbase/), including what's wrong with the released version.
- **Writing the code?** [Start with these Spark window functions](https://github.com/prasannawarad/market-research-copilot/blob/5c4a196d97c965658c2921aa324d4f4459c95222/pipeline/market_pipeline_serverless.py#L306-L334). They feed a stock-research agent with 11 tools, and four of them write back.
- **Interviewing this week?** [PrepAI Pro](https://prepai.prasannawarad.com) asks you five questions and grades you.
- **Doing the interviewing?** I'm at FPL now and open to new roles. [Email me about yours](mailto:waradprasanna@gmail.com?subject=A%20data%20or%20AI%20role).

## `crontab -l`

```crontab
@weekly  play cricket or pickleball
@weekly  watch soccer, no excuses
@daily   anime, Marvel, Suits reruns
@reboot  idea > weekend > real tool
```

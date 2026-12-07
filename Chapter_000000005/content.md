# Chapter 5: Data Acquisition and Quality Frameworks

## Or: Where Your Data Actually Comes From (And Why It's Already Lying to You)

In November 2021, Zillow announced it was shutting down Zillow Offers, its algorithmic home-buying business—and laying off 25% of its workforce. Two thousand people lost their jobs. The company took an $881 million loss. Rich Barton, Zillow's CEO, stood before investors and admitted what everyone in data science already knew: their algorithms had been systematically overpaying for houses, sometimes by tens of thousands of dollars, across 25 metropolitan markets.

Over the life of the program Zillow bought more than 30,000 homes on the strength of its Zestimate algorithm's predictions of future value, and was still holding roughly 7,000 of them when it pulled the plug. When they tried to resell, the gap between algorithm-predicted values and actual market prices was catastrophic. In Phoenix, Atlanta, and other supposedly "hot" markets, the algorithm couldn't adjust to cooling demand. They were left holding thousands of overvalued properties they couldn't profitably sell.

Their models were excellent. Seriously. The Zestimate had been refined for years, and Zillow published a nationwide median error rate of about 1.9% for homes actively listed for sale. That is genuinely impressive.

Note which number that is, though. For homes *not* currently on the market—which is every home Zillow Offers had to price before making an offer—the published median error runs around 7%. On a $400,000 house that's a $28,000 coin flip, taken tens of thousands of times. The data scientists at Zillow were some of the best in the industry, working with sophisticated machine learning systems trained on millions of transactions.

The problem wasn't the models. The problem was the data feeding those models.

Zillow's iBuying algorithm relied on third-party listing feeds with inconsistent update frequencies, with some sources refreshed daily, others weekly, creating temporal mismatches that the model couldn't detect. They ingested user-submitted "Zestimates" that homeowners actively gamed to inflate their property values. They pulled MLS data (the Multiple Listing Service feeds realtors use to list homes) that lagged actual market conditions by weeks, sometimes months. And they wrapped all of this in synthetic confidence intervals that masked the uncertainty baked into every input.

Meanwhile, competitors like Opendoor and Offerpad, using essentially the same iBuying model in the same markets during the same pandemic-era volatility, weathered the storm. They survived on better data acquisition strategies. They had built systems that could detect when their inputs were drifting from reality. They had guardrails that caught systematic overpayment before it metastasized into an $881 million tumor.

No amount of model sophistication can overcome acquisition-layer garbage. You can build the most elegant neural network ever conceived, tune every knob until your validation curves sing, top every benchmark—and still lose nearly a billion dollars because your training data was unreliable.

That's the bile you should feel rising. Not because Zillow failed—companies fail all the time—but because they had every advantage except the one that mattered. They had the data scientists, the compute resources, the market position, the capital. What they didn't have was a clear-eyed understanding of where their data actually came from and what that meant for the decisions it was informing.

The thing Zillow never looked hard at is something called "data acquisition", where you account for everything that happened to get the data into your hands: who collected it, how, under what agreement, and through which systems it traveled before you ever saw it. Whether that data is fit for the decision you're about to make with it is "data quality"—not "clean" in the abstract, but accurate enough, complete enough, fresh enough, and consistent enough for the specific model or dashboard on the other end. The same file can be high quality for one question and worthless for another, which is why quality is a property of the data *plus* the use, never of the data alone.

Chapter 4 showed you what bad data costs. This chapter is about not acquiring bad data in the first place.

---

## 5.1 The Acquisition Hierarchy: Where Data Actually Comes From

Before you can assess data quality, you need something called "provenance", where you trace the actual, physical, organizational journey the data took before it landed in your feature store (the system that serves model-ready inputs; Chapter 9 is all about them). Because every step in that journey is an opportunity for the data to lie to you.

### 5.1.1 First-Party Data: Your Own Exhaust

First-party data is data you generate through your own operations. Event logs, user interactions, transactional records, system telemetry—the digital exhaust your organization produces just by existing. This is, theoretically, the gold standard. You control the collection. You define the schemas. You know the context.

In practice, first-party data comes with its own special category of lies.

The most common lie is "we have all this data!" No, you have all this raw exhaust with no schema, no documentation, no consistency guarantees, and no clear ownership. The petabytes of event logs a team points to proudly turn out, on inspection, to hold seventeen different JSON structures for the "same" event type, timestamps in four different time zones, and user IDs that changed format after a platform migration three years ago that nobody wrote down.

The best payments and fraud teams treat this as gospel. Instead of dumping raw transactions into a log, they build an instrumentation framework that enforces schema at write time, attaches context automatically, and versions every change to the event structure. When they train fraud-detection models, they know exactly what each field means, when the definition changed, and how to handle historical data that predates current schemas. This isn't free. It's expensive upfront investment in instrumentation infrastructure. But it's why their models actually work.

The hidden cost of first-party data is instrumentation debt. You can't analyze what you didn't log. And by the time you realize you should have been logging the user's session context alongside their purchase events, you've got eighteen months of historical data that's permanently incomplete. Every "quick ship" that skipped proper event logging is a hole in your future training data. Every schema change that wasn't versioned is a discontinuity your models will have to paper over—or fail on.

### 5.1.2 Second-Party Data: The Partnership Trap

Second-party data comes from direct data-sharing agreements with partners. Your retail partner shares their customer purchase data. Your ad network shares their attribution data. Your logistics provider shares their delivery timing data. In theory, this extends your data universe without the overhead of collection.

In practice, partnership data is where schema discipline quietly falls apart.

The promise is always compelling: "Our partner will give us their customer data, and we'll combine it with our product data, and together we'll have this complete picture of the customer journey!" The reality involves months of negotiation over data formats, quarterly fire drills when the partner changes their schema without telling you, liability nightmares when someone's personal information ends up somewhere it shouldn't be, and endless meetings about whose definition of "active customer" is correct.

Data-sharing consortia collapse over this constantly, and rarely for technical reasons. A retail co-op's initiative dies because the partners cannot agree on update cadence. One partner pushed daily updates; another pushed weekly. Some partners sent full snapshots; others sent only deltas (just the rows that changed since the last drop). By the time the data engineering team built a system to reconcile all of this, the underlying business reality had drifted so far from the harmonized dataset that the models trained on it were worse than models trained on single-partner data alone.

Second-party data works when you have clear contracts, genuinely shared incentives, technical alignment on formats and cadence, and explicit ownership of what happens when things go wrong. Without an SLA (a service-level agreement: a written commitment with a number in it) for schema-change notification, a data partnership is a ticking time bomb.

### 5.1.3 Third-Party Data: The Vendor Roulette

Third-party data is purchased from aggregators—companies whose entire business is collecting data from various sources and reselling it. Marketing databases, credit data, demographic data, firmographic data (the company-level equivalent of demographics: size, industry, revenue). The pitch is always impressive: "We have 300 million consumer profiles with 2,000 attributes each!"

The reality is some mix of stale, duplicated, inferred, and outright fabricated, in proportions the vendor will not tell you and has usually never measured.

That's not hyperbole. When a Fortune 500 company finally audited its primary third-party marketing data vendor, 23% of the email addresses bounced immediately, 31% of the phone numbers were disconnected or wrong, and 18% of the mailing addresses didn't exist. This was data they'd been paying six figures a year to license. Data they'd been using to train customer lifetime value models. Data they'd been feeding into their marketing automation systems to send millions of dollars in targeted communications.

The vendor's response? "Well, data decays over time." As if that absolved them of selling a product that was broken on delivery.

Due diligence on third-party data requires a sample-then-verify approach, not trust-then-discover. Before you sign a contract, demand a representative sample. Validate that sample against ground truth you control—ground truth being records you have independently confirmed are correct, the answer key you grade everything else against. Match it to your existing customers, verify phone numbers actually ring, spot-check addresses. Calculate your own accuracy, staleness, and duplication rates. If the vendor won't give you a sample to validate, that tells you everything you need to know about what they're actually selling.

### 5.1.4 Scraped Data: The Legal Minefield

Scraped data is programmatically collected from public sources—websites, social media profiles, public records. The temptation is powerful: "It's on the internet, it's public, anyone can see it!"

The legal reality is considerably more complicated.

The hiQ Labs v. LinkedIn saga is instructive here. hiQ, a data analytics company, scraped publicly available LinkedIn profiles to power their "people analytics" products—tools that helped employers identify which employees were at risk of leaving. LinkedIn sent a cease-and-desist letter and implemented technical measures to block hiQ's scraping. What followed was six years of litigation that bounced between the Ninth Circuit and the Supreme Court.

The Ninth Circuit initially ruled that scraping publicly available data doesn't violate the Computer Fraud and Abuse Act (CFAA)—you can't "exceed authorized access" when no authorization is required in the first place. After the Supreme Court remanded the case in light of its Van Buren decision, however, the district court ruled against hiQ on breach of contract for violating LinkedIn's user agreement with automated scraping and fake accounts, and the parties settled in December 2022. LinkedIn won. hiQ agreed to a permanent injunction, accepted a $500,000 judgment, and had to destroy all data and algorithms derived from their scraping.

Scraping genuinely public data like government records or published research is often legal. Even when CFAA claims fail, though, Terms of Service violations, contract claims, and state unfair competition laws can still shut down a scraping operation. If your business model depends on scraping, you need actual lawyers who specialize in this area, not engineers who read blog posts about Beautiful Soup.

### 5.1.5 Synthetic Data: The New Frontier

Synthetic data is algorithmically generated to mimic real distributions—the shape of how a variable's values spread out, which values are common and which are rare. It's the promise of infinite training data, privacy-safe by construction, with no collection costs. Train your models on synthetic faces, synthetic medical records, synthetic financial transactions. Scale without limits.

The danger is subtle and fundamental: when you train on synthetic data, you're training on your assumptions about reality.

Synthetic data generation requires a model of what "realistic" data looks like. That model embeds assumptions—about distributions, correlations, edge cases, temporal patterns. When those assumptions match reality, synthetic data works beautifully. When they don't, you've built a model that's exquisitely calibrated to a world that doesn't exist.

Autonomous-vehicle development illustrates both the power and the limits of synthetic data. The serious programs build sophisticated simulation environments that generate billions of synthetic driving miles—edge cases, adverse weather, unusual scenarios that would take decades to encounter on real roads. Simulation lets them validate safety in a new city before a single physical vehicle rolls onto its streets.

But those same programs are emphatic that simulation supplements, never replaces, real-world driving data. There's no substitute for the sheer volume of actual road experience the vehicles accumulate. The synthetic scenarios are valuable precisely because they're informed by, and validated against, real-world data. They're used to explore edge cases, augment rare scenarios, and stress-test safety systems—not to replace understanding of how humans and vehicles actually behave on real roads.

Synthetic data is a tool for augmentation and edge case exploration, not a replacement for primary training data. If you're using synthetic data because you can't acquire real data, you're probably building a model that will fail in exactly the ways reality differs from your simulation.

---

## 5.2 The Six Dimensions of Data Quality

Academic literature will give you elaborate frameworks with dozens of quality dimensions. I'm going to give you six—not because the academics are wrong, but because these are the six ways your data will actually betray you in practice. These are the six questions you need to ask about every dataset before you trust it.

### 5.2.1 Accuracy: Is It True?

Accuracy is the most intuitive quality dimension: does the data reflect reality? If your dataset says a customer lives at 123 Main Street, do they actually live there? If it says a transaction occurred at 3:47 PM, did it actually occur at 3:47 PM?

The measurement problem is that ground truth is expensive. You can't verify every address by sending a letter and waiting for it to bounce. You can't validate every timestamp against an atomic clock. So you sample—`df.sample(200, random_state=0)` pulls two hundred rows to check by hand—and your sampling strategy determines what you can actually know about accuracy.

Medical imaging labels illustrate this challenge vividly. When you train a model to detect tumors in radiology images, your ground truth is typically radiologist annotations. But radiologists disagree—with each other at rates that would alarm most consumers of their output, and with their own prior readings often enough that intra-reader variability is its own field of study. So what's the "true" label for a contested image? You can use consensus voting, but that biases toward common interpretations. You can use pathology confirmation, but that's only available for a subset of cases. You can use follow-up imaging, but that adds temporal lag and selection bias (the cases you can confirm are no longer a fair sample of the cases you have).

Skip "is this data perfectly accurate?" Ask instead: "what accuracy does this decision actually need, and can I verify that this dataset meets that threshold?" A recommendation system probably doesn't need to know exact addresses—ZIP code accuracy might be sufficient. A fraud detection system probably needs timestamp accuracy to the second. Define your requirements before you start measuring, or you'll measure everything and learn nothing you can act on.

### 5.2.2 Completeness: Is It All There?

Completeness is about missing data—missing values, missing records, missing relationships. The rate is one line, `df.isna().mean()`, which gives the share of nulls in every column. The catch is that two nulls in the same column can mean completely different things.

A null left by someone who skipped a page on a survey and a null left by someone too angry to finish the form are the same character in your database and completely different facts about the world. Statisticians have a taxonomy for this—MCAR, MAR, and MNAR: missing completely at random, missing at random, and missing not at random—and Chapter 10 gives it a whole chapter, because which one you're holding decides whether you can delete the row, fill it in, or neither.

At the acquisition stage you don't need the taxonomy yet. You need the habit of asking the question, because the answer lives with the people who built the collection path and it gets harder to retrieve every month you wait.

When someone tells you "our data is 80% complete," the right question is: which 20% is missing? If you're building a churn prediction model (churn being customers who quietly leave) and the missing data is systematically concentrated among high-risk customers who stopped engaging with your app before you could collect their feedback, your "80% complete" dataset will produce a model that's blind to exactly the patterns you need to detect.

Quantify missingness patterns, not just rates. `df.isna().groupby(df["segment"]).mean()` breaks the null rate out by customer segment, which is where that 20% starts to show its shape. Know not just how much is missing, but why it's missing, and what that means for the inferences your model will draw.

### 5.2.3 Consistency: Does It Agree With Itself?

Consistency means the same entity has the same representation everywhere. This sounds trivial until you realize how many different systems contain overlapping representations of your data—and how rarely those representations actually agree.

The canonical example is the customer who exists in your CRM, your billing system, your support ticketing system, and your product analytics. In the CRM, they're "John Smith." In billing, they're "J. Smith Jr." In support, they're "John A. Smith (Enterprise)." In product analytics, they're user_id_847291. Are these the same person? Probably. Can you prove it programmatically? Often not without something called "entity resolution", where you match records that describe the same real-world thing across systems that never agreed on an identifier (in this case, four systems, four spellings, one customer), and doing it well is heroic work (more on that in 5.2.6). When the systems do share a key, the check is cheap: `crm.merge(billing, on="customer_id", how="outer", indicator=True)["_merge"].value_counts()` counts how many customers exist in one system but not the other.

Temporal consistency adds another layer of complexity. What does "active user" mean? If the definition changed six months ago—maybe you went from "logged in within 30 days" to "performed a meaningful action within 14 days"—your historical analysis will show a discontinuity that has nothing to do with actual user behavior. Teams lose weeks investigating why engagement "dropped" on a specific date, and find a definition change nobody documented.

The solution is canonical definitions, enforced at write time. Agree on what "customer" means, what "active" means, what "transaction" means—and enforce those definitions when data is created, not when it's queried. Schema enforcement, not schema inference. Write-time validation, not read-time discovery.

### 5.2.4 Timeliness: Is It Fresh Enough?

Timeliness measures data age relative to decision requirements. The measurement itself is trivial—`pd.Timestamp.now("UTC") - df["event_time"].max()` is the age of your newest record; the hard part is deciding what age is acceptable. A real-time fraud detection system needs transaction data in milliseconds. A quarterly business review can work with data that's weeks old. Mismatching freshness requirements to actual decision cadence is one of the most expensive mistakes in data engineering.

The latency spectrum runs from real-time streaming (sub-second) through near-real-time (seconds to minutes) to batch (hours to days) to historical analysis (weeks to months). Each point on this spectrum has radically different infrastructure requirements, costs, and failure modes.

The over-engineering trap is assuming everything needs to be real-time. Teams build elaborate streaming pipelines—Kafka clusters, Flink jobs (the standard open-source machinery for moving and processing events the instant they happen), real-time feature stores—for data that feeds a weekly dashboard nobody opens until Tuesday. The operational overhead of maintaining that real-time infrastructure dwarfs any value it provides; a simple batch job on Sunday night achieves the same business outcome at a fraction of the cost and complexity.

Match freshness requirements to actual decision cadence. If your business process runs weekly, daily freshness is probably sufficient. If your model is retrained monthly, real-time features are overkill for training—though you might still need them for inference (the model making live predictions on new data). Be honest about what your use case actually requires, not what sounds impressive in a design document.

### 5.2.5 Validity: Does It Follow the Rules?

Validity means data conforms to defined formats and constraints. Dates are actual dates. Phone numbers have the right number of digits. Foreign keys (IDs pointing to another table, like a `customer_id` on an order) reference records that actually exist. Amounts are within plausible ranges. In pandas, those rules are a boolean mask, and the rows that fail it go to quarantine rather than quietly through:

```python
valid = (
    df["amount"].between(0, 1_000_000)
    & df["phone"].str.fullmatch(r"\d{10}", na=False)
    & df["customer_id"].isin(customers["customer_id"])  # the foreign key exists
)
quarantine = df[~valid]   # hold for a human; never let it through silently
df = df[valid]
```

The standard lie is "we have a schema!" The questions that matter: is it enforced? Is it current? Is it complete?

Schemas that exist only in documentation are not schemas—they're aspirations. Data producers will violate undocumented constraints constantly, because they don't know the constraints exist. Even documented schemas get violated when enforcement happens at read time rather than write time, because by then it's too late. The bad data is already in your system, propagating through downstream transformations, corrupting model training runs, producing predictions based on garbage inputs.

A phone number field can "pass validation" because it matches a regex while still belonging to nobody. The format is valid. The content is garbage. Validity checking is a necessary but insufficient condition for data quality. It catches obvious structural errors but can't tell you whether the structurally-correct data actually corresponds to reality.

Validate at ingestion, not at discovery. Reject or quarantine non-conforming records before they enter your data lake (the cheap bulk store where raw data lands first; Chapter 8 covers the architecture). Make schema enforcement a gate, not a report.

### 5.2.6 Uniqueness: Is It Counted Once?

Uniqueness means no unintended duplicates. `df.duplicated(subset=["order_id"]).sum()` counts the repeats and `df.drop_duplicates(subset=["order_id"])` removes them; the hard part is deciding which columns define "the same" record. This sounds simple until you try to implement it in a distributed system with multiple data sources, eventual consistency (where distributed copies take time to catch up with each other), and entity resolution challenges.

The join explosion is a classic failure mode. You join an orders table to a line-items table where each order has three items, forgetting that each parent row now repeats three times. Suddenly your aggregation is overcounting by 3x, and your marketing attribution model thinks you have three times the conversions you actually have. In pandas, `orders.merge(items, on="order_id", validate="one_to_one")` (or `"many_to_one"`) stops a silent join explosion on the spot by raising an error the instant keys repeat unexpectedly. Multi-million dollar budget decisions get made on dashboards that were systematically overcounting because nobody caught a join explosion.

Entity resolution—determining whether two records represent the same real-world entity—is genuinely hard. Is "John Smith" at "123 Main Street" the same person as "J. Smith" at "123 Main St"? Probably. Maybe. The challenge is distinguishing true matches from false matches across millions of records, with acceptable precision (the share of the matches you declare that are real) and recall (the share of the real matches you actually find), in a way that doesn't require manual review of millions of potential match pairs.

The critical distinction is between deterministic IDs and probabilistic matching—and knowing which you're using. A deterministic ID (customer_id, SSN, email) gives you certainty about identity but requires that the ID actually propagate correctly through all your systems. Probabilistic matching (name + address similarity, behavioral patterns) handles fuzzy cases but introduces false positive and false negative rates. Both are valid approaches. Using one while thinking you're using the other is a recipe for systematic over- or under-counting.

---

## 5.3 Building a Quality Assessment Framework

Knowing the dimensions of quality is different from actually measuring and acting on quality in practice. Frameworks that produce reports nobody reads are worse than useless—they create the illusion of governance while providing none of the protection.

### 5.3.1 The Data Quality Scorecard

Most data quality scorecards fail because they track vanity metrics disconnected from business impact. "97% schema compliance" sounds great until you realize the 3% non-compliant records are disproportionately concentrated in your highest-value customer segment. "99.2% completeness" means nothing if the 0.8% missing data is exactly the churn signal you need to detect.

Effective scorecards tie quality dimensions to business outcomes. Not "what's our completeness rate?" but "what's the completeness rate for the fields that drive our top three revenue-impacting models?" Not "are our schemas enforced?" but "how many production incidents last quarter were caused by schema violations?"

The scorecard needs teeth. If quality drops below a threshold, what happens? If the answer is "someone sends an email" or "we discuss it in the weekly meeting," congratulations: you've built a dashboard people have already learned to scroll past. Effective scorecards trigger automated alerts, block deployments, escalate to on-call engineers. They're integrated into operational workflows, not presented in monthly review meetings.

### 5.3.2 Automated Profiling: Know Your Data Before It Knows You

Automated profiling tools examine your data and report on its statistical properties—distributions, cardinality (the number of distinct values in a column), null rates, correlations, freshness patterns. The landscape includes Great Expectations for validation and testing, Deequ for Spark-based quality checks, whylogs for lightweight profiling and drift detection (`whylogs.log(df).view().to_pandas()` is the entire profile), and dozens of others.

The profiling trap is building elaborate profiling pipelines that generate comprehensive reports that nobody reads. Profiling earns its keep only when you know what you would do differently if a specific metric moved.

Start with the profiles that would actually change behavior. If your null rate for a critical feature (a column the model actually learns from) exceeds 5%, you need to investigate before training. If your cardinality for a categorical variable (one that holds labels like region or plan tier, rather than quantities) doubles unexpectedly, something changed upstream. If your distribution shape shifts dramatically from last week, drift is occurring—drift being the data's statistical shape changing over time, so the model is now seeing a world it wasn't trained on. Those are signals you can act on. Comprehensive reports on 500 columns, generated nightly and stored in S3 buckets nobody opens, are not.

The cost-benefit of automated profiling tips positive earlier than most teams think. Even simple profiling—null rates, basic statistics, freshness checks—catches a surprising number of data quality issues before they reach production. `df.describe(include="all")` and `df.nunique()` are most of a basic profile; the heavier tools add distributions and drift on top. You don't need a sophisticated platform to start. You need the discipline to look at what even basic profiling reveals.

### 5.3.3 Quality Gates: Stop Bad Data at the Border

By the time anyone looks, the bad rows are already in the warehouse. The fix is something called a "quality gate", where you put a check at the point of entry that blocks or flags rows failing the rules before they land (in this case, a null-rate and range check on every daily load). The philosophy is prevention over detection over remediation. Every issue you prevent from entering your system is an issue you never have to detect, investigate, and fix downstream.

Gates should exist at multiple points in your data pipeline. At the source: validate that incoming data matches expected schemas and constraints before ingestion. At ingestion: apply business rules, check referential integrity (every ID points at a record that actually exists), detect obvious anomalies. At transformation: validate that joins behave as expected, that aggregations produce sensible results. At serving: confirm that the data reaching your models or dashboards meets the quality standards those consumers expect.

The distinction between hard gates and soft gates matters. A hard gate blocks data that fails quality checks—it won't proceed until the issue is resolved. A soft gate flags data that fails checks but allows it to proceed, typically with an alert or annotation. The choice depends on the severity of the quality issue and the tolerance of your downstream consumers. Blocked transactions are expensive for a payment system; blocked recommendations are annoying but survivable for a content platform.

The override problem is real. Business pressure will push for exceptions: "We need this data in production for the board meeting tomorrow. Can we just bypass the quality gate this once?" Every bypass is technical debt. Every bypass is a precedent that makes the next bypass easier. If your gates can be overridden without approval workflows and documented justification, they're gates in name only—a latch on a door that never actually closes.

### 5.3.4 Quality SLAs: Making Quality Measurable

Service Level Agreements for data quality formalize the relationship between data producers and data consumers. They specify what quality standards the producer commits to, what the consumer can expect, and what happens when those standards aren't met.

The dimensions worth SLA-ing include freshness (data will be available within X hours of generation), completeness (null rate for critical fields will not exceed Y%), accuracy (verified through periodic sampling), and availability (the data will be queryable Z% of the time). Be specific. "High quality data" isn't an SLA. "Null rate below 2% for customer_id field, measured daily" is an SLA—and, as code, it is `assert df["customer_id"].isna().mean() < 0.02`, run by the daily job.

Who's responsible when the SLA is violated? In many organizations, "the data team" owns everything data-related, which means nobody owns anything specifically. Effective SLAs assign accountability to specific teams or individuals: the team that produces the data is responsible for its quality at the source, the platform team is responsible for ingestion and transformation, and consuming teams are responsible for validation at their layer.

Enforcement mechanisms turn SLAs from aspirations into commitments. Automated alerting when SLA metrics approach thresholds. Escalation paths when violations occur. Incident processes that treat data quality failures with the same seriousness as production outages. If your response to an SLA violation is "we'll discuss it next sprint," you don't have an SLA. You have a wish list.

---

## 5.4 Data Contracts: The Missing Link

Most of the breakages in this chapter were nobody's fault, because nothing had ever been agreed. The remedy is something called a "data contract", where you and the producing team write down what will be delivered, in what format, with what semantics, at what quality level, and version it (in this case, the schema of the events table, signed by both sides). Implicit assumptions become explicit commitments, and a rename becomes a negotiation.

### 5.4.1 What Data Contracts Actually Are

A data contract is more than a schema. Schemas tell you the structure of data—field names, types, nullability. Contracts tell you everything you need to use that data correctly: what the fields mean, how they relate to business concepts, what guarantees the producer makes about quality and freshness, who to contact when something breaks.

The social contract problem is that technical enforcement only works when there's organizational buy-in. You can build the most sophisticated contract validation system in the world, and it will fail if producers don't update their contracts when they change their data, or if consumers ignore contract violations because they're under pressure to ship. Data contracts require cultural change alongside technical infrastructure.

### 5.4.2 Contract Components

A complete data contract includes several layers. The schema definition covers fields, types, nullability, and structural constraints—the stuff traditional schemas handle. The semantic definition explains what fields actually mean in business terms. What is a "customer"? What counts as an "active session"? What time zone are timestamps in? This is the hard part, because it requires producers and consumers to agree on definitions that often weren't explicit before.

Quality expectations specify freshness (how old can data be?), completeness (what's the acceptable null rate?), and accuracy (how do we verify correctness?). Ownership and support information tells consumers who's responsible for this data and how to get help when it breaks. This seems obvious right up until you meet a production-critical data asset with no documented owner, where consumers reverse-engineer the org chart to work out who to page during an outage.

### 5.4.3 Implementation Approaches

Schema registries like Confluent Schema Registry or AWS Glue provide a central repository for schema definitions, typically with versioning and compatibility checking. They're a good starting point but don't capture semantic definitions or quality expectations.

Contract testing extends the schema registry concept with active validation. Consumer-driven contract testing, borrowed from microservices architecture, lets consumers specify their expectations and automatically validates that producers meet them. When a producer's output changes in a way that would break a consumer's expectations, the test fails before the change reaches production.

The schema and quality layers of a contract can be executable rather than aspirational. In pandas-land the usual tool is **pandera**, a library for declaring what a DataFrame must look like and checking real data against the declaration:

```python
import pandera.pandas as pa
orders_contract = pa.DataFrameSchema({
    "order_id": pa.Column(int, unique=True),
    "customer_id": pa.Column(int, nullable=False),
    "amount": pa.Column(float, pa.Check.ge(0)),
    "event_time": pa.Column(pa.DateTime),
})
orders_contract.validate(df)   # raises SchemaError on the first violation
```

Versioning strategies distinguish breaking from non-breaking changes. Adding a new optional field is typically non-breaking—existing consumers can ignore it. Removing a field, changing a type, or modifying semantics is breaking—existing consumers may fail. Contracts should specify versioning policies: how much notice is given before breaking changes, how long deprecated versions are supported, what the upgrade path looks like.

The companies that make data contracts work across hundreds of internal teams treat data products like API products, with explicit versioning, documentation requirements, and deprecation policies. Producers can't just change their outputs without following the contract process. Consumers can rely on stability guarantees that let them build without constantly chasing upstream changes.

---

## 5.5 Metadata: The Context That Makes Data Usable

Metadata is data about data—descriptions, schemas, ownership, lineage, usage patterns. It solves three critical problems: discovery (finding data that exists), interpretation (understanding what data means), and trust (knowing whether data is reliable).

### 5.5.1 The Metadata Crisis

The discovery problem is depressingly common. "I know we have customer churn data somewhere. We built a model for it two years ago. But I don't know what table it's in, who owns it, or whether it's still being maintained." Data exists, but it's effectively invisible because there's no way to find it.

The interpretation problem is more subtle. You find a table called `customer_status`. There's a column called `active_flag`. What does "active" mean? When did the definition change? Is this flag downstream of the same source as the `active_flag` in the other `customer_status` table you found in a different schema? Without metadata, you're reverse-engineering meaning from table names and column patterns—which is to say, you're guessing.

The trust problem comes after discovery and interpretation. You found the data, you think you understand what it means, but should you use it? When was it last updated? Who's responsible for it? Is anyone actively maintaining it, or is it an abandoned artifact from a project that ended three years ago?

### 5.5.2 The Three Types of Metadata

Descriptive metadata answers "what is this data?" Names, descriptions, tags, business glossary terms, usage examples. This is primarily human-authored and requires curation effort.

Structural metadata answers "how is this organized?" Schemas, formats, partitioning strategies, physical storage locations. This can often be extracted automatically from data catalogs and schema registries.

Administrative metadata answers "who owns this, and what's its status?" Lineage (where did this come from?), ownership (who's responsible?), access controls (who can use it?), freshness (when was it last updated?), quality metrics (how reliable is it?). This requires integration with operational systems—your orchestration tools (the schedulers that run your pipelines step by step), your access management, your monitoring.

### 5.5.3 Metadata Management Systems

The tool landscape includes DataHub (open-source, originated at LinkedIn), Apache Atlas (built for Hadoop), Amundsen (open-source, originated at Lyft), and commercial offerings like Atlan and Alation. They all provide some combination of data cataloging, lineage tracking, and search capabilities.

The catalog trap is building a beautiful catalog that nobody uses. The problem is usually workflow integration. If data scientists have to leave their notebook environment, navigate to a separate web application, and search for metadata, they won't do it. The catalog becomes a compliance checkbox, populated once during onboarding and never consulted again.

Catalogs stick when metadata shows up inside the tools engineers already use: inline in query editors, surfaced automatically when debugging pipeline failures, and searchable from the command line or IDE. LinkedIn's DataHub adoption strategy focused on embedding metadata into the tools engineers already used rather than expecting engineers to come to the catalog.

### 5.5.4 Automated Metadata Collection

Schema inference can automatically extract structural metadata from data sources. Connect to your databases, crawl your data lake, extract table and column definitions. This is solved technically but only captures structure, not semantics. Just because we know a column is a VARCHAR(50) doesn't mean we know it represents customer email addresses.

Lineage extraction tracks data flow through transformations. Modern pipeline tools like Airflow, dbt, and Databricks can automatically capture lineage as jobs run. This tells you which upstream tables feed into which downstream tables, making impact analysis (what breaks if I change this?) and root cause analysis (where did this bad data come from?) tractable.

Usage analytics reveal what data is actually being used. Which tables are queried frequently? Which columns appear in joins? Which datasets have active readers versus zombie datasets that exist but are never touched? Usage data helps prioritize curation efforts—invest in documenting the data that people actually use.

But automated collection has limits. It can tell you what a table is named and where its data comes from, but it can't tell you what the data means in business terms. For that, you still need humans. The goal is to automate what can be automated so humans can focus on the curation work that requires judgment and context.

---

## 5.6 Data Versioning and Lineage

Version control for code is table stakes. Version control for data is still surprisingly rare, even though data changes are at least as impactful as code changes—often more so, because data changes can be invisible in ways that code changes aren't.

### 5.6.1 Why Versioning Matters

Reproducibility is the most immediate benefit. Can you rebuild yesterday's model? If you made a prediction on Tuesday and someone asks why on Friday, can you reconstruct exactly what data the model saw when it made that prediction? Without versioning, the answer is probably no. The data has changed. The training set you used no longer exists. You can make educated guesses about what it looked like, but you can't prove anything.

Debugging requires knowing when data changed. Your model's performance degraded last Thursday. Was there a code change? Was there a data change? If you can't point to exactly what data was used before and after the degradation started, you're debugging blind. Versioning gives you the timestamps and snapshots you need to isolate whether a problem is code or data.

Compliance increasingly demands audit trails. Regulations like GDPR, CCPA, and industry-specific requirements often require demonstrating what data was used for specific decisions, especially in regulated industries like healthcare and finance. Versioning is the foundation for those audit trails.

### 5.6.2 Versioning Approaches

Git-based versioning tools like DVC (Data Version Control) and LakeFS treat data like code, with commits, branches, and merges. They're conceptually familiar to engineers who already use Git. DVC works by storing metadata in Git and the actual data in remote storage: `uvx dvc add data/train.parquet` writes a small `.dvc` pointer file you commit with Git, and `uvx dvc push` sends the bytes to the remote. LakeFS provides a Git-like interface directly on top of object storage. The tradeoff is that Git semantics don't always translate perfectly to data—"merging" two versions of a dataset is a much more complex operation than merging two versions of a code file.

Snapshot-based approaches like Delta Lake and Apache Iceberg provide time travel capabilities built into the table format itself. You can query your data "as of" a specific timestamp or version number without maintaining separate snapshot copies; with the `deltalake` Python package, `DeltaTable("s3://lake/orders", version=3).to_pandas()` reads the table exactly as it stood at version 3. The data lake stores all versions together, and the table format handles version selection at query time. This is powerful but adds complexity to your storage layer and query planning.

Immutable logs take an event-sourcing approach—you never overwrite or delete data, only append new events. The current state of any entity can be reconstructed by replaying its event history. This provides complete auditability and natural versioning but requires different query patterns and can make simple questions (what is the current state?) more expensive than they would be in a mutable datastore.

Each approach has tradeoffs in storage cost, query performance, and operational complexity. The right choice depends on your access patterns, your compliance requirements, and your team's familiarity with the tooling.

### 5.6.3 Lineage: Following the Breadcrumbs

Lineage tracks data flow from source to destination through all intermediate transformations. It answers questions like: Where did this data come from? What transformations were applied? What downstream assets will break if I change this upstream table?

Lineage granularity matters. Table-level lineage tells you that Table A depends on Table B. Column-level lineage tells you that Column A.foo comes from Column B.bar. Row-level lineage tells you that specific rows in the output came from specific rows in the input. Finer granularity provides more precise impact analysis but is more expensive to compute and store.

For tooling: Apache Atlas (for Hadoop), OpenLineage (a cross-platform lineage spec), Marquez (the reference implementation of OpenLineage), and lineage features in commercial platforms like Atlan and Monte Carlo. Most modern orchestration tools can emit lineage events automatically as jobs run.

### 5.6.4 Practical Implementation

Start small. Don't try to capture lineage for everything at once. Begin with critical paths—the pipelines that feed your most important models or dashboards. Get lineage working reliably for those, then expand coverage incrementally.

Automate extraction. If data engineers have to manually document lineage, it will be wrong and incomplete. Integrate lineage capture with your pipeline and orchestration tools so it happens automatically as jobs run. Airflow, dbt, Prefect—all of them have mechanisms for emitting lineage, either natively or through plugins.

Make it queryable. Lineage data that sits in log files is only useful during incident investigation. Lineage that's indexed and searchable lets engineers ask ad hoc questions: What depends on this table? Where does this column come from? What's the full path from source to this feature?

A practical example: you notice a data quality issue in a dashboard metric. With good lineage, you can trace backward from that metric, through the transformations and joins that computed it, to the source tables where the bad data originated. You identify the culprit source, fix the upstream issue, and validate that the fix propagates correctly. Without lineage, you're grepping through job definitions and making educated guesses about what transforms what.

---

## 5.7 The Acquisition Audit: A Practical Framework

Theory is useful; a checklist catches mistakes before they ship. Run this three-stage audit on any new data source, any existing pipeline you're inheriting, or any dataset someone is trying to convince you to use.

### 5.7.1 Before You Acquire: Due Diligence Checklist

Source reliability starts with basic questions. Who produces this data? What's their track record? How long have they been doing this? What's their methodology? Have they changed that methodology recently, and if so, what impact did that have on downstream users? For third-party data, what do other customers say about quality?

Schema stability is about change management. How often does the format change? How much notice do they give before changes? Do they maintain backward compatibility, or do they break consumers with every release? Is there documentation, and is it accurate and current?

Coverage and bias assessment asks what's included and, critically, what's systematically missing. Does this data source have known gaps? Does it oversample certain populations and undersample others? For user-generated data, what are the incentives that shape what gets submitted?

Legal and compliance due diligence covers your rights to use this data (is there a clear license or contract?), retention requirements (how long must or can you keep it?), deletion obligations (can you actually delete it if required?), and special handling requirements (is any of this data subject to GDPR, HIPAA, or other regulations?).

### 5.7.2 During Acquisition: Ingestion Safeguards

Schema validation rejects or quarantines records that don't match expected formats. Don't ingest garbage and sort it out later—catch it at the gate.

Quality profiling runs automatically on every batch. Compare incoming data to baseline statistics. If null rates spike, if cardinality changes dramatically, if distributions shift—flag it before the data propagates downstream.

Duplicate detection happens at ingestion, not discovery. If you're receiving data from a source that might have duplicates (and most sources might), dedup as part of the ingestion process. Catching duplicates later, after they've been joined with other tables and aggregated into metrics, is vastly more expensive.

Lineage capture tags every record with source, timestamp, and batch identifier. You need to be able to trace any downstream issue back to the specific ingestion run that introduced it.

### 5.7.3 After Acquisition: Continuous Monitoring

Drift detection watches for distribution changes that signal problems. If your input feature distributions start shifting, your model's predictions may become unreliable even if nothing else changed. Establish baselines, monitor deviations, alert when drift exceeds thresholds. The workhorse check is the two-sample Kolmogorov–Smirnov test, which measures the largest gap between two samples' cumulative distributions: `res = scipy.stats.ks_2samp(baseline[col], today[col])` returns both a p-value (how likely the shift is by random chance) and a `.statistic` from 0 (identical) to 1 (no overlap). On large daily batches, even tiny harmless shifts push `res.pvalue` near zero, so alert on `res.statistic` crossing a threshold you choose rather than on the p-value alone. Chapter 9 covers drift monitoring properly.

Freshness monitoring confirms data is arriving when expected. If your daily batch hasn't landed by 6 AM, something is wrong upstream. Don't wait for consumers to complain—detect staleness proactively.

Quality trending tracks whether things are getting better or worse over time. A 5% null rate today might be fine. A 5% null rate that was 1% six months ago is a problem. Trends tell you whether your quality is stable, improving, or degrading.

Usage tracking answers whether anyone actually uses this data. Acquiring and maintaining data nobody consumes is pure waste. If a dataset has no queries against it for six months, it's a candidate for deprecation.

---

## Quick Wins: Provenance Checks You Can Run Today

**Name the owner of your most important table (10 min).** Not the team. The person. Write the name down. If you cannot produce one inside ten minutes, you have just learned that nobody is accountable for the input to your most important model, and that is a finding you can act on this week.

**Write the metadata entry that doesn't exist (20 min).** Pick your most critical dataset and write down what it is, where it lives, who owns it, what its fields mean, and when anyone last verified any of that. You don't need a catalog to do this. You need a file somewhere the next person will look.

**Profile one table on a schedule (1 hour).** Point whylogs or `ydata-profiling` at it (`ProfileReport(df).to_file("profile.html")` is the entire ydata-profiling invocation), read the output once, and decide which numbers would alarm you if they moved. Then schedule it daily. An hour today buys you standing visibility into that table forever.

**Sample your most expensive vendor feed (30 min).** Take 200 rows from whatever third-party data you pay the most for and check them by hand against something you trust. Two hundred rows is enough to catch a 20% error rate. It is not enough to prove the feed is good, and that asymmetry is the whole point: this test only ever returns bad news, which is the only kind worth paying for.

---

## Your Homework

### Exercise 1: The Six-Dimension Audit (Time: ~2 hours)

Pick the dataset feeding your most important model or dashboard and score it against all six dimensions from 5.2: accuracy, completeness, consistency, timeliness, validity, uniqueness. Give each one a number and one sentence of evidence. The scoring matters less than the fact that you had to look. You will almost certainly find something that concerns you, and finding it on a Tuesday with a coffee is a better experience than finding it at 2 a.m. with a VP on the call.

### Exercise 2: Write the Contract Nobody Wrote (Time: ~2 hours)

Choose one upstream producer you depend on and write down what you actually expect from them: schema, update frequency, acceptable null rates, what "late" means, and who gets paged when it breaks. Then send it to them. The document is not the deliverable. The conversation it forces is the deliverable, and in most organizations that conversation has never happened even once.

### Exercise 3: Trace One Number Home (Time: ~2 hours)

Take a single number off a dashboard an executive looks at and walk it backward by hand—every join, every filter, every transformation—until you reach the original source tables. Write down the path. Two things happen: you learn more about your pipeline than months of normal operation would teach you, and roughly half the time you discover the number does not mean what its label says it means.

---

## Bridge to Chapter 6

You now know where data comes from and how to assess whether it's any good. But assessment requires investigation. You have to sit with the distributions, hunt the anomalies, and build enough intuition to know what normal looks like before you can recognize broken.

That's exploratory data analysis: the art of asking your data questions before you start making demands. And it's harder than it sounds—because data lies easily when you ask the wrong questions. The next chapter is about asking the right ones.

---

*P.S. — Somewhere out there is a data vendor still charging six figures a year for a feed that's 30% bounced emails and addresses that never existed. Nobody's audited it, because auditing it is somebody else's job and somebody else is on vacation. Be the one who runs the audit. Worst case, the data's fine and you've lost an afternoon. Best case, you just found the six figures.*

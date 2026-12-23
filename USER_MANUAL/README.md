# UP-MAVT Suite: User Manual and Tutorial

*This manual describes UP-MAVT Suite version 1.1.0.*

UP-MAVT Suite is an open-source web application for **multi-criteria decision analysis (MCDA) under uncertainty**. It helps a group of people choose between several options ("alternatives") when those options must be judged against several, often conflicting, criteria, and when the data behind those criteria is itself uncertain.

It implements the **UP-MAVT** framework (Uncertainty-Propagated Multi-Attribute Value Theory): a Monte Carlo simulation propagates uncertainty from the raw input data, through each person's individually elicited preferences, all the way to a final ranking of alternatives, so the result reflects not just "which option wins" but *how confidently* it wins.

The software is built for two kinds of users:

- **Practitioners**: the analyst running the study. They define the case study, set up sessions for each decision-maker, and run the analysis pipeline that turns individual preferences into a final, uncertainty-aware ranking.
- **Decision-makers**: people whose preferences are being elicited. No MCDA background is assumed; the interface guides them through simple, visual questions (drag-and-drop ranking, sliders, side-by-side comparisons).

This manual is a single, start-to-finish **tutorial**, written for someone who has never opened the software before. It follows a real (fictional) case study, a port authority choosing among seven candidate ports across six criteria, from the moment a practitioner creates it, through a decision-maker's elicitation session, to the practitioner reviewing the final, computed ranking. Everything is captured live from the running application, in the order you would actually click through it.

If you're only interested in one role, you can jump straight to [Part 3](#part-3-complete-an-elicitation-session-decision-maker) (decision-maker), or read the practitioner parts ([1](#part-1-set-up-a-case-study-practitioner), [2](#part-2-invite-decision-makers-practitioner), [4](#part-4-run-the-analysis-practitioner)) on their own. However, a session code and a case study must exist before a decision-maker can do anything, so the practitioner steps necessarily come first. If you already know version 1.0.0, start with [What's new in version 1.1.0](#whats-new-in-version-110).

---

## Table of contents

1. [Getting started](#getting-started)
2. [What's new in version 1.1.0](#whats-new-in-version-110)
3. [How the software is organized](#how-the-software-is-organized)
4. [Part 1: Set up a case study (practitioner)](#part-1-set-up-a-case-study-practitioner)
5. [Part 2: Invite decision-makers (practitioner)](#part-2-invite-decision-makers-practitioner)
6. [Part 3: Complete an elicitation session (decision-maker)](#part-3-complete-an-elicitation-session-decision-maker)
7. [Part 4: Run the analysis (practitioner)](#part-4-run-the-analysis-practitioner)
8. [Glossary and FAQ](#glossary-and-faq)

---

## Getting started

The fastest way to try UP-MAVT Suite is the hosted deployment, no installation needed:

**https://mcda-up.psi.ch**

Open the link and continue with [Part 1](#part-1-set-up-a-case-study-practitioner) below.

To self-host the application instead (Docker Compose, environment variables, email/OAuth2 setup), see the [README](../README.md) in the repository root. Once it's running, open the app's URL (**http://localhost:3000** for a local deployment) and continue with [Part 1](#part-1-set-up-a-case-study-practitioner) below in the same way.

The bottom of the landing page shows which version you are using. In brackets it adds **(latest)** when that is the newest version released on GitHub or, when a newer one exists, its number and a **see what changed** link. If GitHub can't be reached, only the deployed version is shown. The **Software documentation** link in the page footer opens the in-app technical documentation (architecture, user roles, core concepts, database schema, API reference and file structure).

The app works on phones and tablets as well as on desktop browsers. On small screens the navigation bar collapses into a menu button (☰), and the elicitation pages switch to a single column (see [Part 3](#part-3-complete-an-elicitation-session-decision-maker)).

---

## What's new in version 1.1.0

For readers who know version 1.0.0, these are the changes you will notice:

- **A reorganized Run UP-MAVT page.** A new **Introduction** tab explains the method and what to do in each step. Session selection moved into Step 1, and it appears again in Step 4, where you can exclude a decision-maker whose judgements diverge from the rest. The step tabs stay visible as you scroll. See [Part 4](#part-4-run-the-analysis-practitioner).
- **Confidence Review.** In Step 1, the practitioner can correct each decision-maker's self-declared confidence: overall, for all qualitative indicators, for all value functions, or per criterion. See [Confidence Review](#confidence-review).
- **Opinion weights.** In Steps 2 and 5, you can set how often each decision-maker is drawn when their opinions are pooled. Equal by default. See [Opinion weights](#opinion-weights).
- **Seven aggregation methods.** WAM, GEO and HAR are joined by GEO+offset, WAM+MIN, WPM and WEM, which you tune with a parameter α. You compare methods in Step 2 and mark one **Use for next steps**; Steps 3 to 5 use that method. See [Step 2](#step-2-choose-aggregation-method).
- **A consensus score** for every alternative in Step 4, and **distribution statistics** (mean, median, spread, percentiles, ...) in Step 3, both exportable as CSV.
- **Practitioner notes** for each session on the Manage Elicitation Session page, never shown to the decision-maker.
- **Fixed-width confidence bands.** A confidence level now adds the same uncertainty margin whatever the value, for example ±0.05 on the 0 to 1 value scale at confidence 2, exactly as the elicitation charts have always drawn it. Version 1.0.0 applied the margin as a percentage of each value, which gave low values less uncertainty than shown. Results for the same inputs can therefore differ slightly from version 1.0.0.
- **Correct decision-maker names in Steps 3 and 4.** In version 1.0.0, when not every session was selected, the uncertainty and consensus charts, their statistics and their CSV exports could attribute a distribution to the wrong decision-maker. If you rely on Step 3 or Step 4 results computed with version 1.0.0, run those steps again.
- **An offline bundle that reproduces the web app.** **Download Data ZIP** now runs the web app's own five steps, with the web app's own code and your settings as defaults. See [Running the analysis offline](#running-the-analysis-offline).
- **Phones and tablets.** A mobile navigation menu, tap-to-place ranking of alternatives, and a table for typing value-function points.
- **The version number** on the landing page.

---

## How the software is organized

Everything happens in a single web app with three steps, as shown on the landing page:

![Landing page, with the three-step overview, the three entry points (access a session, create a case study, upload a case study), and the version line at the bottom of the left column](img/login-landing.png)
*The landing page: a decision-maker clicks "Access an existing session"; a practitioner creates or uploads a case study. The line at the bottom of the left column shows the version, here 1.1.0, the latest release.*

1. **Define the input**: a practitioner creates a case study, namely the alternatives, the criteria, and the (possibly uncertain) data behind each one. *(Part 1 below.)*
2. **Elicitation**: one or more decision-makers each complete a guided session recording their personal preferences. *(Parts 2 and 3 below.)*
3. **Review outcomes**: the practitioner runs the analysis pipeline to compute weights, check consensus and uncertainty, and produce a final ranking. *(Part 4 below.)*

Access to the app is by **session code**, a short identifier generated by the software and shared by the practitioner. There are no user accounts or passwords for decision-makers: whoever holds a session's code (or a link containing it) can open it from the landing page's **"Access an existing session"** button. A practitioner uses the same mechanism, with a **study code**, to return to a case study they created earlier.

Once inside, the navigation bar at the top shows the pages for your role. A practitioner sees **Input Definition**, **Manage Elicitation Session** and **Run UP-MAVT**; a decision-maker sees the elicitation steps described in [Part 3](#part-3-complete-an-elicitation-session-decision-maker). On narrow screens, these links are behind the ☰ menu button.

---

## Part 1: Set up a case study (practitioner)

Before anyone can be asked for their preferences, someone has to describe the decision problem itself. That's what this part does: create a case study, list the alternatives and criteria, and enter the data behind them.

### 1. Create or open a case study

From the landing page, a practitioner has three options:

- **"Create a new empty case study"**: start from scratch.
- **"Upload a case study (.zip file)"**: restore a case study previously exported from this software (useful for the [example case studies](../examples/) bundled with the repository, or for moving a study between deployments).
- **"Access an existing session"**: re-open a case study you (or a colleague) created earlier, using its study code.

![The "Upload a case study" panel on the landing page, with a .zip file selected](img/login-upload-panel.png)
*Uploading a previously exported case study, the fastest way to try the software with real data.*

For this tutorial, click **"Create a new empty case study"**. If the deployment has email set up, you're first asked whether you agree to share your email address. If you do, enter it, request a verification code, and enter the code you receive; the study code is then also sent to that address, which we recommend so you don't lose access to your sessions. If you continue without email, or the deployment has no email set up, the case study is created straight away.

Whichever route you take, you land on the **Input Definition** page, and the app gives you a **study code** to save and share. Write the code down, since you'll use it to come back to this case study later.

### 2. Input Definition: building the decision matrix

This is where you describe the decision problem: the alternatives (rows) and criteria (columns), and, for every alternative/criterion pair, the data behind it.

![The Input Definition matrix: seven ports as rows, six criteria as columns, each cell showing its assigned distribution](img/input-definition-matrix.png)
*A completed input matrix. Each cell's value is not a single number but a probability distribution; the small badge under each criterion name (Gaussian, Uniform, Trapezoid, Histogram, Discrete, ...) shows which kind.*

For each criterion you set:
- A **name**, **unit**, and optional **description**.
- Whether it's **Qualitative** (its values will be elicited from decision-makers instead of entered here; such cells appear greyed out, marked "(Qualitative Indicators page)").
- Whether decision-makers should use **mid-value splitting**, the standard technique described in [Part 3, step 3](#3-quantitative-defining-value-functions-for-numeric-criteria) below. Alternatively, you can enable **free edit**, which gives decision-makers the freedom to add their own points and shape the curve however they like; this is not a standard MCDA practice, but it is offered for flexibility.
- Optionally a **group**, if "Hierarchical input" is enabled (useful for large studies with many criteria, so weight comparisons stay manageable; see [Part 3, step 4](#4-weights-comparing-criteria-against-each-other) below).

You can build the matrix by hand (**Add Alternative** / **Add Criterion**, then click each cell to edit it) or by uploading a CSV in one go (a **Download Example CSV** button gives you a template to start from). On a narrow screen the table scrolls sideways, with the alternative names kept in view.

Because the real world is uncertain, every non-qualitative cell isn't just a single number: it is defined as a **probability distribution**. Clicking a cell opens the distribution editor:

![The "Edit Distribution" modal, editing a Gaussian distribution with mean, standard deviation, the resulting 98% confidence range, and a live preview chart](img/input-distribution-modal.png)
*Setting a Gaussian (Normal) distribution for one cell; the preview chart and computed range update live.*

The available distribution types cover most practical cases: a single certain value; a Gaussian (mean and standard deviation); a uniform range; a value with an absolute or percentage error margin; an arbitrary discrete set of equally-likely values; a histogram of ranges with their own probabilities; a triangular or trapezoidal shape; or a categorical (0/1/2) distribution for edge cases. Every cell's uncertainty is later propagated all the way through to the final ranking by the Monte Carlo engine; this is what "input data uncertainty" means throughout the rest of the software.

Once you're happy with the matrix, click **"Save"** to lock it back in. If elicitation sessions already exist, the software warns you that editing the input will reset any sessions affected by the change, so decision-makers don't end up working from stale data.

---

## Part 2: Invite decision-makers (practitioner)

With the case study defined, the next step is to create a session for each person whose preferences you want to elicit.

### 3. Manage Elicitation Session: inviting decision-makers

On the **"Manage Elicitation Session"** page (the page itself is titled "Case Study"), click **"Create New"** to generate a new session. The software generates a unique **session code** automatically; share it with the corresponding decision-maker (or open the session yourself, if you're running the elicitation in person).

![The Case Study page listing two elicitation sessions, each with a short note in the Notes column, complete on all three steps, and locked](img/case-study-sessions.png)
*Two decision-maker sessions, both fully elicited (green progress badges) and locked, ready to be used in the analysis. The Notes column records who each decision-maker is.*

The table shows, per session:

- The **session code**, with two buttons: one copies a direct link to the session, which you can send to the decision-maker so they don't have to type the code; the other opens the elicitation view yourself, for guided or in-person elicitation.
- A **friendly name** you can set for your own reference. The analysis pages use it to label that decision-maker's results.
- **Notes**: a free-text box for a description of the decision-maker (role, organization, expertise) or your own observations from the elicitation. Notes save automatically, are never shown to the decision-maker, and appear next to the session's name in the [Confidence Review](#confidence-review) when you run the analysis.
- A **progress bar** broken down by Qualitative / Quantitative / Weight Elicitation completion.
- A **lock/unlock toggle**. **Locking a session freezes it**, which is required before the analysis pipeline will use it, so that results can't shift under you mid-computation.
- A **download menu** to export any step's data as CSV once it's complete, and a button to delete the session.

---

## Part 3: Complete an elicitation session (decision-maker)

This part switches perspective: you're now the decision-maker who just received a session code from the practitioner (obtained from the Manage Elicitation Session page). This tutorial follows a single elicitation session through the same seven-port case study.

### 1. Access your session

If the practitioner sent you a link, opening it takes you straight to your session. Otherwise, on the landing page, click **"Access an existing session"**, enter the **session code** your practitioner gave you, and click **"Access session"**. No email or extra sign-up is needed: the code is your only credential. If the code isn't recognized, a message will tell you to double-check it with your practitioner.

Once inside, the top navigation bar shows the steps that apply to your study: **Overview**, **Qualitative Indicators**, **Quantitative**, **Weights**. A study may enable only some of these, depending on what the practitioner configured; steps that aren't enabled don't appear.

Your answers **save automatically** as you work (a fraction of a second after each change); there is no explicit "Submit" button. The **Overview** tab always shows you a checklist of what's complete and what's still missing.

You can complete a session on a phone or tablet. On a small screen the navigation links are behind the ☰ menu button, and on the Qualitative Indicators, Quantitative and Weights pages, once you pick an item from the side list, the list moves behind a button at the top of the page, so the question you're answering gets the full width. The small ⓘ icons next to labels open their help text when you hover over them on a computer, or tap them on a touch screen.

### 2. Qualitative Indicators: ranking and scoring

Some criteria are **qualitative**: rather than a hard number, you express your judgement directly. For each such criterion you go through a short two-step wizard.

**Step 1, rank the alternatives.** Drag the alternatives into tiers, best at the top. Alternatives placed in the same tier count as tied. Drop an alternative on one of the small "+" markers to create a new tier between two existing ones. On a touch screen (or with the keyboard), tap an alternative to pick it up, then tap a tier to give it the same rank, or tap a "+" to create a new rank; **Cancel** puts it back.

![Step 1 of a Qualitative Indicators session: dragging port names into ranked tiers](img/stakeholder-qualitative-step1-ranking.png)
*Ranking alternatives by dragging them into tiers; ties are allowed (here Gdansk and Genoa are tied).*

**Step 2, turn the ranking into a value function.** Now you decide *how much* better each tier is than the next, using a slider per tier (0 = worst possible, 1 = best possible). A live chart on the left redraws itself as you move the sliders, so you can see the shape of your judgement: is the improvement gradual, or is there a big jump between two tiers?

For each tier you also pick a **confidence level** (0 to 4, from "Not confident" to "Fully confident"). Lower confidence widens the uncertainty margin shown around your value on the chart, drawn as an error bar: ±10% of the 0 to 1 value scale at confidence 0, down to no margin at confidence 4 (the dropdown lists every level). The software accounts for that uncertainty in later steps.

In this example, Hamburg's satisfaction with terminal operations is judged the best it could possibly be. Antwerp, Koper and Rotterdam are tied for second place, and close to each other. Gdansk and Genoa are tied for third, with a much larger gap from the second tier. Piraeus comes last, though its value doesn't drop all the way to zero, meaning it is judged poor but not the worst possible.

![Step 2: sliders setting the value of each ranked tier, with a live value-function chart and confidence dropdowns](img/stakeholder-qualitative-step2-valuefunction.png)
*Setting how much better each tier is, with a confidence level per judgement.*

Click **"Confirm"** to save and move to the next indicator.

### 3. Quantitative: defining value functions for numeric criteria

For criteria that already come with numeric data (e.g. cost, distance, a count), you don't rank alternatives: instead you define a **value function**, a curve that turns the raw numeric value into a 0 to 1 desirability score, so criteria measured in different units (euros, kilometres, a count of terminals, ...) become comparable.

The standard practice we implemented is **mid-value splitting** (the default): a short wizard asks whether the criterion is increasing or decreasing, has you set a confidence level and the low and high thresholds beyond which further change no longer matters, and then asks one to three simple questions such as *"At which point X is equally important to improve from {low} to X as from X to {high}?"* This locates the "indifference points" that define the curve. The wizard also asks you to rate your confidence in each judgement on a scale from 0 to 4, which is translated into an uncertainty error band around the value function (the shaded area), of the same width as for qualitative indicators.

There is also a **Free edit** option, for researchers who want more freedom to experiment with the shape of this function. It lets you place points directly on the graph and drag them into shape, which is useful when your judgement doesn't follow a simple bend: you create points on the graph and move them until the curve matches the shape you intend. The **Edit point values** link below the chart opens a table where you can type each point's X and Y values, or remove a point, instead of dragging; on a phone the table is open from the start.

Either way, the resulting curve is always shown on the same chart, with the thresholds marked and a shaded confidence band:

![Completed value-function curve for "Terminal handling charges", decreasing from left to right, with thresholds marked](img/stakeholder-quantitative-valuefunction.png)
*A finished value function: as the criterion gets worse (further right), desirability drops towards the threshold.*

### 4. Weights: comparing criteria against each other

The **Weights** step is where you say how much each criterion matters *relative to the others*; this is what ultimately produces the numeric weights used in the final ranking. Because this uses your qualitative and quantitative judgements as reference points, the software asks you to lock those two steps first (a button on this page does that for you in one click; you can always unlock them again if you need to revise something, but doing so pauses the weight comparisons).

If your criteria are organized into groups, you'll compare criteria within each group first, and then compare the "best" and "worst" criterion of each group against each other; this keeps the number of comparisons manageable even for large studies.

For each pairwise comparison, you're shown a simple, visual trade-off:

> On the left, all criteria are at their worst except **{criterion A}**, which is at its best.
> On the right, decide how much **{criterion B}** must improve to compensate for the loss of **{criterion A}**.

You answer with a single slider, dragging **{criterion B}**'s value (in its own real-world units) until you feel the two scenarios are equally good. Two bar charts ("Baseline scenario" vs "Compensated scenario") and a small chart of the relevant value function update live as you move the slider, so you can see exactly what you're comparing.

![A pairwise weight comparison: slider, baseline vs. compensated bar charts, and the relevant value-function chart](img/stakeholder-weights-pairwise.png)
*Answering "how much would Terminal handling charges need to improve to make up for losing Customs service?"*

The software checks each new answer against your previous ones for **consistency**. If an answer would contradict an earlier one, you'll see a warning explaining the valid range. If your earlier answers leave no room at all, the slider is locked to the one value that stays consistent, with an explanation and the option to go back and loosen an earlier answer instead.

Once every comparison in a group is answered, move to the next group, or finish the last one to go straight to the Overview page.

### 5. Overview: checking you're done

The **Overview** tab is a plain status page: a checklist showing which of Input Definition, Qualitative Indicators, Quantitative Indicators and Weight Elicitation are complete. When everything is green, a confirmation message tells you your part is done and you can safely close the page.

![The Overview page showing every step marked Complete](img/stakeholder-overview.png)
*Nothing left to submit: once every checklist item is green, you're finished.*

At this point, the decision-maker's job is done. Everything from here on happens back on the practitioner's side.

---

## Part 4: Run the analysis (practitioner)

Back as the practitioner: once every decision-maker you invited has finished (or you've decided to proceed with the ones who have), it's time to turn their individual sessions into a final, uncertainty-aware ranking.

### 4. Run UP-MAVT: the analysis pipeline

Return to the case study with your study code, open **"Manage Elicitation Session"**, and check that every session you want to include shows **complete and locked** progress (see [Part 2](#part-2-invite-decision-makers-practitioner) above; lock any session that isn't yet). Then open **"Run UP-MAVT"**.

The page has a **Download Data ZIP** button next to its title (see [Running the analysis offline](#running-the-analysis-offline) below) and a **Workflow** made of six tabs: **Introduction**, then Steps 1 to 5, run in order. The tab bar stays at the top of the screen as you scroll. Steps 2 to 5 stay disabled until Step 1 has run, and each step's tab shows a green **Done** badge once it has results. Every step has a **Run** button, a **Stop** button while it runs, and **View Console Output** to follow the computation. Results are saved with the study, so you can leave the page and come back to them later.

The steps use the Monte Carlo engine in two modes (see the [glossary](#glossary-and-faq) for a plain-language version):

- **SMC** (Strict Monte Carlo), in Steps 3 and 4, keeps each decision-maker separate and produces a value distribution for every alternative *and every decision-maker*.
- **NSMC** (Non-Strict Monte Carlo), in Steps 2 and 5, pools all decision-makers' judgements and produces one combined value distribution per alternative.

#### Introduction

The **Introduction** tab is the app's own guide to the method. For each of the five steps it explains what the step is for and lists what to do in it. It also has a quick-reference table of terms (SMC, NSMC, α, confidence adjustment, opinion weight, consensus, ...), two diagrams (the sources of uncertainty that UP-MAVT propagates, and how SMC and NSMC differ), and links to the software paper and to the reference for the α-parameterized aggregation methods. Read it once before your first analysis; the rest of this part follows the same five steps.

#### Step 1: Finalize Elicited Data

**Choose the sessions.** At the top of Step 1, **Session Selection** lists the study's sessions. Only completed and locked sessions can be checked, by design: this guarantees the data feeding the analysis is final (the ⓘ icon next to the heading says the same). An orange warning icon appears when some available sessions are left unchecked, and **Manage Sessions** takes you back to the sessions page.

**Compute the weights.** Click **"Run Compute Weights"**. This turns each decision-maker's pairwise weight comparisons into an actual set of numeric weights per criterion. By default it uses the **non-linear** model, which samples a whole feasible *space* of weight sets to show the range of solutions consistent with the comparisons. To use the **linear** model, which returns a single, deterministic weight set, untick **Use non-linear model** under **Advanced**. Advanced also holds the parameters of the search (target number of solutions, restart attempts, random seeds, tolerances, boundary band); the defaults suit most studies. The search can take a few minutes. **Reset Weights** deletes the computed weights and the results of every later step.

When the computation finishes, pick a decision-maker under **View weight space for** to see their **Weight Space Plot**, the region of weights consistent with their answers. Click **Declared vs Computed Ratios** to check that the weight ratios the algorithm derived roughly match the ones the decision-maker declared; ratios that diverge widely may point to confused or contradictory answers.

![Step 1 of Run UP-MAVT after Run Compute Weights: the workflow tabs starting with Introduction, Session Selection inside Step 1, the Weight Space Plot, and the Declared vs Computed Ratios chart expanded](img/run-upmavt-step1-weights.png)
*Weight computation results: the weight space for one decision-maker, and a check of how closely the computed weights reproduce that decision-maker's original trade-off answers. This example is a small study with four criteria and one decision-maker whose trade-off answers are consistent with each other, so the two series line up closely.*

##### Confidence Review

Below the results, **Confidence Review** lists every selected decision-maker, with the notes you wrote on the sessions page next to their name. Two badges summarize each one: their average declared confidence and the effective value after your corrections (for example `Overall 2.5 → 3.0`), and how many rows you have adjusted. Click a decision-maker to open their table:

| Column | Meaning |
| --- | --- |
| **Scope** | **Overall (all criteria)**, **All Qualitative Indicators**, **All Value Functions**, then one row per criterion |
| **Category** | QI (qualitative indicator) or VF (value function) |
| **Declared** | The confidence (0 to 4) the decision-maker gave, averaged over the scope |
| **Adjustment** | Your correction, from -4 to +4 in steps of 0.1 |
| **Effective** | The confidence the analysis will use, in green when raised and orange when lowered |

Adjustments add up: a criterion's effective confidence is its declared value, plus the overall adjustment, plus the adjustment for its category (QI or VF), plus its own, clipped to the 0 to 4 scale. Use them when you have reason to believe a decision-maker over- or under-stated their confidence: for example, you observed hesitation during the elicitation, or the Declared vs Computed Ratios flag a problem. Adjustments save automatically, are never shown to the decision-maker, and apply the next time you run Steps 2 to 5; there is no need to run Step 1 again.

![The Confidence Review with the first decision-maker expanded: the All Qualitative Indicators row adjusted by -1.0, and the effective confidence of the qualitative criterion lowered from 2 to 1](img/run-upmavt-step1-confidence-review.png)
*The practitioner noted that the first decision-maker hesitated when ranking, so their qualitative indicators are adjusted by -1.0. The effective confidence of "Satisfaction with terminal operations" drops from 2 to 1, shown in orange, and the badge counts 1 of 9 rows adjusted.*

Confidence only sets the width of the uncertainty bands. It does not change how often a decision-maker's opinion is drawn when opinions are pooled: that is the [opinion weight](#opinion-weights).

#### Step 2: Choose Aggregation Method

An aggregation method combines an alternative's values on all the criteria into one overall value. The classic MAVT choice, **WAM**, is fully compensatory: a poor score on one criterion can be completely offset by a good score on another, equally weighted one. That doesn't always match how decision-makers think; a risk-averse decision-maker facing a high-stakes choice may not accept a poor score being offset. Step 2 lets you see, side by side, whether the ranking is sensitive to that choice before you commit to one method for the rest of the analysis.

Check one or more of the seven methods (WAM, GEO and HAR are checked by default); each card shows the method's formula.

- **WAM** (Weighted Arithmetic Mean): a simple weighted average; a weak criterion can be offset by a strong one.
- **GEO** (Geometric Mean): rewards balance across criteria; a very poor score on one criterion pulls the total down harder.
- **HAR** (Harmonic Mean): punishes weak criteria even more strongly than the geometric mean.
- **GEO+offset** (Geometric Mean with Offset), **WAM+MIN** (a mix of WAM and the worst criterion value), **WPM** (Weighted Power Mean) and **WEM** (Weighted Exponential Mean): partially compensatory methods, following [Haag et al. (2019)](https://doi.org/10.1016/j.omega.2018.05.011), with a parameter **α** between -1 and 1 that you set with a slider or by typing it. At α = 0 they are fully compensatory; towards 1 they penalize poor performance on any single criterion more heavily; towards -1 they reward strong performance more heavily.

Set **MC Iterations** (200 by default), optionally set the [opinion weights](#opinion-weights), and click **"Run Aggregation Analysis"**.

The result is a **ranking heatmap** per method: rows are ranks (1st, 2nd, ...), columns are alternatives, and each cell is the percentage of Monte Carlo runs in which that alternative landed at that rank. Comparing the heatmaps side by side tells you how sensitive the ranking is to the choice of aggregation method: the more they agree, the more robust the conclusion.

![Step 2 of Run UP-MAVT: the seven method cards with WAM, GEO and HAR checked and WAM marked Use for next steps, and the WAM, GEO and HAR ranking heatmaps side by side](img/run-upmavt-step2-aggregation.png)
*Comparing how WAM, GEO and HAR rank the ports. Under WAM, Koper and Rotterdam share the top rank and Genoa is almost always last; under GEO and HAR, Antwerp moves to the top and Piraeus to the bottom. The methods disagree, so the choice of method matters for this study. At this window width, each heatmap scrolls sideways to show the remaining ports.*

Finally, mark one of the checked methods as **Use for next steps**. That method and its α are used in Steps 3 to 5, which show them at the top, read-only, with a **Change in Step 2** link. The methods you checked, their α values and your choice are saved with the study.

*Known issue:* for GEO+offset, only α between 0 (excluded) and 1 changes the result. Every α of 0 or below gives the same result as a very small positive α, which is close to (but not exactly) WAM.

##### Opinion weights

When NSMC pools the decision-makers (Steps 2 and 5), each Monte Carlo run draws one decision-maker's elicitation. By default every decision-maker is drawn equally often. To change that, open **Advanced (NSMC)**: its **Opinion weights** table lists each decision-maker with their **Opinion weight** (0 to 100) and the resulting **Sampling share**.

Weights are relative: they are normalized to sum to 1, so 2 and 1 mean "drawn twice as often". A weight of 0 leaves a decision-maker out of the pooling without deselecting them, so they still appear in Steps 3 and 4; if every weight is 0, equal weights are used. **Reset to equal** restores the default. Keep the weights equal unless you have a documented reason to give some opinions more or less influence, such as differing expertise or accountability, representation of stakeholder groups, or several decision-makers from one organization who should count as a single voice.

The same weights apply in Steps 2 and 5, and they save automatically. The SMC steps (3 and 4) keep decision-makers separate and ignore them.

#### Step 3: Uncertainty Analysis

This step uses the method and α chosen in Step 2. Set **MC Iterations** (1,000 by default) and click **"Run Uncertainty Analysis"**. This produces one chart per alternative, showing each decision-maker's individual value distribution (SMC, not aggregated), labelled with the session's friendly name or code. Wide, overlapping curves mean more uncertainty in that alternative's score; narrow, well-separated curves mean the model is confident. If an alternative's uncertainty is too large to draw a meaningful conclusion, that is a signal to go back and review the input data.

![Step 3 of Run UP-MAVT: value-distribution charts, one per alternative, each showing two overlapping coloured curves (one per decision-maker) below its distribution statistics table](img/run-upmavt-step3-uncertainty.png)
*How much each alternative's value could plausibly vary, per decision-maker, before aggregation. These sessions have no friendly name, so the charts are labelled with the session codes.*

For a numeric reading, click **Distribution stats** above a chart. It opens a table with one row per decision-maker: mean, median, standard deviation, interquartile range, skewness, kurtosis, minimum, the 5th, 25th, 75th and 95th percentiles, and maximum; the ⓘ icon in each column heading explains what it measures. The download icon next to the table saves it as CSV, and the one on each chart saves the chart as an image.

#### Step 4: Consensus Analysis

Same mechanics as Step 3 (SMC with the method chosen in Step 2, 1,000 iterations by default; click **"Run Consensus Analysis"**), but interpreted differently: here you're checking **how much the decision-makers agree with each other**, not how uncertain any one of them is. Where the curves for the two (or more) decision-makers overlap heavily, there's consensus; where they're clearly separated, the group disagrees on that alternative and it may be worth a discussion before finalizing.

Each alternative's chart carries a **Consensus** badge with a score from 0% to 100%:

$$C = \frac{A}{N-1}, \qquad A = \sum_x \left|\max_i p_i(x) - \sum_i p_i(x)\right|$$

where $p_i(x)$ is the probability that decision-maker $i$ gives the alternative the value $x$, and $N$ is the number of decision-makers. Identical distributions give 100%; distributions that don't overlap at all give 0%. The higher the score, the more the decision-makers agree; where it is low, aggregating their opinions calls for caution.

On the right of the step's settings, **Included Sessions** lets you act on what you see. If one decision-maker's judgements diverge sharply from the rest, you can uncheck their session and run the step again; you may also want to analyze distinct groups of decision-makers separately. This is the same selection as in Step 1, so it carries forward to Step 5.

![Step 4 of Run UP-MAVT: the Included Sessions list next to the method chosen in Step 2, and one value-distribution chart per port, each with a Consensus badge](img/run-upmavt-step4-consensus.png)
*The two decision-makers agree most on Hamburg (consensus 63%) and least on Koper (2%), where their curves barely overlap.*

#### Step 5: Final Results

This step uses the method and α chosen in Step 2, and the opinion weights from **Advanced (NSMC)**, shared with Step 2. Click **"Run Results"**. This re-runs the aggregation with a much larger number of Monte Carlo samples (10,000 by default, versus a few hundred to a few thousand in the earlier exploratory steps) to produce the final, publication-quality **Results Heatmap**, in the same rank-probability format as Step 2, but now this is the number you report.

![Step 5 of Run UP-MAVT: the final Results Heatmap with WAM, the method chosen in Step 2, showing rank probabilities for all seven ports after the full-resolution run](img/run-upmavt-step5-results.png)
*The final ranking: Rotterdam and Koper share the top rank (first in 43% and 36% of runs), and Genoa is last in almost every run (98%).*

The **"Export Results"** button opens a dialog where you choose what goes into a single ZIP file:

- **Final ranking summary CSV**.
- **Raw simulation CSVs for workflow steps**.
- **Plot Images (PNG and SVG)**.
- **Step 4 consensus quantification**, the consensus scores as CSV.
- **Step 3 uncertainty stats**, the distribution statistics as CSV.
- **All data for local replication**, the same bundle as **Download Data ZIP** (see below), in a `full_data` folder.

That's the whole cycle, start to finish: a practitioner defines the problem (Part 1), invites decision-makers (Part 2), each decision-maker records their preferences (Part 3), and the practitioner turns those preferences into a ranking (Part 4).

#### Running the analysis offline

The **Download Data ZIP** button at the top of the Run UP-MAVT page exports a self-contained bundle for anyone who wants to reproduce the analysis outside the app, without a server or database. It contains the study's data (the decision matrix, each session's elicitation, your confidence adjustments and opinion weights, and the Run page settings) and the Python scripts that the web app itself runs, so a local run computes exactly what the web app computes.

To use it, unzip it and, with Python 3.8 or later:

```bash
pip install -r requirements.txt
python main.py
```

The script runs the same five steps in the same order. Every prompt defaults to what you set in the web app (the selected sessions, the methods compared in Step 2 with their α, the method chosen for Steps 3 to 5, and the iteration counts); press Enter to keep a default. The results, CSV files and plots, are written to a `results` folder. The weight search is seeded, so Step 1 finds the same weights as the web app; the Monte Carlo steps draw new random samples on every run, locally as in the web app, so their results agree within Monte Carlo variation. The `README.md` file in the bundle has the details.

---

## Glossary and FAQ

### Glossary

**Value function**: a curve that converts a criterion's raw value (in its own unit, euros, a score, a count, ...) into a 0 to 1 "desirability" score, so criteria measured on different scales become comparable and combinable.

**Weight**: a number representing how much a criterion matters relative to the others, derived from a decision-maker's pairwise trade-off answers.

**Confidence level**: a 0 to 4 self-declared rating of how sure you are about a given judgement. Each level sets a fixed uncertainty margin on the 0 to 1 value scale, the same whatever the value: ±0.10 at 0 (not confident), ±0.075 at 1, ±0.05 at 2, ±0.025 at 3, and none at 4 (fully confident). The margin is drawn as a band or error bar around the judgement and propagated into the Monte Carlo simulation.

**Confidence adjustment**: a practitioner's correction to a decision-maker's self-declared confidence, made in the [Confidence Review](#confidence-review) of Step 1. Overall, category (QI/VF) and per-criterion adjustments add up, and the result is clipped to the 0 to 4 scale. Never shown to the decision-maker.

**Opinion weight**: how often a decision-maker's elicitation is drawn when NSMC pools all decision-makers (Steps 2 and 5). Relative, equal by default, and independent of confidence. See [Opinion weights](#opinion-weights).

**Aggregation**: combining an alternative's values on all criteria into one overall value. The software offers seven methods: WAM (weighted average), GEO (geometric mean), HAR (harmonic mean), and four α-parameterized methods (GEO+offset, WAM+MIN, WPM, WEM). See [Step 2](#step-2-choose-aggregation-method) above for what each implies in practice.

**α (alpha)**: the parameter of the GEO+offset, WAM+MIN, WPM and WEM aggregation methods, from -1 to 1. At 0 the aggregation is fully compensatory; towards 1 it penalizes poor performance on any single criterion; towards -1 it rewards strong performance.

**SMC vs. NSMC (Strict vs. Non-Strict Monte Carlo)**: two different roles the same Monte Carlo engine plays:
- **SMC** keeps each decision-maker's simulated results separate, producing one value distribution per alternative *per decision-maker*. Used to study individual uncertainty (Step 3) and cross-decision-maker consensus (Step 4).
- **NSMC** pools all decision-makers' subjective judgements together before simulating, drawing each decision-maker according to their opinion weight, and produces one conservative, combined value distribution per alternative. Used to produce the group-level ranking (Steps 2 and 5).

**MC iterations**: the number of Monte Carlo samples drawn in a run. More iterations give smoother, more stable results and take longer.

**Ranking heatmap**: a chart with ranks as rows and alternatives as columns, where each cell gives the percentage of Monte Carlo runs in which that alternative landed at that rank.

**Consensus score (C)**: a 0% to 100% measure, computed in Step 4 for each alternative, of how much the decision-makers' value distributions overlap. 100% means identical distributions; 0% means no overlap.

**Indifference point / mid-value splitting**: a technique for defining a value function by asking, instead of "what's your curve", a simpler question: "at which value would you consider this change exactly as valuable as that other change?" The software uses your answer to locate points on the curve for you.

**Threshold (low/high)**: for a quantitative criterion, the values beyond which further improvement (or worsening) is considered to no longer change desirability. The value function flattens out past these points.

**Criterion group / "intra-B" / "intra-W"**: when a study has many criteria, they can be organized into groups so that pairwise weight comparisons stay within a manageable number. "intra-B" and "intra-W" are the extra, automatically-generated comparisons between the best (respectively, worst) criterion of each group, used to make the groups' weights comparable to each other.

**Consistency (in weight elicitation)**: the software checks that each new pairwise-comparison answer doesn't contradict your earlier ones (e.g., that if A beats B and B beats C, your answer for A vs. C is compatible). Inconsistent or over-constrained answers are flagged, with an explanation of the valid range or, if none remains, an explanation of why a value has been forced.

**Session code**: the only credential a decision-maker needs, a code generated by the software when a session is created, shared by the practitioner (as the code itself or as a link), and entered on the landing page under "Access an existing session". Practitioners use the same mechanism with their **study code** to return to a case study.

**Locking**: freezing a piece of data so it can no longer be edited. Both the input matrix and individual elicitation sessions can be locked; the analysis pipeline only accepts sessions that are both complete and locked, to guarantee results are computed from final, unchanging data.

**Linear vs. non-linear weight model**: a setting under **Advanced** in Step 1 of the analysis pipeline (**Use non-linear model**, on by default). The linear model returns a single, deterministic set of weights per decision-maker. The non-linear model instead explores the full space of weight sets consistent with that decision-maker's comparisons, which can return several valid solutions rather than one.

### Frequently asked questions

**Which version am I using?** The bottom of the landing page shows it, and tells you whether a newer version has been released (see [Getting started](#getting-started)).

**Do I need to run Step 1 again after changing a confidence adjustment or an opinion weight?** No. Both are applied when Steps 2 to 5 run, so run again the steps whose results you want to update.

**The Step 3 or Step 4 charts name the decision-makers "Expert 1", "Expert 2", ... instead of their names.** These results were computed with an older version, and the software can no longer tell with certainty which session produced each distribution, so it doesn't guess. Run the step again to get named results.

**My results differ slightly from those computed with version 1.0.0.** Two reasons: the Monte Carlo steps draw new random samples on every run, and version 1.1.0 applies confidence margins with a fixed width on the value scale (see [What's new in version 1.1.0](#whats-new-in-version-110)).

**Changing α for GEO+offset doesn't change anything.** Only values of α above 0 have an effect on GEO+offset; see the known issue under [Step 2](#step-2-choose-aggregation-method).

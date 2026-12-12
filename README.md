# Data Visualization — Test Preparation

**Mini-notes for all 50 topics on "Topics to prepare for the test on Data Visualization"**

---

## How to use this file

**The test (from the topics PDF):** 25 questions, four possible answers each, 30 minutes, randomly selected from a bank of 100 questions. **One or more answers can be correct** in a single question — read every option, do not stop at the first plausible one. Questions are drawn from the whole course, so all 50 topics below can appear.

**Structure of every entry:**

- **Definition / core answer** — the formulation the test is built on. Where the lecture gives a wording, it is quoted as closely as possible, because the wording is what makes an option correct.
- **Key points** — the lists, distinctions and numbers that MCQs actually test.
- **Watch out** — the confusions and distractors that are most likely to be offered.

**Sources.** The lecture markdown files are referenced as **L1, L2, L3, L5, L6, L7, L8, L9** (Lecture numbers as in the folder). A few topics are not covered by the slides that were provided — those entries are marked **⚠ not in the provided slides** and come from the standard course literature (Munzner, *Visualization Analysis & Design*; Bertin; Tufte; Shneiderman). Note that **the folder has no Lecture 4**; most of the "data and task abstraction" material (topics 29, 32–36, 44, 45) is in that gap, so ask the lecturer for it if you can.

**Quick navigation:** each topic has its number from the official list, so you can search this file for `## 29.` and land on it directly.

---

## Table of contents

**Block A — Concepts and definitions (topics 1–16)**

1. Data Visualization: definitions, techniques, applications, lifecycle
2. Visual Analysis: definitions, advantages, disadvantages, applications
3. Visualization: definitions, types, methods
4. Interactive Data Visualization: definitions
5. Visual Analytics: definitions
6. Analytical design: definitions
7. Design: definitions, types, methods
8. Design object categories
9. Design elements: definitions
10. Communication design: definitions and methods
11. Visual communication: definitions, types, methods
12. Information Visualization: definitions and types
13. Infographics: definitions, types, approaches
14. Technical illustration: definitions
15. Information mapping and mind mapping
16. Knowledge visualization: definitions, types, methods

**Block B — Context, roles, principles (topics 17–24)**

17. Context of Data Visualization
18. Data Visualization systems: design and development principles
19. Human's role in Data Visualization systems
20. Computer's role in Data Visualization systems
21. Perceptual issues in Data Visualization systems
22. Interactivity: advantages and disadvantages
23. Data representation methods based on charts and tables
24. Data Visualization methods based on charts: types, functions, purpose, examples

**Block C — Anatomy, dimensions, data (topics 25–34)**

25. Charts anatomy: rectangular charts
26. Charts anatomy: circular charts
27. Dimensions, mapping, axes and coordinate planes
28. Data normalization for Data Visualization
29. Data and task abstraction
30. 3D Data Visualization: definitions and techniques
31. Flow, vector field and tensor field visualization
32. Scientific, statistical, cognitive and analytical approaches
33. Qualitative and quantitative data
34. Types of data and data attributes

**Block D — Task abstraction, encoding, colour (topics 35–42)**

35. Actions classification for task abstraction
36. Target classification for task abstraction
37. Visual encoding principles
38. Colour encoding principles
39. Colour palettes and schemes
40. Texture and markers encoding
41. Visual discrimination principles
42. Mapping the data with all non-spatial channels

**Block E — Systems, process, advanced data (topics 43–50)**

43. Facet, multi-view and dashboards
44. Dimension-reducing principles
45. Method validation in Data Visualization systems
46. Data Visualization process steps
47. Components of a good Data Visualization application
48. Motion design and animation principles
49. Networks visualization: definitions, types, methods
50. Spatial Data Visualization: definitions, types, methods

**Last-hour recap** — the distinctions most likely to be tested (at the end of the file).

---

# Block A — Concepts and definitions

## 1. Data Visualization: definitions, techniques, applications and lifecycle

**Definition (L1).** *"Data visualization is the presentation of data in a form that makes it easier for humans to study it."*

**Second definition (L2).** Data visualization is a powerful means to *discover, understand and reveal important stories that live within vast amounts of information*. To be effective it must stand out, be distinctive, be clear, and deliver meaning **while representing values and numbers accurately**.

**Applications (L1).**
- Scientific and statistical research — especially **forecasting, data mining, business analysis**
- **Instructional design** for teaching and testing
- **News reports** and **analytical reviews**

**What it deals with (L1).** Data visualization is an umbrella that deals with *information visualization, infographics, scientific data visualization, exploratory data analysis and statistical graphics.*

**Techniques / methods named in L1.**
- **Diagram** — a graphical representation of data using linear segments or geometric shapes
- **Volume rendering** — technique producing a projection of a three-dimensional discrete data set
- **Isosurfaces** — surfaces passing through points with the same value, characterising the distribution of that value in space

**Lifecycle / process (L2 + L5 + L7).** Data → visual encoding → presentation → interaction → insight. Concretely: *acquire* data → *clean / transform* it → *map* data variables to visual variables (marks and visual variables) → *render* the views → *interact* (select, filter, navigate) → *interpret* and form insight. L5 states the pipeline explicitly: the "visual mapping" operator transforms **analytical abstractions** into **visual abstractions**.

**Watch out.** Distractors claim data visualization is *about storing data*, *about automating analysis*, or *about collecting data*. The primary goal is **presenting data in a visual and understandable form so humans can study it** — that is the answer to the sample question printed in the topics PDF (option *c*: "To present data in a visual and understandable format").

---

## 2. Visual Analysis: definitions, advantages and disadvantages, applications

**Definition.** Visual analysis is analysis carried out by **looking at a visual representation** of the data rather than by computing statistics alone: the eye does the pattern detection, the analyst reads off structure. (L1 presents it as a named activity with its own advantages and one characteristic weakness.)

**Advantages (L1).**
- **Fastest analysis**
- **Relatively easy to understand** results
- **Often easy to interpret** results

**Disadvantage (L1).**
- **Too superficial analysis** — the eye is quick but not precise; it does not verify, quantify or prove.

**Applications (L1).**
- Estimation of **sampling statistics**, **distribution of attribute values**, **attribute dependencies**
- **Formation of hypotheses**
- **Finding outliers and errors**

**Watch out.** The single disadvantage is *superficiality*, not "slowness", "expensiveness" or "inaccuracy of the rendering". Equally, "fastest analysis" is the claimed advantage — an option saying visual analysis is *slower but more accurate* is wrong.

---

## 3. Visualization: definitions, types and methods

**Definition (L1).** *"Visualization (or Visualisation) is the general name for techniques for presenting numerical information or a physical phenomenon in a form convenient for visual observation and analysis."*

**Types (L1).**
- **Scientific visualization**
- **Educational visualization**
- **Medical imaging**
- **Architectural visualization**
- **Cartographic visualization**

**Scientific visualization, in turn (L1).**
- Visualization of **physical fields** (electromagnetic, thermal)
- **Flow visualization**
- **Astrophysical imaging**
- **Chemical imaging**
- **Biological imaging**
- **Mathematical (statistical, economic) visualization**

**Methods (L1).** Diagram, volume rendering, isosurfaces (definitions in topic 1).

**Watch out.** *Visualization* is the broad, generic term; *data visualization* is the data-oriented member of that family. "Visualization applies only to numerical data" is false — L1 says "numerical information **or a physical phenomenon**". Also note **scientific visualization ≠ data visualization**: sci-vis deals with physical/simulated phenomena (fields, flows, volumes), data-vis with abstract data.

---

## 4. Interactive Data Visualization: definitions

**Definition (L1).** *"Interactive data visualization is a method of graphically presenting information that allows the user to interact with the information display system and observe the system's response."*

**The two defining halves.**
1. Graphic presentation of information
2. A **feedback loop**: user acts → system responds → user observes the response

**Why it matters (L3, L7).** Interactivity turns a static picture into a **tool for data exploration**: it creates recognition, shortens the learning curve, and the visualization "reaches its maximum value when it allows users to find their own exploration path" (L3). L7 adds the rationale: a *clear* problem with a computable answer needs **computation**; an *ill-defined* problem where the answer can hardly be computed needs **visualization**; if one computation plus one picture is not enough, add **interaction**.

**Watch out.** Interactivity is *not* animation (animation may be non-interactive), and not merely "a nice UI". The defining element is **the user's action changing the representation and the user seeing the change**.

---

## 5. Visual Analytics: definitions

**Definitions (L1).**
- *"Visual analytics is a wide range of interdisciplinary studies, one way or another related to the use of interactive visual tools for data analysis."*
- *"Visual analytics — the ability to think analytically, supported by a graphical interface."* (Illuminating the Path: The R&D Agenda for Visual Analytics, 2004)

**Formula worth memorising.** Visual analytics = **automated analysis + interactive visualisation + human judgement**. It is explicitly *interdisciplinary* and *tool-based*.

**Watch out.** Distractors that define visual analytics as "a chart type", "a statistics method", or "the same as data visualization". The distinguishing words are **interactive**, **analytical**, and **human in the loop**. Also, "the ability to think analytically, supported by a graphical interface" is a *visual analytics* quote, not a Tufte quote.

---

## 6. Analytical design: definitions

**Definitions (L1).**
- *"Analytical design is a term previously used in the years of development of industrial design in the 1920s."*
- *"Analytical design is content design; based on the idea of separation of content and its registration."*

**Key idea.** Separate **what is conveyed** (content, information, meaning) from **how it is registered/presented** (form, layout, graphic execution). Design decisions about form should serve content, not decorate it.

**Watch out.** "Analytical design" is **not** a synonym for "visual analytics" and not a modern software term — historically it belongs to early industrial design (1920s). The pair to remember is **content vs. registration (form)**.

---

## 7. Design: definitions, types and methods

**Definition (L1).** *"Design is the activity of designing the aesthetic properties of industrial products, as well as the result of this activity."* Note both halves: design as **process** and design as **result**.

**Types (L1).**
- **Graphic design**
- **Industrial design**
- **Interaction design**
- **Information design**
- **Communication design**

**Watch out.** The list is exactly these five. Adding "web design" or "fashion design" or "sound design" makes an option wrong in a "which of the following are design types named in the course" question. Also: design is *not only* aesthetic — it is an activity **plus its result**.

---

## 8. Design object categories

**The five categories (L1).**
1. **Image**
2. **Function**
3. **Morphology**
4. **Technological form**
5. **Aesthetic value**

**How to read them.** These are the *aspects of an object* that a designer designs: how it looks (**image**), what it does (**function**), what shape/structure it has (**morphology**), how it is made (**technological form**), and what aesthetic worth it carries (**aesthetic value**).

**Watch out.** Do not mix this list with **design elements** (topic 9): *Concept, Composition, Form, Performance, Content Connection, Scale, Environment*. Two different lists, both from L1, both testable. "Image" and "Aesthetic value" belong to **object categories**; "Composition" and "Scale" belong to **elements**.

---

## 9. Design elements: definitions

**The seven elements (L1).**
1. **Concept** — the guiding idea
2. **Composition** — arrangement of parts into a whole
3. **Form** — the shape/appearance given to the object
4. **Performance** — how the object performs its function
5. **Content connection** — how content and its presentation are linked
6. **Scale** — relative size
7. **Environment** — the context in which the object exists

**Watch out.** Same trap as topic 8 in reverse. If an option offers *"Image"* or *"Technological form"* under the heading "design elements", it is the wrong list.

---

## 10. Communication design: definitions and methods

**Definitions (L1).**
- *"Communication design is a functional area of design that focuses on conveying a message through visual objects."*
- *"Visual communication is a type of communication in which information is transmitted using signs, images, etc. This type of communication relies partially or entirely on vision."*

**Key idea.** Communication design is **functional**, not decorative: its success criterion is **whether the message arrived**.

**Methods (L1, "visual communication methods" — the concrete instruments of communication design).**
- **Pictograms** (letters, ideograms, hieroglyphs)
- **Typography**
- **Logos** (symbols, signs)
- **Technical illustration**
- **Presentations**

**Watch out.** Communication design is a **design type** (topic 7); visual communication is a **type of communication** (topic 11). The exam likes to swap them: "Communication design is a type of communication relying entirely on vision" — wrong, that is *visual* communication.

---

## 11. Visual communication: definitions, types and methods

**Definition (L1).** A type of communication in which information is transmitted using **signs, images** etc.; it relies **partially or entirely on vision**.

**Why visual imagery is used (L1) — six reasons.**
1. **Attracting attention** — images attract and hold attention better than words
2. **Consolidation in memory** — messages are remembered as visual fragments / key images
3. **Telling interesting stories** — images capture and hold interest
4. **Strengthening belief** — "seeing is believing", images enhance credibility
5. **Speed of communication** — a picture tells a story faster than words; text must be deciphered word by word
6. **Fixing associations**

**Types (L1).**
- **Presentation of information**
- **Visual semantics**
- **Cognitive imaging**
- **Character recognition**
- **Pattern recognition**
- **Process recognition**

**Methods (L1).** Pictograms (letters, ideograms, hieroglyphs), typography, logos (symbols, signs), technical illustration, presentations.

**Watch out.** The **six reasons** and the **six types** are different lists — reasons answer *why*, types answer *what kind*. An option that mixes "fixing associations" (a reason) into "types" is a classic distractor.

---

## 12. Information Visualization: definitions and types

**Definition (L1).** *"Information visualization — presentation of numerical and textual information in the form of structural diagrams, maps, linear and non-linear stories, etc."*

**Position in the family.** Information visualization is *one of the areas data visualization deals with* (L1: "deals with information visualization, infographics, scientific data visualization, exploratory data analysis, and statistical graphics"). It is the branch for **abstract, non-spatial data** — as opposed to scientific visualization, which handles **spatially/physical** data.

**Types / forms named (L1).**
- **Structural diagrams**
- **Maps**
- **Linear stories**
- **Non-linear stories**

**Watch out.** "InfoVis is the same as infographics" — false (see topic 13). "InfoVis only handles numbers" — false: **numerical *and* textual** information.

---

## 13. Infographics: definitions, types and approaches

**Two definitions, both used.**

L1: *"Infographics are visualizations of data or ideas that aim to convey complex information to an audience in a quick and understandable way."*

L3: *"Infographics are graphic visual representations of information, data, or knowledge intended to present information quickly and clearly."* They *"can improve cognition by utilising graphics to enhance the human visual system's ability to see patterns and trends"*, they are related to *information visualization, data visualization, statistical graphics, information design and information architecture*, and they have **evolved for mass communication** — therefore they make **fewer assumptions about the readers' knowledge base** than other visualizations.

**Two opposing approaches to infographic design (L1).**
- **Research**
- **Plot (narrative)**

**Types (L1).**
- **Analytical** infographics
- **News** infographics
- **Reconstruction** infographics
- **Process** infographic
- **Static** infographics
- **Dynamic (kinetic)** infographics

**Watch out.** The distinguishing feature of infographics is the **audience and speed**, not the chart type: mass communication, minimal assumed knowledge, quick and clear. An option saying infographics *"are intended only for expert audiences"* contradicts L3 directly. Long-form data journalism and instruction graphics are typical examples.

## 14. Technical illustration: definitions

**Status.** L3 has a slide titled *Technical illustration* (illustrations only), and L1 lists technical illustration among the **methods of visual communication**. So the course treats it as a communication instrument, not as a chart type.

**Definition (standard; ⚠ the slides name the term but do not spell out the definition).** Technical illustration is the use of illustrations to **communicate technical information of a descriptive or explanatory nature** — how a thing is built, assembled, works, or is maintained. Its purpose is **accurate explanation**, not persuasion.

**Typical forms.**
- Assembly and **exploded** views
- **Cutaway** and sectional views
- Schematics and wiring diagrams
- Maintenance and repair-manual drawings
- Instructional step-by-step drawings

**Conventions that separate it from artistic illustration.**
- **Accuracy and correct proportion**; standardised projection and viewpoint
- **Labelling / leader lines** and numbered callouts
- **Line-weight hierarchy** (outline, hidden, centre, dimension lines)
- Consistent symbols; hatching and shading only where they carry information
- Often accompanied by a parts list or legend

**Watch out.** An option claiming technical illustration is *"a decorative art form used in advertising"* is wrong: it is **informational and explanatory**. Do not confuse it with **infographics** either — infographics target a mass audience quickly; technical illustration documents a specific artefact precisely for a technical reader.

---

## 15. Information mapping and mind mapping

### Information mapping

**Definition (⚠ not in the provided slides — standard source: Robert E. Horn's Information Mapping method).** Information mapping is a **method for analysing, organising and presenting information** so that a reader can find and use it quickly. Content is broken down into **small, self-contained, labelled blocks** ("information blocks", usually of one of a few fixed types such as *procedure*, *process*, *principle*, *concept*, *structure*, *fact*, *example*), and each block is placed under a **label** that announces its type.

**Purpose.** Make reference material **modular, consistent and scannable** — the reader jumps to the block they need instead of reading linearly. It is a *writing/structuring* method used before (or instead of) a visual one.

**Mind mapping (L3 definition, quoted).** *"A mind map is a diagram used to visually organize information into a hierarchy, showing relationships among pieces of the whole. It is often created around a single concept, drawn as an image in the center of a blank page, to which associated representations of ideas such as images, words and parts of words are added. Major ideas are connected directly to the central concept, and other ideas branch out from those major ideas."*

L1 gives the shorter equivalent: *"A mind map (associative map) is a method of structuring concepts using a graphical record in the form of a diagram."*

**The three structural facts to remember about a mind map.**
1. **One central concept** in the middle
2. **Radial, hierarchical branches** (major ideas first, sub-ideas from those)
3. **Associations, not sequences** — it shows relationships, not steps

**Watch out.** Mind map ≠ flowchart (a flowchart encodes **process order** with a start and an end); ≠ semantic network (a network is a formal subject-area model — see topic 16); ≠ infographic (a mind map organises ideas, it does not necessarily present data).

---

## 16. Knowledge visualization: definitions, types and methods

**Definition (L1).** *"Knowledge visualization — depiction of theoretical material, business tasks, participants' remarks, etc. in the form of drawings, diagrams, tables, symbols and graphs on a board, flipchart, etc."*

**What it is for.** Making **knowledge and ideas** visible so that people can discuss, share and build on them — the emphasis is on **communication between people**, not on reading values off a chart.

**Types / methods named in L1.**
- **Mind map (associative map)** — a method of structuring concepts using a graphical record in the form of a diagram (topic 15)
- **Semantic network** — *"a model of a subject area that has the form of a graph, the vertices of which correspond to objects of the subject area, and the arcs define the relationships between them; one of the ways of representing knowledge"*
- Plus the general carriers L1 lists: **drawings, diagrams, tables, symbols, graphs** on a **board or flipchart**

**Related standard methods.** Concept maps, argument maps, knowledge maps, sketchnotes, metaphors and visual templates for meetings. In all of them the unit being visualised is a **concept and its relations**, not a measurement.

**The four-way distinction — this is the most testable thing in this block.**

| Term | What is visualised | Typical artefact |
|---|---|---|
| Data visualization | Values of data variables | Bar chart, scatter plot |
| Information visualization | Abstract numerical + textual information | Tree map, parallel coordinates, network diagram |
| Knowledge visualization | Concepts, knowledge, ideas and their relations | Mind map, semantic network, concept map |
| Scientific visualization | Physical phenomena and fields | Volume rendering, isosurfaces, flow lines |

**Watch out.** "Knowledge visualization deals with numerical measurements" is wrong. And a **semantic network** is a graph whose **vertices are objects of the subject area and arcs are relations** — it is not a neural-network diagram and not a computer network topology diagram.

---

# Block B — Context, roles, principles

## 17. Context of Data Visualization

**Definition (L2, the "Contextual" quality).** *"Successful systems require both fixed and fluid elements of expression. A visualization should be crafted based on the environment of the audience and its constraints."* Design decisions are not absolute — they depend on **who** is looking, **where**, **on what device**, and **for which task**.

**What "context" includes (L2, L3).**
- **Audience** — prior knowledge, expertise, expectations; infographics assume *less* knowledge, technical reports assume *more* (L3)
- **Environment / constraints** — screen size and resolution, low-light or glare conditions (L3 mentions readability "even in low light"), medium (print, web, dashboard, mobile, projection), time available
- **Cultural and psychological context** — colour meanings differ between cultures; red can mean danger or luck (L3 explicitly says to keep an eye on *cultural and psychological contexts*)
- **Task context** — exploration vs. presentation; the same data needs different designs (L5: "We need to design for the data and the **task** at hand!")
- **Domain context** — conventions of the field (financial charts, medical imaging, cartography)

**The neighbouring four qualities (L2) — often asked together with context.**
- **Understandable** — communicates a message at a glance, clearly and concisely
- **Essential** — definite **structure, contrast, rhythm and hierarchy** guide the user through complex information
- **Impactful** — lets the user reach the goal and explore in detail through a clear system of **filters, functions and well-known interaction patterns** so that **affordance** is unmistakable
- **Consistent** — each visual representation corresponds to the relative numerical quantity; proportions and scale keep the **integrity of the data**; misrepresentation leads to misinterpretation of reality

**Watch out.** An option saying a good design is "context-independent" or "universal for any audience" contradicts L2. Also keep the five names exact: Understandable, Essential, Impactful, Consistent, Contextual.

---

## 18. Data Visualization systems: design and development principles

This topic aggregates the principles scattered across L2, L3, L5 and L7. Learn them as four layers.

**Layer 1 — Quality criteria of the representation (L5).**
- **Expressiveness** — the representation shows **all and only** the data that is relevant (no information lost, no false information implied)
- **Effectiveness** — the representation is **read correctly** by the human perceptual system
- **Efficiency** — the information can be read **quickly / with little effort**
These are the criteria against which any design is judged; the *representation effect* (topic 21) is why they matter: human performance varies **10–100:1** with different representations (Hanrahan, 2009).

**Layer 2 — Qualities of the visual product (L2).** Understandable, Essential, Impactful, Consistent, Contextual (topic 17).

**Layer 3 — The four design components of a data visualization product (L3).** *"Chart anatomy, colour, interaction, motion"* — these are what makes a visualization *distinctive as a product*, and together they "contribute to a functional and effective representation of data".

**Layer 4 — Interaction design guidelines (L7, Shneiderman & Plaisant 2010's "golden rules").**
1. **Strive for consistency** — consistent actions in similar contexts
2. **Cater to universal usability** — usable for novices, casual users and experts
3. **Offer informative feedback** — appropriate to the action's importance
4. **Design dialogs to yield closure** — beginning, middle, end
5. **Prevent errors** — prevent serious errors, recover from minor ones
6. **Permit easy reversal of actions** — encourage exploration
7. **Support internal locus of control** — the user is in charge, not the computer
8. **Reduce short-term memory load** — **seven plus or minus two** chunks

Plus the **information-seeking mantra** (L7, Shneiderman 1996): *"Overview first, zoom and filter, then details-on-demand."*

**Watch out.** Eight golden rules — not seven, not ten. The short-term memory number is **7 ± 2 chunks**. The three quality criteria are **expressiveness, effectiveness, efficiency** — "elegance" or "beauty" is a distractor.

---

## 19. Human's role in Data Visualization systems

**The core idea (L7).** Neither party is sufficient alone; the system must be a **"human in the loop"**. L7 states the escalation rule: a *clear* problem with a computable answer → **computation**; an *ill-defined* problem → add **visualization**; if one picture is not enough → add **interaction**.

**What humans are good at (L7).**
- **Creativity**
- **Complex reasoning**
- **Reacting to the unexpected**
Plus: setting the **goal**, choosing the question, judging relevance and credibility, deciding when the answer is good enough, and taking the decision.

**What the human actually does in the loop.**
- Forms the **goal** and **intent**, plans and executes actions (L7 action cycle: *intend → plan → execute*, then *perceive → interpret → evaluate*)
- **Selects** what is interesting and **interprets** the response
- Brings **domain knowledge** that the machine does not have
- Owns the **responsibility** for the conclusion

**Bertin, quoted in L7.** *"A graphic is not 'drawn' once and for all; it is 'constructed' and reconstructed until it reveals all the relationships constituted by the interplay of the data. The best graphic operations are those carried out by the decision-maker himself."* — i.e. the human is the **author** of the analysis, not a passive viewer.

**Watch out.** "The human's role is to be replaced by automation as far as possible" is the opposite of the course position. Also: "creativity" and "complex reasoning" are the **human's** strengths; "exact memory" and "tireless repetition" belong to the computer (topic 20).

---

## 20. Computer's role in Data Visualization systems

**What computers are good at (L7).**
- **Produce crisp results** (exact, reproducible drawing)
- **Memory exact rather than approximate**
- **Repetitive computations without getting tired**
Plus: speed, scale (millions of values — pixel-based visualization, L6), consistency, layout computation, filtering and querying, aggregation.

**What the computer actually does in a visualization system.**
- **Stores and transforms** data (cleaning, aggregation, normalisation — topic 28)
- Computes the **mapping** from data variables to visual variables (the *visual mapping* operator, L5)
- Computes **layout** (e.g. force-directed graph layout, L9; viewport projection, L7)
- **Renders** the marks — updates internal state, then **refreshes** the display (L7 "update" vs "refresh")
- Performs **picking** to resolve what is under the cursor (L7: pixel picking $O(1)$, geometry picking $O(n)$ or $O(\log n)$, direct picking $O(1)$)
- Implements **filtering, zooming, animation** and automatic selection support

**Watch out.** The computer is the fast, exact, tireless **executor**; it is *not* the one that decides what is interesting. An option saying the computer "provides creativity and judgement" is wrong.

---

## 21. Perceptual issues in Data Visualization systems

**The master fact (L5).** The **representation effect**: *"Human performance varies enormously (10–100:1) with different representations."* (Hanrahan, 2009). The same data, drawn two ways, yields a ten- to hundred-fold difference in how well people can read it. L5 illustrates this with the same epidemic data as a **line plot** (peaks visible, cycles not) versus a **spiral display with cycle length 28 days** (cycle obvious, locating peaks in time harder). Conclusion: *design for the data and the task*.

**Perceptual issues a test question can be built on.**

- **Pre-attentive processing (L5).** Some features are perceived "in the blink of an eye", without full attention: colour, orientation, size, position, shape (with limits). Important information should be made **pre-attentively perceivable**. Preattentive features pop out; non-preattentive ones need serial search.
- **Accuracy ordering of encodings (Cleveland & McGill, 1984; Heer & Bostock, 2010 — cited in L5).** Common position: **position on a common scale** is most accurate, then position on non-aligned scales, then **length**, then **angle/slope**, then **area**, then **colour hue/volume**. This is why bar charts beat pie charts for precise comparison.
- **Perceptual vs technical colour spaces (L5).** Use **perceptual** spaces (CIE Lab, HSV), not **technical** ones (RGB, CMYK).
- **Perceptually uniform colour maps (L5).** Perceived colour difference should be proportional to data difference.
- **Colour contrast effect (L6).** Isolated single-pixel colours are hard to judge; surrounding colour changes the perceived colour.
- **The sine illusion (L8).** In a stream graph, band **thickness is encoded along the y-axis but perceived perpendicular to the band's direction**, so the reader misjudges the values. Fixes: reorder bands, adjust the baseline.
- **Over-plotting (L6, L9).** Dense regions hide how many items are there; the reader cannot tell 5 dots from 50. Fixes: hexagonal binning, splatter plots, transparency, aggregation, jittering.
- **2D vs 3D perception (L5).** Human perception is naturally more adept at 3 dimensions, the third dimension can carry information — but **projection and perspective distortion** make 3D harder to interpret, and **occlusion** is worse in 3D than in 2D.
- **Limited short-term memory (L7).** 7 ± 2 chunks — hence the golden rule to reduce memory load, and hence the difficulty of comparing a new view against a previous one from memory.
- **Change blindness / subtle changes (L7).** Small updates are easily missed; that is a *mental* interaction cost.

**Watch out.** Two claims are almost always offered as trap options: "3D is always better because we live in 3D" (false — L5 says there is **no definite answer**, decide case by case) and "colour is the most accurate encoding channel" (false — **position and length** are more accurate than colour).

---

## 22. Interactivity in Data Visualization systems: advantages and disadvantages

**Advantages / arguments for (L7, Wegner 1997 quoted).** *"Interaction is more powerful than algorithms: algorithms are metaphorically dumb and blind because they cannot adapt interactively while they compute."* Concretely, interaction lets the user:
- **See things that could otherwise not be seen, and do things that could otherwise not be done** (L7)
- Find **their own exploration path** (L3), satisfy curiosity that the visual representation provokes (Tominski & Schumann 2020, quoted in L7)
- Move from **overview to detail** and back (information-seeking mantra)
- **Filter** to the relevant subset, **select and accentuate**, **navigate**, **change representation/arrangement**
- Handle **ill-defined problems**, where the question itself is refined while looking

**Required degree of interactivity varies with the goal (L7).** High degree for **exploration** and **description**; low degree for **explanation**, **confirmation** and **presentation**.

**Disadvantages / arguments against (L7, Victor 2006 quoted: "interactivity considered harmful").**
- *"The user has to already know what she wants in order to ask for it"* — purely interactive software forces the user to make the first move
- *"The user has to know how to ask"* — she must learn to manipulate a machine
- *"Navigation implies state"* — software that can be navigated is software in which the user can **get lost**; the more navigable state, the more ways to wander into a "bad mode"; state is why people fear computers

**Costs of interaction (L7, Lam 2008).** Costs are **physical** (many repetitive actions, deep menu structures, long pointer movements, much eye scanning) and **mental** (planning which object affords which action, interpreting many simultaneous or very subtle changes, evaluating against the previous version from memory). They arise in the **gulf of execution** (getting the action in) and the **gulf of evaluation** (understanding the response).

**The balanced conclusion (L7).** *"Interaction is powerful, but not a silver bullet."* Interaction can be a burden when simple tasks become cumbersome, when users do not want to be responsible for tuning parameters, and when it becomes unclear whether a visible feature is in the data or an artefact of the user's own adjustments. Think of interaction in a **less-is-more** way: *"Only as a last resort should input be requested from user."* Reduce costs by increasing **directness** (less conceptual, spatial and temporal separation).

**Watch out.** "More interactivity is always better" is the wrong answer, and so is "interactivity is unnecessary". The examinable position is the **conditional** one: interactivity must be *earned* against its costs, and the needed degree depends on the goal.

---

## 23. Data representation methods based on charts and tables

**The choice (L2, slide "TABLES OR CHARTS").** Two basic carriers for data: a **table** (values in rows and columns) and a **chart** (visual marks). L2's chart taxonomy then splits charts by **goal**: comparisons, trends, part-to-whole, correlations, relationships and connections, maps.

**Tables — what they are good for.** Exact values, **lookup** of a specific item, many attributes per record, mixed data types, precision. Weak at: patterns, trends, comparison of magnitude at a glance.

**Table-based visualization (L6)** — a *hybrid*: keep the table layout but put **visual encoding inside the cells** instead of printing the numbers. L6 calls this *"one-to-one mapping of data table to visual table"*, exploiting *"the intuitiveness of tabular spreadsheets"*; encodings used are **colour**, **bars** and **two-tone colouring**. The problem is many rows; the solution is **focus+context**, exemplified by **Table Lens** (Rao and Card, 1994).

**Charts — what they are good for.** Patterns, trends, outliers, distributions, relationships, and comparison **at a glance**; weak at exact lookup of a single value.

**Rule of thumb to state in an answer.** *Table when the reader needs precise individual values or many attributes; chart when the reader needs a pattern, a comparison or a trend.* And note L6's point that a table can be turned into a visual table to get both — a visual table keeps the row/column addressing while adding a perceptual channel.

**Watch out.** "Tables cannot be visualisations" is wrong — L6 treats **table-based visualization** as a full class of multivariate techniques. Conversely, "a chart is always better than a table" is also wrong: exact lookup and many attributes favour tables.

---

## 24. Data Visualization methods based on charts: types, functions, purpose and examples

**L2's framing.** *"Charts are typically divided into categories based on their goals, aesthetics or visual features. Since charts can be versatile and used in different ways, details and features of these categories."* The **six goal categories** are: **Comparisons, Trends, Part to whole, Correlations, Relationships and connections, Maps.**

### 1. Comparisons
**Purpose:** visualise **differences between elements**. They rely on the eye's ability to identify **longer or bigger shapes with very little or no effort**; **side-by-side positioning and alignment** make comparison easier. Used for **time-based** data (units sold per day, hours worked per month) and **categorised** data (revenue by market, sold units by team).
**Types:** **bar (simple)** — vertical or horizontal markers comparing individual values, discrete data or trends over time; **bar (grouped)** — clustered/multi-set bar chart, compares values across multiple categories; **bar (floating)**; **lollipop**; **bubble** — data points and bubbles along a scale, **bubble size = third measure**, for financial data or any data with related measured values; **word cloud**.

### 2. Trends
**Purpose:** represent data **along with the time dimension**; track changes over periods of varying duration and scale. They *"rely on direction to show the evolution of consecutive values and might be influenced by different cultural contexts"*. Used for time-based data (revenue by quarter, rainfall per day).
**Types:** **line** — data at regular intervals connected by lines, trends over time and comparison of several data sets; **area (simple)** — like a line chart but the area below the line is filled, showing the relative value each series contributes to the total; **boxplot**; **histogram**.

### 3. Part to whole
**Purpose:** show the **inner subdivision of a value** among different categories or groups. Mostly used for **percentages**, but also for absolute values. Crucially, *"their function does not depend on the graphic shapes used, such as pie, donut, square and so on."*
**Types:** **pie**, **donut**, **bar (stacked)** — proportional contributions within a category, plots the relative value each series contributes to the total; **bullet**; **area (stacked)**; **meter (proportional)**; **gauge**; **tree maps** — part-to-whole among a **large number of categories**, as long as the data is **hierarchical** and **exact comparison is not a primary concern**; **divergent tree maps** — diverging palette, colour progression in either direction from an inflection point (e.g. 0 midway between −10 and +10); **circle packs** — hierarchical visualization equivalent to a treemap or a dendrogram, each node a circle, sub-nodes circles within the parent.

### 4. Correlations
**Purpose:** show the **association between two variables**; the **correlation coefficient** summarises that association. *"Correlation is one of the most widely used tools in statistics."*
**Types:** **scatter** — data points plot two measures anywhere along a scale, **not only at regular tick marks**, used to explore correlations; **heat map** — a two-dimensional visualization in which the individual values contained in a **matrix are represented as colours**, making complex data visible at a glance; **parallel coordinates** — each variable a **vertical axis**, each data element a **series of connected points** across the axes; with **behaviours** such as hover highlighting, the **brush** component (drag along an axis to filter that dimension).

### 5. Relationships and connections
**Purpose:** represent **hierarchies**; explain the role of an element within an ecosystem, or observe the inner nature of a subject in different phases and states of a process. Used for **categorised** data (country of origin of asylum seekers by gender) and **multidimensional** data (active users by testing phase).
**Types:** **alluvial / Sankey diagrams** — a type of **flow diagram** showing two indicators of a dataset and how records distribute among them, highlighting correlations; **network diagrams** — visual representation of **network architecture**, structure mapped with icons and connecting lines, good for showing layout, isolating problems and designing new systems; **tree diagrams**.

### 6. Maps
**Purpose:** *"the easiest and most immediate way to communicate geolocated information"*. They let the user **recognise areas and places**, understand the **geographical context** and identify patterns, all **relying on the position of elements**. Used for **geographical** data (voters by county, average wage by neighbourhood).
**Types:** **choropleth** — shading, colouring or symbol placement within predefined areas to indicate the **average value** of a property in that area; **proportional symbol map** — data-driven symbols overlaid on regions, a **bubble** is the symbol most often used, with **area proportional to value**; **connection map** — points on a map joined by straight or curved lines, good for connections and for routes through a single chain of links; **geospatial distortions** — **density-equalizing cartograms** (the mapping variable replaces land area or distance, so the map distorts in proportion) and the **Dorling cartogram** (avoids geography in favour of a geometric shape, usually circles, representing the unit areas).

**Watch out.** The classic traps: a **bubble chart** belongs to *comparisons* (its size is a third measure), not to *correlations*; a **histogram** is listed under *trends* in L2 (it shows a distribution); **parallel coordinates** are listed under *correlations*; a **tree map** is *part-to-whole*, not *relationships*; **maps** are their own category and are not "just another chart".

---

# Block C — Anatomy, dimensions, data

## 25. Charts anatomy: rectangular charts

**L3's statement.** *"Most data visualizations are rectangular charts, with two dimensions represented on a vertical and a horizontal axis. Rectangular charts are typically constructed with a set of common elements including a legend, axis titles, and navigation tools like a zoom bar and tooltip."*

**The anatomy, part by part.**

**Framing and area**
- **Title** (and subtitle) — what the chart is about
- **Plot area / plotting region** — where the marks live
- **Frame / border**, and **gridlines** or reference lines
- **Caption / source / footnote** — provenance, units, caveats

**Axes (the two dimensions)**
- **Horizontal axis (x)** and **vertical axis (y)**, in L3's wording the two dimensions of the rectangle
- **Axis title** — the variable and its **unit**
- **Scale, tick marks and tick labels**; the **baseline** (the zero point — truncating it distorts comparison)
- **Categories / ordinal positions** along the axis

**Marks and encodings**
- **Data marks** — bars, lines, points, areas; the **visual variables** they carry (length, position, colour, size)
- **Series** — each data series gets its own set of marks

**Helpers**
- **Legend** — maps colour/shape/size back to categories
- **Labels and annotations** — direct labelling, callouts of notable values
- **Navigation tools** — **zoom bar** and **tooltip** (L3 names these explicitly), pan, brush

**Watch out.** If the question asks which elements L3 names as typical for rectangular charts, the answer is **legend, axis titles, and navigation tools such as zoom bar and tooltip**. If it asks for the *general* anatomy, title / axes with titles and scales / plot area / marks / legend / labels and annotations / source all count. Note that a **tooltip is a navigation/interaction element, not a data mark**.

---

## 26. Charts anatomy: circular charts

**L3's statement.** *"Circular charts are primarily pie and donut charts. Other circular layout charts include radar and solar charts."*

**Anatomy of a pie / donut chart.**
- **Circle** representing **100 % (the whole)**, divided into **slices/sectors**
- **Central angle** (and therefore arc length and slice area) **proportional to the category's share**
- **Radius** — for a **donut**, an inner radius creates the **hole**; the hole may host a total, a KPI or a label
- **Labels** — category names, values or percentages, either inside the slices or connected by **leader lines**
- **Legend**, **title**, and often a **colour-coded key** shared with other views
- **Exploded slice** — pulled out to emphasise one category
- Optional **ring depth / multiple rings** in a **sunburst**-like variant to show a second level of hierarchy

**Other circular-layout charts (L3).**
- **Radar (spider) chart** — several **radial axes** for several variables, a **polygon** per record; the **enclosed area** or the distance along each axis encodes the values
- **Solar (sunburst) chart** — concentric rings, each ring a hierarchy level, **angle = share** within the parent; a radial equivalent of a treemap
- Plus the ones met elsewhere in the course: **polar area / rose chart**, **circular/radial parallel coordinates** (L6), the **Time Wheel** (L8, radial axes around a central time axis), the **cycle plot** for cyclic time (L8), and **radial spiral displays** (L5)

**The critical evaluation point (topics 21, 24).** Angle and area are **less accurately judged than position and length** (Cleveland & McGill, cited in L5). So circular charts suit **part-to-whole with few categories and a rough message**, and are poor for **precise comparison of similar values**. This is why L2 says part-to-whole *"function does not depend on the graphic shapes used"* — the same message can be delivered by a stacked bar, which is more accurately read.

**Watch out.** "A pie chart is the most accurate way to compare values" is false. "A donut chart is not a circular chart" is false. "Radar charts are rectangular" is false — L3 lists radar and solar explicitly as **circular layout** charts.

## 27. Dimensions, mapping, axes and coordinate planes

**Three ideas to keep apart.**

**1. Dimensions.** Data has **dimensions** (variables, attributes); the display has **two spatial dimensions** (the plane) plus **non-spatial channels** (colour, size, shape, texture) and **time**. So a chart's job is to fit *m* data dimensions into *fewer* display dimensions — by choosing channels, by faceting (topic 43), or by reducing dimensions (topic 44). L6 makes dimensionality explicit for marks: **0D points, 1D lines, 2D areas, 3D bodies** (L5).

**2. Mapping (visual mapping).** In the visualization pipeline, *visual mapping* is the **transformation operator from analytical abstractions to visual abstractions** (L5): data variables become **marks** whose **visual variables** are set according to the data. L5 reduces design to two questions: **what to map?** (map the most relevant data variables to the most effective visual variables, decided by the task and by perceptual studies) and **how to map?** (make important information **pre-attentively** perceivable).

**3. Axes and coordinate planes.** An axis **defines how a data variable is mapped to display positions** — usually through a scale: data domain → axis range (a coordinate plane). L6 shows that a whole family of techniques shares one design pattern, the **axes-based visualization** family:
- **Axes** — how each variable maps to position (*simple axis, scroll axis, focus+context axis, hierarchical axis*)
- **Axes arrangement** — how the axes are laid out on the display (*parallel coordinates, scatterplot matrix, radial coordinates*)
- **Data drawing** — how tuples are drawn (*open polyline* in parallel coordinates, *closed polyline* in radial coordinates, *dots* in a scatterplot, *connected dots* in a line chart)

L6 notes these are abstractly modelled via **attribute relation graphs of interest (ARGoI)** (Claessen and van Wijk, 2011).

**Coordinate systems met in the course.**
- **Cartesian plane** — the standard x/y rectangular chart (L3); 2D or 3D (x, y, z)
- **Polar coordinates** — angle + radius: pie, donut, radar, sunburst, spiral (L5 spiral display), Time Wheel (L8)
- **World / viewport / screen coordinates (L7)** — three nested spaces: the **world** is where the visualization resides, the **viewport** is the window through which the world is seen, the **screen** is the display part onto which the view is projected; **projection** maps world → screen, **unprojection** maps screen → world, both depending on the viewport
- **Geographic coordinates (L9)** — latitude, longitude, elevation; **cartographic projection** from polar geographic $(\lambda, \varphi)$ to Cartesian display $(x, y)$, which cannot preserve area, shape, direction and distance at once

**Watch out.** "Dimension" in a test question may mean *data dimension* (number of variables) or *display dimension* (2D/3D). A statement like "a 2D chart can show only two data dimensions" is false — colour, size and shape carry more, and faceting adds more still. Also: mapping is **not** the same as **layout** (layout is where things are drawn; mapping is which channel carries which variable).

---

## 28. Data normalization for Data Visualization

**Why.** Colour maps, sizes and axis ranges are bounded; raw values are not. Normalisation brings a data value into a fixed interval — usually $[0, 1]$ — so it can be mapped onto a bounded visual variable.

**The base formula (L5, quoted structure).** Normalise the data value:

$$t = \frac{d_{val} - d_{min}}{d_{max} - d_{min}}$$

Then map the normalised value **linearly** into the visual variable's range $[v_{min}, v_{max}]$:

$$v_{val} = (1 - t)\cdot v_{min} + t\cdot v_{max}$$

**Problems and the standard fixes (L5).** Linear mapping "might not go well with the data's distribution". L5 lists the practical concerns — colour-legend labels that are difficult to interpret, linear mapping that mismatches the distribution, and colour mapping for visual comparison — and their solutions:
- **Value range expansion** — extend/trim the mapped range, make labels nicer (multiples of 2 or powers of 10)
- **Logarithmic mapping** — compress a long right tail:
  $$t = \frac{\log(d_{val} - d_{min})}{\log(d_{max} - d_{min})}$$
- **Box-whisker mapping** — map based on the data distribution's **interquartile range** (IQR), so the bulk of the data gets most of the colour range and outliers are clamped
- **Merging of colour maps** — for comparison across variables (topic 38)

**Other normalisations that may be offered as options.**
- **Min–max scaling** — the L5 formula above, to $[0,1]$
- **Z-score standardisation** — subtract the mean, divide by the standard deviation; centres at 0 with unit variance; good for comparing variables with different units or spreads
- **Binning / segmentation** — convert continuous values into a few classes (L5: *individual values vs classes → continuous vs segmented maps*); this is also what glyph-based visualization requires (L6: reduce value ranges to a low number of distinguishable values)
- **Rank / percentile transform** — uniformise the distribution
- **Aggregation** — pre-aggregate before mapping (sums, means per category)

**Watch out.** Normalisation is **per variable**, and it is **lossy**: after min–max normalisation the absolute values are gone, so an axis label or a legend must state the original range. A very common trap: "logarithmic mapping makes small values invisible" — the opposite is true, it **expands** the small values and compresses the large ones. Also do not confuse **normalisation** (rescaling for display) with **standardisation** (statistical centring/scaling) or with **data cleaning**.

---

## 29. Data and task abstraction

**Status: ⚠ not in the provided slides** (it belongs to the missing Lecture 4). Standard source: Munzner, *Visualization Analysis & Design*, ch. 2–3. Learn the vocabulary — the bank of 100 questions almost certainly uses it.

**The idea.** Before you design anything, you reduce a messy real problem to a **formal pair**: **what** data you have and **why** the user needs it. This is *abstraction*: you drop the domain story (patients, flights, novels) and keep only the **data type** and the **task type**. The payoff is that a solution designed for one domain transfers to another with the same abstraction — and that you can judge a design without knowing the domain.

**"What" — the data abstraction.**
- **Dataset type**: **table** (rows are *items*, columns are *attributes*), **network or tree** (nodes + links, i.e. relations), **field** (a continuous function over a domain — spatial or temporal: scalar, vector, tensor), **geometry** (shape of items in space), plus **clusters, sets, lists**
- **Attribute type**: **categorical (nominal)** — only difference; **ordinal** — difference plus order; **quantitative** — order plus measurable distance. (This is topic 33/34's material.)
- **Attribute metadata**: unique keys, ranges, units, missing values, and whether the attribute is **dependent** (the thing being explained) or **independent**
- **Data ordering and cardinality** — does order matter (ordinal/sequential) or not (categorical); how many distinct values
- **Dimensionality** — univariate, bivariate, multivariate; **temporal** and **spatial** dependencies add $T$ and $S$ to the attribute set $A$ (L8, L9 use exactly this notation: $T \rightarrow A$, $S \rightarrow A$, $S \times T \rightarrow A$)

**"Why" — the task abstraction.** Two components, both formalised in topics 35 and 36:
- **Action** — *what the user does*: discover, present, enjoy / lookup, browse, locate, explore / identify, compare, summarise
- **Target** — *what they are looking for*: trends, outliers, features / one value, distribution, dependency, correlation, similarity

**Why it matters in this course.** L5's answer to "which variables are relevant?" is exactly an abstraction answer: *"Relevant data variables are prescribed by the analysis tasks."* L5's *"We need to design for the data and the task at hand!"* is the same principle. L8 and L9 make the abstraction explicit for time and space with their lists of **analytical questions** (existence, location, interval, pattern, rate of change, sequence, synchronisation; and for graphs, topology/attribute/browsing/overview tasks).

**Watch out.** Abstraction is **not** "simplifying the data" or "throwing away rows" — no data is discarded; only the *description* is generalised. And it is **two-sided**: abstracting the data alone is only half the job, the task must be abstracted too.

---

## 30. 3D Data Visualization: definitions and techniques

**Definition.** 3D data visualization presents data in a **three-dimensional spatial representation** — either because the data itself is three-dimensional (volumes, terrain, molecules, fields) or because the third dimension is used as an **extra encoding channel** (a third attribute, or time).

**The course's position on 2D vs 3D (L5).** All of the following are stated, and the conclusion is deliberately open:
- **2D is arguably more abstract and easier to explore**
- **Human perception is naturally more adept at 3 dimensions**
- **The 3rd dimension can serve as a carrier of additional information**
- **3D can be more difficult to interpret due to projection and perspective distortion**
- **In 3D, occlusion can be more of a problem than in 2D**
- *"There is no definite answer w.r.t. 2D or 3D. Decision must be made carefully on a case-by-case basis."*

**Techniques named across the lectures.**
- **Volume rendering (L1)** — produces a projection of a three-dimensional discrete data set
- **Isosurfaces (L1)** — surfaces through points of equal value, characterising the distribution of that value in space
- **3D terrain rendering and globes (L9)** — represent latitude, longitude **and elevation**; elevation is crucial for some applications such as air traffic
- **Space-time cube (L9)** — two dimensions show space $S$, the third shows time $T$, the attribute is embedded in the cube; represents **quantitative** temporal information, whereas stacking represents qualitative/ordered time
- **Stacking-based 3D visualization (L9)** — ordered time as stacked layers
- **3D layered map of dynamic spatial trees (L9, Hadlak et al. 2010)** — $R$, $S$, $T$: the map is 2D, the tree is nested into map regions, time is stacked 3D layers encoded as coloured spikes
- **Worlds within worlds (L6)** — nested 3D coordinate systems for multivariate data
- **3D surface plots, 3D scatter plots and 3D bars** — the conventional statistical 3D charts (the *Lab work 3* additional materials in this folder are exactly such sketches)
- **3D glyphs** — Chernoff faces, stick figures, ellipsoids for tensor fields (topic 31)

**When 3D earns its place.** Genuinely volumetric data (medical scans, flow fields, geology); a third quantitative variable whose *shape* the reader must see; a spatial arrangement the audience already knows (a globe, a floor plan); and when interactivity (rotation) removes the occlusion problem.

**When it does not.** Small differences that must be read precisely (3D bars are near-useless for this); categorical comparison; print or static media where the reader cannot rotate the scene.

**Watch out.** "3D is always better because reality is 3D" and "3D is always worse because of occlusion" are both wrong — the examinable statement is L5's **case-by-case** one. A second trap: mixing 3D *data* with 3D *display* — data can be 3D and be shown as a 2D projection (a map), and 3D display can be used for 2D data (a 3D pie).

---

## 31. Flow, vector field and tensor field visualization

**Where the course places it.** L1 lists **flow visualization** under **scientific visualization**, together with physical fields (electromagnetic, thermal), astrophysical imaging, chemical and biological imaging. So this topic belongs to **scientific visualization of continuous fields**, not to abstract data visualization.

**The three field kinds — the distinction that is tested.**

| Field | What each point holds | Typical questions | Typical techniques |
|---|---|---|---|
| **Scalar field** | one number | where are the high/low regions? | colour mapping, isosurfaces, contours |
| **Vector field** | a direction **and** a magnitude | where does it flow, how fast, where does it converge? | arrows/glyphs, streamlines, stream surfaces, texture-based methods |
| **Tensor field** | a matrix (multi-directional, anisotropic) | how does the medium deform / diffuse? | ellipsoids, hyperstreamlines, tensor glyphs |

**Flow visualization (vector fields).** The data comes from simulation or measurement (fluid dynamics, wind, ocean currents, blood flow). Standard techniques:
- **Arrow / hedgehog plots and glyphs** — one arrow per sampled point; direction and length encode the vector. Simple but cluttered at high sampling density.
- **Streamlines** — curves everywhere tangent to the field; **stream surfaces**, **stream ribbons**, and **streamlets**
- **Texture-based methods** — **Line Integral Convolution (LIC)**: a noise texture is smeared along the streamlines, giving a dense, continuous impression of the flow
- **Particles and animated tracers** — motion along the field (dynamic, i.e. *map time to time*, L8)
- **Topology-based methods** — critical points (sources, sinks, saddles) and separatrices

**Tensor field visualization.** The canonical application is **diffusion tensor imaging (DT-MRI)** in the brain, where each voxel holds a diffusion tensor. Techniques: **ellipsoid glyphs** (the ellipsoid's axes show the tensor's eigenvectors and eigenvalues), **hyperstreamlines**, tensor lines and decomposition into isotropic/anisotropic parts.

**The trap to be ready for.** The word "flow" appears twice in this course with two meanings: **flow visualization** (physical vector fields, above) and **flow diagram** (Sankey/alluvial, L2 — records distributing between two indicators). They are unrelated; a question pairing "Sankey diagram" with "flow visualisation of vector fields" is mixing them.

**Watch out.** Flow/vector/tensor visualisation is **scientific** visualization: the data is **continuous and spatial**, and the goal is to understand a **physical phenomenon**, not to compare categories. An option describing it as "a method for displaying business KPIs" is wrong.

---

## 32. Scientific, statistical, cognitive and analytical approaches of Data Visualization

Four **lenses** on the same field, distinguished by what they take as given and what they explain.

**1. Scientific approach.** Roots in **scientific visualization** (L1): visualising **physical fields** (electromagnetic, thermal), **flow**, astrophysics, chemistry, biology, and mathematical/economic phenomena. Data is typically **continuous, spatial, from simulation or measurement**, often 3D and volumetric. Techniques: volume rendering, isosurfaces, streamlines (topics 30–31). Emphasis: **fidelity to the physical phenomenon**.

**2. Statistical approach.** Roots in **statistical graphics** and **exploratory data analysis (EDA)**, both named in L1 as areas data visualization deals with. Data is a **sample of observations with variables**; the goal is to reveal **distribution, spread, outliers, correlation and association**. The correlation coefficient is called "one of the most widely used tools in statistics" (L2). Techniques: histogram, boxplot, scatter plot, heat map, parallel coordinates. Emphasis: **honest representation of quantity** — L2's "Consistent" quality (proportions and scale keep the integrity of the data, so that a misrepresentation does not become a misinterpretation of reality).

**3. Cognitive approach.** Roots in **perception and cognition**: how the eye and the brain actually decode marks. Concerns **pre-attentive processing**, accuracy ordering of channels (Cleveland & McGill), colour perception and perceptual colour spaces, the **representation effect** (10–100:1), memory limits (7 ± 2), and the claim that graphics **improve cognition** by enhancing the visual system's ability to see patterns and trends (L3, on infographics). This lens supplies the **quality criteria** of topic 18 — expressiveness, effectiveness, efficiency — and explains why a design decision is good rather than merely fashionable.

**4. Analytical approach.** Roots in **visual analytics** (L1, topic 5): *interactive visual tools for data analysis*, *the ability to think analytically, supported by a graphical interface*. Concerns the **reasoning loop** — hypotheses, verification, comparison, and the human-in-the-loop cycle of L7 (goal → intend → plan → execute → perceive → interpret → evaluate). Emphasis: **support for reasoning**, not just depiction; the output is a *conclusion*, not an image.

**How to answer a matching question.** Assign by the *object of study*: phenomenon → **scientific**; sample and association → **statistical**; perception and memory → **cognitive**; reasoning and decision with a human in the loop → **analytical**.

**Watch out.** These are **approaches/lenses, not chart types**, and they **overlap** — a single dashboard can be statistical in content, cognitive in its design justification and analytical in its use. Do not treat them as mutually exclusive stages.

---

## 33. Qualitative and quantitative data

**The basic split.**
- **Qualitative (categorical, nominal) data** — labels or categories; values differ in **kind**, not amount. Examples: country, sex, colour, diagnosis, type of vehicle. Operations: equality, grouping, counting. *Not* orderable, *not* addable.
- **Quantitative (numeric) data** — numbers with meaning; values differ in **amount**. Examples: revenue, temperature, age, speed, number of employees. Operations: arithmetic, order, difference, ratio.

**The four measurement scales (Stevens) that refine the split.**
1. **Nominal (qualitative)** — categories only: *sex, country*
2. **Ordinal (qualitative, but ordered)** — categories with a meaningful order, unequal intervals: *small/medium/large, Likert scale, "before"*
3. **Interval (quantitative)** — equal intervals, no true zero: *temperature in °C, calendar year*
4. **Ratio (quantitative)** — equal intervals **and** a true zero, so ratios are meaningful: *revenue, weight, duration*

**How the course phrases it.** L5 uses exactly three levels when it asks which visual variables are effective: **nominal, ordinal and quantitative** data, citing Cleveland and McGill (1984) and Heer and Bostock (2010). L8 characterises *time* in a parallel way: **ordinal** ("before"), **discrete** ("2022-03-24") and **continuous** ("1.5878 ms") time.

**A distinction students mix up.** *Discrete vs continuous* is a different axis from *qualitative vs quantitative*: a discrete quantitative variable has countable values (number of children); a continuous one is measurable at arbitrary precision (1.5878 ms). So "qualitative" is not a synonym of "discrete".

**Why it matters for design.** The data type **decides which visual variable is admissible and effective**: a **sequential** colour scheme or a length encoding implies order, so it must not be used for nominal data; nominal data needs **distinct, unordered** colours (L5: up to about **12** clearly differentiable colours, no order implied); quantitative data needs a **continuous or segmented** scale whose perceived differences are proportional to the data differences. This is the content of topics 37–38.

**Watch out.** The ubiquitous trap: **ordinal data is qualitative but ordered** — so "ordinal is a quantitative scale" is false. And "nominal data can be averaged" is false; a mean of country codes is meaningless.

---

## 34. Types of data and data attributes

**Status: ⚠ the vocabulary is from Munzner** (not spelled out in the provided slides, which only use fragments of it). Learn the table below.

**The core vocabulary.**
- **Items** — the individual entities/records being visualised (rows of a table, nodes of a graph, points of a scatter plot)
- **Attributes** — the properties measured on the items (columns of a table); the things that get encoded
- **Links** — relations between items (edges)
- **Positions** — spatial coordinates attached to items
- **Grids** — a regular sampling structure: **uniform** (all cells the same) or **rectilinear** (cells vary in size, e.g. a map of uneven districts)

**Dataset types.**

| Dataset type | Structure | Example | Course anchor |
|---|---|---|---|
| **Table** | items × attributes, flat | a spreadsheet of games with sales | L6 table-based visualization |
| **Network / tree** | items + links | social network; file system | L9 graph data: $G=(V,E)$ |
| **Field** | attribute values over a continuous domain | temperature over a region; flow field | L1 volume rendering, isosurfaces |
| **Geometry** | items with a shape in space | cars with a 3D model | L9 spatial units |
| **Clusters / sets / lists** | grouping without explicit links | clusters from clustering | L8 cluster-based calendar |

**Attribute types — three, and only three.**
- **Categorical (nominal)** — no order
- **Ordinal** — order, unknown/unequal spacing
- **Quantitative** — order plus measurable magnitude (which may be **discrete** or **continuous**)

**Attribute metadata worth naming in an answer.** Unique key / identifier; **range and units**; **missing values**; **dependent vs independent** role; **cardinality** (how many distinct values); whether the attribute is **given** or **derived** (e.g. node degree, edge weight — L9's examples of derived attributes).

**The course's own uses of this vocabulary, which are the safest things to quote.**
- L5: marks of different dimensionality — **0D points, 1D lines, 2D areas, 3D bodies**
- L5: variables are **nominal, ordinal or quantitative**
- L9: graph facets — **plain graphs $(R)$, multivariate $(R+A)$, dynamic $(R+T)$, spatial $(R+S)$, compound $(R+H)$**; and the types **networks, trees, bipartite graphs, hypergraphs, multi-layer graphs**
- L8: temporal data — **non-temporal vs temporal**, **static vs dynamic**; time as **ordinal, discrete, continuous**
- L9: geo-spatial **spatial units** — **points, lines, areas, volumes**
- L6: nesting is *"suitable for nominal and ordinal attributes and discrete attributes with low cardinality"*

**Watch out.** The single most common error is treating "data types" as a list of chart types. Data types describe **the data**, not the picture. The second: "quantitative" is not the same as "continuous" — a count is quantitative and discrete.

# Block D — Task abstraction, encoding, colour

## 35. Actions classification for task abstraction

**Status: ⚠ not in the provided slides** (missing Lecture 4). Standard source: Munzner. This is the **action** half of "why" (topic 29).

**The taxonomy — three kinds of action, each with sub-actions.**

**1. Analyze — high-level consumption of the data.**
- **Discover** — find new knowledge that was not known in advance; no specific target in mind
- **Present** — communicate known knowledge to an audience (a report, a talk, a dashboard for others)
- **Enjoy** — casual, curiosity-driven or entertainment use

**2. Search — where does the user stand relative to the target?** Two binary questions: *is the **target** known?* and *is the **location** of the target known?*

| Action | Target known? | Location known? | Meaning |
|---|---|---|---|
| **Lookup** | yes | yes | find one known item at a known place |
| **Browse** | no | yes | see what is in a known region |
| **Locate** | yes | no | find known items whose place is unknown |
| **Explore** | no | no | open-ended search for the unknown |

**3. Query — how many things must be identified?**
- **Identify** — one specific target (what is the value of this item?)
- **Compare** — a small number of targets (how do these differ?)
- **Summarise** — all of them (what is the overall pattern?)

**How to use it in a question.** The action is decided by **what the user already knows**, not by the chart. "How many games were sold in 2015?" is a lookup (target and location known). "Which genre has the highest sales?" is a compare/identify across a region — the honest test-maker's framing will make the known/unknown status explicit.

**Relation to the rest of the course.** L7's **interaction intents** (Yi et al., 2007 — *mark something as interesting, show me something else, show me a different arrangement, show me a different representation, show me more or less detail, show me something conditionally, show me related things*, plus *let me go back* and *let me change the interface*) are the **interaction-level** counterpart of these high-level actions; and L7's **information-seeking mantra** (overview → zoom/filter → details-on-demand) is a recipe covering **explore → summarise → identify**.

**Watch out.** Do not confuse **action** (the verb: what the user does) with **target** (the noun: what they look for) — topic 36. "Find the highest value" is *locate/identify* (an action) applied to *an extreme value* (a target).

---

## 36. Target classification for task abstraction

**Status: ⚠ not in the provided slides** (missing Lecture 4). Standard source: Munzner. This is the **target** half of "why": the *kind of thing* the user is looking for.

**1. Targets when all the data is in play.**
- **Trends** — a high-level pattern of change, usually over time (a rise, a decline, a season)
- **Outliers** — values that do not fit the pattern
- **Features** — a distinctive structure or shape that the user is looking for (a cluster, a gap, a peak)

**2. Targets when a single attribute is in play.**
- **One value** — a single measurement (including its **extremes**: minimum, maximum)
- **Distribution** — how the values spread: shape, centre, spread, skew, modes
- **Dependency** — whether one variable depends on another, and along which variables
- **Correlation** — a **linear** dependency between two variables
- **Similarity** — which items are alike

**3. Targets for networks.** **Topology** — *paths* (a route between nodes), *connectivity* (is A connected to B?), plus the **structure** targets (clusters/communities, centrality). L9's graph task taxonomy (Lee et al., 2006) splits these into **topology-based** (*find adjacent nodes, find accessible nodes, find the shortest path*), **attribute-based** (*find nodes with a specific attribute value*), **browsing** (*follow a path, return to a previously visited node*) and **overview** (*graph size, number of connected components*) tasks.

**4. Targets for fields.** *Extremes and ranges, shape of the field, frequency/periodicity.*

**Watch out.** These three vocabularies are **not interchangeable** even though they overlap — use the right one for the right family:
- **Munzner** (above): trends / outliers / features, one / distribution / dependency / correlation / similarity
- **MacEachren, used in L8 for temporal data:** *existence of a data element, temporal location, time interval, temporal pattern, rate of change, sequence, synchronisation*
- **Lee et al., used in L9 for graphs:** *topology-based, attribute-based, browsing, overview*

If the question quotes "temporal pattern" or "rate of change", it is using the **L8** list; if it quotes "outliers" or "distribution", it is the **Munzner** list.

---

## 37. Visual encoding principles of Data Visualization

**Fundamental ideas established by the French cartographer Jacques Bertin (1967, 1983) — cited in L5.** Visual representations are composed of:
- **Marks** — *"the basic building blocks of visual representations"*, distinguished by **dimensionality**: **0D points, 1D lines, 2D areas, 3D bodies**
- **Visual variables** — *"the visual appearance of primitives"*; they *"carry the actual information"*, *"can be varied within a reasonable range"*, and *"different variations can be perceived as different"*

**Bertin's visual variables (the standard set).** **Position** (the two spatial coordinates), **size**, **shape/form**, **orientation** (angle), **colour hue**, **colour value** (brightness/lightness), **texture** (pattern/grain). L8 adds the encodings it uses for time — **length, angle and slope, line width, brightness, connection, texture, symbol, size, text label, containment** — and L7 adds **motion/animation**.

**The three principles a question can test.**

**1. What to map (expressiveness and effectiveness).** *"You should map the most relevant data variables to the most effective visual variables"* (L5). Relevant variables are **prescribed by the analysis tasks**; the most effective variables are **data-dependent** and have been established by **perceptual studies** (Cleveland and McGill, 1984; Heer and Bostock, 2010 — both cited in L5). L5 sums the effectiveness for the three data types with three words: **"Proportionate"** (quantitative), **"Order"** (ordinal), **"Distinguish"** (nominal).

**2. How to map.** *"Map the data such that the important information stands out! Ideally, the important information can be perceived pre-attentively"* (L5) — i.e. in the blink of an eye, without full attention.

**3. Don't overdo it.** Multiple visual variables can be combined (topic 42), but L5 warns: *"Important: Don't overdo!"*, with de Saint-Exupéry (1939): *"perfection is finally attained not when there is no longer anything to add, but when there is no longer anything to take away."*

**The redundancy principle.** Encoding the same variable twice in two channels (position **and** colour, e.g. size + colour for node degree — L5's 1-to-n mapping) is **not** a mistake: redundancy makes the important variable easier to see. Encoding *different* variables in conflicting channels is the mistake.

**Watch out.** Marks are **not** visual variables. A bar is a mark; the bar's **length** and **colour** are visual variables. A distractor like "colour and position are marks" is wrong. Also, the number of visual variables is not fixed at seven in this course — the safe answer is Bertin's set plus the extended ones the lectures list.

---

## 38. Colour encoding principles of Data Visualization

**The three general recommendations of L5 (learn them verbatim).**
1. *"Use perceptual color spaces (CIE Lab, HSV, etc.), not technical color spaces (RGB, CMYK)"*
2. *"Use perceptually uniform color maps (perceived color differences are proportional to differences in data), not just some color maps"*
3. *"Use well-established and tested color maps, not just some fancy colors"* — L5 points to **colorbrewer2.org**

**The governing ideal (L5).** *"Ideally, each data value is mapped to a unique identifiable color, though this ideal is limited by output device and human perception."*

**Mapping by data type.**
- **Quantitative** → a **continuous** (or segmented) ordered scale; perceived colour difference must track data difference
- **Ordinal** → an ordered scale with distinguishable steps (lightness steps are the safest)
- **Nominal** → colours from a **qualitative** map; *"colors must be clearly differentiable"*, *"colors must not suggest any order"*, and *"usually possible for up to 12 colors"* (L5). Beyond that: map nominal values to numbers first, giving them a quantitative meaning based on the data distribution (Rosario et al., 2004, cited in L5)

**Mapping by task (L5).** *"Data: Individual values vs. classes → Continuous vs. segmented maps. Task: Identify vs. locate → Uniform vs. highlighting maps."*

**Practical concerns and their solutions (L5).**
| Concern | Solution |
|---|---|
| Colour-legend labels are difficult to interpret | **Value range expansion** — make labels multiples of 2 or powers of 10 |
| Linear mapping does not fit the data's distribution | **Logarithmic mapping**; **box-whisker mapping** (map on the interquartile range) |
| Colour comparison between variables | **Merging of colour maps** |

**The comparison dilemma (L5) — a favourite MCQ.** Separate colour maps per variable give values that are **differentiable but not comparable**; a global colour map gives values that are **comparable but not differentiable** (local variation gets washed out); the better solution is a **dedicated comparison colour map** — merge the maps so that values are **both comparable and differentiable** to a certain degree.

**The design conditions from L3.** Colour is *"one of the most powerful sensory cues"*. Use it to **emphasise the story** (sharp contrast, and *"every color should have a reason for being there"*), to **improve readability and hierarchy** (contrast, readability in low light, avoid unreadable light greys), and to **represent quantity** (sequential or diverging palettes add depth). Maximise **accessibility and harmony**, and keep an eye on **cultural and psychological contexts**. Remember that *"even the absence of color delivers information"*.

**Watch out.** Traps: "RGB is a perceptual colour space" (false — it is a **technical/device** space); "a rainbow/jet colormap is good because it is colourful" (false — it is **not perceptually uniform**, so equal data steps look unequal); "colour hue is the most accurate channel" (false — position and length beat it, topic 21); "more than 12 nominal colours are easy" (false, L5 states the practical limit).

---

## 39. Colour palettes and schemes for Data Visualization

**L3's list of palettes to consider (verbatim).** *"Categorical palettes, Sequential palettes, Alert palette, Gradient use, Color in action."* The palette's purpose is *"to maximize accessibility and harmony within a page"* and to bring *"a unified and recognizable consistency"* to a family of products.

**L5's scheme names (use these for definition questions).**
- **Qualitative (categorical) palette** — for **nominal** data: distinct hues with **no implied order**; up to about **12** usable categories
- **Sequential palette** — for **ordered / quantitative** data: one hue progressing in **lightness and saturation** from low to high; may be **continuous** (a smooth ramp) or **segmented** (a few classes)
- **Diverging palette** — for data with a **meaningful midpoint** (zero, average, a target): two opposing hues diverge from a neutral centre. L2's **divergent tree maps** illustrate it: *"the diverging palette shows color progression in either direction from an inflection point (for example, a 0 value midway between −10 and +10)"*; L6's meteorological pixel example uses *"a diverging color map with only 5 colors"*
- **Alert palette** (L3) — colours reserved for **state and urgency**: thresholds, warnings, alerts, "good/bad"; used sparingly so that the signal is never diluted
- **Gradient use** (L3) — a smooth ramp where the reading is *"more is more"*, typical for area, density and heat maps
- **Categorical** in L3's sense is the same as L5's *qualitative*

**What "scheme" adds beyond "palette".** A **scheme** is the systematic rule that ties colours to meaning in a product family: which hue set covers the categories, which end of the ramp means "high", which colours are reserved for alerts, and how the scheme stays stable across views. That stability is what L3 calls *"unified and recognizable consistency"* and what L2 calls **Consistent** — the same colour must mean the same thing in every view.

**Practical guidance to quote.**
- Categorical = **hue**; sequential = **lightness/saturation of one hue**; diverging = **two hues from a neutral centre**
- Do not use a **sequential** scheme for **nominal** categories (it implies an order that does not exist)
- Do not use **more than one** alert colour, and do not reuse the alert colour for ordinary categories
- Check **accessibility**: colour-blind safety (do not rely on red/green alone), sufficient **contrast** (L3), and readability in low light
- Respect **cultural** colour meanings (L3)

**Watch out.** "A sequential palette is for nominal data" and "a diverging palette suits any quantitative data" are both traps — diverging **requires a meaningful midpoint**. And "alert palette" is not a synonym for "warning labels in the UI"; in the course it is a **colour scheme** for states.

---

## 40. Texture and markers encoding for Data Visualization

**The principle (L3, quoted).** *"Visualizations can be rich and 'colorful,' even in situations when color can't be used. Patterns aren't just a decoration, but become a way to convey information. Use lines with different weights and play with the density of elements."*

So **texture and markers are full encoding channels**, not ornament — the fallback when colour is unavailable (print, monochrome, colour-blind readers, low-quality projectors) and the **redundant** channel that makes a colour encoding robust.

**Texture as a visual variable (Bertin, used in L5/L6).**
- **Pattern/grain** — hatching, dots, lines, cross-hatching, stippling
- **Density of elements** (L3) — how tightly marks are packed
- **Line weight / width** (L3) — thick vs. thin; L8 also lists **line width** as an encoding of time
- **Orientation of the pattern** — the direction of the hatching
- **Brightness / value** — the light–dark dimension, which is the safest monochrome channel (L8 lists brightness and texture among its time encodings)

**Markers (data marks and symbols).**
- **Shape** — circle, square, triangle, diamond; the standard way to distinguish a **small number** of categories without colour (L5's n-to-n example uses **shape** as the fifth channel of a scatter plot)
- **Size** — a quantitative channel, but weakly discriminated (L5's bubble charts: **bubble size = third measure**; L2's proportional symbol maps: **area proportional to value**)
- **Symbol / pictogram** — iconic markers drawn from a vocabulary: L1 lists **pictograms (letters, ideograms, hieroglyphs)**, **logos (symbols, signs)** as visual-communication methods
- **Glyphs** — composite markers encoding several attributes at once: autoglyphs, stick figures, **Chernoff faces** (L6), tensor ellipsoids (topic 31)
- **Containment / enclosure** — using a border or frame around a mark as a channel (L8 lists **containment**)

**Where the course uses them.**
- L3: the whole *"texture and markers"* design component, alongside chart anatomy, colour and interaction
- L5: texture and shape as visual variables in the n-to-n scatter plot; shape is the weakest of the five channels used there
- L6: glyph-based visualization — the entire technique family is about designing a **marker** that carries several attributes; and **pixel-based** visualization is the degenerate case where the "marker" is a single pixel of colour
- L9: **cluster colour** in calendar views; in practice texture is the accessible substitute
- L8: **symbol**, **texture**, **containment** among the encodings of time

**Watch out.** "Texture is decoration and carries no data" is wrong — L3 says explicitly that patterns *"become a way to convey information"*. And beware the distinction between **marker size** and **marker area**: for bubbles, **area** (not diameter) should be proportional to the value, otherwise the apparent magnitudes are exaggerated.

---

## 41. Visual discrimination principles of Data Visualization systems

**The question this topic answers.** *Can the reader tell these two marks apart, and can they do it quickly and correctly?* Discrimination is the precondition of every encoding decision.

**Principles.**

**1. Accuracy ordering of channels (Cleveland & McGill 1984; Heer & Bostock 2010, cited in L5).** Position on a common scale is judged most accurately, then position on non-aligned scales, then **length**, then **angle/slope**, then **area**, then **colour hue** and volume. This single ranking explains most "why is this chart better" questions in the course: bars over pies for comparison, line charts for trends, position over colour for precise values.

**2. Just-noticeable difference and the limits of a channel.** A visual variable is only an encoding channel if *"different variations can be perceived as different"* (L5). There is a practical cap: about **12** clearly differentiable nominal colours (L5); a handful of distinguishable shapes; a limited number of texture patterns. Beyond the cap, distinct values collapse into one perceived class.

**3. Pre-attentive pop-out (L5).** A target that differs in a pre-attentive feature **pops out** regardless of the number of distractors — it is found instantly. A target that differs only in a **conjunction** of features (e.g. a red circle among red squares and green circles) does **not** pop out and requires serial search. Design rule: encode the important distinction in **one** pre-attentive channel.

**4. Contrast and context effects.**
- **Colour contrast effect (L6)** — *"single pixel colors are difficult to discern"*; the surrounding colour changes the perceived colour, so *"choose color scale with well-distinguishable colors"*
- **Readability in low light (L3)** — light greys and low contrast survive on a bright monitor and fail on a projector
- **Small multiples of the same channel** stay comparable only if the scales match

**5. The sine illusion (L8).** Band **thickness encoded along the y-axis is perceived perpendicular to the band's direction**, so a stream graph misrepresents values where the band is steep. Fixes: reorder bands, adjust the baseline. The general lesson: **perceived** magnitude is not always the **encoded** magnitude.

**6. Over-plotting and occlusion (L6, L9).** In dense regions the reader cannot tell how many marks coincide: *"unclear how many data tuples are represented by a dot"*. Fixes: aggregation (hexagonal binning), splatter plots with contours and density gradients, transparency, sampling, small multiples, filtering.

**7. Gestalt grouping (⚠ standard perceptual psychology, not spelled out in the slides, but the basis of "does this read as one thing or several").** Proximity, similarity, continuity, closure, connectedness, common fate. Practical use: **proximity and similarity create the grouping the reader will see**, whether or not it is the grouping the data has; enclosure (a frame or a background tint) is the strongest grouping cue.

**8. Separability vs integrality (standard).** Some channel pairs are perceived **separately** (position + colour) and can encode two variables independently; others are **integral** (width + height of a rectangle read as one area), so combining them destroys the individual readings.

**Watch out.** "Colour is the best channel to discriminate fine differences" is false (accuracy ranking, above). "More than 12 colours are fine if you add a legend" is false — discrimination, not labelling, is the limit. And a legend does **not** fix a chart whose channels are not discriminable.

---

## 42. Mapping the data with all non-spatial channels

**What "non-spatial channels" means.** Besides **position** (x, y — and z in 3D), the marks can carry information in channels that do not consume the plane: **colour (hue, saturation, brightness/value), size, shape, orientation/angle, length, texture, line width, motion/animation, transparency, containment** (L5, L8). These are what make a 2D chart able to show more than two variables.

**The two mapping patterns (L5, an explicit part of the lecture).**
- **1-to-n mapping** — *"1 data value mapped to n visual variables"*. Purpose: make the representation **more effective and efficient** (the data is easier to see). Example: map node degree to **both size and colour**; or **two-tone colouring** (Saito et al., 2005) — colour gives a quick rough estimate, while the **proportion of the two colours (length)** allows reading the precise value, so *"values can be quickly estimated and precisely read"* with **little display space**
- **n-to-n mapping** — *"n data values mapped to n visual variables"*. Purpose: make the representation **more expressive** — show more data. Example (L5): a **scatter plot encoding five variables** — 2 variables in **position**, 1 in **size**, 1 in **colour**, 1 in **shape**

**The limits.**
- **"Don't overdo!"** (L5, twice) — every added channel costs discriminability; the de Saint-Exupéry quote applies
- Channels differ in **accuracy** (topic 41): use the accurate channels (position, length) for the variables the task cares about, and the weaker channels (colour, shape) for the supporting ones
- Some channels are **learned conventions**, not innate (an option claiming shape is as accurate as position is wrong)

**The specific channel lists to be able to reproduce.**
- **L5 (marks and visual variables):** position, size, shape, colour hue, colour value/brightness, orientation, texture — plus line width
- **L8 (encodings of time, useful as a general channel list):** *position, length, angle and slope, line width, brightness, connection, texture, symbol, size, text label, containment*
- **L6 (channels used in practice):** colour (continuous and segmented), bars, two-tone colouring, size, shape, glyph design, pixel colour
- **L3 (design-level):** colour, texture and markers, motion

**Guideline for a question asking "which channel should carry this variable".** Match the channel to the **data type** (L5's *"Proportionate"* for quantitative — size, length, position; *"Order"* for ordinal — lightness, size gradation; *"Distinguish"* for nominal — hue, shape, texture), and match it to the **task's precision requirement**.

**Watch out.** "A 2D chart shows only two variables" is false — n-to-n mapping is exactly how a scatter plot shows five. "Using two channels for the same variable is redundant and therefore bad" is false — that redundancy is the recommended 1-to-n mapping. And **position is a channel too** — it is simply the *spatial* one, so do not list it under "non-spatial channels".

# Block E — Systems, process, advanced data

## 43. Facet, multi-view and dashboards for Data Visualization systems

**Why multiple views at all (L5).** *"To understand complex data, we often need multiple views, each concentrating on different aspects of the data."*

**Faceting (small multiples).** One chart repeated over the values of a third variable — a grid of panels sharing the same axes and scales so that they can be compared. It is the cheapest way to add a dimension without losing readability, and it is the visual counterpart of dimension reduction by conditioning. (L3's *chart anatomy* + L5's *"presenting multiple views"* are its design basis; the term *small multiples* is Tufte's, ⚠ not in the slides.)

**The three presentation questions of L5 — learn the answers as the examinable structure.**

**1. Present in 2D or 3D?** (topic 30) 2D is more abstract and easier to explore; 3D can carry information but suffers projection distortion and occlusion; **no definite answer — decide case by case**.

**2. Present all data or the data of interest?** Two competing communicative goals — *convey an overall picture* and *provide details where necessary* — which conflict more and more as the data grows. Two fundamental strategies:
- **Overview + detail** — *"show two separate views"*: an **overview** with all data at reduced detail and a **detail view** with the selected data at full detail
- **Focus + context** — *"smoothly embed in a single view"*: the **focus** (selected data, full detail) and the **context** (all data, reduced detail) live in the *same* view. The canonical implementation is **fisheye distortion** (Sarkar and Brown, 1994): points close to the focus are pushed away from it by a parametric mapping of the current distance $d$ to a new distance $d'$, with a **magnification factor $m$** deciding how far they are pushed, affecting only points with $d < d_{max}$:
  $$d' = d_{max}\cdot\frac{(m+1)\cdot \frac{d}{d_{max}}}{m\cdot\frac{d}{d_{max}} + 1}$$

**3. Present multiple views in space or in time?**
- **In space — side by side.** Arrangement can be **fixed** (expert-designed for efficiency: no user effort, no flexibility), **free** (users arrange views freely: costly to set up, full flexibility) or **constrained** (users refine a predefined arrangement within reasonable bounds — the compromise, with useful constraints such as an overlap-free partition and preserved aspect ratios)
- **In time — one after the other.** **Slide show** (slow progression of views) versus **animation** (many views per time unit)
- **Pros and cons (L5).** *"Spatial arrangement allows for detailed comparison; temporal sequence is suited to represent development over time; animations can be difficult to follow (need careful design and interactive control)."*

**Linking the views.** Multiple views *"should not be regarded in isolation. They need to be linked so that the information contained in individual views can be integrated into a coherent image of the data as a whole"* (Buja et al., 1991, quoted in L7). The mechanism is **brushing & linking** (Becker & Cleveland, 1987; Buja et al., 1991): *"selection in one view automatically propagated to all other views"*. L6 gives the same advice for a **scatterplot matrix (SPLOM)** — brushing & linking is what traces individual data elements across the plots.

**Composition strategies for multiple facets (L9).** *"Temporal composition: show one data facet after the other. Spatial composition: show spatial arrangement of multiple facets"* — and spatial composition has three forms: **juxtaposition** (side by side), **superposition** (layered on top of each other) and **nesting** (one inside another, e.g. a graph nested into map regions).

**Dashboards (⚠ the term is not defined in the slides; it is the practical endpoint of this topic).** A **single screen** that combines several coordinated views of the same data for **monitoring at a glance**: KPI cards, a few charts, consistent colour scheme, minimal interaction beyond filtering, and a fixed layout. Distinguish it from an *exploratory* multi-view tool: a dashboard answers *"is everything alright right now?"*, an analysis tool answers *"what is going on?"*. Design requirements follow from L2: **Understandable** (at a glance), **Essential** (hierarchy), **Consistent** (same colour = same meaning), **Contextual** (the viewer is a manager on a large screen).

**Watch out.** **Overview + detail** (two views) is *not* **focus + context** (one view with distortion) — the distinction is explicitly drawn in L5. And **faceting** is not the same as **nesting**: facets are parallel panels, nesting is one view inside another.

---

## 44. Dimensions reducing principles of Data Visualization

**The problem.** Data has more attributes than the display has dimensions, and the reader can hold only a few things in mind at once. Reducing dimensionality is a **design** decision, and there are four families of it.

**1. Visual reduction — show fewer dimensions per view, but several views.**
- **Faceting / small multiples** (topic 43) — condition on a variable instead of encoding it
- **Overview + detail and focus + context** — reduce detail, not variables
- **Matrix reordering (L9)** — the *ordering* of rows and columns changes which patterns are visible; L9 shows a graph matrix *"ordered by name, by frequency, by cluster"* and stresses that *"ordering of rows and columns affects visibility of patterns"*
- **Nesting (L6)** — *"visualize multivariate relationships by visually nesting subsets of data attributes"*; suitable for **nominal and ordinal attributes and discrete attributes with low cardinality**; three steps — *define attribute subsets, define nesting order, embed subsets within subsets*; the technique depends on the subset size: $s=1$ → **mosaic plot**, $s=2$ → **dimensional stacking**, $s=3$ → **worlds within worlds**
- **Aggregation / binning** — collapse many values into few classes (L5's *continuous vs segmented* maps; L6's requirement to reduce value ranges to a low number of distinguishable values for glyphs)

**2. Statistical reduction — build new, fewer variables.**
- **Principal Component Analysis (PCA)** — linear projection onto the directions of maximum variance
- **Multidimensional scaling (MDS)** — a 2D layout that preserves pairwise distances
- **t-SNE / UMAP** — non-linear neighbour-preserving embeddings for high-dimensional points
- **Self-organising maps (SOM)** — a grid of prototype vectors
- **Feature selection / feature extraction** — keep or combine the informative attributes
These are standard remedies (⚠ not in the provided slides). Use them when the data has dozens of attributes and the task is *similarity* or *structure*.

**3. Structural reduction — cluster first, plot the clusters.**
- **Hierarchical clustering** — L8 spells out the algorithm for clustering daily curves: *"1. compute similarity of plots (different similarity metrics possible); 2. merge the two most similar plots to a new cluster with its own representative plot; 3. continue until the hierarchy is complete"* — then colour-code by cluster affiliation. The same recipe works on any multivariate records.
- **k-means, community detection** — for clusters and communities (L9 lists clusters and communities among the relevant graph data objects)

**4. Perceptual reduction — reduce what the reader must discriminate.**
- Encode the important variable in the **accurate** channels and the rest redundantly (topics 41–42)
- Keep to the **channel capacity** — about **12** nominal colours (L5), a handful of shapes
- Apply the *less is more* rule: L5's *"Don't overdo!"*, de Saint-Exupéry's *"no longer anything to take away"*

**The principle to state in an answer.** Reducing dimensions **trades detail for comprehensibility** — the lost dimensions are not shown, so the choice of *what* to drop must follow the **task** (topic 29), not the data's convenience.

**Watch out.** "Dimension reduction" in a visualization exam usually means **design-level** reduction (faceting, nesting, aggregation), not PCA. An option that says dimension reduction "always means applying PCA" is too narrow. Conversely, "you can show any number of dimensions in one 2D chart" contradicts the channel-capacity limits.

---

## 45. Method validation in Data Visualization systems

**What the question is about.** How do we know that a visualization or an interaction method **works**? Validation is empirical: the design claim (*"this is easier to read"*) must be tested against a measurable criterion.

**The evidence the course cites (L5).** The effectiveness of visual variables is **"data-dependent and has been found via perceptual studies"** — explicitly **Cleveland and McGill (1984)** and **Heer and Bostock (2010)** for how accurately people read different encodings. The **representation effect** (Hanrahan, 2009: human performance varies **10–100:1** across representations) is the empirical justification for caring about validation at all. *That* is method validation in the course's own terms: perceptual experiments producing a ranking that designers then apply.

**The standard validation methods (⚠ the general framework is not in the provided slides).**
- **Controlled experiment / user study** — participants, tasks, conditions, **measures**: completion **time**, **error rate / accuracy**, and qualitative **insight** measures; hypothesis testing with significance
- **Case study** — a real analyst on a real dataset; validity comes from the domain, not from \(n\)
- **Field study / deployment** — the tool in real work over time (log analysis, interviews)
- **Usability testing / heuristic evaluation** — against the L7 golden rules
- **Eye tracking, interaction logs** — process measures: where do people look, what do they click
- **Benchmark and task suites** — standard datasets and tasks so results are comparable
- **Replication** — the same study redone with other data or users

**Threats to validity worth naming.** Too few participants; tasks that do not match the real task; learning effects (order); an unrepresentative dataset; the experimenter's own tool compared against a strawman; **Hawthorne effects**; measuring preference instead of performance.

**Where the course touches evaluation indirectly.**
- L7 evaluates **interaction** by its **costs** (physical and mental; the gulfs of execution and evaluation) — a design claim about interaction is validated by measuring those costs
- L7's **golden rules** (8 items) are a checklist for evaluating an interactive system
- L2's standards — **Consistent**: proportions and scale must keep the **integrity of the data**, so *"a misrepresentation of data could lead to a misinterpretation of reality"*; verifying this is a validation step in itself
- L8 and L9 present **pros and cons tables** for each technique and its *"Think about"* prompts — comparing techniques against the task is the qualitative form of validation

**Watch out.** Validation is **not** "does it look nice", not "does the code run", and not "did the client like it". A correct option will name a **measurable criterion** (time, accuracy, insight) and a **comparison** (against another design, a baseline, or a task requirement).

---

## 46. Data Visualization process steps

**The version the slides support.**

**L2's process.** *Data → (choose table or chart) → chart category by goal (comparison, trend, part-to-whole, correlation, relationships, map) → chart type → design (chart anatomy, colour, interaction, motion).* In substance: understand the data, decide the representation, then design the details.

**L5's pipeline (the most formal version in the course).**
1. **Data** — the raw source
2. **Analytical abstraction** — the data model the analysis works with (variables, types, tasks)
3. **Visual abstraction** — marks and visual variables; this step is the **"visual mapping" transformation operator**
4. **Views** — the marks are compiled into views (*"visual encoding is concerned with generating marks and assigning their visual appearance and compiling them to views"*)
5. **Presentation** — *"presenting marks and views to users"*
6. **Interaction** — the user acts on the views; the loop repeats

**L7's human-in-the-loop framing.** A *clear* problem with a computable answer needs **computation**; an *ill-defined* problem needs **visualization**; if one picture is not enough, add **interaction**. The user's own cycle is **Norman's action cycle**: *goal → intend → plan → execute → perceive → interpret → evaluate* (and repeat). L7 notes the loop *"usually runs many times due to the dynamically changing interests of users"*.

**The extended pipeline (⚠ standard, Munzner's "nested model").** Often offered as the complete answer:
1. **Domain situation** — understand the users, their questions and their data
2. **Data and task abstraction** — topics 29, 35, 36
3. **Visual encoding and interaction design** — topics 37–43
4. **Algorithm / implementation** — layout, rendering, picking
5. **Validation** — topic 45
The label "nested" matters: a problem at level 1 cannot be fixed by a better algorithm at level 4.

**The equally common four-step rendering pipeline (also standard).** *Acquire → transform/filter (clean, aggregate, normalise) → map (data variables to visual variables) → render.*

**Watch out.** The process is **iterative**, not a waterfall: L3 and L7 both stress the reconstruction loop. A distractor that presents the steps as strictly one-pass and final is wrong. Another: **the data/task abstraction comes before any chart choice** — an option that starts the process with "choose the chart type" is missing the first step.

---

## 47. Components of a good Data Visualization application

**Component 1 — Data quality and honest encoding.** The application must not distort: L2's **Consistent** quality — *"each visual representation should correspond to the relative numerical quantity, and proportions and scale of the elements should keep the integrity of the data"*, because *"a misrepresentation of data could lead to a misinterpretation of reality."* Practical checks: baseline at zero for bars, area (not diameter) for bubbles, perceptually uniform colour maps (topic 38).

**Component 2 — The quality criteria of the representation (L5).** **Expressiveness** (all and only the relevant data), **effectiveness** (read correctly by human perception), **efficiency** (read quickly). L5's *representation effect* explains why: performance varies **10–100:1** across representations (Hanrahan, 2009).

**Component 3 — The four design components (L3).** *"Chart anatomy, colour, interaction, motion"* — the components that make a visualization *"distinctive as products"* and that *"together all contribute to a functional and effective representation of data."*

**Component 4 — The five qualities of the product (L2).** **Understandable** (a message at a glance), **Essential** (structure, contrast, rhythm, hierarchy), **Impactful** (a clear system of filters, functions and well-known interaction patterns; unmistakable **affordance**), **Consistent** (see component 1), **Contextual** (crafted for the audience's environment and constraints).

**Component 5 — Good interaction design (L7).**
- **Directness** — minimum **conceptual, spatial and temporal separation** between the user's action and the system's response (direct manipulation: continuous objects and metaphors, physical actions instead of syntax, rapid incremental reversible actions with immediately visible effect — Shneiderman, 1983)
- **Low interaction cost** — physical and mental, and the **gulfs of execution and evaluation** narrowed
- **The eight golden rules** (consistency, universal usability, informative feedback, dialogs with closure, error prevention, easy reversal, internal locus of control, reduce short-term memory load to 7 ± 2)
- **Fluid interaction** (Elmqvist et al., 2011) — promote flow, support direct manipulation: *"visual analytics tools must support the fluent and flexible use of visualizations at rates resonant with the pace of human thought"* (Heer & Shneiderman, 2012)

**Component 6 — The exploratory workflow (L7, Shneiderman 1996).** *"Overview first, zoom and filter, then details-on-demand."* The mandatory path from the big picture to a single record and back.

**Component 7 — Accessibility and context fit.** Contrast and low-light readability (L3), colour-blind-safe encodings (topics 38–40), cultural colour meanings, and device/screen constraints (L2's **Contextual**).

**Watch out.** "A good visualization is a beautiful one" is a distractor — beauty is not in L2's five qualities, and L5's three criteria are about **information**, not aesthetics. Equally, "a good visualization shows all the data in all detail" contradicts the **Essential** quality and the *less is more* principle.

---

## 48. Motion design and animation principles for Data Visualization applications

**Motion (L3).** *"Motion is a powerful tool in designing and building communication and user experience."* Rules:
- *"Consider the entrance and exit motions to enhance the visual hierarchy of elements, orientation of axes and the data displayed"* — motion used to establish *where things came from*
- *"Be careful not to communicate contradicting information with different transitions"* — one state change should have one consistent transition vocabulary

**Animation (L3).** *"Animation is a powerful communication tool. It can bring our work to life, guide viewers through complicated problems, tell meaningful stories and help make progress — from here to there, now to next, start to finish."* The design questions are **approach**, **productive and expressive** use, and **applications**.

**The two fundamentally different uses — do not confuse them.**
1. **Animation as a representation of data**: L8's **dynamic strategy**, *"map time to time"* — *"the visual representation changes dynamically, for each time primitive in the data a separate image is shown."* Pros: focus on **process**, general overview, dynamics well represented. Cons: **requires time to consume**, cognitive effort, and L5's warning that *"animations can be difficult to follow (need careful design and interactive control)"*
2. **Animation as feedback and transition**: L7's **animated feedback** — *"smoothly transition between old state and new state"*, in contrast to **static feedback** which *"immediately replace[s] old state with new state"*. Static attracts attention but makes change hard to comprehend; animation helps comprehension but *"takes time, which delays the action cycle"*

**Animated viewport transitions (L7).**
- **Naïve approach** — a default timed animation interpolating between the current and the new viewport, possibly with easing. Drawbacks: it ignores the distinct meanings of viewport **size (scale)** and viewport **position**, and ignores the **distance** covered
- **Better approach** — dedicated smooth and efficient viewport animation (**van Wijk & Nuij, 2004**), which does three things — **zoom out from the current viewport, pan toward the new viewport, zoom in on the new viewport** — *"smoothly intertwined"* instead of sequentially, with the duration determined by the interpolation curve's length
- Why it matters: *"animated feedback would be helpful"* for large viewport changes, precisely because the reader must not lose their place

**Motion as an encoding channel (L5/L7).** Motion/animation is one more channel in the encoding toolkit, and the *"common fate"* of moving elements is a strong grouping cue. It is also the enabler of the whole interaction loop.

**Design principles to state in an answer.**
- Motion must have a **purpose** — reveal structure, preserve object constancy, orient the reader, show state change
- Keep it **short** and **interruptible** (the action cycle is blocked while it plays)
- Be **consistent** — the same transition type for the same kind of change
- Respect **accessibility** (motion sensitivity) and never let animation **carry information alone**
- Motion does not replace static reading: L8's static strategy (map time to space) wins when several points in time must be compared directly

**Watch out.** "Animation is always better than a static chart for time series" is wrong — L8 lists the static pros (**focus on state, details visible, direct comparison of several points in time**) and the dynamic cons (**requires time, cognitive effort**). The correct answer is again task-dependent.

---

## 49. Networks visualization: definitions, types and methods

**Definition (L9).** Graph visualization is concerned with *"showing structural relationships $R$, representing data attributes $A$ associated with $R$, and indicating potential dependencies on time $T$ and space $S$."*

**Graph data (L9).** $G = (V, E)$ — a set of **vertices** $V$ (entities) and a set of **edges** $E$ (relations): **directed pairs** $(u, v) \in E$ or **undirected tuples** $\{u, v\} \in E$, plus **derived or associated data attributes**. Storage forms: **set representation, adjacency list, adjacency matrix, incidence matrix**.

**Types of graphs (L9).**
- **Networks** — *"no particular constraints for nodes and edges"* (social, computer, transportation networks)
- **Trees** — *"connected, acyclic graph of parent-child relations"*, a **designated root node**, **leaf nodes with no outgoing edges** (file systems, organisational hierarchies)
- **Bipartite graphs** — two distinct subsets of nodes, edges only **between** the subsets
- **Hypergraphs** — edges between **more than two** nodes
- **Multi-layer graphs** — nodes and edges exist on **different layers**

**Facets (L9).** **Plain graphs $(R)$** — structure only; **multivariate $(R+A)$** — nodes and edges carry attributes (node degree, edge weight); **dynamic $(R+T)$** — nodes and edges can continue to exist, leave or enter; **spatial $(R+S)$** — associated with coordinates, which may prescribe layout and edge routes (flights between airports, road networks); **compound $(R+H)$** — nodes and edges partitioned into groups, structured in a nesting hierarchy $H$, groups expandable/collapsible.

**Analytical questions (L9).** Relevant data objects: **nodes** (degree, centrality), **edges** (directedness, weight, centrality), **paths** (length, costs), **graphs and subgraphs**, **connected components** (a path exists between any two nodes), **clusters/communities** (e.g. **cliques** = fully connected subgraphs), groups with similar properties. Example questions: who is connected to whom; is there a connection between two entities; are there community structures; who is the central player; are there critical connections. Task taxonomy (Lee et al., 2006): **topology-based**, **attribute-based**, **browsing**, **overview**.

**The four fundamental visual designs (L9) — the spine of this topic.**
1. **Node-link representations** — nodes as dots / size-varying colour-coded circles / **glyphs**; edges as **straight lines, curves, orthogonal paths, or bundled**. Layout: **fixed** (positions predefined, e.g. flight routes), **stylised** (positions confined to a scheme — circle, region; e.g. fisheye treeview, magic eye view), **free** (e.g. **force-directed**). Force-directed algorithm: initialise positions → compute forces → accelerations → velocities → positions → repeat until a stop criterion; complexity **$O(n^2)$ naïve, $O(n\log n)$ with Barnes–Hut**; variants: Eades, Fruchterman & Reingold, Kamada & Kawai, ForceAtlas/ForceAtlas2, Yifan Hu multi-level; Gephi implements several. **Aesthetics criteria** (Bennett et al., 2007): **node metrics** (cluster similar nodes, distribute evenly, keep nodes off edges), **edge metrics** (minimise crossings, uniform/minimal length, minimise bends), **overall layout metrics** (consistent flow direction, correct aspect ratio, minimal area, symmetry) — *"partially conflicting"*, so *"no silver-bullet solution"*. **Advantages:** good overview of structure, all elements explicit, generally applicable. **Disadvantages:** complex layout computation, numeric (in)stability, **"hairball" for large graphs**.
2. **Matrix representations** — rows and columns are nodes, cells visualise edges; edge attributes by colour-coding or embedded mini-glyphs. **Ordering of rows and columns affects visibility of patterns** (ordered by name / frequency / cluster). **Advantages:** focus on edges, **no layout computation**. **Disadvantages:** **quadratic space**, **intricate ordering problem**.
3. **Implicit representations** — edges are **not drawn**; they are encoded by **relative position**: **inclusion** (children inside parent), **overlap** (children overlap parent), **adjacency** (children adjacent to parent). Work only for graphs with regularities — *"hardly applicable to general graphs"*, *"well suited for trees with regular parent-child relationships"*. Examples: **treemap, information pyramids, 3D sunburst**.
4. **Hybrid representations** — combine the above to exploit each one's advantage: **sparse subgraphs as node-link, dense subgraphs as matrices, tree-like substructures as implicit**. Example: **NodeTrix** (Henry et al., 2007; Archambault et al., 2009) — *"each feature is drawn with an algorithm tuned for its topology"*, with **dynamic transformation** between node-link and matrix.

**Multi-faceted graphs (L9).** A **two-step design process**: *"1. decide the primary facet whose depiction governs the overall visualization; 2. incorporate additional facets into the based representation."* So: **topology-driven layout** ($R$ primary, $A$ secondary — nodes positioned by structure, attributes by colour/size/width) versus **attribute-driven layout** ($A$ primary, $R$ secondary — nodes positioned by attribute values, e.g. a scatter plot, edges drawn as links). Composition strategies: **temporal** (one facet after another) and **spatial** — **juxtaposition, superposition, nesting**.

**Watch out.** "A tree is a network with cycles" is false — a tree is **connected and acyclic**. "Matrix representations need a graph layout algorithm" is false — that is their main advantage. "Force-directed layout is $O(n\log n)$" needs the Barnes–Hut qualifier; the **naïve** version is $O(n^2)$. And *"hairball"* is the named failure mode of **node-link**, not of matrices.

---

## 50. Spatial Data Visualization: definitions, types and methods

**Definition (L9).** Visualization of geo-spatial data: *"space is vitally important for understanding many phenomena"*; many analyses ask *"How do data attributes behave in space: $S \rightarrow A$?"*. To do it properly you must know **the characteristics of space and geo-spatial data**, the **analytical questions**, and the **techniques** that take the specifics of space into account.

**Geographic space, characterised by (L9).**
- **Dimensionality** — **latitude** (90° north pole, 0° equator, −90° south pole), **longitude** (0° Greenwich, positive eastward, negative westward), **elevation** (above sea level). Latitude + longitude often suffice (weather data); elevation is crucial for some applications (air traffic)
- **Scale** — space is **continuous and infinite with respect to resolution**, but data collection and analysis are based on **discrete spatial units**; **single scale** (simple points) or **multiple scales** (hierarchical administrative partitions: federal state, districts, zip-code regions); phenomena may be observable at different scales, and *"finding the right scale can be part of the data analysis"*

**Spatial units (L9).** **Points** (weather data), **lines** (traffic data), **areas** (census data), **volumes** (hurricane data). *"According to the first law of geography, geo-spatial data are usually valid in a local scope around spatial units."*

**Analytical questions (L9).** Where are data values located in space? What values are present in a certain region? How are data values distributed in space? Do patterns re-occur spatially?

**Representing geo-space.**
- As a **map** — *"cartography is the science of making and using maps"*; map data formats **Geo-JSON** and **Topo-JSON**
- **2D maps** (latitude + longitude) or **3D terrain rendering and globes** (latitude + longitude + elevation)
- **Cartographic projection** — polar geographic coordinates $(\lambda, \varphi)$ must be projected to Cartesian display $(x, y)$; the Earth's properties to preserve are **area, shape, direction, distance**, and *"because there is no optimal solution, different cartographic projections make different compromises"* — e.g. **Mercator, Equirectangular, Natural Earth, Myriahedral projections** (van Wijk, 2008)
- **Cartographic generalisation** — *"abstract spatial information at a high level of detail to information that can be rendered on a map at a lower level of detail"*, with operators such as **filtering out smaller objects, simplifying geometries, aggregation** — this is how the representation becomes **scalable**

**Representing data in geo-space: two questions (L9).**
1. **How to combine $S$ and $A$?** — **direct** visualization (*"embed A directly in S"*: univariate choropleth maps, multivariate glyphs on maps) or **indirect** (*"show A and S in distinct, but visually linked views"*: interactive highlighting, probes)
2. **Draw $S$ and $A$ in 2D or 3D?** — *"technically, four different combinations possible"*, illustrated by: **$S$ 3D terrain + $A$ 2D colour-coded texture**, and **$S$ 3D terrain + $A$ 3D colour-coded trajectory**

**Spatio-temporal data (L9).** Now we seek $S \times T \rightarrow A$, *"because T and S and A must be analyzed simultaneously"*.
- **2D approaches** — visualise $S$ and $A$ on a map, and handle $T$ either by **display time** (**dynamic time-to-time mapping**: an animated map) or by **display space** (**miniature maps**: multiple small maps)
- **3D approaches** — integrate $S$, $T$ and $A$ directly, using the 3rd dimension for **stacking** or for **mapping time**:
  - **Stacking-based visualization** — stacks represent **ordered (qualitative)** temporal information
  - **Space-time cube** — two dimensions show **space**, the third shows **time**, the attribute is embedded in the cube; this represents **quantitative** temporal information
- **The motivating problem.** Standard visualisation of movement trajectories is **coloured lines on a 2D map**, which suffers **over-plotting of trajectories** and makes **time hardly visible**

**The map types named in L2** (part-to-whole and correlation of geography): **choropleth** (average value per predefined area via shading/colouring/symbols), **proportional symbol map** (data-driven symbols, bubble **area proportional to value**), **connection map** (points joined by lines; routes), **density-equalising cartogram** (the mapping variable replaces land area, distorting the map), **Dorling cartogram** (geography dropped for a geometric shape, usually circles).

**Watch out.** Three traps: (1) "$S$ and $T$ can be visualised independently and then combined" — no, spatio-temporal data requires them **simultaneously**. (2) "A map projection preserves all properties" — impossible; each projection preserves some and compromises others. (3) "Stacking represents quantitative time" — no, stacking gives **ordered/qualitative** time; the **space-time cube** is the quantitative answer.

---

# Last-hour recap

## The distinctions that decide most questions

| Pair | The difference |
|---|---|
| **Data visualization vs Information visualization** | DV is the umbrella; InfoVis is presentation of **numerical and textual** information as diagrams, maps, linear/non-linear stories |
| **Information visualization vs Infographics** | InfoVis is an analytic instrument; infographics target **mass communication** with **fewer assumptions about the reader's knowledge** |
| **Data / Information / Knowledge visualization** | Values → abstract information → **concepts and their relations** (mind maps, semantic networks) |
| **Scientific visualization vs Data visualization** | Physical phenomena and fields (volume rendering, isosurfaces, flow) vs abstract data |
| **Visual analytics vs Data visualization** | Visual analytics adds **interactive visual tools for analysis** and **analytical thinking supported by a graphical interface** |
| **Analytical design vs Visual analytics** | Analytical design is a **1920s industrial-design term**: content design, **separation of content and its registration** |
| **Communication design vs Visual communication** | A **functional area of design** vs a **type of communication** relying on vision |
| **Design object categories vs Design elements** | Image, Function, Morphology, Technological form, Aesthetic value **vs** Concept, Composition, Form, Performance, Content connection, Scale, Environment |
| **Overview + detail vs Focus + context** | **Two separate views** vs **one view with distortion** (fisheye) |
| **Filtering vs Zooming** | Filtering shows the relevant data with the **regular** encoding; zooming shows it with a **special** encoding that uses the space freed by the dropped data |
| **Static vs Dynamic temporal visualization** | Map **time to space** (one image, comparison of moments) vs map **time to time** (animation, process) |
| **Stacking vs Space-time cube** | Stacking = **ordered/qualitative** time; cube = **quantitative** time |
| **Node-link vs Matrix** | Structure overview, all elements explicit, hairball at scale **vs** focus on edges, no layout, quadratic space, ordering problem |
| **Table vs Chart** | Exact values and many attributes **vs** pattern at a glance |
| **Action vs Target** | The **verb** (discover, locate, compare) **vs** the **noun** (trend, outlier, distribution) |
| **Nominal vs Ordinal vs Quantitative** | Differ / differ + ordered / differ + ordered + measurable |

## Numbers the test can ask for

- **25** questions, **4** options, **30** minutes, bank of **100** questions, **one or more** correct answers per question
- **50** topics on the official list
- Visual variables for nominal data: about **12** clearly different colours
- Representation effect: performance varies **10–100:1** across representations (Hanrahan, 2009)
- Short-term memory: **7 ± 2** chunks
- Golden rules: **8**
- Interaction intents (Yi et al., 2007): **7** main categories, plus **2** additional ones
- Design object categories: **5**; design elements: **7**; design types: **5**
- L2 data-visualization qualities: **5**; L5 quality criteria: **3**
- L3 design components: **4** (chart anatomy, colour, interaction, motion)
- L2 chart goal categories: **6**
- Force-directed layout: **$O(n^2)$** naïve, **$O(n\log n)$** with Barnes–Hut
- Picking costs: pixel **$O(1)$**, direct **$O(1)$**, geometry **$O(n)$** or **$O(\log n)$** with spatial structures
- Fisheye: magnification factor **$m$**, only points with $d < d_{max}$ affected
- Two-tone colouring: **Saito et al., 2005**; fisheye: **Sarkar and Brown, 1994**; viewport animation: **van Wijk and Nuij, 2004**; Table Lens: **Rao and Card, 1994**; brushing & linking: **Becker & Cleveland, 1987**; Bertin: **1967, 1983**; Cleveland & McGill: **1984**; Shneiderman mantra: **1996**; Yi et al.: **2007**; NodeTrix: **Henry et al., 2007**; Lee et al. graph tasks: **2006**; Bennett et al. aesthetics: **2007**

## Six statements that are almost always the wrong option

1. "3D is always better / always worse than 2D." (L5: no definite answer, decide case by case.)
2. "More interactivity is always better." (L7: interaction is powerful but not a silver bullet; it has physical and mental costs.)
3. "Colour hue is the most accurate encoding channel." (Position and length are more accurate.)
4. "A pie chart is the most accurate way to compare values." (Angle and area are the weakest comparisons.)
5. "A map projection can preserve all properties." (Every projection compromises.)
6. "A 2D chart can show only two variables." (n-to-n mapping: position ×2, size, colour, shape.)

## If you only have one hour before the test

Read, in this order: **Topics 1, 5, 13, 17, 24, 25, 37, 38, 41, 43, 46, 47, 49, 50** — these carry the largest share of definitional and list-based questions — then the **Last-hour recap** tables above, then the **Watch out** lines of the remaining topics.

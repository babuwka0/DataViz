# Data Visualization — Test: short version

Condensed summary of all 50 topics. Two to three pages. Full detail is in *Data Visualization. Test preparation. Topics 1-50.md*.
Test: 25 questions, 4 options, 30 min, from a bank of 100, **one or more answers may be correct**.

> Topics 29, 32–36, 44, 45 are not covered by the provided slides (no Lecture 4 in the folder) and are summarised from the standard literature (Munzner, Bertin, Shneiderman).

## A. Concepts and definitions

1. **Data visualization** — presentation of data in a form that makes it easier for humans to study it. Used in research (forecasting, data mining, business analysis), teaching/testing, news and analytical reviews. Covers information visualization, infographics, scientific visualization, exploratory data analysis, statistical graphics. Methods: diagram, volume rendering, isosurfaces.
2. **Visual analysis** — analysing by looking, not computing. Advantages: fastest, results easy to understand and interpret. Disadvantage: **too superficial**. Applications: distributions, attribute dependencies, hypotheses, outliers and errors.
3. **Visualization** — general name for techniques presenting numerical information or a physical phenomenon in a form convenient for visual observation. Types: scientific, educational, medical imaging, architectural, cartographic.
4. **Interactive data visualization** — graphical presentation of information that lets the user interact with the display system and observe its response.
5. **Visual analytics** — interdisciplinary use of interactive visual tools for data analysis; "the ability to think analytically, supported by a graphical interface" (2004). = automation + interactive visualisation + human judgement.
6. **Analytical design** — a term from 1920s industrial design; content design, based on **separating content from its registration**.
7. **Design** — designing the aesthetic properties of industrial products and the result of that activity. Types: graphic, industrial, interaction, information, communication.
8. **Design object categories** — image, function, morphology, technological form, aesthetic value.
9. **Design elements** — concept, composition, form, performance, content connection, scale, environment.
10. **Communication design** — functional area of design focused on conveying a message through visual objects.
11. **Visual communication** — communication transmitting information through signs and images; relies partially or entirely on vision. Reasons: attention, memory consolidation, storytelling, belief, speed, fixed associations. Types: presentation of information, visual semantics, cognitive imaging, character/pattern/process recognition. Methods: pictograms, typography, logos, technical illustration, presentations.
12. **Information visualization** — presentation of **numerical and textual** information as structural diagrams, maps, linear and non-linear stories.
13. **Infographics** — visuals of data or ideas conveying complex information quickly and clearly; **mass communication**, with **fewer assumptions about the reader's knowledge**. Two approaches: research vs plot (narrative). Types: analytical, news, reconstruction, process, static, dynamic (kinetic).
14. **Technical illustration** — explanatory drawings of a technical nature (exploded, cutaway, assembly); accuracy, labels, line-weight hierarchy; documents an artefact precisely for a technical reader.
15. **Information mapping** — a method of small, self-contained, labelled information blocks (Horn). **Mind map** — one central concept, radial hierarchical branches, associations not sequences.
16. **Knowledge visualization** — depicting theoretical material, business tasks, remarks as drawings, diagrams, tables, symbols, graphs (board, flipchart). Methods: mind map, **semantic network** (graph: vertices = objects, arcs = relations).

## B. Context, roles, principles

17. **Context** — design is crafted for the audience, its environment and constraints; include culture, device, light, task. Five qualities (L2): **understandable, essential, impactful, consistent, contextual** (consistent = proportions keep the integrity of the data).
18. **Design principles** — quality criteria: **expressiveness, effectiveness, efficiency**. Product: four components — chart anatomy, colour, interaction, motion. Interaction: 8 golden rules + mantra "overview first, zoom and filter, details-on-demand".
19. **Human's role** — creativity, complex reasoning, reacting to the unexpected; sets the goal, interprets, decides; "human in the loop".
20. **Computer's role** — crisp results, exact memory, repetitive computation without tiring; computes mapping, layout, rendering, picking, filtering.
21. **Perceptual issues** — representation effect **10–100:1**; pre-attentive processing; accuracy ranking **position > length > angle/slope > area > colour**; perceptual colour spaces; sine illusion; over-plotting; 2D vs 3D; short-term memory **7 ± 2**.
22. **Interactivity** — for: adapts while computing, lets users find their own path, overview→detail. Against: the user must already know what to ask and how, navigation implies state, users get lost. Costs are physical and mental; **interaction is powerful but not a silver bullet**; required degree depends on the goal (high for exploration, low for presentation).
23. **Tables vs charts** — tables: exact values, many attributes, lookup. Charts: patterns, trends, comparison at a glance. **Table-based visualization** keeps the table and puts colour, bars or two-tone coding in the cells (Table Lens = focus+context).
24. **Chart categories** — **comparisons** (bar, grouped bar, floating bar, lollipop, bubble, word cloud); **trends** (line, area, boxplot, histogram); **part-to-whole** (pie, donut, stacked bar, bullet, stacked area, meter, gauge, treemap, divergent treemap, circle pack); **correlations** (scatter, heat map, parallel coordinates); **relationships** (Sankey/alluvial, network, tree); **maps** (choropleth, proportional symbol, connection map, cartograms).

## C. Anatomy, dimensions, data

25. **Rectangular chart anatomy** — plot area, x and y axes with titles, scale, ticks, baseline, marks and series, **legend, labels and annotations, navigation tools (zoom bar, tooltip)**, source.
26. **Circular charts** — **pie and donut** primarily, plus **radar and solar**; angle, arc and area are proportional to value but are read **less accurately than length or position**.
27. **Dimensions, mapping, axes** — data dimensions vs the two display dimensions; **visual mapping** transforms analytical into visual abstraction; the **axes-based family**: axes, axes arrangement, data drawing (ARGoI); world/viewport/screen coordinates; cartographic projection.
28. **Normalisation** — $t=(d-d_{min})/(d_{max}-d_{min})$, then $v=(1-t)v_{min}+t\,v_{max}$. Fixes: value range expansion, **logarithmic mapping**, **box-whisker (IQR)**, merged colour maps. Also z-score, binning.
29. **Data and task abstraction** — reduce the problem to **what** (dataset and attribute types) and **why** (action + target); this makes designs transferable across domains.
30. **3D** — volume rendering, isosurfaces, terrain and globes, space-time cube, stacking, worlds within worlds. Pros: the third dimension carries information. Cons: projection distortion, worse occlusion. **No definite answer — decide case by case.**
31. **Flow, vector and tensor fields** — scalar (one value) vs vector (direction + magnitude) vs tensor (matrix). Vector: arrows, streamlines, LIC, particles. Tensor: ellipsoid glyphs (DT-MRI). Part of **scientific** visualization, not business data.
32. **Four approaches** — **scientific** (physical phenomena, simulation), **statistical** (EDA, distribution, correlation), **cognitive** (perception, memory, attention), **analytical** (visual analytics, reasoning, decisions).
33. **Qualitative vs quantitative** — nominal, ordinal, interval, ratio; **discrete vs continuous is a separate axis**; nominal needs distinct, unordered colours (about 12).
34. **Types of data** — items, attributes, links, positions, grids. Datasets: table, network/tree, field, geometry. Attributes: categorical, ordinal, quantitative. Graph facets: R, R+A, R+T, R+S, R+H.

## D. Task abstraction, encoding, colour

35. **Actions** — **analyze** (discover, present, enjoy); **search** (lookup, browse, locate, explore); **query** (identify, compare, summarize).
36. **Targets** — trends, outliers, features; one value, distribution, dependency, correlation, similarity; for networks paths and connectivity. (L8 uses temporal questions; L9 uses Lee's graph tasks.)
37. **Visual encoding** — Bertin: **marks** (0D points, 1D lines, 2D areas, 3D bodies) + **visual variables** (position, size, shape, orientation, hue, brightness, texture). Two questions: what to map (task determines relevance), how to map (make it **pre-attentive**). **Don't overdo it.**
38. **Colour principles** — perceptual spaces (CIE Lab, HSV) not technical (RGB, CMYK); **perceptually uniform** maps; well-tested maps (ColorBrewer); continuous vs segmented; uniform vs highlighting; up to **12** nominal colours; comparison dilemma solved by a **merged comparison map**.
39. **Palettes** — categorical, sequential, **alert**, gradient (L3); qualitative, sequential, diverging (L5). **Diverging needs a meaningful midpoint.**
40. **Texture and markers** — encoding without colour: patterns, line weight, density, shape, size, glyphs, pictograms. Patterns **convey information, they are not decoration**.
41. **Visual discrimination** — accuracy ranking; just-noticeable difference; pre-attentive pop-out; contrast effects; sine illusion; over-plotting; Gestalt grouping; separability vs integrality.
42. **Non-spatial channels** — colour, size, shape, orientation, texture, width, brightness, motion. **1-to-n** = more effective (redundant coding, two-tone); **n-to-n** = more expressive (a scatter plot encoding 5 variables). Don't overdo.

## E. Systems, process, advanced data

43. **Multi-view and dashboards** — 2D or 3D; **overview + detail** (two views) vs **focus + context** (one view, fisheye); arrangement in space (fixed, free, constrained) or in time (slideshow, animation); **brushing and linking**; composition by juxtaposition, superposition, nesting. A dashboard = monitoring at a glance.
44. **Dimension reduction** — faceting, matrix reordering, **nesting** (mosaic plot, dimensional stacking, worlds within worlds), aggregation; PCA, MDS, t-SNE, SOM; clustering (hierarchical: similarity → merge → repeat); perceptual capacity limits.
45. **Validation** — perceptual studies (Cleveland & McGill; Heer & Bostock) and the representation effect; experiments measuring **time, accuracy, insight**; case and field studies; usability testing; threats to validity.
46. **Process** — data → analytical abstraction → visual abstraction → views → presentation → interaction → insight; Norman's action cycle (goal, intend, plan, execute, perceive, interpret, evaluate); **iterative**, not a waterfall.
47. **Good application** — honest encoding, expressiveness/effectiveness/efficiency, the four design components, the five qualities, directness and the golden rules, the mantra, accessibility.
48. **Motion** — entrance and exit motions build hierarchy; transitions must not contradict each other; **animated vs static feedback**; smooth viewport animation = zoom out, pan, zoom in (van Wijk & Nuij, 2004). Animation as data = map time to time: shows process, but costs time and cognitive effort.
49. **Networks** — $G=(V,E)$; types: networks, trees (connected, acyclic, rooted), bipartite, hypergraphs, multi-layer. Four designs: **node-link** (fixed, stylised, free; force-directed $O(n^2)$ or $O(n\log n)$ Barnes–Hut; "hairball" at scale), **matrix** (quadratic space, ordering problem), **implicit** (inclusion, overlap, adjacency; treemap, 3D sunburst), **hybrid** (NodeTrix). Layouts: topology-driven vs attribute-driven.
50. **Spatial** — latitude, longitude, elevation; spatial units: points, lines, areas, volumes; projections always compromise (area, shape, direction, distance); **cartographic generalisation** for scale; direct vs indirect visualisation; spatio-temporal: animated map, small multiples, **stacking = ordered time**, **space-time cube = quantitative time**.

## Numbers worth remembering

12 nominal colours · 10–100:1 representation effect · 7 ± 2 chunks · 8 golden rules · 7 (+2) interaction intents · 5 design object categories · 7 design elements · 5 design types · 5 L2 qualities · 3 quality criteria · 4 design components · 6 chart goal categories · $O(n^2)$ / $O(n\log n)$ force-directed · pixel and direct picking $O(1)$.

## Almost always the wrong option

"3D is always better" · "more interactivity is always better" · "colour hue is the most accurate channel" · "a pie chart is the most accurate comparison" · "a projection can preserve all properties" · "a 2D chart can show only two variables".

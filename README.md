- Lesson heading consistency refinement — the chapter heading inside Notes now uses the same sequential display number as the topic list and lesson header; the original topic identifier/title is retained internally so objective and theory banks continue matching the authored curriculum topic. Supporting foundation groups receive distinct non-strand styling. Cache bumped to v34.

- SHS 1 curriculum ordering refinement — topic list and lesson headings now use sequential numbers based on the actual displayed strand/sub-strand order, while original authored topic titles remain intact for Objectives and Theory matching. Foundation/support chapters in ICT, Social Studies, Core PEH and Physics are visually separated from official numbered NaCCA strands. Corrected ICT's duplicate placement of the computer-networks topic so it appears under Strand 2 (Network Systems), and moved Physics electric-circuits content from Electrostatics to Analogue Electronics. Official Social Studies strand numbering (1, 3, 5 and 6) is preserved; the missing numbers are intentional in the SHS 1 scope. JavaScript syntax passed; cache bumped to v33.

- SHS 1 topic navigation architecture upgrade — each lesson now has Previous topic / Next topic controls that follow the displayed strand → sub-strand → topic order across sub-strands and strands. Navigation uses a single ordered topic sequence and retains the exact lesson content, strand and sub-strand context; the previous unsafe fallback that could open the wrong chapter by row position has been removed. Duplicate topic IDs are suppressed across the whole subject outline. JavaScript syntax passed; service-worker cache bumped to v32. Live browser/device interaction testing remains outstanding.

- Assessment navigation cleanup — removed the legacy standalone Practice & Quizzes page, its renderer and the remaining “Take the quiz” link. Topic assessments remain inside each lesson as Objectives (MCQs) and Theory. JavaScript syntax passed; service-worker cache bumped to v31.

- SHS 1 Physics navigation audit — corrected the displayed topic numbering so the 19 authored Physics units now run consecutively from 1 to 19. The change only updates display titles; lesson content and title-based assessment matching are preserved. JavaScript syntax passed. Full NaCCA strand/sub-strand alignment and browser/device testing remain in progress.

# Ghana SHS Science Academy

A browser-based digital textbook project for learners in Ghana's SHS Science learning area.

## Current application

- SHS 1 Mathematics Notes expanded across all 11 current units with worked examples, set diagrams/survey activities, number operations, fractions, percentage change, budgeting and financial mathematics. JavaScript syntax and topic-level assessment matching checked; full curriculum coverage and live-device testing remain in progress.

- SHS 1 English Notes expanded across all six current units with additional instruction on critical reading, paraphrasing, sentence and clause analysis, word formation, punctuation, writing process, listening, speaking and Ghana-context learning activities. Syntax checked; full curriculum mapping and live-device validation remain in progress.

- SHS 1 Social Studies and ICT objective assessments expanded: added three topic-matched MCQs for each of six authored units in each subject (36 questions total). Each item includes four answer options and an explanation. Questions are served in the existing Objectives tab; no separate quiz/practice mode was introduced. Curriculum-indicator and live-device review remain outstanding.

- SHS 1 assessment expansion: added two topic-specific structured theory questions with model answers for each of the six currently authored Social Studies units and six ICT units. These appear in the existing Theory tab; no separate practice or quiz mode was introduced. The questions are authored for the current lesson titles and still require curriculum-indicator review.

## Application structure

The app is kept as a lightweight static web application with separate responsibilities:

- `index.html` — semantic page shell and navigation landmarks.
- `styles.css` — responsive visual system, textbook reading styles and accessibility states.
- `app.js` — subject data, textbook rendering, navigation, quizzes and interactive learning activities.
- `sw.js` — offline app-shell caching and update lifecycle.
- `manifest.json` — installable web-app metadata.

The validation workflow checks JavaScript syntax and exercises subject/class/topic navigation in a real browser at desktop and mobile widths. Curriculum gaps are reported separately from interaction failures so a working button is not mistaken for a completed textbook.

- SHS 1, SHS 2 and SHS 3 navigation
- Core subjects: English Language, Mathematics, Social Studies and Core Physical Education and Health (PEH)
- Electives: Additional Mathematics, ICT, Biology, Chemistry and Physics
- Expanded SHS 1 English Language starter textbook: reading comprehension, summary and note-making, grammar and sentence structure, vocabulary and punctuation, essay/formal-letter writing, oral communication and listening; includes an embedded sentence-structure activity and an 8-question quiz
- Expanded SHS 1 ICT starter textbook: computer systems, hardware/software, data representation and binary, productivity software, networks and internet, cyber safety, algorithms and computational thinking; includes an embedded decimal-to-binary converter and an 8-question quiz
- Expanded SHS 1 Biology textbook across 18 lesson chapters, with topic-specific Objectives (36 MCQs) and structured Theory questions
- Expanded SHS 1 Physics starter lessons covering measurement and SI units, scalars and vectors, matter and particle theory, kinematics, motion graphs, uniform acceleration, Newton’s laws, force and pressure; includes diagrams and a ten-question quiz
- Physics interactive simulations: acceleration calculator, Newton’s second-law force explorer and pressure/contact-area model
- SHS 1 Physics now includes detailed Heat and Thermometry plus Waves, plane and curved mirrors, refraction and total internal reflection lessons, with labelled diagrams, worked examples and 7 additional quiz questions
- SHS 1 Physics now covers all 11 opening curriculum topic sections: measurement, matter, kinematics, dynamics, heat, waves/optics, electrostatics, magnetostatics, analogue electronics, atomic physics and nuclear physics
- Physics practice bank expanded with additional heat, waves, electricity, electronics and nuclear questions
- Physics simulations include thermometer scale conversion, wave speed, Snell's law, electric charge interactions and magnetic pole interactions, alongside motion, force and pressure models
- Physics simulations: Celsius-to-Kelvin thermometer scale explorer, wave speed/frequency/wavelength calculator and Snell's law refraction explorer
- Expanded SHS 1 Chemistry foundation lesson covering matter, particle theory, atoms, symbols and formulae, chemical equations, the mole, solution concentration and laboratory safety, with a ten-question practice quiz
- Chemistry diagrams: particle arrangements in solids, liquids and gases; a labelled simplified atom
- Chemistry interactive simulations: particle-state model and an in-topic chemical-equation balancing explorer
- Local-device progress marker for the Biology starter lesson
- Search and responsive layout for desktop and mobile browsers
- Textbook-first learning experience: relevant interactive simulations are embedded inside the topic where learners need them; the separate simulations menu has been removed
- Illustrated textbook sections with original responsive SVG learning diagrams, topic-specific interactive experiments, and a short reflection/application task after each section
- Embedded simulations currently include microscope magnification (Biology), particle movement (Chemistry), acceleration (Physics), straight-line graphs (Mathematics) and quadratic roots (Additional Mathematics)

## View the real website

**Run it immediately on your computer:** open the repository, choose `index.html`, then use the Download raw file option and open the downloaded file in Chrome or Edge. Alternatively, download the repository as a ZIP, extract it, and double-click `index.html`. The app is a static website and does not need installation.

**Publish it free with GitHub Pages:**
1. Open the repository on GitHub.
2. Select **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**, then click **Save**.
5. Wait for GitHub Pages to finish publishing. The public address will be `https://pentipantsil3347-a11y.github.io/ghana-shs-science-academy/`.

If the page is not available immediately, wait a few minutes and refresh the Pages settings screen to check the deployment status.


## Professional learning tools added

- **Curriculum map:** browse SHS 1, SHS 2 and SHS 3 and see the mapping status for all nine subjects. Items remain labelled draft/in progress until their official NaCCA strands, sub-strands, content standards and learning indicators are checked. Do not treat a draft label as curriculum verification.
- **Topic completion:** mark individual textbook topics complete; completion is counted on the progress page.
- **Bookmarks and personal notes:** save a lesson for revision and write topic-specific notes. These are stored locally in the current browser.
- **Subject glossary:** searchable starter definitions across the nine subjects.
- **Reading accessibility:** increase or decrease text size and switch between light and dark reading themes.
- **Installable/offline shell:** the web app manifest and service worker allow supported browsers to install the app and cache its core shell after the first successful online visit. The current offline cache is an app shell, not a guarantee that every external image or resource is available offline.
- **Mobile navigation:** the subject navigation and learning tools adapt to narrow screens.


### NaCCA SHS 1 opening strand map

The in-app Curriculum Map now lists the first SHS 1 strand and sub-strand for each of the nine selected subjects, with links to the corresponding NaCCA curriculum PDF. These are scope-and-sequence references, not claims that all lesson indicators or all three SHS years have been completed.

The Biology opening unit additionally displays lesson-by-lesson NaCCA learning outcome, content standard and learning indicator references for the four lessons in Year One, Strand 1, Sub-strand 1. An embedded specimen activity lets learners practise identifying symmetry and section planes.

Official source documents:
- [Biology](https://nacca.gov.gh/wp-content/uploads/2025/04/Biology-Curriculum.pdf)
- [Chemistry](https://nacca.gov.gh/wp-content/uploads/2025/04/Chemistry-Curriculum.pdf)
- [Physics](https://nacca.gov.gh/wp-content/uploads/2025/04/Physics-Curriculum.pdf)
- [Mathematics](https://nacca.gov.gh/wp-content/uploads/2025/04/Mathematics-Curriculum.pdf)
- [Additional Mathematics](https://nacca.gov.gh/wp-content/uploads/2025/04/Additional-Mathematics-Curriculum.pdf)
- [English Language](https://nacca.gov.gh/wp-content/uploads/2025/04/English-Language-Curriculum.pdf)
- [ICT](https://nacca.gov.gh/wp-content/uploads/2025/04/ICT-Curriculum.pdf)
- [Social Studies](https://nacca.gov.gh/wp-content/uploads/2025/04/Social-Studies-Curriculum.pdf)
- [Physical Education and Health (Core)](https://nacca.gov.gh/wp-content/uploads/2025/04/PHYSICAL-EDUCATION-HEALTH-CORE-Curriculum.pdf)

## SHS 1-first development policy

Development is being completed across SHS 1 before SHS 2 or SHS 3 is opened. The app now keeps SHS 2 and SHS 3 lesson pages locked until all nine SHS 1 subjects have been completed and reviewed. This is a sequencing safeguard; it does not mean that SHS 1 is already complete.

Biology has been expanded from its opening sub-strand to 18 lesson chapters distributed across the eight Year One sub-strands in the NaCCA Biology scope and sequence. The chapters cover Biology as the science of life, biological enterprise and production, cell structure and movement, identification and lower organisms, ecology, diseases and infections, mammalian morphology, and flowering-plant systems. This is an expanded working textbook, not yet a teacher-approved complete resource.

The remaining eight SHS 1 subjects are being audited against their official Year One curriculum documents. Existing starter chapters are not automatically counted as full curriculum coverage. Missing strands, sub-strands, indicators, practical activities and assessment coverage must be added before a subject can be marked complete.

## Content quality and coverage status

This is an actively developing learning platform, not yet a complete, teacher-verified SHS 1–3 textbook library. Biology has now been expanded across all eight Year One sub-strands with 18 lesson chapters. Chemistry and Mathematics display their full official Year One strand/sub-strand structures, with missing chapters explicitly marked as in development. English Language, ICT, Social Studies and Core PEH also display the official Year One scope structure where mapped, while existing starter chapters remain clearly separated when their indicator mapping is incomplete. Physics and Additional Mathematics have their own SHS 1 strand groupings. Full indicator-by-indicator auditing, missing chapters, expanded practical work and teacher review are still outstanding across the library. All nine subjects must be completed and checked individually before the platform can claim full curriculum coverage. SHS 2 and SHS 3 lesson pages remain locked until this SHS 1 completion gate is met.

The content is original and uses established Ghanaian textbook series as pedagogical inspiration only; it does not reproduce their copyrighted chapters, diagrams or question banks. Before classroom use, teachers should review scientific accuracy, curriculum alignment, worked solutions, diagrams, practical safety and assessment quality.

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Curriculum and subject-choice accuracy
The platform is intentionally scoped to the nine subjects selected for this project: four core subjects (English Language, Mathematics, Social Studies and Core PEH) and five electives (Additional Mathematics, ICT, Biology, Chemistry and Physics). The precise combination taken by each learner should be confirmed with their school and current NaCCA guidance.

Official references:
- [NaCCA Subject Combination Guidelines](https://nacca.gov.gh/wp-content/uploads/2025/02/Subject-Combinations.pdf)
- [NaCCA Secondary Education Curriculum documents](https://nacca.gov.gh/secondary-education-curriculum/)

## Content status
Biology has an expanded SHS 1 lesson for Strand 1, Sub-strand 1 (Biology as the Science of Life), aligned to the curriculum learning outcomes on Biology's importance and branches, the scientific method, symmetry/orientation/sectioning, and safe microscope use. Its practice quiz includes ten questions. Chemistry now has an expanded SHS 1 foundation lesson for Strand 1 (Physical Chemistry), Sub-strand 1 (Matter and Its Properties). It covers everyday chemical processes, laboratory safety, states of matter, atomic structure, symbols and formulae, chemical equations, the mole and solution concentration, with diagrams and a ten-question quiz. The added quantitative sections are taught as foundation extensions and should be checked against the current school scheme of learning. The other subjects are at different stages: Mathematics, Additional Mathematics, Physics, English Language, ICT, Social Studies and Core PEH have introductory SHS 1 starter materials, while Chemistry and Biology have foundation/introductory SHS 1 materials. None should yet be described as complete SHS 1–3 coverage. Each existing textbook topic now includes a visual learning aid and a short reflection/application activity. A relevant interactive simulation is embedded directly in the matching Biology, Chemistry, Physics, Mathematics or Additional Mathematics topic, rather than presented as a separate simulations destination. These interactive models support learning and do not replace supervised practical work. Social Studies and Core PEH now have introductory SHS 1 textbooks with six topic sections each, topic illustrations, embedded interactive activities and eight-question quizzes. English Language, ICT, Social Studies and Core PEH now have introductory SHS 1 textbook lessons with topic illustrations, embedded activities and quizzes; their full curriculum-indicator coverage and SHS 2–3 sequences still need development. The SHS 1–3 subject sequences will be developed from the matching official NaCCA curriculum documents, not guessed from older syllabuses.

## Planned next steps
1. Continue expanding SHS 1 Chemistry with worked examples, practical activities, quantitative chemistry and further topic coverage.
2. Add curriculum maps and learning indicators for the remaining subjects.
3. Build each subject's SHS 1, SHS 2 and SHS 3 textbook lessons.
3. Add diagrams, worked examples, practical activities and Ghana-based examples.
4. Add revision notes, topic quizzes and WASSCE-style practice.
5. Add accessible offline caching and improved progress tracking.
6. Test with teachers and learners before public release.

## Technology
Plain HTML, CSS and JavaScript. No external dependencies.


## Textbook illustration and embedded simulation update\n- Removed the separate simulations item from the main navigation so learners encounter simulations inside the relevant textbook topic.\n- Added original SVG illustrations to each section of the current five textbooks (Biology, Chemistry, Physics, Mathematics and Additional Mathematics). These are scalable diagrams, not externally sourced photographs.\n- Added embedded controls and live feedback to the microscope, particle model, motion/acceleration, straight-line graph and quadratic-root topics.\n- Added a short 'Pause and check' application prompt to every section in those five books.\n\n## Mathematics development update
- SHS 1 Mathematics starter lessons: number systems, sets, standard form, algebra, equations, geometry, mensuration, coordinate graphs, functions, statistics, probability and right-triangle trigonometry; includes an 8-question auto-marked quiz
- SHS 1 Additional Mathematics starter lessons: functions and inverses, quadratics, sequences and series, binomial expansion, differentiation, integration, vectors and radians; includes an 8-question auto-marked quiz
- Mathematics simulations: straight-line graph and quadratic explorer, right-triangle trigonometry calculator, and a derivative/tangent-gradient explorer


## Social Studies and Core PEH development update
- **Social Studies SHS 1 starter textbook:** six illustrated topics covering the meaning and purpose of Social Studies, citizenship and social institutions; culture, values and socialisation; environment, sanitation and sustainability; population, migration and urbanisation; governance, democracy, rights and rule of law in Ghana; and national development, livelihoods and community participation.
- **Social Studies inline activity:** a population compound-growth explorer embedded in the population topic. It demonstrates the formula P(t) = P₀(1 + r)^t and explains why this simplified model is not a real-world population forecast.
- **Core PEH SHS 1 starter textbook:** six illustrated topics covering PE and well-being; components of fitness; exercise principles, warm-up and cool-down; body systems and exercise responses; nutrition, hydration, rest and hygiene; and safety, first-aid awareness, inclusion and fair play.
- **Core PEH inline activity:** a rough age-based heart-rate estimate (220 − age) embedded in the fitness topic, with a clear warning that it is not a diagnosis, target or individual exercise prescription.
- Both subjects include an eight-question auto-marked revision quiz and a reflection/application prompt after each topic.
- These are introductory SHS 1 learning materials, not complete curriculum-indicator coverage. SHS 2 and SHS 3 content remains to be developed and checked against current NaCCA curriculum documents.


## Chemistry textbook expansion
- Added four illustrated SHS 1 foundation-extension topics: electron arrangement and ions; periodic-table structure and element families; ionic and covalent bonding; and acids, bases, indicators, pH and neutralisation.
- Added an interactive balancing activity directly inside the chemical-equations topic. Learners adjust coefficients in H₂ + O₂ → H₂O and receive live atom counts for both sides.
- Expanded the Chemistry revision quiz from 10 to 18 questions.
- The new material extends the introductory foundation and should be mapped against the current NaCCA scheme of learning by teachers; it does not claim complete SHS 1 Chemistry curriculum coverage.


## Biology textbook expansion
- Extended the introductory SHS 1 Biology textbook with five additional topics: cell structure and cell theory; plant and animal cell comparison; diffusion and osmosis; photosynthesis and limiting factors; and ecosystems, food chains and energy flow.
- Added a diffusion-gradient explorer inside the membrane-transport topic. Learners adjust concentrations on two sides and observe the direction of net diffusion; the activity explains that particles continue random movement and that the model is simplified.
- Expanded the Biology revision quiz with eight additional questions on cells, transport, photosynthesis and ecology.
- The textbook illustrations are original diagrammatic visual aids generated by the site, not photographs or fully labelled anatomical plates. More precise labelled biological diagrams and further curriculum-indicator coverage remain part of ongoing development.


## Physics textbook expansion
- Added SHS 1 extension lessons on work, energy, power and efficiency; electric circuits, current, potential difference, resistance and Ohm's law; and density with laboratory measurement methods.
- Embedded three interactive activities directly in the relevant Physics lessons: Newton's second-law force explorer, wave-speed calculator, and Ohm's-law circuit explorer.
- Added six revision questions covering energy, power, circuits, density and wave speed.
- Existing introductory coverage across the eleven Physics strands remains in place. The new material is an extension of the SHS 1 starter resource, not a claim of complete SHS 1–3 curriculum coverage.


## Mathematics and Additional Mathematics textbook expansion
- Expanded the Mathematics starter textbook with lessons on simultaneous linear equations and rates, percentage change and simple interest, including worked examples and solution checks.
- Embedded a simple-interest calculator directly in the Mathematics finance lesson, using Ghana cedi examples and a note that it is a classroom model rather than a bank quote.
- Expanded Additional Mathematics with logarithms and exponential equations, plus trigonometric functions, identities and periodicity.
- Embedded logarithm/exponent and trigonometric-ratio explorers in the matching Additional Mathematics lessons.
- Added eight revision questions across the two subjects. These additions deepen the SHS 1 starter books; full SHS 1–3 indicator-by-indicator coverage is still ongoing.


## Chemistry textbook expansion
- Added detailed lessons on oxidation and reduction, electrolysis, and rates of chemical reactions, including collision theory, activation energy, catalysts and fair-test planning.
- Embedded an interactive pH/universal-indicator colour explorer in the acids, bases and neutralisation lesson.
- Added labelled schematic diagrams for an electrolytic cell and particle-collision comparison directly in the relevant textbook lessons.
- Added four Chemistry revision questions covering redox, electrode attraction, reaction-rate factors and catalysts.
- Practical safety reminder: electrolysis and chemical demonstrations must use teacher-approved materials, low-voltage equipment where applicable, and direct teacher supervision.


### Biology textbook expansion

The Biology textbook now includes additional lessons on plant transport (xylem, phloem and transpiration), human nutrition and digestion, human circulation, and genetics (DNA, genes, inheritance, mitosis and meiosis). Labelled SVG diagrams are embedded in the relevant lessons, and the genetics lesson includes an interactive allele-combination activity. These are growing SHS starter materials, not a claim of complete SHS 1–3 curriculum coverage.


The Biology textbook has also been extended with lessons on cellular respiration and human gas exchange, excretion and the urinary system, homeostasis, and human reproduction. New labelled diagrams are embedded in relevant lessons, alongside an interactive minute-ventilation calculation activity and six revision questions. Coverage remains in progress across SHS 1–3.

### Latest Biology textbook expansion

The Biology SHS1 starter textbook now includes lessons 21–24 on leaf structure and photosynthesis investigations, plant reproduction and pollination, seed structure and germination, and disease, pathogens and immunity. These lessons include labelled in-text diagrams, embedded photosynthesis and germination explorers, and additional revision questions. The starch-test practical includes an ethanol flame-safety warning. The curriculum remains an expanding starter resource and should not yet be described as complete SHS1–SHS3 coverage.

### Biology expansion: variation, evolution, enzymes and cell division

The Biology textbook now includes lessons 25–28 on continuous and discontinuous variation, sources of genetic and environmental variation, natural selection and evolution, enzyme action and factors affecting enzyme activity, and mitosis compared with meiosis. The lessons include labelled diagrams and embedded interactive explorers for variation data, enzyme activity and cell-division outcomes. Eight revision questions have also been added. These additions expand the learning materials but do not yet represent complete SHS1–SHS3 curriculum coverage.

Biology lessons 29–30 now cover ecology fieldwork (quadrat and transect sampling, representative samples, mean estimates and fieldwork ethics) and plant mineral nutrition (nitrate, magnesium, phosphate and potassium ions, soil care and sustainable fertiliser use). The ecology lesson includes an embedded quadrat estimator and labelled sampling diagram; four revision questions have been added.

Biology lessons 31–34 add nervous coordination and reflex arcs, endocrine coordination and hormones, inheritance probability and pedigree charts, and biotechnology (fermentation, tissue culture, genetic engineering and bioremediation). The reflex pathway has a labelled diagram, and the inheritance lesson includes an interactive monohybrid cross explorer. Six revision questions have been added. Full SHS1–SHS3 curriculum mapping remains ongoing.


### Latest Biology expansion
The Biology textbook now includes lessons 35–37 on nutrient cycles and ecological succession, population growth and carrying capacity, and pollution, biodiversity and conservation. The new material includes a labelled nitrogen-cycle diagram, a population-growth diagram, interactive population/carrying-capacity and nutrient-runoff explorers, and four additional quiz questions. These are ongoing curriculum expansions, not a claim of complete SHS1–SHS3 coverage.


### Biology lessons 38–40
Added human support and movement, bones and joints, and plant responses including tropisms and plant hormones. The lessons include labelled arm-muscle and phototropism diagrams, an interactive light-direction explorer, and four additional Biology quiz questions. Curriculum development remains ongoing.

### Biology textbook completion update

The Biology lesson sequence now includes lessons 1–43 in the textbook data, with lessons 25–40 covering variation, natural selection, enzymes, cell division, ecology fieldwork, mineral nutrition, nervous and endocrine coordination, inheritance, biotechnology, nutrient cycles, population growth, conservation, support and movement, plant responses, and the skeleton. Lessons 41–43 cover sex-linked inheritance, codominance/multiple alleles, and genetic counselling. Interactive activities and diagrams are embedded in relevant lessons where available. This is an ongoing curriculum build; the other subjects and full SHS 1–3 indicator coverage are still being expanded.


## Latest Chemistry expansion (SHS 1)
The opening NaCCA Chemistry sub-strand, **Physical Chemistry → Matter and Its Properties**, now has ten sequential textbook lessons covering the four learning outcomes and three content standards across 22 learning indicators. Interactive activities are embedded in relevant lessons. Teacher review and detailed indicator-level audit remain pending; no official approval or certification is claimed.


### Latest Physics expansion (SHS 1)
The opening NaCCA Physics sub-strand, **Mechanics and Matter → Introduction to Physics**, now has six focused lesson sections covering both content standards and all eight learning indicators: physics-related careers; mathematical tools including trigonometry; SI base and derived units; dimensions and dimensional analysis; measuring instruments and systematic, random and parallax errors; scientific notation, unit multipliers, scalars and vectors. Two interactive activities are embedded in the relevant lessons: a right-triangle/ladder trigonometry calculator and a perpendicular-vector resultant calculator. The content is mapped to NaCCA codes `1.1.1.LO.1–LO.2`, `1.1.1.CS.1–CS.2` and `1.1.1.LI.1–LI.6` (the indicator numbering restarts under each content standard). Teacher review remains pending; the app does not claim NaCCA approval or certification.


### Latest Mathematics expansion (SHS 1)
The opening NaCCA Mathematics sub-strand, **Numbers for Everyday Life → Real Number System**, now has six sequential lesson sections aligned with both content standards and all six learning indicators: real-number subsets and closure; properties of operations; rational and irrational decimal representations; two-set Venn diagrams; three-set survey problems; and set relationships, equations and De Morgan's laws. Two activities are embedded in the lessons: a two-set survey calculator and an interactive number-classification prompt. The alignment follows NaCCA codes `1.1.1.LO.1–LO.2`, `1.1.1.CS.1–CS.2`, and `1.1.1.LI.1–LI.3` under each respective standard. Teacher review remains pending; no official approval or certification is claimed.


## Latest Additional Mathematics expansion (SHS 1)

The opening unit now includes seven sequential lessons for NaCCA Year One, Strand 1 (Modelling with Algebra), Sub-strand 1 (Number and Algebraic Patterns): binary operations; operation properties; identity and inverse elements; set operations and identities; binomial expansion; surds and rationalisation; and indices, exponential equations and logarithms. The lessons include worked examples, school-context applications, interactive binary-operation and set-survey activities, and curriculum-alignment panels for the opening sub-strand's learning indicators. Content remains pending subject-teacher review; this is not a claim that the full SHS 1–3 Additional Mathematics curriculum is complete.

### Additional Mathematics — Year One, Strand 2: Spatial Sense

Added eight SHS 1 lessons under **Geometric Reasoning and Measurement → Spatial Sense**, covering straight and parallel/perpendicular lines, coordinate distance, midpoints, internal and external ratio division, gradients and line equations, perpendicular bisectors, point-to-line and parallel-line distances, acute angles between lines, and two-dimensional vectors. The lessons are mapped to the four NaCCA learning outcomes and the 11 learning indicators across content standards 1.2.1.CS.1 and 1.2.1.CS.2. Three topic-specific SVG diagrams and embedded vector-resultant, perpendicular-distance, and angle-between-lines calculators are included. Curriculum alignment and mathematical examples should still be checked by an Additional Mathematics teacher before being marked verified.


### Additional Mathematics — Year One, Strand 2, Sub-strand 2: Measurement of Triangles

Seven original SHS 1 lessons cover right-triangle trigonometric ratios; angles of elevation and depression; exact special-angle values; radian measure and arc length; the unit circle; quadrantal angles; and mixed applications. Topic-specific labelled SVG diagrams and embedded height/arc-length calculators are included in the relevant lessons. Curriculum references use NaCCA Year One learning outcomes 1.2.2.LO.1–LO.2, content standard 1.2.2.CS.1 and learning indicators 1.2.2.LI.1–LI.4. This is a developing resource and requires subject-teacher review.


### Additional Mathematics — Year One, Strand 3, Sub-strand 1: Principles of Calculus

Six original SHS 1 lessons introduce limits, one-sided limits and limits at infinity, continuity, derivatives from first principles, basic differentiation rules and trigonometric derivatives, and rates of change/increasing and decreasing behaviour. Topic-specific labelled diagrams and two embedded interactive explorers (a limit table input and a secant-gradient approximation) support the lessons. The lessons are aligned to the Year One content standard I.3.I.CS.I and learning indicators I.3.I.LI.I–I.3.I.LI.6 in the NaCCA Additional Mathematics curriculum. The curriculum's six indicators are covered across the six lessons; LI.4 is developed in two lessons to connect the limit definition with differentiation rules. Teacher review remains pending.


### Additional Mathematics — SHS 1 Calculus, Sub-strand 2: Applications of Calculus

Added four textbook lessons aligned to the Year One NaCCA curriculum: tangent equations, normal equations, combined tangent/normal problems, and instantaneous rate of change in motion. The lessons include worked examples, checks for understanding, labelled topic-specific diagrams, and embedded tangent/normal and motion-rate explorers. Curriculum references: content standard I.3.2.CS.I; learning indicators I.3.2.LI.I and I.3.2.LI.2. Teacher review remains pending.


### Additional Mathematics — SHS 1 Strand 4, Sub-strand 1: Organising, Representing and Interpreting Data

Added eight sequential lessons aligned with the eight Year One NaCCA learning indicators: data collection and sampling; data types and measurement scales; frequency tables; bar, pie and line graphs; histograms and cumulative frequency curves; selecting and interpreting statistical displays; mean, median and mode; and measures of dispersion including range, quartiles, interquartile range, variance and standard deviation. Includes original labelled diagrams and embedded frequency-table and descriptive-statistics calculators. Curriculum alignment references I.4.1.LO.1–LO.2, I.4.1.CS.1 and I.4.1.LI.1–LI.8. Teacher review remains pending.


### Additional Mathematics — SHS 1, Strand 4, Sub-strand 2: Making Predictions with Data

Added six sequential lessons aligned to the six Year One NaCCA learning indicators: the fundamental counting principle; permutations; combinations; simplifying permutation and combination expressions; probability terminology, experiments and sample spaces; and relative frequency/experimental probability. The lessons include original topic-specific labelled SVG diagrams, a permutation/combination calculator, and an embedded coin-toss experiment. Curriculum references: learning outcomes I.4.2.LO.1–LO.2, content standard I.4.2.CS.I and learning indicators I.4.2.LI.I–LI.6. Teacher review remains pending; this does not mean the full SHS 1–3 curriculum is complete.


### Additional Mathematics — SHS 2, Strand 1, Sub-strand 1: Applications of Algebra (opening unit)

Added the first three sequential lessons from the Year Two NaCCA curriculum: De Morgan's laws of sets; applying set theory to real-life problems; and binomial expansion for approximation. Each lesson includes worked examples, practice questions, curriculum-alignment metadata and an original topic-specific SVG diagram. The SHS 2 lesson page is connected to the existing SHS 1–3 year selector. This is an opening unit, not complete SHS 2 coverage; remaining learning outcomes and indicators are still in progress. Teacher review pending.

The SHS 2 set-law and binomial lessons also include embedded interactive tools: a De Morgan's law set checker and a binomial partial-expansion approximator.


The SHS 2 Additional Mathematics opening unit has been extended with four Year Two sequence-and-series lessons: recursive versus explicit rules; arithmetic sequences, sums and means; geometric sequences, sums and means; and convergent infinite geometric series with modelling. These lessons map to NaCCA outcome 2.1.1.LO.2 and content standard 2.1.1.CS.2. Each contains worked examples and practice, topic-specific diagrams, and an embedded sequence explorer that generates arithmetic or geometric terms and partial sums. Teacher review remains pending; the remainder of the SHS 2 curriculum is still in development.


The SHS 2 Additional Mathematics unit now continues with three lessons for NaCCA learning outcome 2.1.1.LO.3: laws of indices and exponential equations; logarithm laws and change of base; and exponential/logarithmic functions and their graphs. Lessons include worked examples, practice, original graph diagrams and an embedded logarithm calculator that supports different valid bases. The official curriculum outcome includes real-life applications and sketching/interpreting logarithmic functions. Teacher review remains pending.

## SHS 1 development update — 28 November 2026

The SHS 1-first policy remains active: SHS 2 and SHS 3 lesson access stays closed until all nine SHS 1 subjects have been fully developed and checked. This is a developing textbook library, not yet a teacher-approved or fully completed curriculum package.

Recent curriculum-aligned development in `index.html`:
- **English Language:** dedicated lesson chapters for speech sounds, listening comprehension, communication in context, knowledge-building writing and literature, alongside existing reading, grammar and writing foundation lessons.
- **ICT:** chapters across all five Year One sub-strands: productivity tools, emerging technologies, online communication, network systems and data/information security. Earlier computer systems, binary and computational-thinking chapters remain available as supplementary foundations.
- **Social Studies:** dedicated chapters across all ten Year One sub-strands, including Africa's geography, civic ideals and road safety, indigenous knowledge, ethics, African civilisations, revolutions, economic activities, entrepreneurship, consumer rights and financial literacy. Earlier broad foundation chapters remain separately identified as supplementary material.
- **Core PEH:** dedicated chapters for all five Year One sub-strands: sports career pathways, traditional dances, gymnastics, organised sports and health/wellness. Earlier general fitness, exercise, nutrition and safety chapters remain supplementary foundations.
- **Chemistry:** eight additional chapters expand Equilibria, Periodicity, Bonding, organic characterisation and functional groups, complementing the existing Matter and Its Properties chapters.
- **Mathematics:** eight additional chapters expand algebraic expressions/equations, patterns, spatial sense, measurement, statistics, probability and proportional reasoning.
- **Physics:** seven additional chapters expand density/pressure, motion graphs, Newton's laws and momentum, heat capacity/latent heat, waves, magnetism/electromagnetic induction and analogue electronics.

The curriculum outline is intended to make missing chapters visible rather than hide them. Chapter counts alone do not establish full coverage: learning indicators, diagrams, worked examples, practical investigations, embedded simulations and assessment questions still need a systematic audit and teacher review. Additional Mathematics and Biology also remain subject to that audit. Do not mark SHS 1 complete or unlock later years until this review is finished.


## Navigation and update reliability — 28 November 2026

- Reworked SHS strand topic entries into full-width, touch-friendly buttons so the complete topic row opens the corresponding textbook chapter on mobile.
- Improved topic opening: the textbook chapter panel is expanded before scrolling, and an explicit message is shown if a chapter target is missing.
- Updated the service-worker cache version to invalidate the previous app shell and request a service-worker update when the app loads.
- The page remains network-first for HTML, with the cached page retained as an offline fallback.

These changes improve navigation and release visibility. They do **not** certify that every SHS 1 curriculum indicator, explanation, diagram, practical activity, quiz or simulation has passed a complete subject-teacher audit. SHS 1 remains the required completion priority across all nine subjects; SHS 2 and SHS 3 stay locked.


## SHS 1 assessment development — 29 November 2026

- Added topic-specific **Objectives (MCQ)** sets for all five dedicated Core PEH Year One sub-strands: sports career pathways, traditional dances, gymnastics, organised sports participation, and health and wellness.
- Added two structured **Theory** questions with model answers and self-check guidance for each of those five Core PEH chapters.
- The assessments remain inside each topic's Objectives and Theory tabs; no separate practice or quiz destination is required.
- This is a targeted improvement to Core PEH assessment coverage, not a declaration that all nine SHS 1 textbooks are complete. The remaining subjects still require a topic-by-topic audit of NaCCA learning indicators, notes, diagrams, practical work, MCQs and written-response questions, followed by subject-teacher review.

## SHS 1 Biology objective assessment update — 29 November 2026

- Added 36 topic-specific Biology MCQs across all 18 Year One Biology lesson chapters (two questions per chapter).
- Each question has four answer options, a keyed answer and an explanatory feedback note. The question set is selected directly from the chapter number so unrelated Biology questions are not substituted.
- Questions appear in the existing Objectives tab. Notes and Theory remain separate textbook sections; no separate practice/quiz mode was added.
- JavaScript syntax validation passed after the update. Curriculum-indicator review, browser/device interaction testing and subject-teacher review remain outstanding.

## SHS 1 Mathematics alignment audit — 29 November 2026

- The opening Mathematics lesson array contains 11 topic chapters.
- The audit found that the fourth chapter, Properties of real-number operations (`math-real-properties`), had no curriculum alignment panel even though its content and assessment existed.
- Added its learning-outcome/content-standard/indicator mapping and explanatory scope text to the existing Mathematics alignment map.
- The service-worker cache was advanced to ghana-shs-science-academy-v29 so clients can retrieve the updated application bundle.

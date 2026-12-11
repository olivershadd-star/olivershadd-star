<div align="center">

<img src="assets/anks-hero.jpg" width="100%" alt="ANKS Labs — circuits rouges, bleu électrique et détails dorés sur fond noir" />

**AUDIO SOFTWARE · ELECTRONIC INSTRUMENTS · MIDI · SOUND DESIGN**

</div>

# PROJECTS / AUDIO DEVELOPMENT

**ANKS Labs** développe principalement des outils pour créer de la musique : synthétiseurs, boîtes à rythmes, séquenceurs, effets, générateurs MIDI et applications souvent pensées pour **Ableton Live**, ainsi que quelques utilitaires. **Tous les projets sont en évolution**, à des stades très différents. Avant de télécharger, consultez chaque dépôt pour connaître **l'état du développement, les compatibilités et les licences**.

---

**ANKS Labs** mainly builds tools for making music — synthesizers, drum machines, sequencers, effects, MIDI generators and applications often designed around **Ableton Live**, alongside a few utility projects. **Everything is a work in progress**, and some projects are much further along than others. Check each repository for its **development status, compatibility and licence** before downloading.

<div align="center">

[**DRUM MACHINES & SEQUENCERS**](#drum-machines--sequencers) · [**SYNTHESIZERS**](#synthesizers) · [**GROOVEBOXES**](#grooveboxes) · [**MIDI / AUTOMATION**](#midi-generation--automation) · [**EFFECTS**](#audio-effects--processors) · [**APPLICATIONS**](#standalone-applications)

<sub>Le bouton rouge **TÉLÉCHARGER / DOWNLOAD** affiche la version publiée et ouvre la **page des releases**, avec la version la plus récente en haut, ses fichiers à télécharger et l’historique des versions précédentes. Les préversions (*pre-releases*) sont incluses. / The red **DOWNLOAD** button opens the full **Releases page**: newest published version first, downloadable files and earlier version history, including pre-releases.</sub>

</div>

---

## DRUM MACHINES & SEQUENCERS

<a href="https://github.com/olivershadd-star/Berhinger-Kick"><img src="assets/projects/kick.svg" width="100%" alt="KICK — illustration technique ANKS Labs" /></a>

**KICK** — Portage Windows indépendant de la **boîte à rythmes KICK** de Music Tribe / Behringer. Le travail reste centré sur l'original : adapter et fiabiliser le moteur, puis **reconstruire et améliorer le séquenceur** avant de faire évoluer progressivement la machine vers une véritable groovebox. Contrôle souris/clavier et recherches MIDI avec Maschine+ et LPD8.

*An independent Windows port of the original KICK drum machine. Sequencer first, expanded groovebox later.*

<a href="https://github.com/olivershadd-star/Berhinger-Kick/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/Berhinger-Kick?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de KICK / Download the latest KICK" /></a>

<sub>**Preview · version de test** · [Dépôt](https://github.com/olivershadd-star/Berhinger-Kick) · [Toutes les versions](https://github.com/olivershadd-star/Berhinger-Kick/releases)</sub>


---

<a href="https://github.com/olivershadd-star/KINETAKT"><img src="assets/projects/kinetakt.svg" width="100%" alt="KINETAKT — illustration technique ANKS Labs" /></a>

**KINETAKT** *(anciennement ELEKTAKT)* — **Séquenceur pas à pas** pour Windows, en **application autonome et en VST3 pour Ableton Live** (Live Lite compris). Inspiré de la façon de travailler des machines Elektron : **parameter locks** par pas, **trig conditions**, probabilités, micro-timing, retrigs, **longueur et vitesse par piste**, scènes avec crossfader, LFO, générateur de motifs. Chaque piste joue un **sample** ou envoie des **notes MIDI**. Rééchantillonnage, découpage, réverbe et delay partagés, 8 sorties séparées dans Live. Construit sur le moteur audio de **KICK**.

*A free step sequencer for Windows, as a standalone app and a VST3 for Ableton Live: per-step parameter locks, trig conditions, per-track length and speed, scenes, sample and MIDI tracks. Inspired by the Elektron workflow; an independent project.*

<a href="https://github.com/olivershadd-star/KINETAKT/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/KINETAKT?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de KINETAKT / Download the latest KINETAKT" /></a>

<sub>**Preview · application Windows + VST3** · [Dépôt & mode d'emploi](https://github.com/olivershadd-star/KINETAKT) · [Toutes les versions](https://github.com/olivershadd-star/KINETAKT/releases)</sub>


---

## SYNTHESIZERS

<a href="https://github.com/olivershadd-star/MS1"><img src="assets/projects/ms1.svg" width="100%" alt="MS1 — illustration technique ANKS Labs" /></a>

**MS1** — **Synthétiseur wavetable** C++ / JUCE pour VST3 et Windows autonome : deux oscillateurs, modulation, filtres, séquenceur, resampling, rack de quatre slots FX, **213 presets** annoncés dans le dépôt. Un instrument déjà riche, mais encore en évolution et à tester en conditions musicales réelles.

*A wavetable synthesizer with modulation, effects, presets and sequencing — actively developed, not yet a polished final release.*

<a href="https://github.com/olivershadd-star/MS1/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/MS1?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de MS1 / Download the latest MS1" /></a>

<sub>**Version de test · développement actif** · [Dépôt](https://github.com/olivershadd-star/MS1) · [Toutes les versions](https://github.com/olivershadd-star/MS1/releases)</sub>


---

<a href="https://github.com/olivershadd-star/MODULAR"><img src="assets/projects/modular.svg" width="100%" alt="MODULAR — illustration technique ANKS Labs" /></a>

**MODULAR** — **Synthétiseur hybride / laboratoire DSP** : excitations WAV, corps résonants, FM, séquenceur et chaîne de **six emplacements** avec **treize traitements** (granulaire, filtres, saturation, effets spectraux, phaser, delay…). Modulaire par ses chaînes d'effets et son approche expérimentale du son.

*Hybrid synthesis and sound-design laboratory with six effect slots and thirteen DSP treatments.*

<a href="https://github.com/olivershadd-star/MODULAR/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/MODULAR?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de MODULAR / Download the latest MODULAR" /></a>

<sub>**Expérimental** · [Dépôt & documentation](https://github.com/olivershadd-star/MODULAR) · [Toutes les versions](https://github.com/olivershadd-star/MODULAR/releases)</sub>


---

<a href="https://github.com/olivershadd-star/MOOGER"><img src="assets/projects/mooger.svg" width="100%" alt="MOOGER — illustration technique ANKS Labs" /></a>

**MOOGER** — **Synthétiseur semi-modulaire original**, avec deux oscillateurs, patching virtuel, filtre, VCA, modulation CV, séquenceur huit pas et voix de percussion indépendante. L'idée est d'explorer les interactions entre modules, pas de prétendre reproduire les circuits d'un instrument de marque.

*Original semi-modular synth with virtual patch cables, CV modulation, sequencer and a separate percussion voice.*

<a href="https://github.com/olivershadd-star/MOOGER/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/MOOGER?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de MOOGER / Download the latest MOOGER" /></a>

<sub>**Prototype · tests Windows documentés** · [Dépôt](https://github.com/olivershadd-star/MOOGER) · [Toutes les versions](https://github.com/olivershadd-star/MOOGER/releases)</sub>


---

<a href="https://github.com/olivershadd-star/SWARM"><img src="assets/projects/swarm.svg" width="100%" alt="SWARM — illustration technique ANKS Labs" /></a>

**SWARM** — Synthé expérimental à **deux essaims de sept oscillateurs**, detune, largeur stéréo, filtre et **morphing XY** entre scènes. Une recherche sur les textures larges et les mouvements de timbre.

*Dual oscillator-swarm synthesis with four-scene XY morphing and expressive timbral motion.*

<a href="https://github.com/olivershadd-star/SWARM/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/SWARM?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de SWARM / Download the latest SWARM" /></a>

<sub>**Prototype · validation complète Windows/VST3 à poursuivre** · [Dépôt & architecture](https://github.com/olivershadd-star/SWARM) · [Toutes les versions](https://github.com/olivershadd-star/SWARM/releases)</sub>


---

## GROOVEBOXES

<a href="https://github.com/olivershadd-star/RMC7"><img src="assets/projects/rmc7.svg" width="100%" alt="RMC7 — illustration technique ANKS Labs" /></a>

**RMC7** — **Groovebox à six pistes** pour Windows, proposée en **VST3 et application autonome**. Séquenceur avec 16 clips par piste, pistes de batterie, synthèse TONE, sampler et looper, scènes, automatisations, effets et fonctions Scatter. Sa façade et sa navigation s'inspirent des grooveboxes Roland, mais le projet est indépendant. Chargement de samples personnels et kits de batterie synthétisés.

*A six-track Windows groovebox in VST3 and standalone formats, with clip sequencing, drum and synthesis tracks, sampling, looping, scenes and performance effects. Independently developed, with a hardware-inspired workflow.*

<a href="https://github.com/olivershadd-star/RMC7/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/RMC7?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de RMC7 / Download the latest RMC7" /></a>

<sub>**Développement actif · Windows VST3 + standalone** · [Dépôt & mode d'emploi](https://github.com/olivershadd-star/RMC7) · [Toutes les versions](https://github.com/olivershadd-star/RMC7/releases)</sub>


---

<a href="https://github.com/olivershadd-star/LABS-ONE"><img src="assets/projects/labs-one.svg" width="100%" alt="LABS ONE — illustration technique ANKS Labs" /></a>

**LABS ONE** — **Groovebox portable Windows à seize pads** associant samples et instruments intégrés. Dans **TONE**, possibilité de charger les moteurs **MS1** ou **MODULAR** ; programmation en STEP, jeu et édition en KEYBOARD, arpégiateur, blocs de patterns, scènes avec crossfader et export WAV du master ou des pistes séparées. La version distribuée comprend une démo et un guide d'utilisation.

*A portable 16-pad Windows groovebox combining samples with integrated MS1 and MODULAR synth engines. Step programming, piano-roll editing, arpeggiator, pattern blocks, crossfading and WAV master or stem export.*

<a href="https://github.com/olivershadd-star/LABS-ONE/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/LABS-ONE?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de LABS ONE / Download the latest LABS ONE" /></a>

<sub>**Groovebox Windows portable · version de développement** · [Dépôt & mode d'emploi](https://github.com/olivershadd-star/LABS-ONE) · [Toutes les versions](https://github.com/olivershadd-star/LABS-ONE/releases)</sub>


---

## MIDI GENERATION & AUTOMATION

<a href="https://github.com/olivershadd-star/MLG-Alpha"><img src="assets/projects/mlg-alpha.svg" width="100%" alt="MLG ALPHA — illustration technique ANKS Labs" /></a>

**MLG ALPHA** — **Générateur de lignes MIDI pour Max for Live** : rythmes, basses, arpèges, mélodies et nappes. Génération guidée par gamme, probabilités, instructions textuelles, seeds et variations ; le README annonce une bibliothèque de **32 888 lignes**. Le résultat peut être écrit dans les clips d'Ableton.

*A Max for Live MIDI idea generator: rhythmic and melodic lines, guided variation and Ableton clip writing.*

<a href="https://github.com/olivershadd-star/MLG-Alpha/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/MLG-Alpha?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de MLG ALPHA / Download the latest MLG ALPHA" /></a>

<sub>**Alpha · Max for Live (+ VST3 optionnel dans le même ZIP)** · [Dépôt & mode d'emploi](https://github.com/olivershadd-star/MLG-Alpha) · [Toutes les versions](https://github.com/olivershadd-star/MLG-Alpha/releases)</sub>


---

<a href="https://github.com/olivershadd-star/CURVE-EDITOR-M4L"><img src="assets/projects/curve-editor.svg" width="100%" alt="CURVE EDITOR M4L — illustration technique ANKS Labs" /></a>

**CURVE EDITOR M4L** — **Éditeur d'automation MIDI CC pour Ableton / Max for Live**, issu des recherches Curve Mini. **Huit lignes de courbes** indépendantes, canal et CC réglables, fenêtre graphique, pages Destination et Décrire/Code, import/export de sessions et courbes MIDI. Il génère des mouvements de paramètres, pas des sons.

*Draw up to eight MIDI CC automation curves in a dedicated Max for Live editor, with export and editable destinations.*

<a href="https://github.com/olivershadd-star/CURVE-EDITOR-M4L/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/CURVE-EDITOR-M4L?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de CURVE EDITOR M4L / Download the latest CURVE EDITOR M4L" /></a>

<sub>**Module Max for Live en développement** · [Dépôt, installation & tests](https://github.com/olivershadd-star/CURVE-EDITOR-M4L) · [Toutes les versions](https://github.com/olivershadd-star/CURVE-EDITOR-M4L/releases)</sub>


---

## AUDIO EFFECTS & PROCESSORS

<a href="https://github.com/olivershadd-star/ANKS-FX-SUITE"><img src="assets/projects/fx-suite.svg" width="100%" alt="ANKS FX SUITE — illustration technique ANKS Labs" /></a>

**ANKS FX SUITE** — Point de regroupement des effets ANKS Labs : une **suite de 23 effets en chantier**, intégrant notamment les travaux sur **Triple Drive** (trois étages de distorsion) et d'autres modules de traitement. L'objectif est de centraliser le développement plutôt que créer un dépôt par effet.

*A unified home for twenty-three effects under development, including the Triple Drive distortion engine.*

<a href="https://github.com/olivershadd-star/ANKS-FX-SUITE/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/ANKS-FX-SUITE?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de ANKS FX SUITE / Download the latest ANKS FX SUITE" /></a>

<sub>**Suite FX en chantier · les 23 effets dans un seul ZIP** · [Dépôt de la suite](https://github.com/olivershadd-star/ANKS-FX-SUITE) · [Toutes les versions](https://github.com/olivershadd-star/ANKS-FX-SUITE/releases)</sub>


---

<a href="https://github.com/olivershadd-star/BEAT-JUGGLING"><img src="assets/projects/beat-juggling.svg" width="100%" alt="BEAT JUGGLING — illustration technique ANKS Labs" /></a>

**BEAT JUGGLING** — **Module VST3 de passe-passe rythmé** pour Ableton : deux platines virtuelles, chargement de sons, quatre patterns, blocs de lecture, scratch, backspin, roll et inversion. Le logiciel organise les allers-retours entre deux sources sur une grille synchronisée au tempo.

*Sequenced two-deck beat juggling, with timed cuts, scratch-like movements and four editable patterns.*

<a href="https://github.com/olivershadd-star/BEAT-JUGGLING/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/BEAT-JUGGLING?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de BEAT JUGGLING / Download the latest BEAT JUGGLING" /></a>

<sub>**Prototype VST3 + application** · [Dépôt & fonctionnement](https://github.com/olivershadd-star/BEAT-JUGGLING) · [Toutes les versions](https://github.com/olivershadd-star/BEAT-JUGGLING/releases)</sub>


---

<a href="https://github.com/olivershadd-star/FRAGMENT-ENGINE"><img src="assets/projects/fragment-engine.svg" width="100%" alt="FRAGMENT ENGINE — illustration technique ANKS Labs" /></a>

**FRAGMENT ENGINE** — **Effet stutter / beat repeat** qui capture des fragments et les répète au rythme du morceau, avec modes Pattern et Step pour varier la hauteur. Moteur C++20 et intégration VST3 en développement.

*A rhythmic fragment-capture and repeat processor, including pitch-step patterns.*

<a href="https://github.com/olivershadd-star/FRAGMENT-ENGINE/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/FRAGMENT-ENGINE?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de FRAGMENT ENGINE / Download the latest FRAGMENT ENGINE" /></a>

<sub>**Prototype · validation Windows/Ableton à poursuivre** · [Dépôt & documentation](https://github.com/olivershadd-star/FRAGMENT-ENGINE) · [Toutes les versions](https://github.com/olivershadd-star/FRAGMENT-ENGINE/releases)</sub>


---

## STANDALONE APPLICATIONS

<a href="https://github.com/olivershadd-star/STAKER"><img src="assets/projects/stacker.svg" width="100%" alt="STACKER — illustration technique ANKS Labs" /></a>

**STACKER** — **Empileur autonome de loops**, ni synthé ni DAW complet. Seize lignes avec volumes, effets et mise au tempo, séquenceur de relances, blocs A–H, composition par empilement et export **WAV ou projet Ableton**. Le dépôt s'appelle encore `STAKER` et le programme `Empileur.exe`, tandis que le projet est présenté ici sous le nom **Stacker**. Une déclinaison mobile est envisagée.

*A standalone loop-stacking workspace with sixteen lanes, pattern blocks and Ableton project export. A mobile adaptation is planned, not released.*

<a href="https://github.com/olivershadd-star/STAKER/releases"><img src="https://img.shields.io/github/v/release/olivershadd-star/STAKER?include_prereleases&sort=date&display_name=tag&style=for-the-badge&logo=github&logoColor=F7FAFF&label=T%C3%89L%C3%89CHARGER%20%2F%20DOWNLOAD&labelColor=10151E&color=EF343E" alt="Télécharger la dernière version de STACKER / Download the latest STACKER" /></a>

<sub>**Application Windows en développement** · [Dépôt & mode d'emploi](https://github.com/olivershadd-star/STAKER) · [Toutes les versions](https://github.com/olivershadd-star/STAKER/releases)</sub>


---

<a href="https://github.com/odoare/Mango"><img src="assets/projects/mango.svg" width="100%" alt="MANGO / FX-MECHANICS — illustration technique ANKS Labs" /></a>

**MANGO / FX-MECHANICS** — Projet open source original d'**Olivier Doaré**, étudié au laboratoire : **séquenceur de blocs d'effets** avec plusieurs pistes, glitch, stutter, mangling et empilement de traitements suivant la grille rythmique. C'est davantage un outil de manipulation audio par blocs qu'un synthétiseur. Le fork ANKS Labs reste **privé** ; aucune adaptation ANKS téléchargeable n'est annoncée.

*An open-source effect-block sequencer under private ANKS Labs study. Original project by Olivier Doaré; no public ANKS build.*

<sub>**Étude / adaptation privée · crédits et licence de l'auteur d'origine** · [Projet original & documentation](https://github.com/odoare/Mango)</sub>


**Autres expérimentations / Other experiments :** [Curve Pilot — hébergement VST3 & courbes](https://github.com/olivershadd-star/CURVE-PILOT) · [Curve Mini — recherche archivée](https://github.com/olivershadd-star/Curve-Mini) · [Surge XT — source ouverte étudiée](https://github.com/surge-synthesizer/surge). Ces pistes ne sont pas annoncées comme des releases stables.

---

# ABOUT ANKS LABS / QUI SOMMES-NOUS ?

## ANKS LABS — PRÉSENTATION

**ANKS Labs** est un laboratoire indépendant de création et d'expérimentation consacré à la production musicale électronique. Il explore les **instruments virtuels, les moteurs audio, les effets VST3, les applications Windows, les séquenceurs, le contrôle MIDI** et, ponctuellement, de petits outils utilitaires.

Le laboratoire développe ses propres idées, mais étudie aussi des **projets open source** pour comprendre leur architecture, les adapter à d'autres machines ou méthodes de travail et expérimenter de nouvelles possibilités. Les sources ouvertes de [Music Tribe / Behringer](https://github.com/MusicTribeOpenSource), les architectures de [Surge XT](https://github.com/surge-synthesizer/surge) ou le travail d'[Olivier Doaré sur Mango](https://github.com/odoare/Mango) constituent des exemples de cette curiosité technique. Les marques et licences restent celles de leurs auteurs.

### ANKS / ANIKI SHAD

**ANKS**, porté par **Aniki Shad**, fait le lien entre la passion pour la musique et l'expérimentation technique. Après **plus de trente ans de passion musicale**, mais sans formation classique en programmation, l'arrivée des outils d'intelligence artificielle a ouvert une possibilité nouvelle : **fabriquer et adapter lui-même les instruments et logiciels qu'il voulait utiliser**.

Le *vibe coding* ne sert pas ici uniquement à produire rapidement des logiciels destinés à la vente. C'est avant tout une façon **d'apprendre en construisant, d'essayer, de se tromper, de corriger et de partager**. La musique reste le point de départ ; le code, les machines et l'IA sont des moyens.

ANKS Labs travaille et échange avec des **musiciens, des passionnés et de petits producteurs indépendants**, dont les projets donnent un terrain concret à ces expérimentations. La démarche n'est **pas systématiquement commerciale** : elle privilégie la curiosité, l'autonomie et la circulation des idées.

### NOTRE PHILOSOPHIE

**Tester, comprendre, transformer et partager.** Si un outil fonctionne, autant l'utiliser pour faire de la musique. S'il peut être amélioré, autant essayer. Et si un autre développeur propose une bonne idée, autant dialoguer, apprendre et améliorer encore — dans le respect des licences.

**Vous ne savez pas coder ?** Testez les versions disponibles, faites du son et partagez vos retours. **Vous codez aussi ?** Forkez les projets lorsque leurs licences le permettent, apportez vos modifications et montrez ce que vous avez construit. L'échange fonctionne dans les deux sens.

> **Nous n'avons pas tous appris à programmer. Mais nous pouvons apprendre à construire.**
>
> **BUILD. BREAK. REWIRE. LISTEN. SHARE.**

---

## ANKS LABS — PRESENTATION

**ANKS Labs** is an independent laboratory dedicated to experimental tools for electronic music production: **virtual instruments, audio engines, VST3 effects, Windows applications, sequencers, MIDI control systems** and occasional utility software.

The lab develops original ideas while studying **open-source projects** to understand how they work, adapt them to different workflows and explore new possibilities. Sources from [Music Tribe / Behringer](https://github.com/MusicTribeOpenSource), [Surge XT](https://github.com/surge-synthesizer/surge) and [Mango by Olivier Doaré](https://github.com/odoare/Mango) are examples of the technical landscape we explore. Original authors, trademarks and licences remain fully acknowledged.

### ANKS / ANIKI SHAD

**ANKS**, represented by **Aniki Shad**, connects a long-standing passion for music with technical experimentation. After **more than thirty years of making and exploring music**, but without a traditional programming background, AI-assisted development opened a new door: **building and adapting the software instruments and tools he actually wanted to use**.

Here, *vibe coding* is not merely a shortcut to mass-produce software for sale. It is a way **to learn by building, experiment, make mistakes, fix things and share discoveries**. Music comes first; code and AI are tools for getting there.

ANKS Labs exchanges ideas with **musicians, enthusiasts and small independent producers** whose music provides a real-world testing ground. There is **no systematic commercial agenda**: curiosity, independence and knowledge-sharing come first.

### OUR PHILOSOPHY

**Test, understand, transform and share.** If a tool works, make music with it. If it can be improved, experiment. If another developer has a better idea, learn from it and keep building — while respecting applicable licences.

**Not a developer?** Try available builds, create music and share your feedback. **Writing code yourself?** Fork projects where the licence permits it, show your modifications and exchange ideas with us. Collaboration should go both ways.

> **We may not all have learned to code. But we can learn to build.**
>
> **BUILD. BREAK. REWIRE. LISTEN. SHARE.**

### AU-DELÀ DES MACHINES — AI, PROMPTS & METHODS

Au-delà des VST et des machines, **ANKS Labs développe aussi des méthodes** : générateurs de prompts pour l'IA musicale (dont l'approche **ANKS Sound Editor**), conception de rythmes et de textures, *vibe coding* appliqué à l'audio, documentation de passation, tests reproductibles et méthodes de collaboration avec les IA. Le but est de rendre ces pratiques compréhensibles et utiles, même sans formation de développeur.

Beyond VSTs and hardware, **ANKS Labs also develops methods**: musical-AI prompt generators (including **ANKS Sound Editor**), rhythm and sound-design workflows, AI-assisted coding, handover documentation, repeatable testing and ways to collaborate with AI systems. The aim is to make these tools genuinely useful to music makers, including those without a programming background.

**Un programme qui compile n'est pas forcément un programme qui sonne bien. / A successful build does not replace listening and real musical testing.**

---

## MUSIC CONNECTION — HURk

**Vous voulez savoir ce que ces expérimentations donnent musicalement ?** Écoutez **HURk**, projet de musique électronique industrielle, où se rencontrent créations assistées par IA musicale, travail sonore et outils conçus ou expérimentés au sein d'ANKS Labs.

**Curious about the music behind these experiments?** Discover **HURk**, an industrial electronic music project combining AI-assisted music creation, sound design and software developed or tested within ANKS Labs.

<div align="center">

[![Spotify HURk](https://img.shields.io/badge/SPOTIFY-LISTEN_TO_HURk-10151E?style=for-the-badge&logo=spotify&logoColor=1ED760)](https://open.spotify.com/intl-fr/artist/35kgknATs5ibL9zNGeA8ui)
[![SoundCloud HURk](https://img.shields.io/badge/SOUNDCLOUD-LISTEN_TO_HURk-10151E?style=for-the-badge&logo=soundcloud&logoColor=FF6033)](https://soundcloud.com/hurk666)

</div>

---

## SHARING, LICENCES & CONTRIBUTIONS / PARTAGE ET CONTRIBUTIONS

### Attribution / Reconnaissance du travail

**FR —** ANKS Labs encourage la réutilisation de ses contributions originales lorsque la licence du projet le permet. Si vous construisez un nouvel instrument ou effet à partir de notre code, merci de créditer **Aniki Shad / ANKS Labs**, d'indiquer le projet source et de conserver les mentions requises par sa licence. Les auteurs et licences des composants tiers doivent également être respectés. Les conditions juridiquement applicables restent celles de chaque dépôt, notamment son éventuel fichier `ATTRIBUTION.md`. Cette politique ne change aucune licence et ne rend pas les dépôts sans licence librement réutilisables.

**EN —** ANKS Labs welcomes reuse of its original contributions where the project licence permits it. When building on our code, please credit **Aniki Shad / ANKS Labs**, identify the original project and preserve the notices required by its licence. Respect all third-party authors and licences as well. Each repository's applicable licence and any attribution terms govern reuse; this policy does not relicense any project.

Suggested credit: **Based on code from [project name] — Aniki Shad / ANKS Labs.**



**ANKS Labs** encourage les tests, les retours, les forks et le partage des améliorations. Mais **un dépôt public n'est pas automatiquement un logiciel libre** : vérifiez la licence propre à chaque projet avant de copier, modifier ou redistribuer son code. Les portages de Music Tribe et l'étude de Mango restent soumis aux licences de leurs auteurs et composants respectifs. Les noms de marques appartiennent à leurs titulaires ; ces expérimentations sont indépendantes.

**ANKS Labs** welcomes testing, feedback, forks and shared improvements. However, **a public repository is not automatically open-source software**: check its actual licence before copying, modifying or redistributing code. Music Tribe adaptations and Mango research remain subject to their authors' and dependencies' licences. Trademarks belong to their owners; these projects are independent.

---

## CONTACT, FEEDBACK & COLLABORATION

Un bug, une meilleure idée, un fork, une remarque sur le son ou une proposition de collaboration ? Utilisez les **Issues**, **Pull Requests** ou **Discussions** des dépôts publics lorsqu'elles sont activées.

Found a bug, made an improvement or built an alternative version? Use the public repositories' **Issues**, **Pull Requests** or **Discussions**, where available.

<div align="center">

**ANKS LABS — BUILD. BREAK. REWIRE. LISTEN. SHARE.**

[**ALL PUBLIC REPOSITORIES / TOUS LES PROJETS PUBLICS**](https://github.com/olivershadd-star?tab=repositories)

<sub>Independent audio development · Electronic instruments · AI-assisted creative workflows</sub>

</div>

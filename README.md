# tcg-cardshop-simulator

Foil & Fortune — Second Print

A full rewrite of Shop Floor. Same premise: you run a trading card shop. Almost everything else is new.

Cards

Cards are now generated as SVG rather than drawn as flat panels, with procedural art seeded per card — sky, horizon, element sigil and foreground framing all compose to fit whatever shape the frame gives them.

Five frame tiers: Standard → Retro → Extended Art → Borderless → Showcase
Six Showcase frames, one per set, each with its own geometry rather than a recolour — Ember Seal (a struck medallion), Tide Glass (leaded glass in an arched window), Storybook (a printed page with an illuminated capital), Constellation (a star chart with margin coordinates), Schematic (a drafting blueprint), and Deco (a stepped ziggurat over a sunburst)
Eight foil finishes built as reflectivity maps — the foil layer is shiny in some places and not others, so the pattern only appears where the light currently falls and tilting the card lights a different part of it: Non-foil, Traditional, Relief, Ripple, Cracked Ice, Moiré, Firework and Leaf
Grading slabs, a five-step rarity ladder, and frame/finish rolled independently of rarity

Gameplay

A live meta. Set values drift daily and shift hard every third day, so buying cold and selling hot is the core lever
Three things to do with a carton: shelf it, rip it, or vault it sealed to appreciate
Pricing is a real decision — a fair-value gauge, and customers who walk out if you gouge
Five customer archetypes with their own budgets, patience and targets, now with proper A* pathfinding
Checkout minigame, display case, card grading, walk-in trade offers, Friday Night tournaments, staff, upgrades and shop expansion
Four-minute days with an end-of-day ledger — rent, wages, upkeep, and eviction if you stay underwater

Presentation

Rebuilt as a rain-lit night shop: warm lamp pools against a cold street, real lighting and depth sorting, and a living window with falling rain, traffic, pedestrians, lightning and droplets crawling down the glass. New UI throughout, plus a nine-step tutorial.

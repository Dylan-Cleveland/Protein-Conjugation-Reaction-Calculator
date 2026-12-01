# Protein Conjugation Reaction Calculator

A single-page web calculator for setting up protein conjugation reactions. Enter protein A's final concentration and molecular weight, add any number of partner proteins (B, C, D…) with their molecular weights and stock concentrations, choose your molar ratios, and it tells you how many µL of each stock and of buffer to pipette into each tube. Every value updates as you type.

**Live version:** https://dylan-cleveland.github.io/Protein-Conjugation-Reaction-Calculator/

## Features

- **Fixed reaction volume and protein A concentration.** Set the reaction size (e.g. 50 µL) and the final concentration of A (µg/mL).
- **Unlimited partner proteins.** Add, rename and remove partners. Each one has its own molecular weight (kDa) and stock concentration (mg/mL).
- **Flexible molar ratios.** Add as many reactions as you need, each with its own ratio (e.g. A:B:C = 1:5:2). Presets cover common series such as 1:5 → 5:1.
- **Pipetting table.** For each reaction, the volume of A stock, each partner stock and buffer.
- **Concentrations by partner.** Molar concentration (nM), mass concentration (µg/mL), mass per tube (µg) and stock volume for every partner.
- **Tube diagram.** A to-scale drawing of each tube's contents.
- **Built-in checks.** Warns when the volumes add up to more than the reaction volume, or when a volume is under 0.5 µL and hard to pipette accurately.
- **Stock totals.** Total volume of each stock needed across all reactions and replicates.
- **Copy to spreadsheet.** Copies both tables as tab-separated text for Excel or an electronic lab notebook.
- **Remembers your inputs** in your own browser (localStorage). Nothing is sent to a server.

## How it calculates

| Step | Formula |
|---|---|
| Molarity of A | [A] (nM) = c<sub>A</sub> (µg/mL) × 1000 ÷ MW<sub>A</sub> (kDa) |
| Molarity of each partner X | [X] (nM) = [A] (nM) × (X ÷ A) |
| Mass concentration of X | [X] (µg/mL) = [X] (nM) × MW<sub>X</sub> (kDa) ÷ 1000 |
| Mass of X per tube | X (µg) = [X] (µg/mL) × V (µL) ÷ 1000 |
| Volume of stock to add | X (µL) = X (µg) ÷ stock (mg/mL) |
| Buffer | V − A − ΣX |

**Example:** in a 50 µL reaction, 50 µg/mL of a 150 kDa protein A is 333 nM. At a 1:5 ratio with a 50 kDa protein B, B should be 1,667 nM, which is 83.3 µg/mL or 4.17 µg per tube. From 1 mg/mL stocks, that means adding 4.17 µL of B, 2.5 µL of A and 43.3 µL of buffer.

## Usage

Open `index.html` in any modern browser. You don't need to install or build anything. The only thing it loads from the internet is its fonts.

To host it yourself on GitHub Pages: go to **Settings → Pages**, set the source to *Deploy from a branch*, choose `main` and `/ (root)`, and save.

## Notes

- Ratios are **molar**, not mass ratios.
- Results assume that the stock concentrations are accurate and that the proteins are 100% active and monomeric. Check your stock concentrations by A280 or BCA before you set up reactions.

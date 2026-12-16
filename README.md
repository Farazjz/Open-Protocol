# Open-Protocol

A shared protocol library for **Lab Assist** — the voice-controlled lab protocol
timer for Android ([github.com/Farazjz/Lab-Assist](https://github.com/Farazjz/Lab-Assist)).

Every `.json` file in this repository is a ready-made, real-world laboratory
protocol. In the app, tap **Protocol library** on the home screen and the app
fetches this repository, lists every protocol here, and copies the one you
choose into your own library — no typing needed.

## Protocols included

| File | Protocol | Steps | Total time |
| --- | --- | --- | --- |
| `adherent-cell-passaging-t25.json` | Adherent Cell Passaging (T25) | 11 | ~42 min |
| `thawing-cryopreserved-cells.json` | Thawing Cryopreserved Cells (Vial Recovery) | 8 | ~21 min |
| `cell-counting-trypan-blue.json` | Cell Counting with Trypan Blue (Hemocytometer) | 7 | ~10 min |
| `lipofectamine-3000-transfection-24well.json` | Lipofectamine 3000 Transfection (24-well) | 8 | ~33 min |
| `immunofluorescence-staining-adherent.json` | Immunofluorescence Staining (Adherent Cells) | 12 | ~4.5 h |
| `lactobacillus-rhamnosus-gg-culture-passage.json` | Lactobacillus rhamnosus GG Culture & Passage (MRS) | 14 | ~62 min |
| `lactobacillus-reuteri-culture-passage.json` | Lactobacillus reuteri Culture & Passage (MRS) | 14 | ~62 min |
| `lactobacillus-crispatus-culture-passage.json` | Lactobacillus crispatus Culture & Passage (MRS + Cysteine) | 14 | ~62 min |
| `pseudomonas-aeruginosa-culture-passage.json` | Pseudomonas aeruginosa (PAO1 / PA14) Culture & Passage (LB) - BSL-2 | 11 | ~37 min |
| `staphylococcus-aureus-culture-passage.json` | Staphylococcus aureus (RN4220 / JE2) Culture & Passage (TSB) - BSL-2 | 13 | ~50 min |
| `escherichia-coli-k12-culture-passage.json` | E. coli (K-12 / DH5 alpha / BL21) Culture & Passage (LB) | 14 | ~45 min |
| `bacillus-subtilis-168-culture-passage.json` | Bacillus subtilis 168 Culture & Passage (LB) | 13 | ~60 min |
| `streptomyces-coelicolor-culture-passage.json` | Streptomyces coelicolor Culture & Spore Maintenance (MS) | 13 | ~55 min |
| `mycobacterium-smegmatis-culture-passage.json` | Mycobacterium smegmatis mc2 155 Culture & Passage (7H9) | 13 | ~52 min |
| `vibrio-natriegens-culture-passage.json` | Vibrio natriegens (Vmax) Culture & Passage (BHIv2) | 13 | ~46 min |

Timed durations cover the hands-on bench work only; steps that say "incubate
overnight" or "check after 24–48 h" carry that instruction in their notes, not
in their timer.

## File format

One protocol per file, saved at the repository root with a `.json` extension:

```json
{
  "id": "unique-protocol-id",
  "name": "Protocol name shown in the app",
  "steps": [
    {
      "id": "unique-step-id",
      "title": "Short step name shown while the timer runs",
      "detail": "Optional longer instructions, read aloud by text-to-speech",
      "seconds": 300
    }
  ]
}
```

Rules:

- `seconds` is the countdown length for the step (use `0` for untimed steps).
- Write the spoken-friendly detail in words ("5 millilitres", "37 degrees",
  "70 percent") — the app reads it aloud with text-to-speech.
- The app regenerates `id` values when a protocol is imported, so duplicate
  ids across files are harmless.

## Adding a protocol

1. Create a `.json` file following the format above (one protocol per file).
2. Upload it to the root of this repository — via the GitHub web UI
   (the **Add file → Upload files** page) or a pull request.
3. Open Lab Assist, tap **Protocol library** and pull to refresh — your
   protocol appears in the list.

## Disclaimer

These protocols are starting points for trained personnel working in a proper
laboratory. Always adapt them to your cell line, reagents and institutional
safety rules, and follow the manufacturer's instructions for your reagents.

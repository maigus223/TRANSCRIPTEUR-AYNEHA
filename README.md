# Transcripteur AYNEHA

Outil web (PWA, utilisable hors connexion) qui transcrit le songhay tapé en lettres latines (forme phonétique) vers l'écriture **AYNEHA**, affichée de droite à gauche, et, dans l'autre sens, un texte AYNEHA vers les lettres latines.

*Web tool (installable, offline-capable) that transcribes phonetic Songhay typed in Latin letters into the AYNEHA script, shown right to left, and the other way round, AYNEHA text into Latin letters.*

**En ligne / Live : https://maigus223.github.io/TRANSCRIPTEUR-AYNEHA/**
Site officiel : https://ayneha.org

## Règles de transcription
- voyelle + n (simple) = voyelle nasalisée ; lettre doublée = accent double
- n en fin de mot de plus de trois lettres = N muette ; consonne qui n'est pas suivie d'une voyelle = muette
- sh / š → Ʃ · c / tch → TƩ · dj, ou di + voyelle → DJ · ny, ou ni + voyelle, ou ɲ → Ɲ · ŋ → Ŋ · v → w
- ŋ au début d'un mot devant une consonne (ŋda, ŋga) → Ŋ muette ; n en début de mot devant une consonne : nb, np → mb, mp ; nm → mm ; devant toute autre consonne → ŋ (nda → ŋda)
- ng, gn → les deux lettres, la première muette
- ɛ, ɔ saisis directement = voyelles ouvertes ; è / ê → ɛ, ô → ɔ
- chiffres, virgule et point-virgule : caractères AYNEHA ; point d'interrogation inversé (⸮)
- Dans l'autre sens (⇄) : chaque caractère AYNEHA donne une seule forme latine, celle du lexique (ã ẽ ĩ õ ũ, ɛ ɔ, lettres doublées, Ʃ = sh, TƩ = c, DJ = dj, Ɲ = ɲ, Ŋ = ŋ)

## Fonctions
- Touches rapides : ŋ ɲ ɛ ɔ et voyelles nasales
- Copie **pour WhatsApp / Word** (texte déjà retourné pour les applications qui ne gèrent pas le droite-à-gauche), copie **en ordre normal**, copie des codes Unicode
- Détail de la transcription mot par mot, installation sur l'écran d'accueil
- Bouton **⇄** : AYNEHA → latin, avec le clavier AYNEHA à l'écran (même disposition que l'application AYNEHA Keyboard) ; copie du texte latin

## Version 4.0.1 (21 déc. 2026)

- Règle complète de l'auteur, en début de mot, n devant une consonne : nb, np → mb, mp ; nm → mm ; devant toute autre consonne → ŋ (nw → ŋw, ng → ŋg, nt → ŋt, nl → ŋl, ns → ŋs, nc → ŋc, nr → ŋr, nd → ŋd).

## Version 4.0
- Transcription dans les deux sens : latin → AYNEHA et AYNEHA → latin (bouton ⇄), avec le clavier AYNEHA à l'écran
- Même moteur que le transcripteur de ayneha.org (`ayneha.js`) : règles du 13 octobre 2026 (gn, ng), ŋ en début de mot, n en début de mot devant une consonne (nb, np → mb, mp ; nm → mm ; sinon → ŋ)
- Police **Ayneha Pro 4.0**
- Numéro de version affiché sous le titre

## Version 3.0
- Police **Ayneha Pro**, caractères du **plan 16** (U+10FF7C-U+10FFDD), comme le clavier, les applications et le site
- Vrai affichage de droite à gauche : le texte reste dans l'ordre de lecture, chaque caractère est placé de droite à gauche
- Thème bleu nuit et orange, nouveau logo
- Mises à jour automatiques : page servie « réseau d'abord » ; changer le même numéro dans `version.txt`, `manifest.json` et `sw.js` à chaque mise en ligne

## Développement
HTML/CSS/JS sans dépendance. `ayneha.js` (moteur de transcription, le même que sur ayneha.org), `clavier.js` (clavier AYNEHA) et la police `ayneha-pro.woff2` doivent rester à côté de `index.html`.

## Contribuer
Un cas de transcription incorrect ? Ouvrez une *Issue* avec le mot saisi et le résultat attendu.

## Licence / License
- **Code** : GNU GPL v3.0 ou ultérieure (voir [LICENSE](LICENSE)). / Code: GNU GPL v3.0 or later.
- **Police Ayneha Pro** : SIL Open Font License 1.1 (voir [OFL.txt](OFL.txt)). / Font: SIL OFL 1.1.
- **Nom « AYNEHA », logos et identité visuelle** : non couverts par la GPL. / The AYNEHA name, logos and visual identity are not covered by the GPL.

**Concepteur et créateur : Mahamadou Issiaka MAIGA (MAIGUS)**
Contact : gwokmt2q@duck.com · Omniglot : https://www.omniglot.com/conscripts/ayneha.htm

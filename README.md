# FateStay-assets

## Character portraits

The `chars/` folder contains AI-generated, white-background anime portraits for the FateStay card. There are 756 independent portraits and 766 WebP file keys, including 10 compatibility aliases.

`character-portraits.json` records character names, periods and variants, aliases, worldbook UIDs, image hashes, conditional gender selection and intentional omissions. Generic Fujimaru Ritsuka aliases require the current profile gender; male and female portraits remain separate from Ritsuka Suse.

Twelve targets without a sufficiently reliable usable appearance reference are left blank, along with one collective entry. Generation used original-work references where available. The manifest records the limits of independent reference checking for the earliest portraits; fine details can differ from the original artwork.

## Card media

`card-media/` holds the images that used to be embedded in the FateStay card (`fate_media_pack`). Moving them out keeps the card light enough for SillyTavern on Android/Termux.

- `portraits/`: four reference portraits referenced as `fate-media-asset:uidNNN`.
- `npc/`: 29 NPC dialogue avatars.
- `endings/`: five ending reward CGs.

The card pins these files by commit through jsDelivr. Do not rename or overwrite them; add new files instead.

## Avatar supplement — 2026-11-29

The V1.12.7 supplement processes 155 listed entries: 104 newly generated portraits (including independent male and female Prelati forms), 17 reused portraits, and 35 intentional omissions for collective entries, nonhuman forms, or unavailable reliable appearance references.

atches/avatars-1129.json records the supplemental assets, original-work references, prompts, omissions, and variant selection. Its source file numbers are display indices and differ from entry UIDs. Use the versioned worldbook bindings for the matching V1.12.7 SHA-256; gender-dependent forms require the profile selector. Historical worldbook UID arrays retain their original namespace.

## Card art

`card-art/` holds the pictures that used to be embedded in the FateStay card (`fate_art_pack`): 74 chapter and event maps, 84 floor plans, and the class frames, halls, windows and emblems. All of them were drawn for this card.

- File names carry a content hash (`map/fuyuki2004.<hash>.webp`). A changed picture gets a new file name, so earlier card versions keep working.
- `plan/*.bin` are the compressed line drawings that belong to the floor plans.
- The card pins these files by commit. It asks raw.githubusercontent.com first and falls back to jsDelivr, then keeps what it has fetched in the player's browser.

Do not rename or overwrite them; add new files instead.

## Theater half-body expressions

`theater-cam/` holds transparent half-body expressions for the theater's camera layout: 148 characters, up to 10 moods each, about 1200 to 1500 px tall. One folder per character key; `w-<key>/` marks sets that are cropped higher, at the chest. Used by the FateStay card from V1.23 on.

The card pins these files by commit. Do not rename or overwrite them; add new files instead.

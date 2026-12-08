# Archives Sombres · production vidéo automatisée

🇫🇷 [Français](#français) · 🇬🇧 [English](#english)

## Français

Chaîne de production de la série TikTok / Instagram **Archives Sombres** : des histoires vraies et sombres, en français, en vidéos courtes verticales.

Un script validé devient une vidéo prête à publier : images animées, voix off, sous-titres mot à mot, musique et bruitages, puis export MP4 1080×1920. Plus de 20 vidéos ont été produites avec ce pipeline (les catacombes, l'affaire des poisons, le masque de fer, la danse de 1518, le radium…).

### Comment ça marche

1. **Script** : un fichier par vidéo, validé à la main avant toute suite.
2. **Voix** : la voix off est générée, puis alignée mot à mot à partir d'une transcription (`prepare_audio3.py`). Les silences trop longs sont raccourcis, avec de petits fondus aux raccords.
3. **Images** : chaque plan est une image fixe animée en Ken Burns, ou, dans les versions récentes, rendu image par image avec des calques animés (flammes, secousses, flashs, titres). Les plans sont rendus en parallèle (`multiprocessing`).
4. **Sous-titres** : groupes de 3 mots au plus, coupés aux fins de phrase, mot prononcé surligné en jaune. Le texte reste dans les zones visibles de TikTok et Instagram.
5. **Son** : nappe de tension et bruitages générés en Python, musique mixée sous la voix.
6. **Montage** : FFmpeg assemble le tout en MP4 1080×1920 à 30 images par seconde, avec les couvertures TikTok et Instagram.

**Règle** : aucune voix générée et aucune publication avant la validation du script par un humain.

### Contenu du dépôt

| Dossier | Rôle |
|---|---|
| `pipeline/render.py` | Moteur de montage générique : images + voix + sous-titres animés → MP4. Format d'entrée décrit dans l'en-tête et dans `pipeline/exemple-spec.json` |
| `scripts/<numéro>/` | Scripts de production de chaque vidéo : plans, sous-titres, sons, compression de la voix |
| `videos/` | Vidéos publiées, accessibles par lien direct pour la programmation des publications |
| `covers/` | Couvertures par plateforme |

### Lancer un montage

```bash
python3 pipeline/render.py pipeline/exemple-spec.json sortie.mp4
```

Le fichier de spécification donne la voix, la musique (facultative), la liste des plans avec leurs horaires et les horaires de chaque mot.

### Stack

Python, NumPy, Pillow, FFmpeg (sous-titres ASS), multiprocessing.

## English

Production pipeline for the TikTok / Instagram series **Archives Sombres**: true dark history stories, in French, as short vertical videos.

An approved script becomes a ready-to-post video: animated images, voice-over, word-by-word subtitles, music and sound effects, exported as a 1080×1920 MP4. More than 20 videos have been produced with this pipeline (the Paris catacombs, the Affair of the Poisons, the Man in the Iron Mask, the dancing plague of 1518, radium…).

### How it works

1. **Script**: one file per video, approved by hand before anything else.
2. **Voice**: the voice-over is generated, then aligned word by word from a transcription (`prepare_audio3.py`). Long silences are shortened, with short fades at the joins.
3. **Images**: each shot is a still image animated with a Ken Burns effect or, in recent versions, rendered frame by frame with animated layers (flames, shakes, flashes, titles). Shots are rendered in parallel (`multiprocessing`).
4. **Subtitles**: groups of at most 3 words, cut at sentence ends, the spoken word highlighted in yellow. Text stays inside the areas TikTok and Instagram keep visible.
5. **Sound**: tension bed and sound effects generated in Python, music mixed under the voice.
6. **Editing**: FFmpeg assembles everything into a 1080×1920 MP4 at 30 fps, plus TikTok and Instagram covers.

**Rule**: no generated voice and no publication before a human approves the script.

### Repository

| Folder | Role |
|---|---|
| `pipeline/render.py` | Generic editing engine: images + voice + animated subtitles → MP4. Input format described in the file header and in `pipeline/exemple-spec.json` |
| `scripts/<number>/` | Production scripts for each video: shots, subtitles, sounds, voice compression |
| `videos/` | Published videos, reachable by direct link for scheduling |
| `covers/` | Covers per platform |

### Render a video

```bash
python3 pipeline/render.py pipeline/exemple-spec.json output.mp4
```

The spec file gives the voice, the optional music, the list of shots with their timings and the timing of each word.

### Stack

Python, NumPy, Pillow, FFmpeg (ASS subtitles), multiprocessing.

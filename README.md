# Archives Sombres · production vidéo automatisée

Chaîne de production de la série TikTok / Instagram **Archives Sombres** : des histoires vraies et sombres, en français, en vidéos courtes verticales.

Un script validé devient une vidéo prête à publier : images animées, voix off, sous-titres mot à mot, musique et bruitages, puis export MP4 1080×1920. Plus de 20 vidéos ont été produites avec ce pipeline (les catacombes, l'affaire des poisons, le masque de fer, la danse de 1518, le radium…).

## Comment ça marche

1. **Script** : un fichier par vidéo, validé à la main avant toute suite.
2. **Voix** : la voix off est générée, puis alignée mot à mot à partir d'une transcription (`prepare_audio3.py`). Les silences trop longs sont raccourcis, avec de petits fondus aux raccords.
3. **Images** : chaque plan est une image fixe animée en Ken Burns, ou, dans les versions récentes, rendu image par image avec des calques animés (flammes, secousses, flashs, titres). Les plans sont rendus en parallèle (`multiprocessing`).
4. **Sous-titres** : groupes de 3 mots au plus, coupés aux fins de phrase, mot prononcé surligné en jaune. Le texte reste dans les zones visibles de TikTok et Instagram.
5. **Son** : nappe de tension et bruitages générés en Python, musique mixée sous la voix.
6. **Montage** : FFmpeg assemble le tout en MP4 1080×1920 à 30 images par seconde, avec les couvertures TikTok et Instagram.

**Règle** : aucune voix générée et aucune publication avant la validation du script par un humain.

## Contenu du dépôt

| Dossier | Rôle |
|---|---|
| `pipeline/render.py` | Moteur de montage générique : images + voix + sous-titres animés → MP4. Format d'entrée décrit dans l'en-tête et dans `pipeline/exemple-spec.json` |
| `scripts/<numéro>/` | Scripts de production de chaque vidéo : plans, sous-titres, sons, compression de la voix |
| `videos/` | Vidéos publiées, accessibles par lien direct pour la programmation des publications |
| `covers/` | Couvertures par plateforme |

## Lancer un montage

```bash
python3 pipeline/render.py pipeline/exemple-spec.json sortie.mp4
```

Le fichier de spécification donne la voix, la musique (facultative), la liste des plans avec leurs horaires et les horaires de chaque mot.

## Stack

Python, NumPy, Pillow, FFmpeg (sous-titres ASS), multiprocessing.

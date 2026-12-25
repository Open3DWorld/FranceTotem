# Ajouter un totem par pull request

Crée un dossier `totems/<département>-<commune>/` (exemple de forme : `34-sete`) avec :

- `totem.json`, sur le modèle de [`modele.json`](modele.json) ;
- `totem.png`, `totem.jpg` ou `totem.webp` (moins de 2 Mo), sans données de localisation dans le fichier.
- `totem.glb` (facultatif), pour le poser en 3D sur la carte : voir [les règles](https://github.com/Open3DWorld/openworldfrance/blob/main/docs/STRUCTURE.md#le-totem). Indique alors `"modele_3d": "totem.glb"`.

Exemple complet : [`34-montpellier`](34-montpellier).

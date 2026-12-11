# Variante compacte de l’hymnaire

Cette branche prépare les assets de distribution sans déplacer ni modifier les
sources GABC ou les gravures de référence conservées sur `franzoom/main`,
au commit `62f79a2202c1b2873c8badfea40bb0bae0dddb77`.

Depuis ce commit de référence, reproduire la sortie dans un dossier neuf :

```sh
python3 hymnaire-source/prepare-compact-svgs.py assets/hymnaire /tmp/hymnaire-compact
```

La sortie garde les mêmes chemins et textes, et met à jour les empreintes des
SVG. Le script réutilise les tracés identiques sans changer leurs coordonnées.
Il laisse intactes les gravures qui ne se prêtent pas à cette optimisation.

Contrôles : 188 SVG, 83 modifiés, 105 inchangés. Tous les rendus comparés
pixel par pixel avec `flutter_svg` sont identiques. Contrôle supplémentaire
à 393 px dans Inkscape. L’audit du corpus valide les 136 hymnes.
SVG bruts : 21,8 → 11,7 Mo ; ZIP des assets : 3,9 → 2,7 Mo.
Le poids d’une version installée et le rendu sur iPhone restent à vérifier.

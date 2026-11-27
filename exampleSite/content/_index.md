---
title: "3Dmol 4 Hugo Demo"
---

# 3Dmol 4 Hugo

Un module Hugo pour intégrer facilement des représentations 3D interactives de molécules et protéines avec [3Dmol.js](https://3dmol.csb.pitt.edu/) depuis **PubChem**, la **Protein Data Bank (PDB)** ou des fichiers locaux (`.sdf`, `.mol2`, `.xyz`, `.pdb`).

---

## 1. Depuis PubChem (par identifiant `cid`)

Idéal pour afficher rapidement n'importe quelle petite molécule connue, comme la caféine (`cid="2519"`), avec rotation continue sur l'axe vertical par défaut :

<div class="mol-card">
  <p><strong>Caféine (PubChem CID 2519) :</strong></p>
  {{< molecule cid="2519" show_reference=true >}}
</div>

```markdown
{{</* molecule cid="2519" */>}}
```

---

## 2. Depuis la Protein Data Bank (par code `pdb`)

Pratique pour les macromolécules et protéines avec un rendu ruban (`cartoon:color=spectrum`) :

<div class="mol-card">
  <p><strong>Protéine PDB 4N8T (rendu ruban / spectrum) :</strong></p>
  {{< molecule pdb="4N8T" style="cartoon:color=spectrum" height="450px" show_reference=true >}}
</div>

```markdown
{{</* molecule pdb="4N8T" style="cartoon:color=spectrum" height="450px" */>}}
```

---

## 3. Depuis un fichier local (`.sdf`, `.mol2`, `.xyz`, `.pdb`)

Placez votre fichier exporté (par exemple depuis MolDraw ou Avogadro) dans `static/molecules/` ou dans le dossier de l'article (Page Bundle) :

<div class="mol-card">
  <p><strong>Benzène (`static/molecules/benzene.sdf`, sans rotation automatique) :</strong></p>
  {{< molecule src="/molecules/benzene.sdf" spin="false" show_reference=true >}}
</div>

```markdown
{{</* molecule src="/molecules/benzene.sdf" spin="false" */>}}
```

<div class="mol-card">
  <p><strong>Éthanol (`static/molecules/ethanol.xyz`) :</strong></p>
  {{< molecule src="/molecules/ethanol.xyz" show_reference=true >}}
</div>

```markdown
{{</* molecule src="/molecules/ethanol.xyz" */>}}
```

---

## 4. Syntaxe raccourcie (paramètre positionnel) & alias `3dmol`

Le shortcode est utilisable sous le nom `molecule` ou `3dmol`, et détecte automatiquement si le premier argument positionnel est un identifiant PubChem (numérique ou `cid:...`), un code PDB (4 caractères ou `pdb:...`), ou un chemin de fichier :

<div class="mol-card">
  <p><strong>Aspirine (`{{</* 3dmol "2244" */>}}`) :</strong></p>
  {{< 3dmol "2244" >}}
</div>

```markdown
{{</* molecule "2519" */>}}
{{</* 3dmol "2244" */>}}
{{</* 3dmol "4N8T" "cartoon:color=spectrum" */>}}
{{</* molecule "/molecules/benzene.sdf" */>}}
```

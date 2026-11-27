# 3Dmol 4 Hugo

A Hugo Module to embed interactive 3D molecular structures in your static website, publications, and blog posts using [3Dmol.js](https://3dmol.csb.pitt.edu/).

Supports **PubChem** Compound IDs (`cid`), **Protein Data Bank** codes (`pdb`), and local or remote molecular structure files (`.sdf`, `.mol2`, `.xyz`, `.pdb`, `.cif`, `.cube`) with declarative rendering styles (`stick`, `sphere`, `cartoon`, `line`, `cross`), surfaces, automatic rotation (`spin`), and optional reference links.

Compatible with [Hugo Blox](https://hugoblox.com/) and standard Hugo sites.

---

## Installation

### As a Hugo Module (Recommended)

1. Initialize Hugo modules in your site (if not already done):
   ```bash
   hugo mod init my-site
   ```

2. Add `3dmol4hugo` to your site configuration (`hugo.yaml` or `config.yaml`):
   ```yaml
   module:
     imports:
       - path: github.com/drgoulu/3dmol4hugo
   ```

3. *(Optional)* The shortcode automatically loads `3Dmol-min.js` once per page via `.Page.Scratch`. If you want to include the module's CSS for floating containers and reference captions (unless using Hugo Blox which auto-registers hooks):
   * **In your `<head>`:**
     ```html
     {{ partial "3dmol/css.html" . }}
     ```

---

## Configuration (`config.yaml` / `hugo.yaml`)

You can define default site-wide parameters under `params.molecule`:

```yaml
params:
  molecule:
    # Default visual and interaction settings
    style: "stick:radius=0.15;sphere:scale=0.3"
    width: "100%"
    height: "350px"
    bg: "0xffffff"
    spin: "true"              # "true" (axis:y;speed:0.5), "false", or custom e.g. "axis:x;speed:1"
    float: "none"             # Options: "none", "left", "right", "center"

    # Reference / caption display & link options
    show_reference: false     # Displays identifier (e.g. PubChem CID: 2519, PDB: 4N8T) below the viewer
    link_reference: true      # Turns the reference into a clickable link to PubChem, RCSB PDB, or file URL
```

---

## Usage & Examples

You can call the shortcode using either `{{< molecule ... >}}` or `{{< 3dmol ... >}}`.

### 1. From PubChem (by Compound ID `cid`)

Ideal for quickly displaying any known small molecule, such as caffeine (`cid="2519"`):

```markdown
{{< molecule cid="2519" >}}
```

### 2. From the Protein Data Bank (by `pdb` code)

Ideal for macromolecules, proteins, and nucleic acids with ribbon (`cartoon`) rendering:

```markdown
{{< molecule pdb="4N8T" style="cartoon:color=spectrum" height="450px" >}}
```

### 3. From a local or remote file (`.sdf`, `.mol2`, `.xyz`, `.pdb`)

Place your exported file (e.g. from MolDraw or Avogadro) in `static/molecules/` or directly inside your article's Page Bundle folder:

```markdown
{{< molecule src="/molecules/ma-molecule.sdf" spin="false" >}}
```

### 4. Positional Shortcut Syntax

You can pass the identifier or file path directly as the first positional argument (and an optional style as the second positional argument):

```markdown
{{< molecule "2519" >}}
{{< molecule "4N8T" "cartoon:color=spectrum" >}}
{{< molecule "/molecules/benzene.sdf" >}}
{{< 3dmol "cid:2244" >}}
```

### 5. Reference Display & Captions

Enable `show_reference=true` or set `caption="..."` to display a clickable reference link below the viewer:

* **PubChem CID** &rarr; `https://pubchem.ncbi.nlm.nih.gov/compound/[cid]`
* **PDB** &rarr; `https://www.rcsb.org/structure/[pdb]`
* **Local / remote file** &rarr; direct link to the structure file

```markdown
{{< molecule cid="2519" show_reference=true >}}
{{< molecule pdb="4N8T" style="cartoon:color=spectrum" caption="Crystal structure 4N8T" >}}
```

---

## Parameters Reference

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `cid` (or `0`) | String | `""` | PubChem Compound ID (e.g. `2519` for caffeine) |
| `pdb` (or `0`) | String | `""` | 4-character Protein Data Bank ID (e.g. `4N8T`, `1BNA`) |
| `src` / `href` / `url` / `file` (or `0`) | String | `""` | Path or URL to a molecular file (`.sdf`, `.mol2`, `.xyz`, `.pdb`, `.cif`, `.cube`) |
| `type` / `format` | String | `""` | Explicit file format override (`sdf`, `pdb`, `mol2`, `xyz`, `cif`, `cube`) |
| `style` (or `1`) | String | `"stick:radius=0.15;sphere:scale=0.3"` | 3Dmol.js style specification (`stick`, `sphere`, `cartoon:color=spectrum`, `line`, `cross`) |
| `surface` | String | `""` | 3Dmol.js surface specification (e.g. `"opacity:0.7;color:white"`) |
| `select` | String | `""` | Atom selection specification for styling |
| `labelres` | String | `""` | Residue label style specification |
| `width` | String | `"100%"` | Viewer container width |
| `height` | String | `"350px"` | Viewer container height |
| `bg` / `background` | String | `"0xffffff"` | Background color (hex code like `0xffffff` or color name) |
| `alpha` / `backgroundalpha` | String | `""` | Background opacity (`0.0` to `1.0`) |
| `spin` | String / Boolean | `"true"` | Continuous rotation (`"true"` sets `axis:y;speed:0.5`, `"false"` disables, or pass custom string e.g. `"axis:x;speed:1"`) |
| `ui` | Boolean | `false` | Enable built-in 3Dmol.js interactive UI (`true` / `false`) |
| `float` / `align` | String | `"none"` | Float/alignment (`none`, `left`, `right`, `center`) |
| `caption` | String | `""` | Custom caption displayed below the viewer |
| `show_reference` / `ref` | Boolean | `false` | Display identifier reference below the viewer |
| `link_reference` / `link` | Boolean | `true` | Turn reference/caption into a clickable external link |
| `ref_label` / `label` | String | `auto` | Custom text label for the reference |
| `ref_url` / `ref_link` | String | `auto` | Custom URL target for the reference link |
| `id` | String | `auto` | Custom HTML `id` for the viewer element |
| `class` | String | `""` | Additional CSS class(es) |

---

## Testing Locally (exampleSite)

You can run the demo site locally:

```bash
cd exampleSite
hugo server
```

Navigate to `http://localhost:1313/` to see the interactive 3D molecules in action.

---

## License

MIT License.

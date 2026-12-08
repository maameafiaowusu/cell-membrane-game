# 🧬 Cell & Membrane Rescue

**Cell & Membrane Rescue** is an interactive, browser-based educational game designed for **Cellular and Molecular Biology** students. Players diagnose and resolve real-time cellular crises by pairing key biological structures and molecules with their corresponding physiological functions or membrane transport mechanisms.

---

## 🎯 Core Biology Topics Covered

Each 8-round session tests two scenarios from each of the following four core modules:

1. **Cell Structure**
   * Identifying eukaryotic organelles and structural features (e.g., mitochondrial cristae, ribosome-studded rough endoplasmic reticulum).
2. **Cell Function**
   * Linking cellular compartments to their biochemical roles (oxidative phosphorylation, secretory protein folding, Golgi glycosylation/vesicle sorting, and lysosomal autophagy).
3. **Cell Membranes**
   * Understanding phospholipid bilayer architecture, the selective hydrophobic core, and cholesterol's role as a membrane fluidity buffer across temperature shifts.
4. **Membrane Transport**
   * Distinguishing passive vs. active transport routes: Simple Diffusion ($O_2$, $CO_2$), Facilitated Diffusion (glucose carriers), Osmosis (aquaporins), and ATP-driven Active Transport ($Na^+$/$K^+$ pumping against gradients).

---

## 🎮 How to Play

1. **Select a Difficulty Mode:**
   * **🌱 Easy Mode:** 25-second timer per round with full structural/chemical hints.
   * **⚡ Intermediate Mode:** 18-second timer per round with concise hints.
   * **🔥 Difficult Mode:** 12-second timer per round with no hints.
2. **Complete the Two-Step Diagnosis:**
   * **Step 1:** Choose the target molecule, ion, organelle, or membrane component involved in the crisis.
   * **Step 2:** Choose the matching transport pathway or biological mechanism.
3. **Maintain Cellular Homeostasis:**
   * Correct answers restore homeostasis, award **+100 Glucose Units** (plus up to **+50 Speed Bonus**), and display a concise molecular biology explanation.
   * Incorrect choices or expired timers deduct **1 Heart** (out of 3).
4. **Review Your Topic Breakdown:**
   * At the end of the session, view your accuracy across all four biology modules.

---

## 🚀 Running & Hosting the Game

Because the game is built as a self-contained single-page web application (`index.html`), no external build tools, servers, or installations are required.

### Play Locally
1. Download or clone this repository.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Safari, or Firefox).

### Host via GitHub Pages
1. Push `index.html` and `README.md` to the root of a public GitHub repository.
2. Navigate to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Share the generated `https://<username>.github.io/<repository-name>/` URL with students and instructors.

---

## 🛠️ Built With

* **HTML5** — Semantic structure and responsive layout
* **CSS3** — Custom properties, Flexbox/Grid, and keyframe feedback animations
* **Vanilla JavaScript (ES6)** — Randomized round generation, countdown timers, scoring logic, and per-topic performance tracking
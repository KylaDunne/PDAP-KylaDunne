# Term Project Template (GitHub Browser Workflow)

Everything in this project is edited directly on GitHub—you do **not** need to install Ruby, Jekyll, or anything else on your computer.

## Where Each Assessment Requirement Lives

| Requirement | Where to Put Your Work |
| :--- | :--- |
| **1. Question of interest** | `index.md` (Section 1) |
| **2. Collection strategy & tool** | `tools/` folder + `index.md` (Section 2) |
| **3. Collected & transformed data** | `data/raw/`, `scripts/`, `data/processed/`, `_data/findings_summary.csv` + `index.md` (Section 3) |
| **4. One-page findings website** | `index.md` (Sections 1–4) + `assets/images/` |
| **5. Paradata documentation** | `paradata.md` |
| **6. Practice-based exercises** | `_exercises/` folder (automatically compiled onto your live `/exercises/` page) |

---

## Step 1: Fork & Turn On Your Website (Do This First!)

1. Click the **Fork** button (top right of this repository) to copy it to your own GitHub account.
2. In your new fork, click **Settings** (top tab) → **Pages** (left sidebar).
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, select **`main`** and **`/ (root)`**, then click **Save**.
5. Click the **Actions** tab at the top of your repo. You will see a `pages build and deployment` workflow running (yellow dot). When it turns green (usually 30–60 seconds), click into it—or return to **Settings → Pages**—to open your live website URL!

---

## Step 2: Personalize `_config.yml`

1. Click **`_config.yml`** in your repository, then click the **pencil icon (Edit this file)**.
2. Change `title:`, `description:`, and `author:` to match your project.
3. Click **Commit changes…**
   *(Leave `url` and `baseurl` out—GitHub Pages fills those in automatically for your fork.)*

---

## Step 3: Editing & Uploading Files on GitHub

### Editing existing files (`index.md`, `paradata.md`)
* Click any file → click the **pencil icon** → edit → **Commit changes**.
* **Pro tip:** Press the **`.` (period) key** on your keyboard while viewing your repo on GitHub. It opens a full browser-based VS Code editor (`github.dev`) so you can edit multiple files and commit them all at once!

### Adding a new practice exercise in `_exercises/`
1. Open the **`_exercises/`** folder.
2. Click **Add file → Create new file**.
3. Name it sequentially, e.g., `02-cleaning-practice.md`.
4. Paste this front matter at the very top:
   ```markdown
   ---
   title: "Descriptive Exercise Title"
   order: 2
   date: 2026-10-20
   skill: "What skill you practiced"
   ---

   Write your notes in Markdown here...
# កម្មវិធីរៀន · Kids Learning

មេរៀនភាសាខ្មែរ (ព្យញ្ជនៈ លេខ ពណ៌ ថ្ងៃ មេគុណ ផាត់រូប) · English Lessons (ABC, Phonic, Numbers, Days, Months, Colors, Times Tables, Songs, Videos) · មេរៀន ICT (Khmer Typing Master)

គេហទំព័រ HTML តែមួយ (`index.html`) គ្មានការ build ។ បទចម្រៀងបន្ថែមស្ថិតក្នុង `songs/` ។ សម្លេង Alphabet និង Phonic ស្ថិតក្នុង `sounds/` ។

## Deploy ជាមួយ GitHub Pages
1. ចូល github.com ជាមួយគណនីរបស់អ្នក → **New repository** → ដាក់ឈ្មោះ (ឧ. `kids-learning`) → Public → Create។
2. Upload ឯកសារទាំងអស់ក្នុងថតនេះ (`index.html`, `songs/`, `sounds/`, `.nojekyll`, `README.md`) តាមរយៈ **Add file → Upload files** (ឬប្រើ git ខាងក្រោម)។
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**។
4. រង់ចាំ ១–២ នាទី ហើយបើក `https://<username>.github.io/kids-learning/`

### ប្រើ git
```bash
git init && git branch -M main
git add . && git commit -m "Kids learning app"
git remote add origin https://github.com/<username>/kids-learning.git
git push -u origin main
```
ចំណាំ: ឯកសារធំបំផុតគឺ `index.html` (~១៥ MB) និង `songs/*.mp4` (~១២–១៤ MB) សុទ្ធតែក្រោមកម្រិត ១០០ MB របស់ GitHub ។

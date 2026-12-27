# ផ្ទះសំណាក់និស្ស័យប៊ូទិក — Cloud HR & Payroll (GitHub Pages + Google Sheets)

កញ្ចប់ឯកសារនេះរៀបចំតាមលំនាំដូច `nissay-boutique-pos/cloud-github` សម្រាប់ដាក់ **Cloud Hosting ២៤/៧ ឥតគិតថ្លៃ** ដោយប្រើ **GitHub Pages** ភ្ជាប់ផ្ទាល់ជាមួយ **Google Sheets Apps Script** (`00_និស្ស័យ-ប្រព័ន្ធគ្រប់គ្រងប្រាក់ខែរួម (Master Cloud 2026)`)។

## ១. ឯកសារសំខាន់ៗ
- `../google-apps-script/Code.gs` — កូដ Google Apps Script Cloud Backend (`doGet` + `doPost` គាំទ្រទាំង ៤ ផ្ទាំង៖ សង្ខេប, បុគ្គលិក ៤ ស្ថានភាព, ប្រាក់ខែគ្រប់ខែ, វត្តមាន)
- `../public/index.html` — ផ្ទាំងគ្រប់គ្រងប្រាក់ខែ និងបុគ្គលិកស្តាយ n8n
- `../public/checkin.html` — ទំព័រស្កែនវត្តមានសម្រាប់ទូរស័ព្ទស៊េរីចាស់

## ២. របៀបដំឡើង Google Apps Script (១ នាទី)
1. បើក Google Sheet៖ `https://docs.google.com/spreadsheets/d/1jxOMCfL15GOkimyvQ_wePshVyyBB5mUnPC4QWPAKy1c/edit`
2. ចុច **Extensions → Apps Script**
3. លុបកូដចាស់ទាំងអស់ → ចម្លងកូដពី `google-apps-script/Code.gs` ទៅ Paste ចូល → ចុច **Save (`Ctrl+S`)**
4. ចុច **Deploy → New deployment → Web app**
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
5. ចុច **Deploy → Authorize access** → ចម្លង **Web app URL** (`https://script.google.com/macros/s/.../exec`)

## ៣. របៀបដាក់ Hosting លើ GitHub Pages
1. ចូល [GitHub](https://github.com) → បង្កើត Repository ថ្មី (ឧ. `nissay-boutique-salary`)
2. Upload ឯកសារ HTML (`index.html`, `checkin.html`) ចូល Repository (**សំខាន់៖ កុំ Upload `data/salary-db.json` ព្រោះមាន Telegram Bot Token ជាឯកជន!**)
3. ចូល **Settings → Pages → Source: Deploy from a branch (`main` / `/root`) → Save**
4. ភ្ជាប់ **Apps Script Web App URL** ពីជំហានទី ២ ដើម្បីប្រើប្រាស់ ២៤/៧ ពីទូរស័ព្ទ និងកុំព្យូទ័រគ្រប់ទីកន្លែង។

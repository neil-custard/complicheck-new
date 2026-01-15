# CompliCheck - ABPI Code Compliance Checker

A tool for checking pharmaceutical promotional claims against the ABPI Code of Practice 2024.

## Features

- ✅ **Pattern-based compliance checking** - Detects superlatives, safety claims, comparisons
- ✅ **Full ABPI Code 2024** - All 31 clauses with supplementary information  
- ✅ **PMCPA Case Database** - 16 real precedent cases searchable by clause
- ✅ **AI Substantiation Analysis** - Uses Claude API to check claims against your reference documents
- ✅ **Risk Scoring** - Combined pattern + substantiation risk assessment
- ✅ **PDF Text Extraction** - Upload PDFs, TXT, CSV files as reference documents

---

## Quick Start (5 minutes)

### Option 1: Local Testing (Simplest)

1. **Download** the `index.html` file
2. **Start a local server** (required for PDF reading and API calls):

   **Using Python:**
   ```bash
   cd CompliCheck_Deploy
   python -m http.server 8000
   ```
   
   **Using Node.js:**
   ```bash
   npx serve .
   ```
   
   **Using PHP:**
   ```bash
   php -S localhost:8000
   ```

3. **Open browser** to `http://localhost:8000`
4. **Enter your Claude API key** when prompted (get one from https://console.anthropic.com)

### Option 2: Web Server Deployment

1. Upload `index.html` to any web server (Apache, Nginx, IIS, etc.)
2. Access via your server URL
3. Enter Claude API key on first use

### Option 3: Static Hosting

Works on any static hosting platform:
- **Netlify**: Drag and drop the folder
- **Vercel**: `vercel deploy`
- **GitHub Pages**: Push to a gh-pages branch
- **AWS S3**: Upload and enable static hosting
- **Azure Blob Storage**: Upload and enable static website

---

## Getting a Claude API Key

1. Go to https://console.anthropic.com/
2. Sign up or log in
3. Navigate to "API Keys"
4. Create a new key
5. Copy the key (starts with `sk-ant-api...`)
6. Paste into CompliCheck when prompted

**Cost:** Claude API usage is pay-per-use. A typical substantiation check costs ~$0.01-0.05.

---

## File Structure

```
CompliCheck_Deploy/
├── index.html      # The complete application (single file)
└── README.md       # This file
```

That's it! Everything is contained in the single HTML file.

---

## Features Explained

### 1. Check Claim Tab

**Enter your promotional text**, then either:
- Click **"Check ABPI Compliance"** for pattern-based analysis only (no API needed)
- Upload reference documents + click **"Check Compliance + Substantiation"** for full AI analysis

**Pattern Detection** (no API required):
- Superlatives (best, strongest, safest)
- Unqualified safety claims
- Comparative language
- Competitor brand/company/molecule mentions
- Statistical claims
- Patient preference claims

**AI Substantiation** (requires API key):
- Extracts individual claims from your text
- Checks each against uploaded documents
- Identifies which document supports each claim
- Provides overall substantiation score

### 2. ABPI Code Tab

- All 31 clauses with full text
- Supplementary information included
- Searchable by clause number or keyword
- Click any clause to see full details

### 3. Cases Tab

- 16 real PMCPA cases
- Searchable by:
  - Case ID (e.g., "AUTH/1790")
  - Company name
  - Drug name
  - Clause number (e.g., "7.2" or "clause 14.1")
  - Therapy area
- Click any case for full ruling details

---

## Risk Scoring

The risk score combines two components:

### Pattern Matching Points
| Trigger | Points |
|---------|--------|
| Competitor brand | +4 |
| Competitor company | +3 |
| Generic molecule | +2 |
| High-risk pattern | +3 each |
| Medium-risk pattern | +2 each |
| Low-risk pattern | +1 each |

### Substantiation Gap Points (from AI)
| Finding | Points |
|---------|--------|
| Unsubstantiated comparative claim | +4 |
| Unsubstantiated safety claim | +4 |
| Unsubstantiated efficacy claim | +3 |
| Low overall score (0-30%) | +5 |
| Medium-low score (31-50%) | +3 |

**Risk Levels:**
- 🟢 **Low**: Score < 3
- 🟡 **Medium**: Score 3-5
- 🔴 **High**: Score ≥ 6

---

## Troubleshooting

### "API key required" error
- Click "Set API Key" in the top right
- Enter your Claude API key from console.anthropic.com

### PDF not reading
- Some PDFs are image-based (scanned) and can't be read
- Try copying text to a .txt file instead
- Check that the file isn't password protected

### CORS errors in browser console
- Make sure you're running via a web server, not opening the file directly
- Use `python -m http.server 8000` or similar

### API errors
- Check your API key is valid
- Ensure you have credits in your Anthropic account
- Check console.anthropic.com for usage/errors

---

## Security Notes

- **API key storage**: Stored in browser localStorage only (never sent to any server except Anthropic)
- **Document processing**: All documents are processed client-side; nothing is uploaded to external servers
- **No tracking**: No analytics or tracking included

---

## Offline Usage

These features work **without** an API key or internet (after initial page load):
- Pattern-based compliance checking
- Risk scoring (pattern component)
- ABPI Code reference
- PMCPA case database

Only the **AI Substantiation Analysis** requires the Claude API.

---

## Support

For issues or feature requests related to this tool, contact Catalyst Health.

For ABPI Code questions, visit: https://www.pmcpa.org.uk/

---

*CompliCheck is a compliance assistance tool. It does not constitute legal advice. Always have materials reviewed by qualified regulatory professionals before certification.*

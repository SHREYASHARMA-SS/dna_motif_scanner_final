# 🧬 DNA Target Motif & Cleavage Site Scanner

A dynamic, browser-based bioinformatics web application built with **Python** and **Flask** for analyzing DNA sequences, scanning target regulatory and restriction motifs, mapping cleavage sites across dual strands, and simulating restriction digest fragments.

🔗 **Live Web Application:** [https://dna-motif-scanner-final.onrender.com/](https://dna-motif-scanner-final.onrender.com/)

> *Note: Hosted on Render's Free tier. If the app has been inactive for more than 15 minutes, the first visit may take ~30–50 seconds to wake the server.*

---

## ✨ Key Features

- **Flexible Sequence Input:** Supports raw nucleotide strings, multi-line **FASTA** format inputs, and built-in **NCBI reference sequences** for quick testing.
- **Motif & Restriction Site Scanning:** Detects common restriction endonuclease recognition sites and promoter/regulatory motifs along both forward ($5' \rightarrow 3'$) and reverse ($3' \rightarrow 5'$) strands.
- **In Silico Restriction Digest:** Calculates exact cleavage positions and predicted restriction fragment lengths.
- **Nucleotide Composition & Statistics:** Computes total sequence length (bp), individual base counts (`A`, `T`, `G`, `C`), and overall **GC / AT content percentages**.
- **Interactive Dual-Strand Map:** Renders a visual SVG map illustrating motif locations and cleavage cut sites across the DNA duplex.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Python 3, Flask |
| **Frontend** | HTML5, CSS3, Interactive SVG Visualization |
| **Production Server** | Gunicorn |
| **Hosting & Deployment** | Render (auto-deployed from GitHub) |

---

## 📁 Project Structure

```text
dna_motif_scanner_final/
├── app.py               # Flask routes, sequence parsing, motif & cleavage logic
├── requirements.txt     # Python dependencies (Flask, Gunicorn)
├── templates/
│   └── index.html       # Interactive user interface and dual-strand SVG map
└── README.md            # Project documentation

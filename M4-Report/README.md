# M4 – Final Penetration Testing Report

**Status:** ✅ Complete

**Report:** [Mediroza-Week4-VAPT-Report.pdf](Mediroza-Week4-VAPT-Report.pdf)

**LaTeX source:** [Mediroza-Week4-VAPT-Report.tex](Mediroza-Week4-VAPT-Report.tex)

The consolidated Week 4 VAPT report for Mediroza General Hospital covers:

- Executive summary
- Scope, objectives, limitations and assessment boundaries
- Methodology and tools
- Findings and proof of exploitation (M1–M3)
- Risk ratings and impact
- Recommendations and remediation priorities
- Conclusion and evidence register

The report is written in LaTeX so the content and styling can be edited. It uses sanitised copies of the password-recovery screenshots and cropped table-structure figures; the original evidence remains in `M1-Initial-Access/`, `M2-Data-Extraction/` and `M3-Data-Exposure/`.

## Compile

From this folder:

```bash
pdflatex -interaction=nonstopmode Mediroza-Week4-VAPT-Report.tex
pdflatex -interaction=nonstopmode Mediroza-Week4-VAPT-Report.tex
```

The second pass updates the table of contents, page references and `LastPage` footer.

## Report figures

The `figures/` folder contains the sanitised report copies:

- `PDF1-Password-Recovery.png`
- `PDF2-Password-Recovery.png`
- `PDF3-Password-Recovery.png`
- `staff-structure.png`
- `shareholder-structure.png`

Recovered passwords and record-level SQL values are withheld from the report. The unredacted source screenshots remain in the milestone folders for assessment evidence.

---

*Prepared by Amir Bhattarai — NetworkWalks Batch B084B.*

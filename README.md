# lab-7

CSIT248 · Module V (XML) — practical worksheet, exercises 1–6.

| File | Exercise |
|------|----------|
| `students_broken.xml`, `exercise1_answers.txt` | 1 — the original file with 5 errors and the list of fixes |
| `scratch.xml`, `scratch_duplicate.xml`, `exercise2_answers.txt` | 2 — elements vs attributes, entities vs CDATA |
| `students.dtd`, `exercise3_answers.txt` | 3 — DTD and validation tests |
| `students.css`, `exercise4_answers.txt` | 4 — display with CSS |
| `students.xsl`, `out.html`, `exercise5_answers.txt` | 5 — transform with XSLT |
| `students.xml`, `exercise6_answers.txt` | 6 — fifth student, final version |

```
xmllint --noout --valid students.xml
xsltproc students.xsl students.xml > out.html
```

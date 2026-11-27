# quiz.ebigpictures.com

Certification-style practice exams by Mohamed Dyabi, Microsoft Certified Trainer. Static site on GitHub Pages, styled like learn.ebigpictures.com and ai.ebigpictures.com.

| Exam | Level | Path |
|---|---|---|
| DPX-100: Windows vs Mac Fundamentals | Fundamentals | `exams/dpx-100/` |
| DPX-200 | Associate | coming soon |
| DPX-300 | Expert | coming soon |

Each exam is one self-contained `index.html`: questions, scoring and timer are inline JavaScript. Answers are saved only in the visitor's browser (localStorage).

To add an exam, create `exams/<code>/index.html` and add it to the path, the cards and the footer on the home page.

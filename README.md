# quiz.ebigpictures.com

Practice exams on Microsoft products by Mohamed Dyabi, Microsoft Certified Trainer. Static site on GitHub Pages, styled like learn.ebigpictures.com and ai.ebigpictures.com.

Each exam is a standalone module, with no certification path between them.

| Exam | Topic | Path |
|---|---|---|
| DPX-100: Windows vs Mac Fundamentals | Windows | `exams/dpx-100/` |
| WS-100: Windows Server 2025 Fundamentals | Windows Server | `exams/ws-100/` |

Each exam is one self-contained `index.html`: questions, scoring and timer are inline JavaScript. Answers are saved only in the visitor's browser (localStorage).

To add an exam, copy an existing `exams/<code>/index.html`, replace `DOM`, `Q`, `KEY` and `T0`, and add a card and a footer link on the home page.

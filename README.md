# GradeLens: OMR Answer Sheet Evaluation System using OpenCV and Flask

A Python project that checks printed OMR answer sheets from a phone photo, a scan or a webcam capture. The teacher sets the answer key, prints the sheet the app makes, and GradeLens reads every bubble and the roll number and gives back the score.

![GradeLens OMR answer sheet checker on a laptop](https://project-api.codeaj.com/media/projects/images/gradelens-omr-answer-sheet-evaluation-system-opencv-flask-final-year-project.webp)

**Get the full source code:** [GradeLens on CodeAj Marketplace](https://projects.codeaj.com/projects/gradelens-omr-answer-sheet-evaluation-system-opencv-flask-final-year-project/)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## What is GradeLens?

GradeLens turns a normal laptop and a phone camera into an OMR checker. There's no OMR machine, no paid API and no GPU. It runs offline with Flask, OpenCV and SQLite.

It reads sheets printed from GradeLens itself, because the reader relies on the four black corner squares and the fixed bubble layout. That keeps the pipeline simple enough to explain step by step in a viva.

## Features

- **Exam builder:** 5 to 60 questions, options A to D, answer key picked on a bubble grid.
- **Negative marking:** set marks for a right answer and marks to cut for a wrong one, like +1 and -0.25.
- **Printable sheet:** each exam gets its own A4 OMR sheet with a 6-digit roll number grid.
- **Grade from anything:** phone photos, scans, bulk upload for a whole class, or a webcam capture in the browser.
- **Tilted photos work:** corner detection and a perspective warp flatten a slanted photo before reading.
- **Roll number reading:** unclear digits show as ? so the teacher can fix them.
- **Blank and double marks:** blanks are counted, two filled bubbles in a row get no marks.
- **Checked sheet image:** green for right, red for wrong with the key ringed, amber for blank or double.
- **Class view:** merit list, average, pass count and question-wise analysis that flags weak questions.
- **Extras:** dashboard with score distribution, CSV export, admin and teacher roles, and a test photo generator so you can demo without a printer.

## How the reading works

```
Photo or scan
    |
    v
Grayscale + blur + adaptive threshold
    |
    v
Find the 4 corner squares (contours)
    |
    v
Perspective warp to a fixed A4 layout
    |
    v
Otsu threshold + morphological opening
    |
    v
Fill ratio per bubble (45%+ = filled)
    |
    v
Compare with answer key -> score, annotated sheet, analysis
```

![GradeLens project architecture](https://project-api.codeaj.com/media/projects/slider_images/gradelens-omr-answer-sheet-evaluation-system-opencv-flask-final-_eJGGUl9.webp)

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3, Flask 3 |
| Image processing | OpenCV, NumPy |
| Sheet generation | Pillow |
| Database | SQLite |
| Frontend | Jinja2, HTML5, CSS3, JavaScript, getUserMedia for the webcam |
| Auth | Werkzeug password hashing |

## Who is it for?

- BCA, MCA, BTech CSE and BSc IT students looking for a computer vision or image processing final year project
- Anyone learning OpenCV who wants a project with a clear, real-world result
- Teachers and coaching centres curious about grading MCQ tests from photos

Basic Python is enough to follow the code.

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[GradeLens: OMR Answer Sheet Evaluation System using OpenCV and Flask](https://projects.codeaj.com/projects/gradelens-omr-answer-sheet-evaluation-system-opencv-flask-final-year-project/)**

The download has the Flask app, the OpenCV reader, the sheet generator, demo data with graded sample sheets, a test photo generator and a setup guide. A setup and code walkthrough is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, machine learning, Next.js and more.

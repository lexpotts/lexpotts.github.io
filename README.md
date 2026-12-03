# lexpotts.github.io

- `/mri-quiz/`: MRI study quiz (static build of the private `mer-mri-quiz` repo, made with
  `_study/quiz-app/tools/build-static.js`). Progress is stored only in each visitor's browser.
  The folder URL opens the study tools page (`index.html`); the quiz is `quiz.html`.
  `tools.html` links the study tools (physics, protocols, labs, k-space, MRI viewer); `scans/` holds only
  CC BY / CC BY-SA MRI scans, credited in `scans/LICENSES.txt`.
  To update: rebuild there (`--scans <path to quiz-app/scans>`), replace this folder with the new `_site/`, commit and push.

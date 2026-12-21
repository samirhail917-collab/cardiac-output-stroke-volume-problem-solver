# Cardiac Output and Stroke Volume Problem Solver

A problem-solving study tool for cardiac output, stroke volume and heart rate, with unit checks, worked steps and practice questions.

## Live page

Open the solver: https://samirhail917-collab.github.io/cardiac-output-stroke-volume-problem-solver/

## What it does

- Finds cardiac output from stroke volume and heart rate, in cm3/min and dm3/min.
- Finds stroke volume from cardiac output and heart rate.
- Finds heart rate from cardiac output and stroke volume.
- Shows the cm3 to dm3 conversion explicitly and checks by reversing.
- Includes common mistakes and three practice questions with revealable answers.

## Formula

`cardiac output = stroke volume x heart rate`

## Why it is built this way

Public GitHub issue feedback shaped the design, and the reporters are credited here with thanks. No code was copied from those projects; this is an original single-file implementation.

- [obophenotype/human-phenotype-ontology#6561](https://github.com/obophenotype/human-phenotype-ontology/issues/6561) discusses the definition and units of cardiac output, supporting the explicit unit conversion and per-minute labelling on this page.
- The public issue on cardiac output, stroke volume and heart rate in the vx9k project (issue #122) treats the three quantities together, which is the three-mode design used here.

## Feedback

Please use this repository's Issues page to report unclear steps or practice questions you would like added. Issue reporters who improve the tool will be credited in this README.

For study only, not medical advice.

## Licence

MIT. See [LICENSE](LICENSE).

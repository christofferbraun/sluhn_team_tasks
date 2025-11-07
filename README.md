# Team Tasks Template

A LaTeX-based printable template for tracking patient care tasks across call and night teams.

## Description

This document creates a one-page A4 task sheet with:
- A title field to write in the team number
- 16 patient rows
- 4 columns: Patient Name, Room Number, Call Team Tasks, Night Team Tasks
- 3 checkboxes per task column for handwritten task entries

The template is optimized for printing and handwriting, with appropriately sized rows and checkboxes.

## Prerequisites

- A LaTeX distribution (MiKTeX, TeX Live, or MacTeX)
- VS Code with LaTeX Workshop extension (or any LaTeX editor)

## Building the PDF

### Using VS Code with LaTeX Workshop:
1. Open `team_tasks.tex`
2. Press `Ctrl+Alt+B` to build
3. Press `Ctrl+Alt+V` to view the PDF

### Using command line:
```bash
pdflatex team_tasks.tex
```

## Customization Guide

### Changing the Number of Rows
To add or remove patient rows, find the table section and add/remove row blocks:
```latex
& & \smallbox \newline \smallbox \newline \smallbox & \smallbox \newline \smallbox \newline \smallbox \\
\hline
```
**Note:** Keep in mind the one-page constraint when adding rows.

### Adjusting Row Height
Modify the `\arraystretch` value (currently `1.4`):
```latex
\renewcommand{\arraystretch}{1.4}  % Increase for taller rows, decrease for shorter
```

### Changing Number of Checkboxes
Each task column has 3 checkboxes. To change this, modify the `\smallbox \newline` pattern:
```latex
% For 2 checkboxes:
& & \smallbox \newline \smallbox & \smallbox \newline \smallbox \\

% For 4 checkboxes:
& & \smallbox \newline \smallbox \newline \smallbox \newline \smallbox & ... \\
```

### Adjusting Column Widths
Modify the column width percentages in the table definition:
```latex
\begin{tabularx}{0.984\textwidth}{|p{0.28\textwidth}|p{0.11\textwidth}|p{0.27\textwidth}|p{0.27\textwidth}|}
```
- First column (Patient Name): `0.28\textwidth` (28%)
- Second column (Room Number): `0.11\textwidth` (11%)
- Third column (Call Team Tasks): `0.27\textwidth` (27%)
- Fourth column (Night Team Tasks): `0.27\textwidth` (27%)

**Important:** Keep the total under 0.93 to account for borders and padding.

### Changing Checkbox Size
Modify the scale factor in the `\smallbox` command:
```latex
\newcommand{\smallbox}{\scalebox{0.7}{$\square$}}  % 0.7 = 70% size
```
Increase the value for larger checkboxes, decrease for smaller.

### Adjusting Margins
Modify the geometry package settings:
```latex
\usepackage[margin=0.75in]{geometry}  % Change 0.75in to your desired margin
```

### Changing Title
Modify the title text:
```latex
\centerline{\textbf{\normalsize Team \underline{\hspace{1.5cm}} Tasks}}
```

## File Structure

```
.
├── team_tasks.tex          # Main LaTeX source file
├── team_tasks.pdf          # Generated PDF (after building)
├── .gitignore              # Git ignore file for LaTeX auxiliary files
└── README.md               # This file
```

## Troubleshooting

### PDF is more than one page
- Reduce `\arraystretch` value
- Decrease number of checkboxes per cell
- Reduce the number of rows
- Consider using landscape orientation

### Table doesn't fit width properly
- Adjust the table width: `\begin{tabularx}{0.984\textwidth}{...}`
- Modify column width percentages

### Compilation errors
1. Clean auxiliary files: `Ctrl+Shift+P` → "LaTeX Workshop: Clean up auxiliary files"
2. Rebuild: `Ctrl+Alt+B`

## License

Feel free to modify and use this template for your team's needs.
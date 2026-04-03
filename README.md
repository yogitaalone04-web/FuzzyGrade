# 🎓 FuzzyGrade — Student Evaluation System

![HTML](https://img.shields.io/badge/HTML5-Single%20File-orange?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=flat-square)
![Chart.js](https://img.shields.io/badge/Chart.js-4.4.1-ff6384?style=flat-square)

## 📌 Title
FuzzyGrade — Student Evaluation System

## ❗ Problem Statement
Traditional grading systems use fixed cut-off marks which fail to account for uncertainty in student performance. A student scoring 79 and another scoring 80 receive very different grades despite nearly identical performance. Also, evaluating only on exam scores ignores attendance, assignments, projects etc.

## 🎯 Objective
- Build a fuzzy logic-based evaluation system for fair grading
- Calculate weighted fuzzy score across 6 parameters:
  - Internal Marks (20%)
  - External Exam (30%)
  - Assignments (15%)
  - Quiz / Viva (10%)
  - Project Work (15%)
  - Attendance (10%)
- Visualize performance using Bar, Radar & Membership Degree charts

## 📄 Detail Document
### Tech Stack
| Technology | Purpose |
|---|---|
| HTML5/CSS3 | Structure & Styling |
| JavaScript | Fuzzy Logic & Interactivity |
| Chart.js 4.4.1 | Data Visualization |

### Fuzzy Logic (Mamdani Inference)
| Fuzzy Set | Range |
|---|---|
| Poor | 0 – 50 |
| Average | 30 – 70 |
| Good | 55 – 88 |
| Excellent | 75 – 100 |

### Grade Table
| Score | Grade | Letter |
|---|---|---|
| 85-100 | Excellent | A+ |
| 72-84 | Good | A |
| 58-71 | Average | B |
| 40-57 | Poor | C |
| Below 40 | Fail | F |

## 💡 Proposed Solution
A single-file web app (index.html) with:
- Landing page with feature highlights
- Login page (student/admin)
- Dashboard with Overview, Evaluate, Results & About sections

### 🔐 Demo Login
| Role | Username | Password |
|---|---|---|
| Student | `student` | `pass123` |
| Admin | `admin` | `admin123` |

## ✅ Result / Outcome
- Students get a fuzzy-enhanced fair score
- Visual charts help understand strengths & weaknesses
- Runs directly in browser — no installation needed

## 📸 Screenshots
> Open `index.html` in browser to see full UI

## 🚀 How to Run
1. Clone this repo
2. Open `index.html` in any browser
3. Login with demo credentials
4. Input scores → Click "Run Fuzzy Evaluation"

## 🌐 Live Demo
https://yogitaalone04-web.github.io/FuzzyGrade/

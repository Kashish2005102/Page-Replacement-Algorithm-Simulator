# Page Replacement Algorithm Simulator

## Overview
This project is an interactive, web-based simulator designed to visualize and compare various Page Replacement Algorithms used by Operating Systems for memory management. 

It provides an intuitive interface to step through memory frames, instantly spot page faults, and calculate performance metrics such as hit ratio and total page faults. The simulator is highly beneficial for students studying Operating Systems as it breaks down theoretical concepts into visual, step-by-step actions.

## Features
- **Three Core Algorithms:** Simulate **FIFO** (First-In, First-Out), **LRU** (Least Recently Used), and **Optimal** (Belady's) algorithms.
- **Step-by-Step Visualization:** Watch pages load and replace within memory frames. Page hits and faults are color-coded in a clean, structured frame state table.
- **Customizable Inputs:** Enter any custom reference string and choose the number of memory frames (from 1 to 10).
- **Side-by-Side Comparison:** Run all three algorithms simultaneously on the same input. View summary cards and a bar chart comparing the total page faults for each algorithm.
- **Theory & FAQ Section:** Built-in educational material explaining each algorithm, their advantages, disadvantages, and phenomena like Belady's Anomaly.

## Tech Stack
- **Frontend:** HTML5, CSS3 (CSS Grid & Flexbox), Vanilla JavaScript
- **Deployment:** Ready for static hosting platforms like Vercel, Netlify, or GitHub Pages.

## How to Run / Deploy
### Local Execution
1. Clone the repository or download the source code.
2. Simply open `index.html` in any modern web browser. No local server or dependencies are required!

### Vercel Deployment
This project is a static site and is **100% ready to be deployed on Vercel**. 
1. Go to [Vercel](https://vercel.com/) and click "Add New Project".
2. Import this GitHub repository.
3. Leave all build settings as default (no framework, no build command).
4. Click **Deploy**. Your site will be live in seconds!

## Author
**Kashish Jaiswal** - Operating Systems Lab Project

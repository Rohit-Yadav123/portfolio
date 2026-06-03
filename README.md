# Rohit Kumar - Professional Portfolio Website

A premium, interactive, and responsive portfolio website showcasing the skills, experience, and accomplishments of Rohit Kumar. Built using modern semantic HTML5, custom vanilla CSS (featuring Dark/Light themes and glassmorphism), and lightweight vanilla JavaScript.

---

## 📂 Project Structure

```text
portfolio/
├── index.html           # Main markup structure
├── style.css            # Stylesheet (layout, animations, dark/light themes)
├── script.js            # Interactivity (typing banner, theme toggler, active navigation)
├── rohit.png            # Profile photo
├── Rohit_Kumar_Resume.pdf # Downloadable resume PDF
├── cppsecrets.pdf       # Downloadable cppsecrets internship certificate
└── stackroute.pdf       # Downloadable Stackroute MERN Stack certificate
```

---

## 🚀 How to Run & View Locally

Since this is a static website with zero external build dependencies, you can run and view it using any of the options below:

### Option 1: Open Directly in Your Browser (Easiest)
Simply locate the `index.html` file in your system's file manager and double-click it. 

Alternatively, open your web browser (Chrome, Firefox, Safari, Edge) and drag-and-drop the `index.html` file directly into a browser tab.

### Option 2: Launch a Simple Python Server (Recommended)
If you have Python installed, you can spin up a lightweight local server to serve the website. This provides a closer representation of a real deployment:

1.  Open your terminal and navigate to the `portfolio` folder:
    ```bash
    cd portfolio
    ```
2.  Start the Python HTTP server:
    ```bash
    # For Python 3.x
    python3 -m http.server 8000
    ```
3.  Open your browser and navigate to:
    [http://localhost:8000](http://localhost:8000)

### Option 3: Use Node.js `npx serve`
If you use Node.js, you can run:
1.  Navigate to the `portfolio` folder:
    ```bash
    cd portfolio
    ```
2.  Start the static file server:
    ```bash
    npx serve
    ```
3.  Open your browser and navigate to the local URL displayed in the terminal (usually `http://localhost:3000` or `http://localhost:5000`).

---

## ⚡ Main Features

*   **Dark & Light Mode Support:** Toggle color schemes dynamically. The application remembers user preferences using `localStorage`.
*   **Automated Typewriter Text:** Automatically cycles through profile roles in the Hero section.
*   **Tabbed Experience Showcase:** Recruiter-friendly interactive experience sections for scanning projects.
*   **Direct Contact Information Cards:** Displays clean cards for email, phone, location, and social links.
*   **Downloadable Credentials:** Provides direct download actions for the Resume PDF, Stackroute certificate, and cppsecrets internship certificate.

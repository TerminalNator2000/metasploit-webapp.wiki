![](https://github.com/TerminalNator2000/metasploit-webapp/blob/master/static/images/latest_image.jpeg)

---

## Metasploit Web Interface Wiki

Welcome to the **Metasploit Web Interface Wiki**. This documentation will guide you through setting up, using, and troubleshooting the Metasploit Web Interface project.

### Table of Contents

1. [Project Overview](#project-overview)
2. [Installation Guide](#installation-guide)
3. [Usage Guide](#usage-guide)
4. [Troubleshooting](#troubleshooting)
5. [Screenshots](#screenshots)

### Project Overview

This project provides a web-based interface for interacting with Metasploit exploits. Users can select and execute exploits against specific target IPs through an intuitive form.

---

# Installation Guide

---

**Title**: Installation Guide

---

### Installation Guide

Follow these steps to set up the Metasploit Web Interface project.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/metasploit-webapp.git
cd metasploit-webapp
```

#### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 3: Run the Application

```bash
flask run
```

The application should now be accessible at `http://127.0.0.1:5000`.

---

# Usage Guide

---

**Title**: Usage Guide

---

### Usage Guide

1. **Launch the Application**: After starting the Flask server, navigate to `http://127.0.0.1:5000`.
2. **View Exploits**: On the home page, select "View Exploits" to display a list of available Metasploit exploits.
3. **Execute Exploits**:
   - Use the dropdown menu to select an exploit.
   - Enter the target IP address in the provided field.
   - Click **Execute** to run the selected exploit against the specified IP.

---

# Troubleshooting

---

**Title**: Troubleshooting

---

### Troubleshooting

#### Common Issues and Fixes

- **Missing Dependencies**:
    - Run `pip install -r requirements.txt` to install all necessary packages.
- **404 Errors for Static Files**:
    - Ensure that all static assets (CSS, images) are in the correct folders (`static/style.css`, `static/images/latest_image.jpeg`, etc.).
- **Server Not Starting**:
    - Verify that Flask is installed (`pip show Flask`) and correctly set up.


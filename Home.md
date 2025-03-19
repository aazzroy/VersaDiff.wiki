
# Welcome to the VersaDiff Wiki!

Welcome to the VersaDiff Wiki—your central hub for all information related to VersaDiff, a modern open-source web application for comparing multiple code versions. This wiki contains everything from getting started guides to developer documentation, contribution guidelines, and future plans.

Below is an overview of the main pages included:

- **[Home](#home)**  
  A high-level overview of VersaDiff and links to other wiki pages.
  
- **[Getting Started](#getting-started)**  
  Quick start instructions to install, configure, and run VersaDiff.
  
- **[Installation](#installation)**  
  Detailed steps on setting up your environment and installing required dependencies.
  
- **[Usage](#usage)**  
  How to use VersaDiff, including screenshots, feature descriptions, and practical tips.
  
- **[Developer Guide](#developer-guide)**  
  A walkthrough of the project structure, architecture, and setup for local development.
  
- **[Contribution Guidelines](#contribution-guidelines)**  
  Standards and steps for contributing to VersaDiff, including branching strategies and coding conventions.
  
- **[Roadmap](#roadmap)**  
  Future plans and features to be added to VersaDiff.
  
- **[FAQ](#faq)**  
  Answers to frequently asked questions about VersaDiff.
  
- **[Troubleshooting](#troubleshooting)**  
  Common issues and solutions.
  
- **[Changelog](#changelog)**  
  A history of changes, improvements, and fixes in VersaDiff.
  
- **[Architecture Overview](#architecture-overview)**  
  A high-level look at the project's architecture and key components.

---

## Home

Welcome to the VersaDiff Wiki! VersaDiff is a web-based tool designed to compare multiple versions of code, providing clear, color-coded diff visualizations and an interactive experience through CodeMirror editors with dynamic language support.

**Key Features:**
- **Multi-Version Comparison:** Compare 2 to 5 versions of code.
- **Interactive Code Editors:** Built using CodeMirror for syntax highlighting and a modern editing experience.
- **Responsive UI:** Designed with Bootstrap for a clean and responsive layout.
- **Clear Diff Visualizations:** Utilizes Python’s `difflib` for generating side-by-side comparisons.

Use the sidebar or the table of contents above to navigate through the documentation.

---

## Getting Started

This page will help you quickly get up and running with VersaDiff.

### Prerequisites
- Python 3.x
- Git
- A web browser

### Quick Setup
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/aazzroy/VersaDiff.git
   cd VersaDiff
   ```

2. **Create a Virtual Environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install Flask
   ```

4. **Run the Application:**
   ```bash
   python app.py
   ```
   
5. **Open in Your Browser:**  
   Visit [http://127.0.0.1:5000/](http://127.0.0.1:5000/) to see VersaDiff in action.

---

## Installation

### Detailed Installation Instructions

1. **Clone the Repository:**
   - Use Git to clone the repository:
     ```bash
     git clone https://github.com/aazzroy/VersaDiff.git
     cd VersaDiff
     ```

2. **Set Up Your Virtual Environment:**
   - Create and activate a virtual environment:
     ```bash
     python -m venv venv
     source venv/bin/activate  # For Windows: venv\Scripts\activate
     ```

3. **Install Dependencies:**
   - Install Flask (and any future dependencies):
     ```bash
     pip install Flask
     ```

4. **Additional Tools (Optional):**
   - If you plan to contribute or run tests, consider installing linting tools (like Flake8) or testing frameworks (like Pytest).

5. **Configuration:**
   - No special configuration is required out-of-the-box. Make sure your environment variables are set if you add any secure configurations later.

---

## Usage

### How to Use VersaDiff

1. **Select Code Versions:**
   - On the landing page, choose the number of code versions (2 to 5) you wish to compare.

2. **Input Code:**
   - Enter your code into the interactive CodeMirror editors.
   - Select the appropriate language for each editor using the dropdown menus.

3. **Compare Code:**
   - Click the "Compare Code" button.
   - View the diff results, which display side-by-side comparisons highlighting additions, deletions, and modifications.

4. **Navigation & Options:**
   - Use the navigation links to go back to the start or review different comparisons.
   - The diff results are color-coded for clarity:
     - **Green:** Additions
     - **Red:** Deletions
     - **Yellow:** Modifications

---

## Developer Guide

### Project Structure

```
VersaDiff/
├── app.py              # Main Flask application
├── templates/          # HTML templates
│   ├── index.html      # Version selection landing page
│   ├── compare.html    # Code input and CodeMirror editors
│   └── result.html     # Diff result display page
├── README.md           # Project overview and instructions
├── CONTRIBUTING.md     # Guidelines for contributing to the project
├── CODE_OF_CONDUCT.md  # Code of conduct for contributors
├── LICENSE.md          # MIT License
└── SECURITY.md         # Security policies and reporting guidelines
```

### Setting Up the Development Environment

1. **Clone and Set Up:**
   Follow the [Getting Started](#getting-started) instructions.

2. **Code Structure:**
   - **app.py:** Contains Flask routes and diff generation logic.
   - **templates/:** Contains HTML files for the user interface.
   - **Static Files:** (If needed) You can add a `static/` folder for custom CSS, JavaScript, or images.

3. **Running Tests:**
   - (Future Implementation) Consider setting up a testing framework such as Pytest to ensure code quality.

4. **Coding Standards:**
   - Follow PEP 8 for Python code.
   - Use clear, descriptive commit messages and branch names.

---

## Contribution Guidelines

For details on contributing to VersaDiff, please refer to our [CONTRIBUTING.md](https://github.com/aazzroy/VersaDiff/blob/main/CONTRIBUTING.md) page. Here’s a brief summary:

- **Fork and Clone:** Create your own fork of the repository and clone it locally.
- **Branch:** Always create a new branch for your work.
- **Commit:** Write clear commit messages.
- **Pull Request:** Open a pull request and reference any issues your changes address.
- **Follow Code of Conduct:** Ensure all contributions adhere to our [CODE_OF_CONDUCT.md](https://github.com/aazzroy/VersaDiff/blob/main/CODE_OF_CONDUCT.md).

---

## Roadmap

### Planned Features & Enhancements

- **Advanced Diffing:**  
  Integrate libraries such as [diff-match-patch](https://github.com/google/diff-match-patch) or [jsdiff](https://github.com/kpdecker/jsdiff) for non-consecutive and three-way diff views.

- **Extended Language Support:**  
  Enhance CodeMirror with automatic language detection and support for additional programming languages.

- **Version Control Integration:**  
  Add features to compare code directly from Git repositories (commits, branches).

- **UI/UX Improvements:**  
  Further refine the user interface and add interactive features.

- **Testing & CI:**  
  Implement automated tests and continuous integration using GitHub Actions.

---

## FAQ

### Frequently Asked Questions

1. **What is VersaDiff?**  
   VersaDiff is a web application that compares multiple versions of code and highlights differences using an interactive UI.

2. **How many code versions can I compare?**  
   You can compare between 2 to 5 versions in the current implementation.

3. **Which programming languages are supported?**  
   Currently, the project supports Python, JavaScript, HTML/XML, CSS, and C/C++/Java via CodeMirror modes. More can be added.

4. **How do I report a bug?**  
   Please report bugs through our [GitHub Issues](https://github.com/aazzroy/VersaDiff/issues) page. For security-related issues, refer to our [SECURITY.md](https://github.com/aazzroy/VersaDiff/blob/main/SECURITY.md).

---

## Troubleshooting

### Common Issues & Solutions

- **Application Won't Start:**
  - Ensure you have installed all dependencies.
  - Verify that you are using a compatible Python version.

- **Diff Output Not Displaying Correctly:**
  - Check the code input for syntax errors or unusual formatting.
  - Ensure that the CodeMirror editors are properly initialized.

- **Styling Issues:**
  - Clear your browser cache.
  - Verify that the CDN links for Bootstrap and CodeMirror are accessible.

For any unresolved issues, please open a new issue on GitHub.

---

## Changelog

### Version History

- **1.0.0** (Initial Release)
  - Basic multi-version diff comparison
  - Integration with CodeMirror and Bootstrap
  - Simple diff generation using `difflib`

*Future updates will be documented here as new features and fixes are added.*

---

## Architecture Overview

### System Architecture

VersaDiff is built using a simple, modular architecture:

1. **Backend:**
   - **Flask:** Serves the web application, handles routing, and processes diff generation.
   - **Python's difflib:** Used for generating HTML diff tables.

2. **Frontend:**
   - **HTML/CSS & Bootstrap:** Provides a responsive and modern UI.
   - **CodeMirror:** Offers an interactive code editing experience with syntax highlighting and dynamic language support.

3. **Data Flow:**
   - User inputs code into the CodeMirror editors.
   - The application collects and processes the code versions.
   - Differences are computed and rendered as HTML diff tables.
   - The results are displayed on the result page.

For a more detailed diagram or additional technical details, please refer to the developer documentation.

---

## Support

For further assistance, visit the [GitHub Issues](https://github.com/aazzroy/VersaDiff/issues) page, or contact the project maintainers. We appreciate your feedback and contributions!

---

Feel free to expand or modify these pages as VersaDiff evolves. This wiki is designed to serve as a living document that grows with the project, ensuring that all contributors and users have the latest information and guidance.

Happy coding and thank you for being a part of the VersaDiff community!
# TMS - Project Overview

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Security](https://img.shields.io/badge/security-scanned-blue)

Welcome to the central documentation for the **TMS** project. This ecosystem consists of a comprehensive web application and a companion native Android mobile application, both rigorously tested for functionality and security.

## 📦 Project Repositories

This project's source code is split into two main repositories:

| Component | Repository | Primary E2E Framework |
| :--- | :--- | :--- |
| **Web Application** | [godwin1428/tms1](https://github.com/godwin1428/tms1) | Selenium |
| **Android Application** | [godwin1428/tms2](https://github.com/godwin1428/tms2) | Appium |

---

## 🧪 Quality Assurance & CI/CD

We prioritize reliability and security. Both repositories utilize GitHub Actions to run automated End-to-End (E2E) tests and comprehensive vulnerability scans.

### 🌐 Web Application (`tms1`)
- **Testing Scope:** UI/UX flows, cross-browser compatibility, and application security.
- **Tools:** Selenium WebDriver
- 🔗 **Action Workflow:** [View Selenium E2E & Vulnerability Test Combined Run](https://github.com/godwin1428/tms1/actions/runs/27601979824)

### 📱 Android Application (`tms2`)
- **Testing Scope:** Mobile workflows, device compatibility, and mobile security profiling.
- **Tools:** Appium
- 🔗 **Action Workflow:** [View Appium E2E & Vulnerability Test Combined Run](https://github.com/godwin1428/tms2/actions/runs/27601704469)

---

## 🚀 Getting Started

To run these projects locally, please navigate to the respective repositories for detailed, component-specific setup instructions:

1. **Web App:** Clone the `tms1` repository and follow the setup guide to initialize the web server and frontend assets.
2. **Android App:** Clone the `tms2` repository, open the project in Android Studio, and sync your Gradle dependencies to build the APK.

---
*Note: This README serves as a high-level overview. For code-level documentation, please refer to the individual repositories.*

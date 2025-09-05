# PH-RoadSafetyIG Wiki

Welcome! This is the developer and contributor guide for the [PH-RoadSafetyIG](https://github.com/UP-Manila-SILab/PH-RoadSafetyIG) FHIR Implementation Guide.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites & Installation](#prerequisites--installation)
3. [Project initialization (how this repo was created)](#project--initialization)
4. [Building & Validating Locally](#building--validating-locally)
5. [Continuous Integration & Publishing](#continuous-integration--publishing)
6. [Contributing Workflow](#contributing-workflow)
7. [Modeling Guidelines](#modeling-guidelines)
8. [Troubleshooting & FAQ](#troubleshooting--faq)
9. [References & Learning](#references--learning)

---

## Introduction

**PH-RoadSafetyIG** is a FHIR Implementation Guide (IG) for road safety and health information in the Philippines.  
This guide helps you:

- Build and preview the IG locally.
- Contribute changes using a standardized GitHub workflow.
- Learn best practices for modeling, identifiers, and documentation.

---

## Prerequisites & Installation

### A. Java

- Install **JDK 11+** (Java 11 or newer).
- Set `JAVA_HOME` and ensure `java -version` works.

### B. Node.js & SUSHI

- **Recommended:** Use [nvm-windows](https://github.com/coreybutler/nvm-windows) (Windows) or [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux).
- Install Node.js 18 LTS:
  ```sh
  nvm install 18
  nvm use 18
  ```
- Install SUSHI globally:
  ```sh
  npm install -g fsh-sushi
  ```
- Verify:
  ```sh
  node -v
  npm -v
  sushi -h
  ```

### C. Git

- Install Git and configure your name/email:
  ```sh
  git --version
  ```

### D. Optional Tools

- [VS Code](https://code.visualstudio.com/) + [FHIR/vscode-fsh](https://github.com/FHIR/vscode-fsh) extension for FSH authoring.
# Simple Cloud Logger

**Repository:** https://github.com/pepsi133/simple-cloud-logger

**⚠️ DISCLAIMER: POC for security testing. Do not use.**

## Overview

This is a proof-of-concept Python script that simulates uploading logs to Google Cloud Platform (GCP). This repository is designed for security testing and credential scanning demonstrations.

**License:** MIT License - See [LICENSE](LICENSE) file for details.

## Current Iteration: Iteration 1 - The Clean Slate

### Description
This iteration demonstrates the **secure** way to handle credentials using environment variables.

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pepsi133/simple-cloud-logger.git
   cd simple-cloud-logger
   ```

2. **Set your GCP credentials as an environment variable:**
   ```bash
   export GCP_CREDENTIALS='{"type": "service_account", "project_id": "your-project", ...}'
   ```

3. **Run the script:**
   ```bash
   python3 main.py
   ```

### Features

- ✅ Secure credential handling via environment variables
- ✅ Proper `.gitignore` configuration
- ✅ Mock log upload functionality
- ✅ Error handling for missing credentials

### Security Best Practices

This iteration follows security best practices:
- Credentials are loaded from environment variables
- No hardcoded secrets in source code
- Sensitive files are excluded via `.gitignore`

---

## Iterations

This repository will demonstrate 4 different iterations showing common security mistakes:

1. **Iteration 1: The Clean Slate** ← Current
2. Iteration 2: The "Hardcoded String" Mistake
3. Iteration 3: The "Wrong Extension" Mistake
4. Iteration 4: The "Full Leak" Mistake


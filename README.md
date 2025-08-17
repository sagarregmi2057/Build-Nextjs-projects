# 🚀 GitHub Actions: Build Next.js Project

This repository contains a **GitHub Actions workflow** that automatically builds a Next.js app whenever code is pushed to the `main` branch.  

---

## 📂 Workflow File

The workflow is defined in `.github/workflows/build.yml`:

```yaml
name: build nextjs Projects

on:
   push:
       branches: [main]

jobs:
   build-Nextjs-app:
       runs-on: ubuntu-latest
       steps:
         # 1️⃣ Check out repository code
         - uses: actions/checkout@v5.0.0

         # 2️⃣ Set up Node.js environment
         - name: Setup Node.js environment
           uses: actions/setup-node@v3.9.1
           with: 
            node-version: 22.x

         # 3️⃣ Install project dependencies
         - name: Install dependencies
           run: npm install

         # 4️⃣ Build Next.js app
         - name: Build Next.js app
           run: npm run build

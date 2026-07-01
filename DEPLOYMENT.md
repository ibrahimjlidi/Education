# Deploying mern-docs-guide

## 1. Initialize Git

```bash
git init
git add .
git commit -m "Initial commit"
```

## 2. Create a GitHub repository

Create a new repository on GitHub and push the code:

```bash
git branch -M main
git remote add origin https://github.com/your-username/your-repo.git
git push -u origin main
```

## 3. Deploy on Render

1. Go to Render
2. Create a new Web Service
3. Connect your GitHub repository
4. Use the following settings:
   - Build Command: `pip install -r requirements.txt && mkdocs build`
   - Start Command: `python -m http.server 10000 --directory site`

## 4. Deploy on Vercel

1. Go to Vercel
2. Import the GitHub repository
3. Set the build command to:
   - `pip install -r requirements.txt && mkdocs build`
4. Set the output directory to:
   - `site`

## 5. Result

After deployment, your documentation site will be available online.

name: Deploy Astro to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repo
        uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - name: Install Dependencies
        run: npm install --prefix astro-frontend
      - name: Build
        run: npm run build --prefix astro-frontend
      - name: Deploy to Vercel
        run: npx vercel --prod --token=${{ secrets.VERCEL_TOKEN }}# 🌐 Community Hub

Platform komunitas modern dengan:
- **Astro + React** untuk tampilan cepat
- **Strapi CMS** untuk manajemen konten mudah
- **AI Summary (OpenAI)** untuk ringkasan otomatis artikel
- **CI/CD** dengan GitHub Actions + Vercel

## 🚀 Cara Menjalankan
```bash
cd strapi-backend
npm install
npm run develop
---
import ArticleCard from "../components/ArticleCard.jsx";
import { getAISummary } from "../utils/aiSummary.js";

const articles = await fetch("http://localhost:1337/api/articles").then(r => r.json());
---

<html>
  <head><title>Community Hub</title></head>
  <body>
    <h1>🌐 Community Hub</h1>
    <p>Platform berbasis Astro + Strapi + AI untuk berbagi artikel dan ide kreatif.</p>

    {articles.data.map((a) => (
      <ArticleCard title={a.attributes.title} summary={await getAISummary(a.attributes.content)} />
    ))}
  </body>
</html>

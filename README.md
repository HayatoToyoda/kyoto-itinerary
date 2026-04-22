# Kyoto Day Trip — Travel Itinerary

A single-page travel itinerary for a Kyoto day trip, hosted on GitHub Pages.

## Structure

```
kyoto-itinerary/
├── index.html        # Main itinerary page
├── images/
│   ├── ippodo.jpg    # Ippodo Tea / 一保堂茶舗
│   ├── bouchon.jpg   # Le Bouchon (French bistro)
│   ├── byodoin.jpg   # Byodo-in Temple / 平等院
│   └── nintendo.jpg  # Nintendo Museum
└── README.md
```

## Deploy to GitHub Pages

### 1. Create a repository

Create a new repository on GitHub (e.g. `kyoto-itinerary`).

### 2. Push the project

```bash
git init
git add .
git commit -m "Initial commit: Kyoto travel itinerary"
git remote add origin https://github.com/<your-username>/kyoto-itinerary.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Build and deployment**, set:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `(root)`
4. Click **Save**

Your site will be live at:

```
https://<your-username>.github.io/kyoto-itinerary/
```

> It may take 1–2 minutes for the first deploy to become available.

## Replacing placeholder images

The `images/` folder currently contains colored placeholder images.
To use real photos, replace each file with a JPEG of the same name:

| File | Subject |
|---|---|
| `ippodo.jpg` | Matcha / tea ceremony |
| `bouchon.jpg` | French bistro food or interior |
| `byodoin.jpg` | Byodo-in Phoenix Hall |
| `nintendo.jpg` | Nintendo Museum or retro gaming |

Recommended free sources: [Unsplash](https://unsplash.com), [Pexels](https://pexels.com), [Wikimedia Commons](https://commons.wikimedia.org).

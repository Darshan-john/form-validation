# SCET Login Page

This project implements the SCET Login Page (React + Firebase Authentication) described in your documentation.

## Features
- React front-end
- Firebase Authentication (email/password)
- Responsive layout
- Simple validation and error handling
- Netlify-compatible `_redirects` for SPA routing

## Setup (local)

1. Install dependencies:
   ```bash
   npm install
   ```

2. Add Firebase config:
   - Open `src/firebase.js` and replace the placeholder fields with your Firebase project's config values.
   - For example:
     ```js
     const firebaseConfig = {
       apiKey: "REPLACE_ME",
       authDomain: "your-project.firebaseapp.com",
       projectId: "your-project-id",
       storageBucket: "your-project.appspot.com",
       messagingSenderId: "12345",
       appId: "1:123:web:abc"
     };
     ```

3. Run locally:
   ```bash
   npm start
   ```

## Build for production
```bash
npm run build
```

## Deploy
- Deploy to Netlify or Vercel.
- For Netlify, include the `_redirects` file in the `public` folder (already present) to handle client-side routing.

## Uploading to GitHub (from this folder)
Replace `<your-repo-url>` with the repository URL you create on GitHub.

```bash
cd scet-login-page
git init
git add .
git commit -m "Initial: SCET Login Page"
git branch -M main
# create an empty repo on GitHub, then:
git remote add origin <your-repo-url>
git push -u origin main
```

Alternatively, use the GitHub CLI:
```bash
gh repo create scet-login-page --public --source=. --remote=origin --push
```

## Next steps / Enhancements
- Add Sign Up & Forgot Password flows.
- Add role-based redirects (student/faculty/admin).
- Improve accessibility and add unit tests.

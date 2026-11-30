# Setup

**You need:** Git, Node.js 22.13 or later, and npm.

```bash
git clone https://github.com/Amraniw/SOEN_341_GroupF.git
cd SOEN_341_GroupF
npm ci
npm start
```

Then open http://localhost:3000.

**AI features:** set the `OPENAI_API_KEY` environment variable before starting. Never commit the key.

**Testing:** `npm test` runs the automated tests, and `npm run lint` runs ESLint.
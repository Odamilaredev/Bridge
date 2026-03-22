# Bridge — Data Analyst's Workbench

A unified workspace where data analysts can connect to databases, explore datasets, write and run SQL queries, visualize results, and export insights — all from a single, beautifully crafted interface.

---

## Features

### Connection Manager
- Support for PostgreSQL, MySQL, SQLite, BigQuery, CSV/Excel
- Save, test, and manage multiple connections
- Real-time connection status indicator
- Schema browser with table/column tree navigation

### SQL Editor
- Syntax-highlighted code editor with JetBrains Mono font
- Multi-tab query management
- Query runner with `Ctrl+Enter` shortcut and cancel support
- SQL formatter and Explain Plan visualizer
- Live line numbers and cursor position tracking
- Query history with one-click restore

### Data Explorer
- Browse all tables and views with search/filter
- Table cards showing row counts and column counts
- Column profiling: null %, distinct %, min/max values
- Value frequency charts for categorical columns
- Summary statistics and correlation matrix for numeric columns

### Results & Visualization
- Tabular results with column sorting
- JSON view for raw data inspection
- Explain Plan with optimization suggestions
- Drag-and-configure chart builder: Bar, Line, Scatter, Donut, Radar, Polar
- Multiple color themes: Amber, Teal, Mixed, Violet
- Export: CSV, JSON, Excel

### Dashboard
- 6 KPI cards with delta indicators
- Revenue by Category (bar chart)
- Monthly Trend with target line (line chart)
- Save charts from the builder to dashboard

### AI Assistant
- Natural language to SQL conversion
- Query explanation in plain English
- Performance optimization suggestions with index recommendations
- Python/Pandas equivalent code generation
- Collapsible panel with keyboard shortcut (`Ctrl+Shift+A`)

### UX & Accessibility
- Dark / Light theme toggle
- Resizable results panel (drag to adjust)
- Keyboard shortcuts throughout
- Toast notifications for all actions
- Responsive layout for desktop and tablet

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| Charts | Chart.js 4.4 |
| Typography | Syne (display), DM Sans (body), JetBrains Mono (code) |
| Icons | Inline SVG |
| Fonts | Google Fonts CDN |
| Charts CDN | jsDelivr |

> This is a **fully self-contained single-file** frontend demo with mock data. For production, connect to a real backend (Node.js/Express or Python/FastAPI) via fetch/WebSocket APIs.

---

## File Structure

```
bridge-workbench/
└── index.html          # Complete application (HTML + CSS + JS)
```

For a full-stack production setup:

```
bridge-workbench/
├── index.html              # Frontend entry
├── src/
│   ├── editor/             # Monaco Editor integration
│   ├── charts/             # Chart.js configurations
│   ├── connections/        # Connection manager UI
│   ├── explorer/           # Data explorer components
│   └── ai/                 # AI assistant chat UI
├── backend/
│   ├── server.js           # Express API server
│   ├── routes/
│   │   ├── connections.js  # DB connection endpoints
│   │   ├── queries.js      # Query execution
│   │   └── export.js       # CSV/Excel export
│   ├── db/
│   │   ├── pool.js         # Connection pooling
│   │   └── drivers/        # PostgreSQL, MySQL, SQLite adapters
│   └── ai/
│       └── openai.js       # LLM integration
├── docker-compose.yml
├── Dockerfile
└── README.md
```

---

## Local Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools required for the single-file version

### Run Locally (Zero Setup)

```bash
# Option 1: Open directly in browser
open index.html

# Option 2: Serve with Python (recommended to avoid CORS)
python3 -m http.server 8080
# Then visit: http://localhost:8080

# Option 3: Serve with Node.js
npx serve .
# Then visit: http://localhost:3000

# Option 4: VS Code Live Server
# Install "Live Server" extension → Right-click index.html → Open with Live Server
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Enter` | Run current query |
| `Ctrl + S` | Save query |
| `Ctrl + Shift + A` | Toggle AI Assistant |
| `Tab` | Indent in editor (2 spaces) |
| `Escape` | Close AI panel / modal |

---

## Deploying to Netlify from GitHub — Step by Step

### Step 1 — Prepare Your GitHub Repository

```bash
# 1. Create a new folder and initialize git
mkdir bridge-workbench
cd bridge-workbench

# 2. Add your index.html file here
# (copy the index.html into this folder)

# 3. Create a netlify.toml configuration file
cat > netlify.toml << 'EOF'
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Content-Security-Policy = "default-src 'self' 'unsafe-inline' 'unsafe-eval' https://fonts.googleapis.com https://fonts.gstatic.com https://cdn.jsdelivr.net data:; img-src * data:; connect-src *;"
EOF

# 4. Initialize git and push to GitHub
git init
git add .
git commit -m "feat: initial Bridge workbench app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/bridge-workbench.git
git push -u origin main
```

### Step 2 — Create a Netlify Account

1. Go to [https://app.netlify.com](https://app.netlify.com)
2. Click **Sign up** → choose **Sign up with GitHub**
3. Authorize Netlify to access your GitHub account
4. You'll land on the Netlify dashboard

### Step 3 — Connect Your Repository

1. From the Netlify dashboard, click **"Add new site"**
2. Select **"Import an existing project"**
3. Click **"GitHub"** as your Git provider
4. Search for `bridge-workbench` in the repository list
5. Click the repository to select it

### Step 4 — Configure Build Settings

In the "Configure site" screen:

| Setting | Value |
|---|---|
| **Branch to deploy** | `main` |
| **Base directory** | *(leave empty)* |
| **Build command** | *(leave empty — no build needed)* |
| **Publish directory** | `.` (just a dot) |

> Since this is a pure HTML/CSS/JS app with no build step, leave the build command blank.

Click **"Deploy site"**.

### Step 5 — Watch the Deployment

1. Netlify will show a deployment log — it should complete in under 30 seconds
2. You'll see **"Site is live"** with a URL like: `https://amazing-name-12345.netlify.app`
3. Click the URL to open your live Bridge app

### Step 6 — Set a Custom Domain (Optional)

1. In your Netlify site dashboard, go to **Domain settings**
2. Click **"Add a custom domain"**
3. Enter your domain (e.g., `bridge.yourdomain.com`)
4. Follow the DNS instructions to add a CNAME record pointing to your Netlify URL
5. Netlify automatically provisions a free SSL/TLS certificate via Let's Encrypt

### Step 7 — Enable Automatic Deployments

Every time you push to GitHub, Netlify auto-deploys:

```bash
# Make a change
nano index.html

# Push to GitHub → Netlify auto-deploys in ~30s
git add .
git commit -m "fix: update chart colors"
git push
```

You can monitor deployments at:
`https://app.netlify.com/sites/YOUR-SITE-NAME/deploys`

---

## netlify.toml (Full Configuration)

```toml
[build]
  publish = "."

# Security headers
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Permissions-Policy = "camera=(), microphone=(), geolocation=()"
    Content-Security-Policy = """
      default-src 'self' 'unsafe-inline' 'unsafe-eval';
      script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.jsdelivr.net;
      style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
      font-src https://fonts.gstatic.com;
      img-src * data: blob:;
      connect-src *;
    """

# SPA fallback (useful if you add client-side routing later)
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

---

## Production Backend (Optional Extension)

To connect to real databases, add a backend:

### Node.js + Express

```bash
npm init -y
npm install express pg mysql2 better-sqlite3 @google-cloud/bigquery cors dotenv ws
```

```js
// server.js
const express = require('express');
const { Pool } = require('pg');
const cors = require('cors');
const WebSocket = require('ws');

const app = express();
app.use(cors());
app.use(express.json());

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Execute query endpoint
app.post('/api/query', async (req, res) => {
  const { sql, params = [] } = req.body;
  const client = await pool.connect();
  try {
    const result = await client.query(sql, params);
    res.json({ rows: result.rows, rowCount: result.rowCount });
  } catch (err) {
    res.status(400).json({ error: err.message });
  } finally {
    client.release();
  }
});

// Schema endpoint
app.get('/api/schema', async (req, res) => {
  const result = await pool.query(`
    SELECT table_schema, table_name, table_type
    FROM information_schema.tables
    WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
    ORDER BY table_schema, table_name
  `);
  res.json(result.rows);
});

app.listen(3001, () => console.log('Bridge API running on :3001'));
```

### Environment Variables

```env
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
OPENAI_API_KEY=sk-...
JWT_SECRET=your-secret-key
PORT=3001
```

---

## Docker Deployment

```yaml
# docker-compose.yml
version: '3.8'
services:
  frontend:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html

  api:
    build: ./backend
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    ports:
      - "3001:3001"
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: analytics_db
      POSTGRES_USER: analyst
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

```bash
docker-compose up -d
```

---

## Security Best Practices

| Practice | Implementation |
|---|---|
| SQL Injection | Use parameterized queries — never string concatenation |
| Credential Storage | Encrypt with AES-256 before storing connection strings |
| Read-only Mode | Create a read-only DB user for analyst connections |
| Query Timeouts | Set `statement_timeout` per connection |
| Rate Limiting | Limit query execution to N per minute per user |
| JWT Auth | Sign tokens with RS256, short expiry + refresh |

---

## Browser Support

| Browser | Support |
|---|---|
| Chrome 90+ | Full |
| Firefox 88+ | Full |
| Safari 14+ | Full |
| Edge 90+ | Full |

---

## License

MIT — free to use, modify, and distribute.

---

Built with precision for data analysts who demand both power and beauty.

# Shrinkly: URL Shortener & Analytics Platform

Live at https://shortener-ramya.duckdns.org

A production-grade URL shortener built with FastAPI, PostgreSQL, Redis, and Celery. It features a modern Single Page Application (SPA) frontend, ultra-fast redirects, and deep asynchronous analytics tracking.

---

## 1. The Technology Stack
We chose a modern, high-performance, asynchronous stack:
* **Backend:** `FastAPI` (Python) - Extremely fast, handles asynchronous web requests.
* **Database:** `PostgreSQL` with `SQLAlchemy` - A robust relational database for storing users, URLs, and click data.
* **Caching & Queues:** `Redis` - Used to cache shortened URLs for instant redirection and as a message broker.
* **Background Workers:** `Celery` - Handles heavy data processing (like looking up IP addresses) in the background so the user's redirect isn't slowed down.
* **Frontend:** Vanilla HTML/CSS/JS in `app/static/` with no build step - a single-page dashboard with a hand-drawn 30-day clicks chart.
* **Deployment & Infrastructure:** `Docker Compose` and `Caddy` - Containerized for easy deployment, with Caddy acting as a reverse proxy that automatically secures the site with Let's Encrypt HTTPS via DuckDNS.

## 2. Core Features & Architecture

### A. Creating a Short URL
1. You log in to the dashboard (authenticated via secure **JWT Tokens**) and paste a long URL.
2. FastAPI generates a unique 6-character random string (e.g., `aB3x9Q`).
3. The mapping (short code ➔ long URL) is saved in PostgreSQL.

### B. The Redirect Flow (Optimized for Speed)
When a visitor clicks your link (e.g., `https://your-site.com/aB3x9Q`):
1. **Caddy** receives the HTTPS request and forwards it to FastAPI.
2. FastAPI checks **Redis Cache** first. If the long URL is in memory, it is returned without touching the database. If not, it queries PostgreSQL and caches the result for next time.
3. FastAPI immediately sends a `307 Redirect` response back to the visitor's browser.
4. **Before finishing**, FastAPI bundles up the visitor's HTTP headers (IP address, User-Agent, Referrer) and throws them into a **Celery Queue** for background processing.

### C. Asynchronous Analytics (The Celery Worker)
While the visitor is already looking at the destination website, the Celery Worker wakes up in the background and processes the data:
* **Geolocation:** It takes the IP address (using the `X-Forwarded-For` header to see past Caddy) and pings `ip-api.com` to figure out the visitor's Country and City.
* **Device Parsing:** It reads the `User-Agent` string to determine if they are on a Mobile phone or Desktop, and what browser they are using.
* **Referrer Parsing:** It checks where the user clicked the link (e.g., GitHub, Twitter) and cleans up the domain.
* **Deduplication:** It ensures that if the same person clicks the same link twice in 1 second, it isn't counted twice.
* Finally, it saves all this enriched data into the `clicks` table in PostgreSQL.

### D. The Real-Time Dashboard
When you view your analytics, the frontend uses JavaScript `fetch()` to call the `/api/analytics` endpoints. 
The backend runs SQL `GROUP BY` queries to instantly calculate your total clicks, top countries, top referrers, and builds a time-series array (clicks per day) which the dashboard draws as a 30-day clicks chart.

### E. API Keys & Security
For developers who want to use the shortener programmatically (without logging into the UI), there is an API Key system. 
Users can click "Regenerate API Key", which generates a secure token, hashes it (so even the database admin can't see their raw key), saves the hash to PostgreSQL, and shows them the raw key exactly once. They can use this key in an `Authorization: Bearer <key>` header to create links via scripts.

## 3. Production Deployment
Instead of running it locally, the app is built for a 5-container architecture:
1. **App:** The FastAPI web server.
2. **Worker:** The Celery processor.
3. **Postgres:** The database.
4. **Redis:** The cache.
5. **Caddy:** The SSL Reverse Proxy.

By hosting this on a **GCP Compute Engine VM**, the system is highly secure, handles traffic smoothly, automatically restarts if the server crashes, and maintains its own SSL certificates without human intervention.

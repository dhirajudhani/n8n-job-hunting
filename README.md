# Job Finder: n8n + Claude

An n8n workflow that searches Google Jobs and LinkedIn for working student jobs in Germany, scores each one against your profile with Claude, and saves the good matches to a Google Sheet.

It does not apply for you. You review the list and apply yourself.

## How it works

```mermaid
flowchart LR
    A[Daily schedule or test run] --> B[Settings]
    B --> C[Google Jobs via SerpApi]
    B --> D[LinkedIn via Apify]
    C --> E[Clean, filter by city, remove duplicates]
    D --> E
    E --> F[Skip jobs already in the sheet]
    F --> G[Claude scores each job]
    G --> H[Google Sheet]
```

Each job gets a score from 0 to 100 and a verdict:

| Verdict | Score | Saved to the sheet |
|---|---|---|
| STRONG APPLY | 80-100 | Yes |
| APPLY | 60-79 | Yes |
| BORDERLINE | 45-59 | Yes |
| SKIP | Below 45, or a hard requirement is missing | No |
| CHECK | Claude's answer could not be read | Yes, so you can check it by hand |

## Files

| File | Purpose |
|---|---|
| `job-finder-workflow.json` | The workflow you import into n8n |
| `docker-compose.yml` | Starts n8n on your computer |
| `jobs-sheet-headers.csv` | Column names for the Google Sheet |

## What you need

| Service | Used for | Cost |
|---|---|---|
| [Docker](https://www.docker.com/products/docker-desktop/) | Running n8n | Free for personal use |
| [SerpApi](https://serpapi.com) | Google Jobs results | Free plan: 250 searches a month |
| [Apify](https://apify.com) | LinkedIn results | About $1.50 per 1,000 jobs |
| [Claude API](https://platform.claude.com) | Scoring | Pay as you go, separate from a Claude subscription |
| Google account | Google Sheets | Free |

Prices were checked in December 2026 and may change.

## Step 1: Start n8n

### macOS

1. Install [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/). Choose the Apple silicon or Intel version to match your Mac.
2. Open Docker Desktop and wait until it is running.
3. Download this repository: **Code > Download ZIP**, then unzip it.
4. Open **Terminal**, type `cd ` (with a space), drag the unzipped folder into the window and press Enter.
5. Run:
   ```bash
   docker compose up -d
   ```

### Windows

1. Install [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/). Keep the WSL 2 option selected and restart if asked.
2. Open Docker Desktop and wait until it is running.
3. Download this repository: **Code > Download ZIP**, then right-click it and choose **Extract All**.
4. Open the extracted folder that contains `docker-compose.yml`. Click the address bar, type `powershell` and press Enter.
5. Run:
   ```powershell
   docker compose up -d
   ```

### Linux

1. Install [Docker Engine](https://docs.docker.com/engine/install/) with the Compose plugin for your distribution.
2. Download this repository: **Code > Download ZIP**, then unzip it.
3. Open a terminal in the folder that contains `docker-compose.yml` and run:
   ```bash
   sudo docker compose up -d
   ```

### All systems

Open <http://localhost:5678> and create your n8n owner account. It is stored on your computer.

## Step 2: Create the Google Sheet

1. Open <https://sheets.new>.
2. Go to **File > Import > Upload** and choose `jobs-sheet-headers.csv`.
3. Select **Replace current sheet**.
4. Rename the tab at the bottom to exactly `Jobs`.

## Step 3: Import the workflow

1. In n8n, create a **new, empty** workflow.
2. Open the `...` menu and choose **Import from File**.
3. Select `job-finder-workflow.json`.

## Step 4: Add your keys

Open each node and create the credential shown here.

| Node | Credential type | What to enter |
|---|---|---|
| SerpApi Google Jobs | Query Auth | Name: `api_key`, Value: your SerpApi key |
| Apify LinkedIn | Header Auth | Name: `Authorization`, Value: `Bearer YOUR_APIFY_TOKEN` |
| Claude score | Anthropic | Your Claude API key |
| Read sheet, Add to sheet | Google Sheets OAuth2 | See below |

### Connect Google Sheets

1. Create a project in the [Google Cloud Console](https://console.cloud.google.com).
2. Enable the **Google Sheets API** and the **Google Drive API**.
3. Set up the OAuth consent screen as **External**, then publish the app. In testing mode, Google ends the connection after 7 days.
4. Create an **OAuth client ID** of type **Web application** with this redirect URI:
   ```
   http://localhost:5678/rest/oauth2-credential/callback
   ```
5. Paste the Client ID and Client Secret into the n8n credential and click **Sign in with Google**.
6. In **Read sheet** and **Add to sheet**, replace `PASTE_YOUR_GOOGLE_SHEET_URL_HERE` with your sheet's link.
7. In **Add to sheet**, check that **Mapping Column Mode** is **Map Automatically**.

## Step 5: Make it yours

Open the **Settings** node. Everything you need to change is there:

| Setting | What it does |
|---|---|
| `candidateProfile` | Your studies, skills, languages and locations. Claude scores jobs against this |
| `googleQueries` | Google Jobs searches |
| `googlePages` | Pages per Google search, up to 10 jobs each |
| `linkedinSearches` | LinkedIn locations, with the distance in miles |
| `linkedinKeywords` | LinkedIn search words |
| `linkedinMaxPerSearch` | Most jobs per LinkedIn search |
| `maxJobsToScore` | Most jobs sent to Claude per run |
| `nearCities`, `farCities` | Jobs in `farCities` are dropped, unless they are remote or also list a `nearCity` |

The workflow only keeps student jobs in software, AI, data, automation or IT. To change that, edit the **Clean and filter** and **Build Claude request** nodes.

## Step 6: Test it

1. Click **Execute workflow** and choose **Test run**. It can take several minutes.
2. Open **Source check** to see how many jobs each source returned and whether anything failed.
3. Check your Google Sheet.

When the results look right, click **Publish** (called **Active** in older versions). The workflow then runs every day at 08:00 Berlin time while your computer is awake and Docker is running.

## Watch your costs

- SerpApi searches per run = number of `googleQueries` x `googlePages`. The default is 8 x 1 = 8 per run, or 248 in a 31-day month. Test runs count too.
- LinkedIn jobs per run = `linkedinSearches` x `linkedinMaxPerSearch`. The default allows up to 500 jobs, about $0.75 per run. Start with a lower `linkedinMaxPerSearch`, such as 20.

## Useful commands

On Linux, add `sudo` in front if needed.

| Action | Command |
|---|---|
| Start | `docker compose up -d` |
| Stop | `docker compose stop` |
| See logs | `docker compose logs --tail 50` |
| Update n8n | `docker compose pull`, then `docker compose up -d` |

Do not run `docker compose down -v`. It deletes your workflows and saved keys.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Cannot connect to the Docker daemon` | Start Docker Desktop, or on Linux run `sudo systemctl start docker` |
| `port is already allocated` | n8n may already be running. Try <http://localhost:5678> |
| `401` in **Source check** | The SerpApi key or Apify token is wrong. The Apify value must start with `Bearer ` |
| `At least one value has to be added under 'Values to Send'` | In **Add to sheet**, set **Mapping Column Mode** to **Map Automatically** |
| The sheet is not found | The tab must be named exactly `Jobs` |
| Two rows of nodes after importing | You imported into an existing workflow. Delete all the nodes and import again |
| No new rows | Every job found was already in the sheet, or none scored high enough |

## Privacy and safety

- Your keys stay in your own n8n and are not part of the workflow file. Never commit them.
- Before you share your own version, remove your profile and sheet link from the exported file.
- Your profile text and the job ads are sent to the Claude API for scoring.
- No LinkedIn login or cookies are used. Do not add them, because it could get your account restricted.
- The job data comes from third-party scrapers. Check the terms of each site and use this for your own job search only.
- AI scores can be wrong. Read the original ad before you apply.
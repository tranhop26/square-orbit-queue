# square-orbit-queue (private)

Queue repo for the Binance Square + OKX Orbit market-analysis line.
Owner: tranhop26. Muse only queues; the Chrome extension on the owner's
computer is the only poster (Square first, Orbit second, verbatim).

## Contents
- `queue.json` — one JSON object, a single `jobs` list. Job schema:
  `{"id", "text", "image_url", "square_url": "", "queued_at", "status": "pending"}`
- `images/` — the first image for each queued post, uploaded BEFORE the job
  is pushed. `image_url` is the raw.githubusercontent.com URL of that file.

## Create it (owner, do NOT ask Muse to create it silently)
1. In chat, approve the repo creation. The GitHub connector will ask for
   fresh approval for the `create_repository` write call.
2. Create a PRIVATE repo named `square-orbit-queue` in the personal account
   `tranhop26` (no organisation), with `autoInit` off — the initial files
   here (`queue.json` with `{"jobs": []}`, `images/.gitkeep`, this README)
   are the first commit. Default branch: `main`.
   Connector call (for reference only, needs owner approval when run):
   `create_repository {name: "square-orbit-queue", private: true}`
3. After creation, open the GitHub App installation and SELECT this repo:
   run `/opt/hatch/bin/github install-url` in chat and open the returned
   "Select repositories" link, choose `tranhop26/square-orbit-queue`.
   Without this step Muse cannot read or push `queue.json` — OAuth
   connection alone does NOT prove repo access.
4. Verify: `github_queue.py read --owner tranhop26 --repo square-orbit-queue`
   must print `{"jobs": []}`.

## Image upload — KNOWN GAP (2026-12-03)
The GitHub connector pushes UTF-8 TEXT only; binary PNG images are
rejected by its snapshot validation. So `queue.json` can be pushed by
Muse, but images CANNOT be pushed through the connector. Until a
different image path is agreed, upload each image with git from the
owner's own machine or through the GitHub web UI into `images/`, then
give Muse the raw URL for the queue push. Never base64-encode an image
into queue.json, and never queue a post text-only.

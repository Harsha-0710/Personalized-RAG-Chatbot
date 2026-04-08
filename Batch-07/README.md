---
title: RAG Flask API
emoji: 🔍
colorFrom: blue
colorTo: purple
sdk: docker
pinned: false
---

# RAG Flask API

A Retrieval-Augmented Generation API built with Flask, FAISS, and Hugging Face Inference API.

## Secrets to configure in HF Spaces → Settings → Variables and secrets

| Secret name     | Description                                              |
|-----------------|----------------------------------------------------------|
| `HF_TOKEN`      | Your Hugging Face token (needs Inference API access)     |
| `DRIVE_FOLDER_ID` | Your Google Drive folder ID                            |
| `GDRIVE_JSON`   | Full content of `service_account.json` as a single string |

## API Usage

**Health check:**
```
GET /
```

**Query:**
```
POST /query
Content-Type: application/json

{ "text": "your question here" }
```

## How to get GDRIVE_JSON

Run this in your terminal to convert your service account file to a single line:
```bash
cat service_account.json | python3 -c "import sys,json; print(json.dumps(json.load(sys.stdin)))"
```
Paste the output as the `GDRIVE_JSON` secret value.

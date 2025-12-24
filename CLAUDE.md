# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GoHighLevel Marketplace App Template - Express.js server with Vue 3 frontend for building GHL marketplace integrations. Handles OAuth authorization flow, API requests to GHL, webhook processing, and SSO decryption.

## Commands

```bash
# Development
npm run dev              # Build UI + start dev server with ts-node-dev (port 3000)

# Build
npm run build            # Full build: TypeScript + Vue UI
npm run build-ui         # Build Vue UI only

# Production
npm start                # Run compiled dist/index.js

# Vue UI development (in src/ui/)
cd src/ui && npm run serve   # Vue dev server
cd src/ui && npm run build   # Build Vue for production
cd src/ui && npm run lint    # Lint Vue code
```

## Architecture

### Backend (Express + TypeScript)

- **`src/index.ts`** - Express server entry point. Defines routes:
  - `/authorize-handler` - OAuth callback, exchanges code for tokens
  - `/example-api-call` - Company-level API request example
  - `/example-api-call-location` - Location-level API request example
  - `/decrypt-sso` - SSO data decryption endpoint
  - `/example-webhook-handler` - Webhook receiver
  - `/` - Serves Vue SPA

- **`src/ghl.ts`** - GHL class handles:
  - OAuth token generation and refresh (with axios interceptors)
  - API request wrapper that auto-injects auth headers
  - SSO data decryption using AES-256-CBC
  - Location token derivation from company tokens

- **`src/model.ts`** - In-memory token storage keyed by resourceId (companyId or locationId). Note: tokens are lost on server restart.

### Frontend (Vue 3)

- Located in `src/ui/`
- Built output goes to `src/ui/dist/`, served statically by Express
- Used for custom pages displayed in GHL iframe

## Environment Variables

Required in `.env` (copy from `.env.example`):
- `GHL_APP_CLIENT_ID` - App client ID from GHL marketplace
- `GHL_APP_CLIENT_SECRET` - App client secret
- `GHL_APP_SSO_KEY` - SSO decryption key
- `GHL_API_DOMAIN` - API base URL (https://services.leadconnectorhq.com)
- `PORT` - Server port (default 3000)

## Key Patterns

- **resourceId**: Either `companyId` or `locationId` - used to look up tokens
- **Token flow**: Company tokens can derive location tokens via `/oauth/locationToken`
- **API versioning**: GHL API requires `Version: "2021-07-28"` header

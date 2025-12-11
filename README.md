# NextBid Portal - Port 8004

> **Start here:** Read `C:\Projects\NextBid_Patcher\gateway-7000\CLAUDE-START-HERE.md`

## Purpose

**PRODUCTION** NextBid Portal - User-facing opportunity and proposal UI.

- **Droplet:** Portals (146.190.169.112)
- **Port:** 8004
- **Test:** NextBid_Dev/portal-live-5004
- **Dev:** NextBid_Dev/portal-dev-5104

## What is NextBid Portal?

The **main user interface** where bidders:

### Core Features
- **Opportunity Dashboard** - View filtered opportunities from subscribed tradelines
- **Proposal Builder** - Create and manage bid proposals
- **Bid Tracking** - Track submission status and win rates
- **Credential Vault** - Store logins for government portals (SAM.gov, etc.)
- **Company Profile** - Manage certifications, NAICS codes, capabilities

### The Quest System (NextTask)
Users complete "quests" that secretly train the AI:
- Procurement Officer → Trains opportunity classifier
- Bid Writer → Trains BidWriter AI
- Estimator → Trains pricing engine

*"Every user is a player. Every task is a quest. Every action trains the AI."*

## User Roles

| Role | Access |
|------|--------|
| `owner` | Full company access |
| `admin` | Manage users, view all bids |
| `user` | View opportunities, create bids |

## Access

Users access via Gateway (7000) → proxied to this port.

```
User → Gateway (7000) → /portal/* → Here (8004)
```

## Deployment

Deployed via Patcher (7101) from test environment (5004).

## Status

**SHELL** - Not yet built

---

*Part of the NextBid ecosystem*

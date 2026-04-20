# Toast Daily Sales Report — Instructions

## Overview
Daily sales summary pulled from Toast POS API for all 13 locations.
Generated every night at 2AM ET. Sent to Miguel via WhatsApp.

## Data Source
- Toast Official API (OAuth machine client)
- Auth: scripts/toast_api_creds.json
- Script: scripts/toast_api_pull.py / scripts/toast_fast_pull.py

## Locations (13)
Beltline, Midtown, West Midtown, Decatur, Woodstock, Lawrenceville, Buckhead,
Sandy Springs, Chamblee, Duluth, Sugar Hill, Cumming, Zocalo

## Cron Job
ID: c3cb7a29 — runs daily at 2AM ET

## Notes
- Sales are on check.amount (not order.totalAmount which is null)
- Location name map hardcoded to prevent West Midtown/Midtown collision

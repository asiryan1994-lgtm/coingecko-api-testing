# CoinGecko API Requests

## Base URL

https://pro-api.coingecko.com/api/v3

## Authentication

- Method: API Key
- Header: x-cg-pro-api-key

## Request 1: Ping

- Method: GET
- Endpoint: /ping
- Purpose: Check API connectivity
- Expected response: 200 OK

## Request 2: Simple Price

- Method: GET
- Endpoint: /simple/price

### Query Parameters

- ids: bitcoin, ethereum, solana
- vs_currencies: usd

### Purpose

Retrieve cryptocurrency prices in USD.

## Testing Tool

Postman

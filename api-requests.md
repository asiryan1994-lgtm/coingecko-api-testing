# CoinGecko API Requests

## Project Overview

This document describes API requests used to test CoinGecko API functionality with Postman.

## Base URL

`https://pro-api.coingecko.com/api/v3`

## Authentication

- Authentication Method: API Key
- Header: `x-cg-pro-api-key`
- Content Type: `application/json`

## Request 1: API Ping

- Method: GET
- Endpoint: `/ping`
- Full URL: `/ping`
- Purpose: Check API connectivity.
- Expected Status Code: 200 OK
- Actual Status Code: 200 OK

## Request 2: Cryptocurrency Simple Price

- Method: GET
- Endpoint: `/simple/price`

### Query Parameters

| Parameter | Value |
|---|---|
| ids | bitcoin, ethereum, solana |
| vs_currencies | usd |

### Purpose

Retrieve cryptocurrency prices in USD.

### Expected Response

- HTTP Status: 200 OK
- Response Format: JSON
- Price data for requested cryptocurrencies.

## Testing Tool

- Postman
- HTTP Method: GET
- API Type: REST

## Conclusion

Two API requests were successfully tested using Postman. The project demonstrates API connectivity testing, authentication configuration, query parameter handling and JSON response validation.

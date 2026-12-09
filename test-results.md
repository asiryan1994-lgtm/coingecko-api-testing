# CoinGecko API Test Results

## Test 1: API Ping

- Method: GET
- Endpoint: /ping
- Expected Status: 200 OK
- Actual Result: 200 OK
- Status: PASS

## Test 2: Cryptocurrency Price

- Method: GET
- Endpoint: /simple/price
- Parameters: ids, vs_currencies
- Status: PASS

## Test 3: Authentication Error

- Error: 401 Unauthorized
- Cause: Incorrect or missing API key
- Status: Resolved

## Test 4: Incorrect Endpoint

- Error: 404 Not Found
- Cause: Incorrect API path
- Status: Resolved

## Test 5: Missing Parameters

- Error: 422 Unprocessable Entity
- Cause: Missing required parameter
- Status: Resolved

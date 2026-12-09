# CoinGecko API Test Cases

## TC-01: API Connectivity

- Objective: Verify API availability.
- Method: GET
- Endpoint: /ping
- Expected Result: HTTP 200 OK
- Status: PASS

## TC-02: Cryptocurrency Price Request

- Objective: Retrieve cryptocurrency prices.
- Method: GET
- Endpoint: /simple/price
- Parameters: ids, vs_currencies
- Expected Result: Valid cryptocurrency prices in USD.
- Status: PASS

## TC-03: Invalid API Key

- Objective: Verify authentication error handling.
- Expected Result: HTTP 401 Unauthorized.
- Status: PASS

## TC-04: Invalid Endpoint

- Objective: Verify incorrect endpoint handling.
- Expected Result: HTTP 404 Not Found.
- Status: PASS

## TC-05: Missing Required Parameter

- Objective: Verify parameter validation.
- Expected Result: HTTP 422 Unprocessable Entity.
- Status: PASS

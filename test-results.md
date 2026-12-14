# CoinGecko API Test Results

## Project Overview

API testing of CoinGecko API using Postman.

## Test Environment

- Tool: Postman
- API: CoinGecko API
- Method: REST API
- Response Format: JSON

## Test Results

### Test 1: API Ping

- Method: GET
- Endpoint: `/ping`
- Expected Status: 200 OK
- Actual Status: 200 OK
- Result: PASS

### Test 2: Cryptocurrency Price

- Method: GET
- Endpoint: `/simple/price`
- Parameters: `ids`, `vs_currencies`
- Result: PASS

### Test 3: Authentication Error

- Scenario: Incorrect or missing API key
- Expected Status: 401 Unauthorized
- Result: Error successfully identified and resolved.

### Test 4: Incorrect Endpoint

- Scenario: Invalid API path
- Expected Status: 404 Not Found
- Result: Error successfully identified and resolved.

### Test 5: Missing Parameters

- Scenario: Required parameter missing
- Expected Status: 422 Unprocessable Entity
- Result: Error successfully identified and resolved.

## Summary

- Total test scenarios: 5
- Successful functional tests: 2
- Negative test scenarios: 3
- Errors investigated: 3

## Conclusion

The CoinGecko API was tested using Postman.

Both successful API requests and negative testing scenarios were investigated.

This project demonstrates practical skills in:

- REST API testing
- HTTP status code validation
- Authentication testing
- Error handling
- API request analysis

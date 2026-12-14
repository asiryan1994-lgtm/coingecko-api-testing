# CoinGecko API Test Cases

## Project Overview

This document contains test cases designed to verify CoinGecko API functionality using Postman.

## TC-01: API Connectivity

- Objective: Verify API availability.
- Method: GET
- Endpoint: `/ping`
- Preconditions: API endpoint is accessible.
- Test Steps:
  1. Send a GET request to `/ping`.
  2. Check the HTTP response status.
- Expected Result: HTTP 200 OK.
- Actual Result: HTTP 200 OK.
- Status: PASS

## TC-02: Cryptocurrency Price Request

- Objective: Retrieve cryptocurrency prices.
- Method: GET
- Endpoint: `/simple/price`
- Parameters: `ids`, `vs_currencies`
- Preconditions: Valid API authentication.
- Test Steps:
  1. Send a GET request to `/simple/price`.
  2. Provide cryptocurrency IDs and currency parameters.
  3. Check the response body.
- Expected Result: Valid cryptocurrency prices in USD.
- Status: PASS

## TC-03: Invalid API Key

- Objective: Verify authentication error handling.
- Method: GET
- Scenario: Send a request with an invalid or missing API key.
- Test Steps:
  1. Configure an invalid or missing API key.
  2. Send an API request.
  3. Check the response status.
- Expected Result: HTTP 401 Unauthorized.
- Status: PASS

## TC-04: Invalid Endpoint

- Objective: Verify incorrect endpoint handling.
- Method: GET
- Scenario: Send a request to an invalid API path.
- Test Steps:
  1. Enter an incorrect endpoint.
  2. Send a GET request.
  3. Check the response status.
- Expected Result: HTTP 404 Not Found.
- Status: PASS

## TC-05: Missing Required Parameter

- Objective: Verify parameter validation.
- Method: GET
- Endpoint: `/simple/price`
- Scenario: Remove a required parameter.
- Test Steps:
  1. Send a request without a required parameter.
  2. Check the response status.
- Expected Result: HTTP 422 Unprocessable Entity.
- Status: PASS

## Conclusion

Five API test cases were documented, covering connectivity, cryptocurrency price retrieval, authentication, endpoint validation and missing parameters.

# TC-API-001 — HTTP Cache Testing

**Date:** 31 December 2026  
**Tool:** Microsoft Edge Developer Tools  
**API:** https://dummyjson.com/products/1  
**Method:** GET

## Test Objective

Verify HTTP response behavior with browser cache enabled and disabled.

## Test Steps

1. Open the API endpoint.
2. Open Developer Tools and select Network.
3. Reload the page and check the status code.
4. Enable Disable cache.
5. Reload the page and check the status code again.

## Test Results

| Scenario | Expected | Actual | Result |
|---|---|---|---|
| Cache enabled, unchanged resource | 304 | 304 | PASS |
| Cache disabled | 200 | 200 | PASS |

## Conclusion

The observed responses were consistent with the expected HTTP cache behavior.

## Skills Practiced

- API Testing
- HTTP Status Codes
- Browser Cache Testing
- Developer Tools
- Test Documentation

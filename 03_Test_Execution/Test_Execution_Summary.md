# Test Execution Summary

## 1. Overview

This document summarizes the execution results of the API test cases in this project.

A total of 23 API test cases were designed and executed using Postman to verify API functionality, response data, HTTP status codes, and basic validation.

## 2. Test Execution Results

| Status | Number of Test Cases |
|---|---:|
| Pass | 20 |
| Fail | 3 |
| Blocked | 0 |
| Not Run | 0 |
| **Total** | **23** |

## 3. Test Execution Metrics

| Metric | Result |
|---|---:|
| Total Test Cases | 23 |
| Executed Test Cases | 23 |
| Execution Progress | 100% |
| Pass Rate | 86.96% |
| Failure Rate | 13.04% |

### Calculation

- Pass Rate = (20 / 23) × 100 = 86.96%
- Failure Rate = (3 / 23) × 100 = 13.04%

## 4. Summary of Findings

- 20 test cases passed successfully.
- 3 test cases did not meet their expected results.
- All 23 test cases were executed.
- No test cases were blocked or left unexecuted.

### Failed Test Cases

| Test Case ID | Issue Description |
|---|---|
| API_TC011 | API accepted a POST request without the required title field. |
| API_TC012 | API accepted a POST request with an invalid userId data type. |
| API_TC015 | The post remained accessible after sending a DELETE request. |

**Note:** API_TC015 reflects a limitation of JSONPlaceholder's simulated DELETE operation and is not a confirmed API defect.

## 5. Testing Notes and Limitations

- JSONPlaceholder is a simulated practice API used for learning and testing.
- POST, PUT, and DELETE operations simulate write operations and do not permanently modify stored resources.
- Some expected validation behaviours are based on assumed requirements for practice purposes rather than an official production API specification.
- Failed test results indicate that the actual API behaviour did not match the expected results defined for this project.
- These findings should not be interpreted as confirmed defects in a production API.

## 6. Conclusion

The API testing project successfully completed all 23 test cases using Postman.

The testing activities covered GET, POST, PUT, and DELETE methods, including positive testing, negative testing, response validation, and basic response-time checking.

This project demonstrates practical knowledge of manual API testing, test case design, test execution, result analysis, Postman automation scripts, and defect documentation.

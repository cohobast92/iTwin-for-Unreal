# Changelog


## 2025-10-09
- Fix the test that was flaky due to reliance on system time

## 2025-10-21
- Simplify the main loop by extracting request handling into a dedicated function

## 2025-10-24
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2025-10-24
- Remove the feature flag now that the feature is fully rolled out

## 2025-10-27
- Remove the temporary debug endpoint before the release

## 2025-10-27
- Handle the case when the config file exists but is not readable

## 2025-10-30
- Clean up the test fixtures and move shared data to a single file

## 2025-11-02
- Add integration test that covers the full flow from request to response

## 2025-11-02
- Simplify the config merge logic so overrides are predictable

## 2025-11-05
- Support config reload without restart via SIGHUP or file watch

## 2025-11-08
- Correct the default path used when no config file is specified

## 2025-11-11
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-11-14
- Refactor exports so the public API is clearer and easier to use

## 2025-11-14
- Support passing secrets via a separate file for security

## 2025-11-17
- Improve performance by caching the result of the expensive lookup

## 2025-11-26
- Bump the library version and pin the dependency in requirements

## 2025-10-21
- Support custom headers in the client for API key or auth tokens

## 2025-10-24
- Refactor exports so the public API is clearer and easier to use

## 2025-10-24
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2025-10-27
- Remove the feature flag now that the feature is fully rolled out

## 2025-11-05
- Clean up the commented-out code that was left from debugging

## 2025-11-17
- Adjust buffer size for the stream reader to reduce memory usage

## 2025-11-17
- Implement a simple metrics endpoint for Prometheus scraping

## 2025-11-20
- Update documentation to reflect the new API and usage examples

## 2025-11-20
- Refactor the main entry point to make it easier to test

## 2025-10-15
- Handle edge case when the response body is empty but status is 200

## 2025-10-24
- Correct typo in the error message shown when validation fails

## 2025-10-27
- Adjust default timeout value to prevent premature connection drops

## 2025-11-08
- Update documentation to reflect the new API and usage examples

## 2025-11-23
- Clean up the formatting and run the linter on the changed files

## 2025-11-23
- Correct the logic that determined whether to use cache or not

## 2025-12-02
- Improve performance by caching the result of the expensive lookup

## 2025-12-02
- Simplify error messages so they are actionable for the end user

## 2025-10-16
- Update the example config with all available options and comments

## 2025-10-19
- Remove the unused parameter that was left from an old refactor

## 2025-11-09
- Clean up debug print statements before the release

## 2025-11-18
- Simplify the config merge logic so overrides are predictable

## 2025-11-18
- Support loading config from multiple files with later overriding earlier

## 2025-11-21
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2025-11-21
- Bump the CI image to use the latest stable runner version

## 2025-12-03
- Handle the redirect response and follow it to get the final resource

## 2025-12-03
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2025-12-09
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2025-12-09
- Remove the deprecated wrapper and use the library API directly

## 2025-12-09
- Correct the formula used for calculating the backoff delay

## 2025-12-12
- Adjust the queue size to prevent drops under burst traffic

## 2025-12-15
- Adjust the threshold so we only log when it's actually an issue

## 2025-10-15
- Remove the deprecated wrapper and use the library API directly

## 2025-10-15
- Improve the setup script to check for required tools before running

## 2025-10-30
- Refactor the client to use async context manager for the session

## 2025-11-05
- Handle the duplicate key case by merging the values instead of failing

## 2025-11-11
- Refactor the main entry point to make it easier to test

## 2025-11-11
- Support both relative and absolute paths for the config file

## 2025-11-17
- Handle timeout gracefully and return a clear error to the caller

## 2025-12-08
- Bump the Docker base image to get the latest security patches

## 2025-12-11
- Correct the default value for the feature flag in production

## 2025-12-11
- Bump the library version and pin the dependency in requirements

## 2025-12-11
- Simplify the config merge logic so overrides are predictable

## 2025-12-11
- Fix the ordering of middleware so auth runs before the handler

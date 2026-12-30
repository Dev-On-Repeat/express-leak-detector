# Changelog

## 1.0.1

### Fixed
- **Express 5:** the detector crashed as soon as it was started. It now works with Express 4 and 5, and every change is tested against both.
- **False alarms:** no more reports for requests that do not hang. This happened when `next()` was called after the response, when the client disconnected, and when one middleware opened an event stream for the next one.
- **Durations:** a middleware that finished in 0 ms was shown with the whole waiting time.
- **Arrays:** middleware given to a router as an array is now named in the report.

### Faster
- No stack trace is captured while requests are served. A small test app now serves about twice as many requests per second as with 1.0.0.

## 1.0.0
- First release.

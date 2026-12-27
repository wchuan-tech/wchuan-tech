## Hi, I'm wchuan

### Open Source Contributions

- **[reactive-resume/reactive-resume #4164](https://github.com/reactive-resume/reactive-resume/pull/4164)** — Fixed `formatTimeSince` and `formatTimeAgo` returning `0y` / `this year` on day 364 due to an ascending `below: 52` week cutoff by switching both unit tables to descending `elapsed >= ms` lookups and adding boundary unit tests.
- **[reactive-resume/reactive-resume #4152](https://github.com/reactive-resume/reactive-resume/pull/4152)** — Fixed account data exports failing with `404 Not Found` on archived cover letters by adding `coverLetterService.exportData` and extending unit/integration test coverage.

[View all merged external PRs →](https://github.com/search?q=is%3Apr+author%3Awchuan-tech+is%3Amerged+-user%3Awchuan-tech&type=pullrequests)

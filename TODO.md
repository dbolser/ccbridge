# TODO

- **IMAP status codes are ignored.** `poll()` in `ccbridge.py` discards the
  status of `SEARCH` and `FETCH`, so a failed command shows up later as a
  confusing parsing error. Check each status and raise with the server's
  message. (Found in review of ccbridge#2.)

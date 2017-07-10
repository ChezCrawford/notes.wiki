### Dates and Times

* See the current time TimeZone: `SHOW TIMEZONE;`
* `timestamp with time zone`
    * Internally stored value is always in UTC.
    * Input values are converted to UTC before being stored.  If no time zone is present in the string, the `TimeZone` parameter is used.

*Useful Links*
* https://stackoverflow.com/questions/21277170/postgresql-wrong-converting-from-timestamp-without-time-zone-to-timestamp-with-t
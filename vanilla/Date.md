# Date

## Timezones

UTC stands for Universal Coordinated Time
https://en.wikipedia.org/wiki/Coordinated_Universal_Time#Etymology
https://www.rfc-editor.org/info/rfc3339/

2 Offsets:
- Standard Time (SDT)
- Daylight Saving Time (DST)

## Formats

### ISO
ISO refer to [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601)
Date is `YYYY-MM-DD`
Time is `HH:MI:SSZ` => `Z` stands for `UTC+00:00`
Date and time: `${DATE}T${TIME}`
An in all: `YYYY-MM-DDTHH:MI:SSZ`


## Date-time or Date-only

JS [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) type is actually a timestamp/datetime, including hour:minute:seconds

Date as we speak of "23rd of March 2023", aka date-only, is not supported.
It can be represented as the time "00:00:00", midnight.

## Serialization

String interchange

[ECMA specify](https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-date-time-string-format)  a string interchange format for date based on ISO-8601.

It is called "date time string format".
Is value is 
- UTC:    `YYYY-MM-DDTHH:mm:ss.sssZ`
- no UTC: `YYYY-MM-DDTHH:mm:ss.sss+01:00` for UTC+01:00
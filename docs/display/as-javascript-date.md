---
id: as-javascript-date
title: As Javascript Date 
---

Use `dayjs#toDate` to get a new native `Date` object representing the same instant as the Day.js object.

By default, Day.js parses date-only strings in local time. The native `Date` uses local time for methods such as `getDate()`, but `toISOString()` displays the instant in UTC, so the calendar date may differ.

For example, in a time zone with an offset of UTC+02:00 on January 25, 2019:

```js
const date = dayjs('2019-01-25').toDate()
date.getDate() // 25
date.toISOString() // '2019-01-24T22:00:00.000Z'
```

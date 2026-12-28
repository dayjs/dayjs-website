---
id: weeks
title: Weeks
---

Both methods use the full duration. One week is seven days.

- `.weeks()` returns the number of whole weeks, truncating toward zero.
- `.asWeeks()` returns the number of weeks, including any fractional part.

```javascript
const duration = dayjs.duration(38.5, 'days')
duration.weeks()   // 5
duration.asWeeks() // 5.5
```

Calling `.weeks()` does not subtract those weeks from the value returned by `.days()`.

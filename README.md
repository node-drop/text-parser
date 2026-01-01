# Text Parser Node

Comprehensive text, number, date, and utility operations for workflow automation.

## Categories

### Text Operations (40+)
- **Case**: uppercase, lowercase, titleCase, camelCase, snake_case, kebab-case, capitalize
- **Trim/Pad**: trim, trimStart, trimEnd, padStart, padEnd
- **Replace**: replace, replaceAll, regexReplace, remove, removeWhitespace, stripHtml
- **Extract**: substring, slice, extractBetween, regexExtract, truncate
- **Split/Join**: split, join
- **Encode**: urlEncode, urlDecode, base64Encode, base64Decode, htmlEncode, htmlDecode
- **Validate**: contains, startsWith, endsWith, regexMatch, isEmpty, length
- **Other**: reverse, repeat, slugify

### Number Operations
- **Rounding**: round, floor, ceil, abs
- **Format**: formatNumber, formatCurrency, formatPercent, parseNumber
- **Math**: add, subtract, multiply, divide, modulo, power, min, max

### Date Operations
- **Format**: formatDate, parseDate, now
- **Manipulate**: addTime, subtractTime, startOf, endOf
- **Extract**: getPart (year, month, day, hour, minute, second, dayOfWeek, timestamp)
- **Compare**: difference, isBefore, isAfter

### Utility Operations
- defaultValue, convertType, isNull, isEmpty, coalesce, jsonParse, jsonStringify

## Examples

```
Text: "hello world" → toTitleCase → "Hello World"
Text: "My Blog Post!" → slugify → "my-blog-post"
Number: 1234.567 → formatCurrency (USD) → "$1,234.57"
Date: "2024-01-15" → addTime (7 days) → "2024-01-22T00:00:00.000Z"
Utility: null → defaultValue ("N/A") → "N/A"
```

## Version
2.0.0 - Added Number, Date, and Utility categories

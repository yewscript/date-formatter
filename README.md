# Date Formatter

Date formatting utilities.

## Install

```bash
npm install date-formatter
```

## Usage

```javascript
const { format, parse } = require('date-formatter');

format(new Date(), 'YYYY-MM-DD'); // 2026-05-31
parse('2026-05-31', 'YYYY-MM-DD'); // Date object
```

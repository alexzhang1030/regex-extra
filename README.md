# regex-extra

[![NPM version](https://img.shields.io/npm/v/regex-extra?color=a1b858&label=)](https://www.npmjs.com/package/regex-extra)

![Logo](https://raw.githubusercontent.com/alexzhang1030/regex-extra/main/resources/logo.png)

Helpers for working with regular expressions. Supports ESM and CommonJS.

## Usage

Install with `npm install regex-extra`, then construct a `RegexExtra` with a regular expression.

```ts
import { RegexExtra } from 'regex-extra'

const reg = new RegexExtra(/\d+/)
reg.isMatch('Item 42') // true
```

In CommonJS, use `const { RegexExtra } = require('regex-extra')`.

## Functions

### 1. findAt

```ts
interface FindAtResult {
  value: string
  end: number
}
function findAt(str: string, start?: number, end?: number): FindAtResult | null
```

Pass start and end index to find the string.

### 2. isMatch

```ts
function isMatch(str: string, start?: number, end?: number): boolean
```

Pass string to check if the regex is matched.

### 3. captures

```ts
function captures(str: string, start?: number, end?: number): string[] | null
```

Get all the captures.

### 4. capturesAll

```ts
function capturesAll(str: string, start?: number, end?: number): string[][]
```

On main, get capture groups for each match in the selected slice, starting
at the beginning of the slice without changing the original regular expression.
This behavior is not part of the npm 0.2.2 release.

```ts
new RegexExtra(/(\d+)/).capturesAll('Items 42 and 17') // [['42'], ['17']]
```

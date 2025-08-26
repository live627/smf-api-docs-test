SMF API Documentation: $smcFunc String Functions

Overview

The $smcFunc string functions provide a comprehensive set of utilities for string manipulation within Simple Machines Forum (SMF). These functions are specifically designed to handle the complexities of UTF-8 encoding and HTML entities that are common in web applications. Unlike standard PHP string functions, these implementations ensure consistent behavior across different environments and character sets.

Detailed Function Reference

$smcFunc['entity_fix']

```php
function entity_fix(string $string): string
```

A security-focused function that sanitizes strings by removing potentially harmful characters while preserving valid content through entity encoding.

Key Features:

· Removes control characters (ASCII < 32, except whitespace)
· Eliminates byte order markers (BOMs)
· Filters out invalid Unicode characters
· Converts valid characters to HTML numeric entities

Parameters:

Type Parameter Description
string $string Input string to process

Usage Example:

```php
$clean_string = $smcFunc['entity_fix']($user_input);
```

$smcFunc['htmlspecialchars']

```php
function htmlspecialchars(
    string $string, 
    int $quote_style = ENT_COMPAT, 
    string $charset = 'ISO-8859-1'
): string
```

An enhanced version of PHP's native function with additional security checks and entity handling.

Improvements over PHP's version:

· Validates character encoding before processing
· Uses regex patterns to handle HTML entities more reliably
· Provides consistent behavior across different PHP configurations

Parameters:

Type Parameter Default Description
string $string - Input string
int $quote_style ENT_COMPAT How to handle quotes
string $charset 'ISO-8859-1' Character encoding

$smcFunc['htmltrim']

```php
function htmltrim(string $string): string
```

Removes whitespace from both ends of a string with extended Unicode support.

Features:

· Trims standard whitespace characters (space, tab, newline)
· Removes Unicode whitespace characters
· Preserves HTML entity integrity

$smcFunc['strlen']

```php
function strlen(string $string): int
```

Returns the visual character count rather than byte count, treating HTML entities as single characters.

Entities counted as single characters:

· Basic HTML entities: &quot;, &amp;, &lt;, &gt;, &nbsp;
· Decimal entities: &#123;, &#123456;
· Hexadecimal entities: &#x1F;, &#x1F600;

$smcFunc['strpos']

```php
function strpos(string $haystack, string $needle, int $offset = 0): int|false
```

Finds the position of the first occurrence of a substring in a string, with entity awareness.

$smcFunc['substr']

```php
function substr(string $string, int $start, int $length): string
```

Extracts a portion of a string while preserving multibyte characters and HTML entities.

Restrictions:

· Negative values for $start and $length are not supported
· Always returns a valid string without broken entities

Case Conversion Functions

$smcFunc['strtolower']

```php
function strtolower(string $string): string
```

Converts a string to lowercase with proper Unicode support.

$smcFunc['strtoupper']

```php
function strtoupper(string $string): string
```

Converts a string to uppercase with proper Unicode support.

$smcFunc['ucfirst']

```php
function ucfirst(string $string): string
```

Makes a string's first character uppercase.

$smcFunc['ucwords']

```php
function ucwords(string $string): string
```

Makes the first character of each word in a string uppercase.

Advanced Comparison: truncate() vs substr()

$smcFunc['truncate']

```php
function truncate(string $string, int $length): string
```

A specialized function for safely shortening strings to fit within byte-limited storage.

Functional Differences

Aspect substr() truncate()
Primary Purpose Extract substring for display Prepare string for storage
Length Handling Character count (visual length) Byte count (storage size)
Entity Safety Prevents broken entities Prevents broken entities
Multibyte Safety Preserves multibyte characters Preserves multibyte characters
Output Length Visual length matches parameter Byte length ≤ parameter
Best For Displaying text excerpts Database field insertion

Practical Examples

Using substr():

```php
// For display - ensures visual consistency
$excerpt = $smcFunc['substr']($content, 0, 150);
echo $excerpt; // Visually 150 characters long
```

Using truncate():

```php
// For storage - ensures database compatibility
$for_database = $smcFunc['truncate']($content, 255);
// Guaranteed to fit in a VARCHAR(255) field
```

Implementation Notes

All these functions are defined in the reloadSettings() function in Load.php and are available after SMF has initialized its environment. They provide a consistent API regardless of the underlying PHP installation's capabilities, ensuring SMF works correctly even on servers without full multibyte string support.

When working with user-generated content in SMF, always prefer these functions over native PHP string functions to maintain security and encoding consistency.

---

This documentation is part of the Unofficial SMF API Documentation. Content licensed under MIT License.

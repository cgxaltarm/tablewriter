# pkg/twwarp

## SplitWords

```go
func SplitWords(s string) []string
```

## WrapString

```go
func WrapString(s string, lim int) ([]string, int)
```

WrapString wraps s into a paragraph of lines of length lim, with minimal raggedness.

## WrapStringWithSpaces

```go
func WrapStringWithSpaces(s string, lim int) ([]string, int)
```

WrapStringWithSpaces wraps a string into lines of a specified display width while preserving leading and trailing spaces. It splits the input string into words, condenses internal multiple spaces to a single space, and wraps the content to fit within the given width limit, measured using Unicode-aware display width. The function is used in the logging library to format log messages for consistent output. It returns the wrapped lines as a slice of strings and the adjusted width limit, which may increase if a single word exceeds the input limit. Thread-safe as it does not modify shared state.

## WrapWords

```go
func WrapWords(words []string, spc, lim, pen int) [][]string
```

WrapWords is the low-level line-breaking algorithm, useful if you need more control over the details of the text wrapping process. For most uses, WrapString will be sufficient and more convenient.

WrapWords splits a list of words into lines with minimal "raggedness", treating each rune as one unit, accounting for spc units between adjacent words on each line, and attempting to limit lines to lim units. Raggedness is the total error over all lines, where error is the square of the difference of the length of the line and lim. Too-long lines (which only happen when a single word is longer than lim units) have pen penalty units added to the error.

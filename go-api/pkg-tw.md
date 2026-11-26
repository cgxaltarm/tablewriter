# tw

Package tw provides utility functions for text formatting, width calculation, and string manipulation specifically tailored for table rendering, including handling ANSI escape codes and Unicode text.

Package tw defines types and constants for table formatting and configuration, including validation logic for various table properties.

## Pending

```go
const (
	Pending = 0  // Operation failed
	Fail    = -1 // Operation failed
	Success = 1  // Operation succeeded

	MinimumColumnWidth = 8

	DefaultCacheStringCapacity = 10 * 1024 // 10 KB
)
```

Operation Status Constants Used to indicate the success or failure of operations

## Fail

```go
const (
	Pending = 0  // Operation failed
	Fail    = -1 // Operation failed
	Success = 1  // Operation succeeded

	MinimumColumnWidth = 8

	DefaultCacheStringCapacity = 10 * 1024 // 10 KB
)
```

Operation Status Constants Used to indicate the success or failure of operations

## Success

```go
const (
	Pending = 0  // Operation failed
	Fail    = -1 // Operation failed
	Success = 1  // Operation succeeded

	MinimumColumnWidth = 8

	DefaultCacheStringCapacity = 10 * 1024 // 10 KB
)
```

Operation Status Constants Used to indicate the success or failure of operations

## MinimumColumnWidth

```go
const (
	Pending = 0  // Operation failed
	Fail    = -1 // Operation failed
	Success = 1  // Operation succeeded

	MinimumColumnWidth = 8

	DefaultCacheStringCapacity = 10 * 1024 // 10 KB
)
```

Operation Status Constants Used to indicate the success or failure of operations

## DefaultCacheStringCapacity

```go
const (
	Pending = 0  // Operation failed
	Fail    = -1 // Operation failed
	Success = 1  // Operation succeeded

	MinimumColumnWidth = 8

	DefaultCacheStringCapacity = 10 * 1024 // 10 KB
)
```

Operation Status Constants Used to indicate the success or failure of operations

## Empty

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## Skip

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## Space

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## NewLine

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## CRLF

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## Column

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## Dash

```go
const (
	Empty   = ""
	Skip    = ""
	Space   = " "
	NewLine = "\n"
	CRLF    = "\r\n" // Windows line ending, normalized to NewLine
	Column  = ":"
	Dash    = "-"
)
```

## SectionHeader

```go
const (
	SectionHeader = "header"
	SectionRow    = "row"
	SectionFooter = "footer"
)
```

## SectionRow

```go
const (
	SectionHeader = "header"
	SectionRow    = "row"
	SectionFooter = "footer"
)
```

## SectionFooter

```go
const (
	SectionHeader = "header"
	SectionRow    = "row"
	SectionFooter = "footer"
)
```

## WrapNone

```go
const (
	WrapNone     = iota // No wrapping
	WrapNormal          // Standard word wrapping
	WrapTruncate        // Truncate text with ellipsis
	WrapBreak           // Break words to fit
)
```

Text Wrapping Constants Defines text wrapping behavior in table cells

## WrapNormal

```go
const (
	WrapNone     = iota // No wrapping
	WrapNormal          // Standard word wrapping
	WrapTruncate        // Truncate text with ellipsis
	WrapBreak           // Break words to fit
)
```

Text Wrapping Constants Defines text wrapping behavior in table cells

## WrapTruncate

```go
const (
	WrapNone     = iota // No wrapping
	WrapNormal          // Standard word wrapping
	WrapTruncate        // Truncate text with ellipsis
	WrapBreak           // Break words to fit
)
```

Text Wrapping Constants Defines text wrapping behavior in table cells

## WrapBreak

```go
const (
	WrapNone     = iota // No wrapping
	WrapNormal          // Standard word wrapping
	WrapTruncate        // Truncate text with ellipsis
	WrapBreak           // Break words to fit
)
```

Text Wrapping Constants Defines text wrapping behavior in table cells

## MergeNone

```go
const (
	MergeNone         = iota // No merging
	MergeVertical            // Merge cells vertically
	MergeHorizontal          // Merge cells horizontally
	MergeBoth                // Merge both vertically and horizontally
	MergeHierarchical        // Hierarchical merging
)
```

## MergeVertical

```go
const (
	MergeNone         = iota // No merging
	MergeVertical            // Merge cells vertically
	MergeHorizontal          // Merge cells horizontally
	MergeBoth                // Merge both vertically and horizontally
	MergeHierarchical        // Hierarchical merging
)
```

## MergeHorizontal

```go
const (
	MergeNone         = iota // No merging
	MergeVertical            // Merge cells vertically
	MergeHorizontal          // Merge cells horizontally
	MergeBoth                // Merge both vertically and horizontally
	MergeHierarchical        // Hierarchical merging
)
```

## MergeBoth

```go
const (
	MergeNone         = iota // No merging
	MergeVertical            // Merge cells vertically
	MergeHorizontal          // Merge cells horizontally
	MergeBoth                // Merge both vertically and horizontally
	MergeHierarchical        // Hierarchical merging
)
```

## MergeHierarchical

```go
const (
	MergeNone         = iota // No merging
	MergeVertical            // Merge cells vertically
	MergeHorizontal          // Merge cells horizontally
	MergeBoth                // Merge both vertically and horizontally
	MergeHierarchical        // Hierarchical merging
)
```

## CharEllipsis

```go
const (
	CharEllipsis = "…" // Ellipsis character for truncation
	CharBreak    = "↩" // Break character for wrapping
)
```

Special Character Constants Defines special characters used in formatting

## CharBreak

```go
const (
	CharEllipsis = "…" // Ellipsis character for truncation
	CharBreak    = "↩" // Break character for wrapping
)
```

Special Character Constants Defines special characters used in formatting

## AlignNone

```go
const (
	AlignNone    Align = "none"    // Center-aligned text
	AlignCenter  Align = "center"  // Center-aligned text
	AlignRight   Align = "right"   // Right-aligned text
	AlignLeft    Align = "left"    // Left-aligned text
	AlignDefault       = AlignLeft // Left-aligned text
)
```

Table Alignment Constants Defines text alignment options for table content

## AlignCenter

```go
const (
	AlignNone    Align = "none"    // Center-aligned text
	AlignCenter  Align = "center"  // Center-aligned text
	AlignRight   Align = "right"   // Right-aligned text
	AlignLeft    Align = "left"    // Left-aligned text
	AlignDefault       = AlignLeft // Left-aligned text
)
```

Table Alignment Constants Defines text alignment options for table content

## AlignRight

```go
const (
	AlignNone    Align = "none"    // Center-aligned text
	AlignCenter  Align = "center"  // Center-aligned text
	AlignRight   Align = "right"   // Right-aligned text
	AlignLeft    Align = "left"    // Left-aligned text
	AlignDefault       = AlignLeft // Left-aligned text
)
```

Table Alignment Constants Defines text alignment options for table content

## AlignLeft

```go
const (
	AlignNone    Align = "none"    // Center-aligned text
	AlignCenter  Align = "center"  // Center-aligned text
	AlignRight   Align = "right"   // Right-aligned text
	AlignLeft    Align = "left"    // Left-aligned text
	AlignDefault       = AlignLeft // Left-aligned text
)
```

Table Alignment Constants Defines text alignment options for table content

## AlignDefault

```go
const (
	AlignNone    Align = "none"    // Center-aligned text
	AlignCenter  Align = "center"  // Center-aligned text
	AlignRight   Align = "right"   // Right-aligned text
	AlignLeft    Align = "left"    // Left-aligned text
	AlignDefault       = AlignLeft // Left-aligned text
)
```

Table Alignment Constants Defines text alignment options for table content

## StyleNone

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleASCII

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleLight

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleHeavy

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleDouble

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleDoubleLong

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleLightHeavy

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleHeavyLight

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleLightDouble

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleDoubleLight

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleRounded

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleMarkdown

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleGraphical

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleMerger

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleDefault

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleDotted

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleArrow

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleStarry

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleHearts

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleCircuit

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleNature

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleArtistic

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## Style8Bit

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleChaos

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleDots

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleBlocks

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleZen

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleVintage

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleSketch

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleArrowDouble

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleCelestial

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleCyber

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleRunic

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleIndustrial

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleInk

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleArcade

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleBlossom

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleFrosted

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleMosaic

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleUFO

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleSteampunk

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleGalaxy

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleJazz

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StylePuzzle

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## StyleHypno

```go
const (
	StyleNone BorderStyle = iota
	StyleASCII
	StyleLight
	StyleHeavy
	StyleDouble
	StyleDoubleLong
	StyleLightHeavy
	StyleHeavyLight
	StyleLightDouble
	StyleDoubleLight
	StyleRounded
	StyleMarkdown
	StyleGraphical
	StyleMerger
	StyleDefault
	StyleDotted
	StyleArrow
	StyleStarry
	StyleHearts
	StyleCircuit // Renamed from StyleTech
	StyleNature
	StyleArtistic
	Style8Bit
	StyleChaos
	StyleDots
	StyleBlocks
	StyleZen
	StyleVintage
	StyleSketch
	StyleArrowDouble
	StyleCelestial
	StyleCyber
	StyleRunic
	StyleIndustrial
	StyleInk
	StyleArcade
	StyleBlossom
	StyleFrosted
	StyleMosaic
	StyleUFO
	StyleSteampunk
	StyleGalaxy
	StyleJazz
	StylePuzzle
	StyleHypno
)
```

Border style constants

## LevelHeader

```go
const (
	LevelHeader Level = iota // Topmost line position
	LevelBody                // LevelBody line position
	LevelFooter              // LevelFooter line position
)
```

## LevelBody

```go
const (
	LevelHeader Level = iota // Topmost line position
	LevelBody                // LevelBody line position
	LevelFooter              // LevelFooter line position
)
```

## LevelFooter

```go
const (
	LevelHeader Level = iota // Topmost line position
	LevelBody                // LevelBody line position
	LevelFooter              // LevelFooter line position
)
```

## LocationFirst

```go
const (
	LocationFirst  Location = "first"  // Topmost line position
	LocationMiddle Location = "middle" // LevelBody line position
	LocationEnd    Location = "end"    // LevelFooter line position
)
```

## LocationMiddle

```go
const (
	LocationFirst  Location = "first"  // Topmost line position
	LocationMiddle Location = "middle" // LevelBody line position
	LocationEnd    Location = "end"    // LevelFooter line position
)
```

## LocationEnd

```go
const (
	LocationFirst  Location = "first"  // Topmost line position
	LocationMiddle Location = "middle" // LevelBody line position
	LocationEnd    Location = "end"    // LevelFooter line position
)
```

## Header

```go
const (
	Header Position = "header" // Table header section
	Row    Position = "row"    // Table row section
	Footer Position = "footer" // Table footer section
)
```

## Row

```go
const (
	Header Position = "header" // Table header section
	Row    Position = "row"    // Table row section
	Footer Position = "footer" // Table footer section
)
```

## Footer

```go
const (
	Header Position = "header" // Table header section
	Row    Position = "row"    // Table row section
	Footer Position = "footer" // Table footer section
)
```

## SpotNone

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotTopLeft

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotTopCenter

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotTopRight

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotBottomLeft

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotBottomCenter

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotBottomRight

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotLeftTop

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotLeftCenter

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotLeftBottom

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotRightTop

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotRightCenter

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## SpotRIghtBottom

```go
const (
	SpotNone Spot = iota
	SpotTopLeft
	SpotTopCenter
	SpotTopRight
	SpotBottomLeft
	SpotBottomCenter // Default for legacy SetCaption
	SpotBottomRight
	SpotLeftTop
	SpotLeftCenter
	SpotLeftBottom
	SpotRightTop
	SpotRightCenter
	SpotRIghtBottom
)
```

## Unknown

```go
const (
	Unknown State = Pending // Feature is enabled
	On      State = Success // Feature is enabled
	Off     State = Fail    // Feature is disabled
)
```

Feature State Constants Represents enabled/disabled states for features

## On

```go
const (
	Unknown State = Pending // Feature is enabled
	On      State = Success // Feature is enabled
	Off     State = Fail    // Feature is disabled
)
```

Feature State Constants Represents enabled/disabled states for features

## Off

```go
const (
	Unknown State = Pending // Feature is enabled
	On      State = Success // Feature is enabled
	Off     State = Fail    // Feature is disabled
)
```

Feature State Constants Represents enabled/disabled states for features

## StyleNameNothing

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameASCII

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameLight

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameHeavy

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameDouble

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameDoubleLong

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameLightHeavy

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameHeavyLight

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameLightDouble

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameDoubleLight

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameRounded

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameMarkdown

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameGraphical

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameMerger

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameDotted

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameArrow

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameStarry

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameHearts

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameCircuit

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameNature

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameArtistic

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleName8Bit

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameChaos

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameDots

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameBlocks

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameZen

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameVintage

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameSketch

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameArrowDouble

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameCelestial

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameCyber

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameRunic

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameIndustrial

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameInk

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameArcade

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameBlossom

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameFrosted

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameMosaic

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameUFO

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameSteampunk

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameGalaxy

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameJazz

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNamePuzzle

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## StyleNameHypno

```go
const (
	StyleNameNothing     StyleName = "nothing"
	StyleNameASCII       StyleName = "ascii"
	StyleNameLight       StyleName = "light"
	StyleNameHeavy       StyleName = "heavy"
	StyleNameDouble      StyleName = "double"
	StyleNameDoubleLong  StyleName = "doublelong"
	StyleNameLightHeavy  StyleName = "lightheavy"
	StyleNameHeavyLight  StyleName = "heavylight"
	StyleNameLightDouble StyleName = "lightdouble"
	StyleNameDoubleLight StyleName = "doublelight"
	StyleNameRounded     StyleName = "rounded"
	StyleNameMarkdown    StyleName = "markdown"
	StyleNameGraphical   StyleName = "graphical"
	StyleNameMerger      StyleName = "merger"
	StyleNameDotted      StyleName = "dotted"
	StyleNameArrow       StyleName = "arrow"
	StyleNameStarry      StyleName = "starry"
	StyleNameHearts      StyleName = "hearts"
	StyleNameCircuit     StyleName = "circuit" // Renamed from Tech
	StyleNameNature      StyleName = "nature"
	StyleNameArtistic    StyleName = "artistic"
	StyleName8Bit        StyleName = "8bit"
	StyleNameChaos       StyleName = "chaos"
	StyleNameDots        StyleName = "dots"
	StyleNameBlocks      StyleName = "blocks"
	StyleNameZen         StyleName = "zen"
	StyleNameVintage     StyleName = "vintage"
	StyleNameSketch      StyleName = "sketch"
	StyleNameArrowDouble StyleName = "arrowdouble"
	StyleNameCelestial   StyleName = "celestial"
	StyleNameCyber       StyleName = "cyber"
	StyleNameRunic       StyleName = "runic"
	StyleNameIndustrial  StyleName = "industrial"
	StyleNameInk         StyleName = "ink"
	StyleNameArcade      StyleName = "arcade"
	StyleNameBlossom     StyleName = "blossom"
	StyleNameFrosted     StyleName = "frosted"
	StyleNameMosaic      StyleName = "mosaic"
	StyleNameUFO         StyleName = "ufo"
	StyleNameSteampunk   StyleName = "steampunk"
	StyleNameGalaxy      StyleName = "galaxy"
	StyleNameJazz        StyleName = "jazz"
	StyleNamePuzzle      StyleName = "puzzle"
	StyleNameHypno       StyleName = "hypno"
)
```

## PaddingNone

```go
var (
	// PaddingNone represents explicitly empty padding (no spacing on any side)
	// Equivalent to Padding{Overwrite: true}
	PaddingNone    = Padding{Left: Empty, Right: Empty, Top: Empty, Bottom: Empty, Overwrite: true}
	BorderNone     = Border{Left: Off, Right: Off, Top: Off, Bottom: Off}
	LinesNone      = Lines{ShowTop: Off, ShowBottom: Off, ShowHeaderLine: Off, ShowFooterLine: Off}
	SeparatorsNone = Separators{ShowHeader: Off, ShowFooter: Off, BetweenRows: Off, BetweenColumns: Off}
)
```

BorderNone defines a border configuration with all sides disabled.

## BorderNone

```go
var (
	// PaddingNone represents explicitly empty padding (no spacing on any side)
	// Equivalent to Padding{Overwrite: true}
	PaddingNone    = Padding{Left: Empty, Right: Empty, Top: Empty, Bottom: Empty, Overwrite: true}
	BorderNone     = Border{Left: Off, Right: Off, Top: Off, Bottom: Off}
	LinesNone      = Lines{ShowTop: Off, ShowBottom: Off, ShowHeaderLine: Off, ShowFooterLine: Off}
	SeparatorsNone = Separators{ShowHeader: Off, ShowFooter: Off, BetweenRows: Off, BetweenColumns: Off}
)
```

BorderNone defines a border configuration with all sides disabled.

## LinesNone

```go
var (
	// PaddingNone represents explicitly empty padding (no spacing on any side)
	// Equivalent to Padding{Overwrite: true}
	PaddingNone    = Padding{Left: Empty, Right: Empty, Top: Empty, Bottom: Empty, Overwrite: true}
	BorderNone     = Border{Left: Off, Right: Off, Top: Off, Bottom: Off}
	LinesNone      = Lines{ShowTop: Off, ShowBottom: Off, ShowHeaderLine: Off, ShowFooterLine: Off}
	SeparatorsNone = Separators{ShowHeader: Off, ShowFooter: Off, BetweenRows: Off, BetweenColumns: Off}
)
```

BorderNone defines a border configuration with all sides disabled.

## SeparatorsNone

```go
var (
	// PaddingNone represents explicitly empty padding (no spacing on any side)
	// Equivalent to Padding{Overwrite: true}
	PaddingNone    = Padding{Left: Empty, Right: Empty, Top: Empty, Bottom: Empty, Overwrite: true}
	BorderNone     = Border{Left: Off, Right: Off, Top: Off, Bottom: Off}
	LinesNone      = Lines{ShowTop: Off, ShowBottom: Off, ShowHeaderLine: Off, ShowFooterLine: Off}
	SeparatorsNone = Separators{ShowHeader: Off, ShowFooter: Off, BetweenRows: Off, BetweenColumns: Off}
)
```

BorderNone defines a border configuration with all sides disabled.

## PaddingDefault

```go
var PaddingDefault = Padding{Left: " ", Right: " ", Overwrite: true}
```

PaddingDefault represents standard single-space padding on left/right Equivalent to Padding{Left: " ", Right: " ", Overwrite: true}

## Styles

```go
var Styles = map[BorderStyle]StyleName{
	StyleNone:        StyleNameNothing,
	StyleASCII:       StyleNameASCII,
	StyleLight:       StyleNameLight,
	StyleHeavy:       StyleNameHeavy,
	StyleDouble:      StyleNameDouble,
	StyleDoubleLong:  StyleNameDoubleLong,
	StyleLightHeavy:  StyleNameLightHeavy,
	StyleHeavyLight:  StyleNameHeavyLight,
	StyleLightDouble: StyleNameLightDouble,
	StyleDoubleLight: StyleNameDoubleLight,
	StyleRounded:     StyleNameRounded,
	StyleMarkdown:    StyleNameMarkdown,
	StyleGraphical:   StyleNameGraphical,
	StyleMerger:      StyleNameMerger,
	StyleDefault:     StyleNameLight,
	StyleDotted:      StyleNameDotted,
	StyleArrow:       StyleNameArrow,
	StyleStarry:      StyleNameStarry,
	StyleHearts:      StyleNameHearts,
	StyleCircuit:     StyleNameCircuit,
	StyleNature:      StyleNameNature,
	StyleArtistic:    StyleNameArtistic,
	Style8Bit:        StyleName8Bit,
	StyleChaos:       StyleNameChaos,
	StyleDots:        StyleNameDots,
	StyleBlocks:      StyleNameBlocks,
	StyleZen:         StyleNameZen,
	StyleVintage:     StyleNameVintage,
	StyleSketch:      StyleNameSketch,
	StyleArrowDouble: StyleNameArrowDouble,
	StyleCelestial:   StyleNameCelestial,
	StyleCyber:       StyleNameCyber,
	StyleRunic:       StyleNameRunic,
	StyleIndustrial:  StyleNameIndustrial,
	StyleInk:         StyleNameInk,
	StyleArcade:      StyleNameArcade,
	StyleBlossom:     StyleNameBlossom,
	StyleFrosted:     StyleNameFrosted,
	StyleMosaic:      StyleNameMosaic,
	StyleUFO:         StyleNameUFO,
	StyleSteampunk:   StyleNameSteampunk,
	StyleGalaxy:      StyleNameGalaxy,
	StyleJazz:        StyleNameJazz,
	StylePuzzle:      StyleNamePuzzle,
	StyleHypno:       StyleNameHypno,
}
```

Styles maps BorderStyle to StyleName

## BreakPoint

```go
func BreakPoint(s string, limit int) int
```

BreakPoint finds the rune index where the display width of a string first exceeds the specified limit. It returns the number of runes if the entire string fits, or 0 if nothing fits.

## IsIsNumericOrSpace

```go
func IsIsNumericOrSpace(r rune) bool
```

IsIsNumericOrSpace checks if a rune is a digit or space character. Used in formatting logic to determine safe character replacements.

## IsNumeric

```go
func IsNumeric(s string) bool
```

IsNumeric checks if a string represents a valid integer or floating-point number.

## MakeAlign

```go
func MakeAlign(l int, align Align) Alignment
```

## Max

```go
func Max(a, b int) int
```

Max returns the greater of two integers.

## Min

```go
func Min(a, b int) int
```

Min returns the smaller of two integers.

## NewBoolMapper

```go
func NewBoolMapper[K comparable](keys ...K) Mapper[K, bool]
```

## NewIdentityMapper

```go
func NewIdentityMapper[K comparable](keys ...K) Mapper[K, K]
```

## NewIntMapper

```go
func NewIntMapper[K comparable](keys ...K) Mapper[K, int]
```

## NewMapper

```go
func NewMapper[K comparable, V any]() Mapper[K, V]
```

NewMapper creates and returns a new initialized Mapper.

## NewMapperFromPairs

```go
func NewMapperFromPairs[K comparable, V any](pairs ...any) Mapper[K, V]
```

NewMapperFromPairs creates a Mapper from alternating key-value pairs

## NewMapperWithKeys

```go
func NewMapperWithKeys[K comparable, V any](keys ...K) Mapper[K, V]
```

NewMapperWithKeys creates a Mapper with the given keys and zero values

## NewSlicer

```go
func NewSlicer[T any]() Slicer[T]
```

NewSlicer creates and returns a new initialized Slicer.

## NewSymbolCustom

```go
func NewSymbolCustom(name string) *SymbolCustom
```

NewSymbolCustom creates a new customizable border style

## NewSymbols

```go
func NewSymbols(style BorderStyle) Symbols
```

NewSymbols creates a new Symbols instance with the specified style

## NormalizeNewLines

```go
func NormalizeNewLines(s string) string
```

NormalizeNewLines replaces Windows line endings (CRLF) with NewLine, so text with either kind of line ending is split into the same lines.

## Or

```go
func Or(cond bool, valid, inValid string) string
```

Or provides a ternary-like operation for strings, returning 'valid' if cond is true, else 'inValid'.

## Pad

```go
func Pad(s, padChar string, totalWidth int, alignment Align) string
```

Pad aligns a string within a specified width using a padding character. It truncates if the string is wider than the target width.

## PadCenter

```go
func PadCenter(s, pad string, width int) string
```

PadCenter centers a string within a specified width using a padding character. Extra padding is split between left and right, with slight preference to left if uneven.

## PadLeft

```go
func PadLeft(s, pad string, width int) string
```

PadLeft right-aligns a string within a specified width, filling remaining space on the left with padding.

## PadRight

```go
func PadRight(s, pad string, width int) string
```

PadRight left-aligns a string within a specified width, filling remaining space on the right with padding.

## SlicerToMapper

```go
func SlicerToMapper[K comparable, V any](s Slicer[KeyValuePair[K, V]]) Mapper[K, V]
```

SlicerToMapper converts a Slicer of KeyValuePair to a Mapper.

## SplitCamelCase

```go
func SplitCamelCase(src string) (entries []string)
```

SplitCamelCase splits a camelCase or PascalCase or snake\_case string into separate words. It detects transitions between uppercase, lowercase, digits, and other characters.

## Title

```go
func Title(name string) string
```

Title normalizes and uppercases a label string for use in headers. It replaces underscores and certain dots with spaces and trims whitespace.

## Align

```go
type Align string
```

Align specifies the text alignment within a table cell.

## Validate

```go
func (a Align) Validate() error
```

Validate checks if the Align is one of the allowed values: None, Center, Left, or Right.

## Alignment

```go
type Alignment []Align
```

## Add

```go
func (a Alignment) Add(aligns ...Align) Alignment
```

## Copy

```go
func (a Alignment) Copy() Alignment
```

Copy creates a new independent copy of the Alignment

## Set

```go
func (a Alignment) Set(col int, align Align) Alignment
```

## String

```go
func (a Alignment) String() string
```

## Behavior

```go
type Behavior struct {
	AutoHide  State // AutoHide determines whether empty columns are hidden. Ignored in streaming mode.
	TrimSpace State // TrimSpace determines trimming of leading and trailing spaces from cell content.
	TrimLine  State // TrimLine determines whether empty visual lines within a cell are collapsed.
	TrimTab   State // TrimTab determines trimming of leading and trailing tabs from cell content.

	Header Control // Header specifies control settings for the table header.
	Footer Control // Footer specifies control settings for the table footer.

	// Compact enables optimized width calculation for merged cells, such as in horizontal merges,
	// by systematically determining the most efficient width instead of scaling by the number of columns.
	Compact Compact

	// Structs contains settings for how struct data is processed.
	Structs Struct
}
```

Behavior defines settings that control table rendering behaviors, such as column visibility and content formatting.

- `AutoHide: State`: AutoHide determines whether empty columns are hidden. Ignored in streaming mode.
- `TrimSpace: State`: TrimSpace determines trimming of leading and trailing spaces from cell content.
- `TrimLine: State`: TrimLine determines whether empty visual lines within a cell are collapsed.
- `TrimTab: State`: TrimTab determines trimming of leading and trailing tabs from cell content.
- `Header: Control`: Header specifies control settings for the table header.
- `Footer: Control`: Footer specifies control settings for the table footer.
- `Compact: Compact`: Compact enables optimized width calculation for merged cells, such as in horizontal merges, by systematically determining the most efficient width instead of scaling by the number of columns.
- `Structs: Struct`: Structs contains settings for how struct data is processed.

## Border

```go
type Border struct {
	Left      State // Left border visibility
	Right     State // Right border visibility
	Top       State // Top border visibility
	Bottom    State // Bottom border visibility
	Overwrite bool
}
```

Border defines the visibility states of table borders.

- `Left: State`: Left border visibility
- `Right: State`: Right border visibility
- `Top: State`: Top border visibility
- `Bottom: State`: Bottom border visibility
- `Overwrite: bool`: 

## BorderStyle

```go
type BorderStyle int
```

BorderStyle defines different border styling options

## String

```go
func (s BorderStyle) String() string
```

String returns the string representation of a border style

## Caption

```go
type Caption struct {
	Text  string
	Spot  Spot
	Align Align
	Width int
}
```

- `Text: string`: 
- `Spot: Spot`: 
- `Align: Align`: 
- `Width: int`: 

## WithAlign

```go
func (c Caption) WithAlign(align Align) Caption
```

## WithSpot

```go
func (c Caption) WithSpot(spot Spot) Caption
```

## WithText

```go
func (c Caption) WithText(text string) Caption
```

## WithWidth

```go
func (c Caption) WithWidth(width int) Caption
```

## CellAlignment

```go
type CellAlignment struct {
	Global    Align   // Default alignment applied to all cells
	PerColumn []Align // Column-specific alignment overrides
}
```

CellAlignment defines alignment settings for table cells.

- `Global: Align`: Default alignment applied to all cells
- `PerColumn: []Align`: Column-specific alignment overrides

## CellCallbacks

```go
type CellCallbacks struct {
	Global    func()   // Global callback applied to all cells
	PerColumn []func() // Column-specific callbacks
}
```

CellCallbacks holds callback functions for cell processing. Note: These are currently placeholders and not fully implemented.

- `Global: func()`: Global callback applied to all cells
- `PerColumn: []func()`: Column-specific callbacks

## CellConfig

```go
type CellConfig struct {
	Formatting   CellFormatting // Cell formatting options
	Padding      CellPadding    // Padding configuration
	Callbacks    CellCallbacks  // Callback functions (unused)
	Filter       CellFilter     // Function to filter cell content (renamed from Filter Filter)
	Alignment    CellAlignment  // Alignment configuration for cells
	ColMaxWidths CellWidth      // Per-column maximum width overrides
	Merging      CellMerging    // Merging holds all configuration related to cell merging.

	// Deprecated: use Alignment.PerColumn instead. Will be removed in a future version.
	// will be removed soon
	ColumnAligns []Align // Per-column alignment overrides
}
```

CellConfig combines formatting, padding, and callback settings for a table section.

- `Formatting: CellFormatting`: Cell formatting options
- `Padding: CellPadding`: Padding configuration
- `Callbacks: CellCallbacks`: Callback functions (unused)
- `Filter: CellFilter`: Function to filter cell content (renamed from Filter Filter)
- `Alignment: CellAlignment`: Alignment configuration for cells
- `ColMaxWidths: CellWidth`: Per-column maximum width overrides
- `Merging: CellMerging`: Merging holds all configuration related to cell merging.
- `ColumnAligns: []Align`: Deprecated: use Alignment.PerColumn instead. Will be removed in a future version. will be removed soon

Per-column alignment overrides

## CellContext

```go
type CellContext struct {
	Data    string     // Content to be displayed in the cell, provided by the caller
	Align   Align      // Text alignment within the cell (Left, Right, Center, Skip)
	Padding Padding    // Padding characters surrounding the cell content
	Width   int        // Suggested width (often overridden by Row.Widths)
	Merge   MergeState // Details about cell spanning across rows or columns
}
```

CellContext defines the properties and formatting state of an individual table cell.

- `Data: string`: Content to be displayed in the cell, provided by the caller
- `Align: Align`: Text alignment within the cell (Left, Right, Center, Skip)
- `Padding: Padding`: Padding characters surrounding the cell content
- `Width: int`: Suggested width (often overridden by Row.Widths)
- `Merge: MergeState`: Details about cell spanning across rows or columns

## CellFilter

```go
type CellFilter struct {
	Global    func([]string) []string // Processes the entire row
	PerColumn []func(string) string   // Processes individual cells by column
}
```

CellFilter defines filtering functions for cell content.

- `Global: func([]string) []string`: Processes the entire row
- `PerColumn: []func(string) string`: Processes individual cells by column

## CellFormatting

```go
type CellFormatting struct {
	AutoWrap   int   // Wrapping behavior (e.g., WrapTruncate, WrapNormal)
	AutoFormat State // Enables automatic formatting (e.g., title case for headers)

	// Deprecated: Kept for backward compatibility. Use CellConfig.CellMerging.Mode instead.
	// This will be removed in a future version.
	MergeMode int

	// Deprecated: Kept for backward compatibility. Use CellConfig.Alignment instead.
	// This will be removed in a future version.
	Alignment Align
}
```

CellFormatting holds formatting options for table cells.

- `AutoWrap: int`: Wrapping behavior (e.g., WrapTruncate, WrapNormal)
- `AutoFormat: State`: Enables automatic formatting (e.g., title case for headers)
- `MergeMode: int`: Deprecated: Kept for backward compatibility. Use CellConfig.CellMerging.Mode instead. This will be removed in a future version.
- `Alignment: Align`: Deprecated: Kept for backward compatibility. Use CellConfig.Alignment instead. This will be removed in a future version.

## CellMerging

```go
type CellMerging struct {
	// Mode is a bitmask specifying the type of merge (e.g., MergeHorizontal, MergeVertical).
	Mode int

	// ByColumnIndex specifies which column indices should be considered for merging.
	// If the mapper is nil or empty, merging applies to all columns (if Mode is set).
	// Otherwise, only columns with an index present as a key will be merged.
	ByColumnIndex Mapper[int, bool]

	// ByRowIndex is reserved for future features to specify merging on specific rows.
	ByRowIndex Mapper[int, bool]
}
```

CellMerging holds the configuration for how cells should be merged. This new struct replaces the deprecated MergeMode.

- `Mode: int`: Mode is a bitmask specifying the type of merge (e.g., MergeHorizontal, MergeVertical).
- `ByColumnIndex: Mapper[int, bool]`: ByColumnIndex specifies which column indices should be considered for merging. If the mapper is nil or empty, merging applies to all columns (if Mode is set). Otherwise, only columns with an index present as a key will be merged.
- `ByRowIndex: Mapper[int, bool]`: ByRowIndex is reserved for future features to specify merging on specific rows.

## CellPadding

```go
type CellPadding struct {
	Global    Padding   // Default padding applied to all cells
	PerColumn []Padding // Column-specific padding overrides
}
```

CellPadding defines padding settings for table cells.

- `Global: Padding`: Default padding applied to all cells
- `PerColumn: []Padding`: Column-specific padding overrides

## CellWidth

```go
type CellWidth struct {
	Global    int
	PerColumn Mapper[int, int]
}
```

- `Global: int`: 
- `PerColumn: Mapper[int, int]`: 

## Constrained

```go
func (c CellWidth) Constrained() bool
```

## Compact

```go
type Compact struct {
	Merge State // Merge enables compact width calculation during cell merging, optimizing space allocation.
}
```

Compact configures compact width optimization for merged cells.

- `Merge: State`: Merge enables compact width calculation during cell merging, optimizing space allocation.

## Control

```go
type Control struct {
	Hide State
}
```

- `Hide: State`: 

## Counter

```go
type Counter interface {
	io.Writer // It must be a writer to be used in io.MultiWriter.
	Total() int
}
```

Counter defines an interface that combines io.Writer with a method to retrieve a total. This is used by the WithCounter option to allow for counting lines, bytes, etc.

- `io.Writer: io.Writer`: It must be a writer to be used in io.MultiWriter.
- `Total: func() int`: 

## Filter

```go
type Filter func([]string) []string
```

Filter defines a function type for processing cell content. It takes a slice of strings (representing cell data) and returns a processed slice.

## Formatter

```go
type Formatter interface {
	Format() string // Returns the formatted string representation
}
```

Formatter defines an interface for types that can format themselves into a string. Used for custom formatting of table cell content.

- `Format: func() string`: Returns the formatted string representation

## Formatting

```go
type Formatting struct {
	Row              RowContext // Detailed configuration for the row and its cells
	Level            Level      // Hierarchical level (Header, Body, Footer) affecting line drawing
	HasFooter        bool       // Indicates if the table includes a footer section
	IsSubRow         bool       // Marks this as a continuation or padding line in multi-line rows
	NormalizedWidths Mapper[int, int]
}
```

Formatting encapsulates the complete formatting context for a table row. It provides all necessary information to render a row correctly within the table structure.

- `Row: RowContext`: Detailed configuration for the row and its cells
- `Level: Level`: Hierarchical level (Header, Body, Footer) affecting line drawing
- `HasFooter: bool`: Indicates if the table includes a footer section
- `IsSubRow: bool`: Marks this as a continuation or padding line in multi-line rows
- `NormalizedWidths: Mapper[int, int]`: 

## Glyphs

```go
type Glyphs struct {
	// contains filtered or unexported fields
}
```

Glyphs provides fully independent border symbols with a corners array

## BottomLeft

```go
func (s *Glyphs) BottomLeft() string
```

## BottomMid

```go
func (s *Glyphs) BottomMid() string
```

## BottomRight

```go
func (s *Glyphs) BottomRight() string
```

## Center

```go
func (s *Glyphs) Center() string
```

## Column

```go
func (s *Glyphs) Column() string
```

## HeaderLeft

```go
func (s *Glyphs) HeaderLeft() string
```

## HeaderMid

```go
func (s *Glyphs) HeaderMid() string
```

## HeaderRight

```go
func (s *Glyphs) HeaderRight() string
```

## MidLeft

```go
func (s *Glyphs) MidLeft() string
```

## MidRight

```go
func (s *Glyphs) MidRight() string
```

## Name

```go
func (s *Glyphs) Name() string
```

Glyphs symbol methods

## Preview

```go
func (s *Glyphs) Preview() string
```

Preview renders a small sample table to visualize the border style

## Row

```go
func (s *Glyphs) Row() string
```

## TopLeft

```go
func (s *Glyphs) TopLeft() string
```

## TopMid

```go
func (s *Glyphs) TopMid() string
```

## TopRight

```go
func (s *Glyphs) TopRight() string
```

## KeyValuePair

```go
type KeyValuePair[K comparable, V any] struct {
	Key   K
	Value V
}
```

KeyValuePair represents a single key-value pair from a Mapper.

- `Key: K`: 
- `Value: V`: 

## Level

```go
type Level int
```

Level indicates the vertical position of a line in the table (e.g., header, body, or footer).

## Validate

```go
func (l Level) Validate() error
```

Validate checks if the Level is one of the allowed values: Header, Body, or Footer.

## LineCounter

```go
type LineCounter struct {
	// contains filtered or unexported fields
}
```

LineCounter is the default implementation of the Counter interface. It counts the number of newline characters written to it.

## Total

```go
func (lc *LineCounter) Total() int
```

Total implements the Counter interface, returning the final count.

## Write

```go
func (lc *LineCounter) Write(p []byte) (n int, err error)
```

Write implements the io.Writer interface, counting newlines in the input. It uses a pointer receiver to modify the internal count.

## Lines

```go
type Lines struct {
	ShowTop        State // Top border visibility
	ShowBottom     State // Bottom border visibility
	ShowHeaderLine State // Header separator line visibility
	ShowFooterLine State // Footer separator line visibility
}
```

Lines manages the visibility of table boundary lines.

- `ShowTop: State`: Top border visibility
- `ShowBottom: State`: Bottom border visibility
- `ShowHeaderLine: State`: Header separator line visibility
- `ShowFooterLine: State`: Footer separator line visibility

## Location

```go
type Location string
```

Location specifies the horizontal position of a cell or column within a table row.

## Validate

```go
func (l Location) Validate() error
```

Validate checks if the Location is one of the allowed values: First, Middle, or End.

## Mapper

```go
type Mapper[K comparable, V any] map[K]V
```

Mapper is a generic map type with comparable keys and any value type. It provides type-safe operations on maps with additional convenience methods.

## Clear

```go
func (m Mapper[K, V]) Clear()
```

## Clone

```go
func (m Mapper[K, V]) Clone() Mapper[K, V]
```

Clone returns a shallow copy of the Mapper.

## Delete

```go
func (m Mapper[K, V]) Delete(key K) Mapper[K, V]
```

Delete removes the specified key from the map. Does nothing if the key doesn't exist or the map is nil.

## Each

```go
func (m Mapper[K, V]) Each(fn func(K, V))
```

Each iterates over each key-value pair in the map and calls the provided function. Does nothing if the map is nil.

## Filter

```go
func (m Mapper[K, V]) Filter(fn func(K, V) bool) Mapper[K, V]
```

Filter returns a new Mapper containing only the key-value pairs that satisfy the predicate.

## Get

```go
func (m Mapper[K, V]) Get(key K) V
```

Get returns the value associated with the key. If the key doesn't exist or the map is nil, it returns the zero value for the value type.

## Has

```go
func (m Mapper[K, V]) Has(key K) bool
```

Has returns true if the key exists in the map, false otherwise.

## Keys

```go
func (m Mapper[K, V]) Keys() []K
```

Keys returns a slice containing all keys in the map. Returns nil if the map is nil or empty.

## Len

```go
func (m Mapper[K, V]) Len() int
```

Len returns the number of elements in the map. Returns 0 if the map is nil.

## MapValues

```go
func (m Mapper[K, V]) MapValues(fn func(V) V) Mapper[K, V]
```

MapValues returns a new Mapper with the same keys but values transformed by the provided function.

## OK

```go
func (m Mapper[K, V]) OK(key K) (V, bool)
```

OK returns the value associated with the key and a boolean indicating whether the key exists.

## Set

```go
func (m Mapper[K, V]) Set(key K, value V) Mapper[K, V]
```

Set sets the value for the specified key. Does nothing if the map is nil.

## Slicer

```go
func (m Mapper[K, V]) Slicer() Slicer[KeyValuePair[K, V]]
```

Slicer converts the Mapper to a Slicer of key-value pairs.

## SortedKeys

```go
func (m Mapper[K, V]) SortedKeys() []K
```

## Values

```go
func (m Mapper[K, V]) Values() []V
```

Values returns a slice containing all values in the map. Returns nil if the map is nil or empty.

## MergeState

```go
type MergeState struct {
	Vertical     MergeStateOption // Properties for vertical merging (across rows)
	Horizontal   MergeStateOption // Properties for horizontal merging (across columns)
	Hierarchical MergeStateOption // Properties for nested/hierarchical merging
}
```

MergeState captures how a cell merges across different directions.

- `Vertical: MergeStateOption`: Properties for vertical merging (across rows)
- `Horizontal: MergeStateOption`: Properties for horizontal merging (across columns)
- `Hierarchical: MergeStateOption`: Properties for nested/hierarchical merging

## MergeStateOption

```go
type MergeStateOption struct {
	Present bool // True if this merge direction is active
	Span    int  // Number of cells this merge spans
	Start   bool // True if this cell is the starting point of the merge
	End     bool // True if this cell is the ending point of the merge
}
```

MergeStateOption represents common attributes for merging in a specific direction.

- `Present: bool`: True if this merge direction is active
- `Span: int`: Number of cells this merge spans
- `Start: bool`: True if this cell is the starting point of the merge
- `End: bool`: True if this cell is the ending point of the merge

## Padding

```go
type Padding struct {
	Left   string
	Right  string
	Top    string
	Bottom string

	// Overwrite forces tablewriter to use this padding configuration exactly as specified,
	// even when empty. When false (default), empty Padding fields will inherit defaults.
	//
	// For explicit no-padding, use the PaddingNone constant instead of setting Overwrite.
	Overwrite bool
}
```

Padding defines the spacing characters around cell content in all four directions. A zero-value Padding struct will use the table's default padding unless Overwrite is true.

- `Left: string`: 
- `Right: string`: 
- `Top: string`: 
- `Bottom: string`: 
- `Overwrite: bool`: Overwrite forces tablewriter to use this padding configuration exactly as specified, even when empty. When false (default), empty Padding fields will inherit defaults.

For explicit no-padding, use the PaddingNone constant instead of setting Overwrite.

## Empty

```go
func (p Padding) Empty() bool
```

Empty reports whether all padding strings are empty (all fields == ""). Note that an Empty padding may still take effect if Overwrite is true.

## Equals

```go
func (p Padding) Equals(padding Padding) bool
```

Equals reports whether two Padding configurations are identical in all fields. This includes comparing the Overwrite flag as part of the equality check.

## Paddable

```go
func (p Padding) Paddable() bool
```

Paddable reports whether this Padding configuration should override existing padding. Returns true if either:

  - Any padding string is non-empty (!p.Empty())
  - Overwrite flag is true (even with all strings empty)

This is used internally during configuration merging to determine whether to apply the padding settings.

## Position

```go
type Position string
```

Position defines where formatting applies in the table (e.g., header, footer, or rows).

## Validate

```go
func (pos Position) Validate() error
```

Validate checks if the Position is one of the allowed values: Header, Footer, or Row.

## Renderer

```go
type Renderer interface {
	Start(w io.Writer) error
	Header(headers [][]string, ctx Formatting) // Renders table header
	Row(row []string, ctx Formatting)          // Renders a single row
	Footer(footers [][]string, ctx Formatting) // Renders table footer
	Line(ctx Formatting)                       // Renders separator line
	Config() Rendition                         // Returns renderer config
	Close() error                              // Gets Rendition form Blueprint
	Logger(logger *ll.Logger)                  // send logger to renderers
}
```

Renderer defines the interface for rendering tables to an io.Writer. Implementations must handle headers, rows, footers, and separator lines.

- `Start: func(w io.Writer) error`: 
- `Header: func(headers [][]string, ctx Formatting)`: Renders table header
- `Row: func(row []string, ctx Formatting)`: Renders a single row
- `Footer: func(footers [][]string, ctx Formatting)`: Renders table footer
- `Line: func(ctx Formatting)`: Renders separator line
- `Config: func() Rendition`: Returns renderer config
- `Close: func() error`: Gets Rendition form Blueprint
- `Logger: func(logger *ll.Logger)`: send logger to renderers

## Rendition

```go
type Rendition struct {
	Borders   Border   // Border visibility settings
	Symbols   Symbols  // Symbols used for table drawing
	Settings  Settings // Rendering behavior settings
	Streaming bool
}
```

Rendition holds the configuration for the default renderer.

- `Borders: Border`: Border visibility settings
- `Symbols: Symbols`: Symbols used for table drawing
- `Settings: Settings`: Rendering behavior settings
- `Streaming: bool`: 

## Renditioning

```go
type Renditioning interface {
	Rendition(r Rendition)
}
```

Renditioning  has a method to update its rendition. Let's define an optional interface for this.

- `Rendition: func(r Rendition)`: 

## RowContext

```go
type RowContext struct {
	Position     Position            // Section of the table (Header, Row, Footer)
	Location     Location            // Boundary position (First, Middle, End)
	Current      map[int]CellContext // Cells in this row, indexed by column
	Previous     map[int]CellContext // Cells from the row above; nil if none
	Next         map[int]CellContext // Cells from the row below; nil if none
	Widths       Mapper[int, int]    // Computed widths for each column
	ColMaxWidths CellWidth           // Maximum allowed width per column
}
```

RowContext manages layout properties and relationships for a row and its columns. It maintains state about the current row and its neighbors for proper rendering.

- `Position: Position`: Section of the table (Header, Row, Footer)
- `Location: Location`: Boundary position (First, Middle, End)
- `Current: map[int]CellContext`: Cells in this row, indexed by column
- `Previous: map[int]CellContext`: Cells from the row above; nil if none
- `Next: map[int]CellContext`: Cells from the row below; nil if none
- `Widths: Mapper[int, int]`: Computed widths for each column
- `ColMaxWidths: CellWidth`: Maximum allowed width per column

## GetCell

```go
func (r RowContext) GetCell(col int) CellContext
```

## Separators

```go
type Separators struct {
	ShowHeader     State // Controls header separator visibility
	ShowFooter     State // Controls footer separator visibility
	BetweenRows    State // Determines if lines appear between rows
	BetweenColumns State // Determines if separators appear between columns
}
```

Separators controls the visibility of separators in the table.

- `ShowHeader: State`: Controls header separator visibility
- `ShowFooter: State`: Controls footer separator visibility
- `BetweenRows: State`: Determines if lines appear between rows
- `BetweenColumns: State`: Determines if separators appear between columns

## Settings

```go
type Settings struct {
	Separators  Separators // Separator visibility settings
	Lines       Lines      // Line visibility settings
	CompactMode State      // Reserved for future compact rendering (unused)

}
```

Settings holds configuration preferences for rendering behavior.

- `Separators: Separators`: Separator visibility settings
- `Lines: Lines`: Line visibility settings
- `CompactMode: State`: Reserved for future compact rendering (unused)

## Slicer

```go
type Slicer[T any] []T
```

Slicer is a generic slice type that provides additional methods for slice manipulation.

## Append

```go
func (s Slicer[T]) Append(elements ...T) Slicer[T]
```

Append appends elements to the slice and returns the new slice.

## Clone

```go
func (s Slicer[T]) Clone() Slicer[T]
```

Clone returns a shallow copy of the Slicer.

## Contains

```go
func (s Slicer[T]) Contains(fn func(T) bool) bool
```

Contains returns true if the slice contains an element that satisfies the predicate.

## Each

```go
func (s Slicer[T]) Each(fn func(T))
```

Each iterates over each element in the slice and calls the provided function. Does nothing if the slice is nil.

## Filter

```go
func (s Slicer[T]) Filter(fn func(T) bool) Slicer[T]
```

Filter returns a new Slicer containing only elements that satisfy the predicate.

## Find

```go
func (s Slicer[T]) Find(fn func(T) bool) (T, bool)
```

Find returns the first element that satisfies the predicate, along with a boolean indicating if it was found.

## First

```go
func (s Slicer[T]) First() T
```

First returns the first element of the slice, or the zero value if empty.

## Get

```go
func (s Slicer[T]) Get(index int) T
```

Get returns the element at the specified index. Returns the zero value if the index is out of bounds or the slice is nil.

## GetOK

```go
func (s Slicer[T]) GetOK(index int) (T, bool)
```

GetOK returns the element at the specified index and a boolean indicating whether the index was valid.

## Has

```go
func (s Slicer[T]) Has(index int) bool
```

Has returns true if the index exists in the slice.

## IsEmpty

```go
func (s Slicer[T]) IsEmpty() bool
```

IsEmpty returns true if the slice is nil or has zero elements.

## Last

```go
func (s Slicer[T]) Last() T
```

Last returns the last element of the slice, or the zero value if empty.

## Len

```go
func (s Slicer[T]) Len() int
```

Len returns the number of elements in the slice. Returns 0 if the slice is nil.

## Map

```go
func (s Slicer[T]) Map(fn func(T) T) Slicer[T]
```

Map returns a new Slicer with each element transformed by the provided function.

## Prepend

```go
func (s Slicer[T]) Prepend(elements ...T) Slicer[T]
```

Prepend adds elements to the beginning of the slice and returns the new slice.

## Spot

```go
type Spot int
```

## State

```go
type State int
```

State represents an on/off state

## Cond

```go
func (o State) Cond(c func() bool) bool
```

Cond executes a condition if the state is enabled

## Default

```go
func (o State) Default() bool
```

Default checks if the state is unknown

## Disabled

```go
func (o State) Disabled() bool
```

Disabled checks if the state is off

## Enabled

```go
func (o State) Enabled() bool
```

Enabled checks if the state is on

## Or

```go
func (o State) Or(c State) State
```

Or returns this state if enabled, else the provided state

## String

```go
func (o State) String() string
```

String returns the string representation of the state

## Toggle

```go
func (o State) Toggle() State
```

Toggle switches the state between on and off

## StreamConfig

```go
type StreamConfig struct {
	Enable bool

	// StrictColumns, if true, causes Append() to return an error
	// in streaming mode if the number of cells in an appended row
	// does not match the established number of columns for the stream.
	// If false (default), rows with mismatched column counts will be
	// padded or truncated with a warning log.
	StrictColumns bool

	// Deprecated: Use top-level Config.Widths for streaming width control.
	// This field will be removed in a future version. It will be respected if
	// Config.Widths is not set and this field is.
	Widths CellWidth
}
```

- `Enable: bool`: 
- `StrictColumns: bool`: StrictColumns, if true, causes Append() to return an error in streaming mode if the number of cells in an appended row does not match the established number of columns for the stream. If false (default), rows with mismatched column counts will be padded or truncated with a warning log.
- `Widths: CellWidth`: Deprecated: Use top-level Config.Widths for streaming width control. This field will be removed in a future version. It will be respected if Config.Widths is not set and this field is.

## Struct

```go
type Struct struct {
	// AutoHeader automatically extracts and sets headers from struct fields when Bulk is called with a slice of structs.
	// Uses JSON tags if present, falls back to field names (title-cased). Skips unexported or json:"-" fields.
	// Enabled by default for convenience.
	AutoHeader State

	// Tags is a priority-ordered list of struct tag keys to check for header names.
	// The first tag found on a field will be used. Defaults to ["json", "db"].
	Tags []string
}
```

Struct holds settings for struct-based operations like AutoHeader.

- `AutoHeader: State`: AutoHeader automatically extracts and sets headers from struct fields when Bulk is called with a slice of structs. Uses JSON tags if present, falls back to field names (title-cased). Skips unexported or json:"-" fields. Enabled by default for convenience.
- `Tags: []string`: Tags is a priority-ordered list of struct tag keys to check for header names. The first tag found on a field will be used. Defaults to \["json", "db"].

## StyleName

```go
type StyleName string
```

StyleName defines names for border styles

## String

```go
func (s StyleName) String() string
```

## SymbolASCII

```go
type SymbolASCII struct{}
```

Deprecated: SymbolASCII is deprecated; use Glyphs with StyleASCII instead. this will be removed soon

## BottomLeft

```go
func (s *SymbolASCII) BottomLeft() string
```

## BottomMid

```go
func (s *SymbolASCII) BottomMid() string
```

## BottomRight

```go
func (s *SymbolASCII) BottomRight() string
```

## Center

```go
func (s *SymbolASCII) Center() string
```

## Column

```go
func (s *SymbolASCII) Column() string
```

## HeaderLeft

```go
func (s *SymbolASCII) HeaderLeft() string
```

## HeaderMid

```go
func (s *SymbolASCII) HeaderMid() string
```

## HeaderRight

```go
func (s *SymbolASCII) HeaderRight() string
```

## MidLeft

```go
func (s *SymbolASCII) MidLeft() string
```

## MidRight

```go
func (s *SymbolASCII) MidRight() string
```

## Name

```go
func (s *SymbolASCII) Name() string
```

SymbolASCII symbol methods

## Row

```go
func (s *SymbolASCII) Row() string
```

## TopLeft

```go
func (s *SymbolASCII) TopLeft() string
```

## TopMid

```go
func (s *SymbolASCII) TopMid() string
```

## TopRight

```go
func (s *SymbolASCII) TopRight() string
```

## SymbolCustom

```go
type SymbolCustom struct {
	// contains filtered or unexported fields
}
```

SymbolCustom implements the Symbols interface with fully configurable symbols

## BottomLeft

```go
func (c *SymbolCustom) BottomLeft() string
```

## BottomMid

```go
func (c *SymbolCustom) BottomMid() string
```

## BottomRight

```go
func (c *SymbolCustom) BottomRight() string
```

## Center

```go
func (c *SymbolCustom) Center() string
```

## Column

```go
func (c *SymbolCustom) Column() string
```

## HeaderLeft

```go
func (c *SymbolCustom) HeaderLeft() string
```

## HeaderMid

```go
func (c *SymbolCustom) HeaderMid() string
```

## HeaderRight

```go
func (c *SymbolCustom) HeaderRight() string
```

## MidLeft

```go
func (c *SymbolCustom) MidLeft() string
```

## MidRight

```go
func (c *SymbolCustom) MidRight() string
```

## Name

```go
func (c *SymbolCustom) Name() string
```

Implement all Symbols interface methods

## Preview

```go
func (s *SymbolCustom) Preview() string
```

Preview renders a small sample table to visualize the border style

## Row

```go
func (c *SymbolCustom) Row() string
```

## TopLeft

```go
func (c *SymbolCustom) TopLeft() string
```

## TopMid

```go
func (c *SymbolCustom) TopMid() string
```

## TopRight

```go
func (c *SymbolCustom) TopRight() string
```

## WithBottomLeft

```go
func (c *SymbolCustom) WithBottomLeft(s string) *SymbolCustom
```

## WithBottomMid

```go
func (c *SymbolCustom) WithBottomMid(s string) *SymbolCustom
```

## WithBottomRight

```go
func (c *SymbolCustom) WithBottomRight(s string) *SymbolCustom
```

## WithCenter

```go
func (c *SymbolCustom) WithCenter(s string) *SymbolCustom
```

Builder methods for fluent configuration

## WithColumn

```go
func (c *SymbolCustom) WithColumn(s string) *SymbolCustom
```

## WithHeaderLeft

```go
func (c *SymbolCustom) WithHeaderLeft(s string) *SymbolCustom
```

## WithHeaderMid

```go
func (c *SymbolCustom) WithHeaderMid(s string) *SymbolCustom
```

## WithHeaderRight

```go
func (c *SymbolCustom) WithHeaderRight(s string) *SymbolCustom
```

## WithMidLeft

```go
func (c *SymbolCustom) WithMidLeft(s string) *SymbolCustom
```

## WithMidRight

```go
func (c *SymbolCustom) WithMidRight(s string) *SymbolCustom
```

## WithRow

```go
func (c *SymbolCustom) WithRow(s string) *SymbolCustom
```

## WithTopLeft

```go
func (c *SymbolCustom) WithTopLeft(s string) *SymbolCustom
```

## WithTopMid

```go
func (c *SymbolCustom) WithTopMid(s string) *SymbolCustom
```

## WithTopRight

```go
func (c *SymbolCustom) WithTopRight(s string) *SymbolCustom
```

## SymbolGraphical

```go
type SymbolGraphical struct{}
```

Deprecated: SymbolGraphical is deprecated; use Glyphs with StyleGraphical instead. this will be removed soon

## BottomLeft

```go
func (s *SymbolGraphical) BottomLeft() string
```

## BottomMid

```go
func (s *SymbolGraphical) BottomMid() string
```

## BottomRight

```go
func (s *SymbolGraphical) BottomRight() string
```

## Center

```go
func (s *SymbolGraphical) Center() string
```

## Column

```go
func (s *SymbolGraphical) Column() string
```

## HeaderLeft

```go
func (s *SymbolGraphical) HeaderLeft() string
```

## HeaderMid

```go
func (s *SymbolGraphical) HeaderMid() string
```

## HeaderRight

```go
func (s *SymbolGraphical) HeaderRight() string
```

## MidLeft

```go
func (s *SymbolGraphical) MidLeft() string
```

## MidRight

```go
func (s *SymbolGraphical) MidRight() string
```

## Name

```go
func (s *SymbolGraphical) Name() string
```

SymbolGraphical symbol methods

## Row

```go
func (s *SymbolGraphical) Row() string
```

## TopLeft

```go
func (s *SymbolGraphical) TopLeft() string
```

## TopMid

```go
func (s *SymbolGraphical) TopMid() string
```

## TopRight

```go
func (s *SymbolGraphical) TopRight() string
```

## SymbolMarkdown

```go
type SymbolMarkdown struct{}
```

Deprecated: SymbolMarkdown is deprecated; use Glyphs with StyleMarkdown instead. this will be removed soon

## BottomLeft

```go
func (s *SymbolMarkdown) BottomLeft() string
```

## BottomMid

```go
func (s *SymbolMarkdown) BottomMid() string
```

## BottomRight

```go
func (s *SymbolMarkdown) BottomRight() string
```

## Center

```go
func (s *SymbolMarkdown) Center() string
```

## Column

```go
func (s *SymbolMarkdown) Column() string
```

## HeaderLeft

```go
func (s *SymbolMarkdown) HeaderLeft() string
```

## HeaderMid

```go
func (s *SymbolMarkdown) HeaderMid() string
```

## HeaderRight

```go
func (s *SymbolMarkdown) HeaderRight() string
```

## MidLeft

```go
func (s *SymbolMarkdown) MidLeft() string
```

## MidRight

```go
func (s *SymbolMarkdown) MidRight() string
```

## Name

```go
func (s *SymbolMarkdown) Name() string
```

SymbolMarkdown symbol methods

## Row

```go
func (s *SymbolMarkdown) Row() string
```

## TopLeft

```go
func (s *SymbolMarkdown) TopLeft() string
```

## TopMid

```go
func (s *SymbolMarkdown) TopMid() string
```

## TopRight

```go
func (s *SymbolMarkdown) TopRight() string
```

## SymbolMerger

```go
type SymbolMerger struct {
	// contains filtered or unexported fields
}
```

Deprecated: SymbolMerger is deprecated; use Glyphs with StyleMerger instead. this will be removed soon

## BottomLeft

```go
func (s *SymbolMerger) BottomLeft() string
```

## BottomMid

```go
func (s *SymbolMerger) BottomMid() string
```

## BottomRight

```go
func (s *SymbolMerger) BottomRight() string
```

## Center

```go
func (s *SymbolMerger) Center() string
```

## Column

```go
func (s *SymbolMerger) Column() string
```

## HeaderLeft

```go
func (s *SymbolMerger) HeaderLeft() string
```

## HeaderMid

```go
func (s *SymbolMerger) HeaderMid() string
```

## HeaderRight

```go
func (s *SymbolMerger) HeaderRight() string
```

## MidLeft

```go
func (s *SymbolMerger) MidLeft() string
```

## MidRight

```go
func (s *SymbolMerger) MidRight() string
```

## Name

```go
func (s *SymbolMerger) Name() string
```

SymbolMerger symbol methods

## Row

```go
func (s *SymbolMerger) Row() string
```

## TopLeft

```go
func (s *SymbolMerger) TopLeft() string
```

## TopMid

```go
func (s *SymbolMerger) TopMid() string
```

## TopRight

```go
func (s *SymbolMerger) TopRight() string
```

## SymbolNothing

```go
type SymbolNothing struct{}
```

Deprecated: SymbolNothing is deprecated; use Glyphs with StyleNone instead. this will be removed soon

## BottomLeft

```go
func (s *SymbolNothing) BottomLeft() string
```

## BottomMid

```go
func (s *SymbolNothing) BottomMid() string
```

## BottomRight

```go
func (s *SymbolNothing) BottomRight() string
```

## Center

```go
func (s *SymbolNothing) Center() string
```

## Column

```go
func (s *SymbolNothing) Column() string
```

## HeaderLeft

```go
func (s *SymbolNothing) HeaderLeft() string
```

## HeaderMid

```go
func (s *SymbolNothing) HeaderMid() string
```

## HeaderRight

```go
func (s *SymbolNothing) HeaderRight() string
```

## MidLeft

```go
func (s *SymbolNothing) MidLeft() string
```

## MidRight

```go
func (s *SymbolNothing) MidRight() string
```

## Name

```go
func (s *SymbolNothing) Name() string
```

SymbolNothing symbol methods

## Row

```go
func (s *SymbolNothing) Row() string
```

## TopLeft

```go
func (s *SymbolNothing) TopLeft() string
```

## TopMid

```go
func (s *SymbolNothing) TopMid() string
```

## TopRight

```go
func (s *SymbolNothing) TopRight() string
```

## SymbolUnicode

```go
type SymbolUnicode struct {
	// contains filtered or unexported fields
}
```

Deprecated: SymbolUnicode is deprecated; use Glyphs with appropriate styles (e.g., StyleLight, StyleHeavy) instead. this will be removed soon

## BottomLeft

```go
func (s *SymbolUnicode) BottomLeft() string
```

## BottomMid

```go
func (s *SymbolUnicode) BottomMid() string
```

## BottomRight

```go
func (s *SymbolUnicode) BottomRight() string
```

## Center

```go
func (s *SymbolUnicode) Center() string
```

## Column

```go
func (s *SymbolUnicode) Column() string
```

## HeaderLeft

```go
func (s *SymbolUnicode) HeaderLeft() string
```

## HeaderMid

```go
func (s *SymbolUnicode) HeaderMid() string
```

## HeaderRight

```go
func (s *SymbolUnicode) HeaderRight() string
```

## MidLeft

```go
func (s *SymbolUnicode) MidLeft() string
```

## MidRight

```go
func (s *SymbolUnicode) MidRight() string
```

## Name

```go
func (s *SymbolUnicode) Name() string
```

SymbolUnicode symbol methods

## Row

```go
func (s *SymbolUnicode) Row() string
```

## TopLeft

```go
func (s *SymbolUnicode) TopLeft() string
```

## TopMid

```go
func (s *SymbolUnicode) TopMid() string
```

## TopRight

```go
func (s *SymbolUnicode) TopRight() string
```

## Symbols

```go
type Symbols interface {
	// Name returns the style name
	Name() string

	// Basic component symbols
	Center() string // Junction symbol (where lines cross)
	Row() string    // Horizontal line symbol
	Column() string // Vertical line symbol

	// Corner and junction symbols
	TopLeft() string     // LevelHeader-left corner
	TopMid() string      // LevelHeader junction
	TopRight() string    // LevelHeader-right corner
	MidLeft() string     // Left junction
	MidRight() string    // Right junction
	BottomLeft() string  // LevelFooter-left corner
	BottomMid() string   // LevelFooter junction
	BottomRight() string // LevelFooter-right corner

	// Optional header-specific symbols
	HeaderLeft() string
	HeaderMid() string
	HeaderRight() string
}
```

Symbols defines the interface for table border symbols

- `Name: func() string`: Name returns the style name
- `Center: func() string`: Basic component symbols

Junction symbol (where lines cross)
- `Row: func() string`: Horizontal line symbol
- `Column: func() string`: Vertical line symbol
- `TopLeft: func() string`: Corner and junction symbols

LevelHeader-left corner
- `TopMid: func() string`: LevelHeader junction
- `TopRight: func() string`: LevelHeader-right corner
- `MidLeft: func() string`: Left junction
- `MidRight: func() string`: Right junction
- `BottomLeft: func() string`: LevelFooter-left corner
- `BottomMid: func() string`: LevelFooter junction
- `BottomRight: func() string`: LevelFooter-right corner
- `HeaderLeft: func() string`: Optional header-specific symbols
- `HeaderMid: func() string`: 
- `HeaderRight: func() string`:

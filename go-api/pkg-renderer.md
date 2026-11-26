# renderer

## BgHex

```go
func BgHex(s string) (Colors, error)
```

BgHex behaves like Hex but returns background Colors.

## BgRGB

```go
func BgRGB(r, g, b int) Colors
```

BgRGB returns background Colors for a 24-bit ("true color") value. It behaves like RGB but sets the background rather than the foreground.

## Hex

```go
func Hex(s string) (Colors, error)
```

Hex parses a hexadecimal color string and returns foreground Colors for the equivalent 24-bit color. Both the shorthand "#RGB" and full "#RRGGBB" forms are accepted, with or without the leading '#'. An error is returned for strings that are not a valid hex color.

## NewBlueprint

```go
func NewBlueprint(configs ...tw.Rendition) *Blueprint
```

NewBlueprint creates a new Blueprint instance with optional custom configurations.

## NewColorized

```go
func NewColorized(configs ...ColorizedConfig) *Colorized
```

NewColorized creates a Colorized renderer with the specified configuration, falling back to defaults if none provided. Only the first config is used if multiple are passed.

## NewHTML

```go
func NewHTML(configs ...HTMLConfig) *HTML
```

NewHTML initializes an HTML renderer with the given w, debug setting, and optional configuration. It panics if the w is nil and applies defaults for unset config fields. Update: see [https://github.com/olekukonko/tablewriter/issues/258](https://github.com/olekukonko/tablewriter/issues/258)

## NewJunction

```go
func NewJunction(ctx JunctionContext) *Junction
```

NewJunction initializes a Junction with the given symbols, context, and tints. If debug is nil, a no-op debug function is used.

## NewMarkdown

```go
func NewMarkdown(configs ...tw.Rendition) *Markdown
```

NewMarkdown initializes a Markdown renderer with defaults tailored for Markdown.

## NewOcean

```go
func NewOcean(oceanConfig ...OceanConfig) *Ocean
```

## NewSVG

```go
func NewSVG(configs ...SVGConfig) *SVG
```

NewSVG creates a new SVG renderer with configuration. Parameter configs provides optional SVGConfig; defaults used if empty. Returns a configured SVG instance.

## RGB

```go
func RGB(r, g, b int) Colors
```

RGB returns foreground Colors for a 24-bit ("true color") value. Each of r, g and b is a channel in the range 0-255; values outside that range are clamped.

The result is a plain Colors slice, so it can be used anywhere Colors are accepted and combined with regular attributes via append, for example:

	Tint{FG: append(renderer.RGB(255, 128, 0), color.Bold)}

Terminals that do not support 24-bit color may ignore or approximate the sequence.

## Blueprint

```go
type Blueprint struct {
	// contains filtered or unexported fields
}
```

Blueprint implements a primary table rendering engine with customizable borders and alignments.

## Close

```go
func (f *Blueprint) Close() error
```

Close performs cleanup (no-op in this implementation).

## Config

```go
func (f *Blueprint) Config() tw.Rendition
```

Config returns the renderer's current configuration.

## Footer

```go
func (f *Blueprint) Footer(footers [][]string, ctx tw.Formatting)
```

Footer renders the table footer section with configured formatting.

## Header

```go
func (f *Blueprint) Header(headers [][]string, ctx tw.Formatting)
```

Header renders the table header section with configured formatting.

## Line

```go
func (f *Blueprint) Line(ctx tw.Formatting)
```

Line renders a full horizontal row line with junctions and segments.

## Logger

```go
func (f *Blueprint) Logger(logger *ll.Logger)
```

Logger sets the logger for the Blueprint instance.

## Rendition

```go
func (f *Blueprint) Rendition(config tw.Rendition)
```

Rendition updates the Blueprint's configuration.

## Row

```go
func (f *Blueprint) Row(row []string, ctx tw.Formatting)
```

Row renders a table data row with configured formatting.

## Start

```go
func (f *Blueprint) Start(w io.Writer) error
```

Start initializes the rendering process (no-op in this implementation).

## Colorized

```go
type Colorized struct {
	// contains filtered or unexported fields
}
```

Colorized renders colored ASCII tables with customizable borders, colors, and alignments.

## Close

```go
func (c *Colorized) Close() error
```

Close performs cleanup (no-op in this implementation).

## Config

```go
func (c *Colorized) Config() tw.Rendition
```

Config returns the renderer's configuration as a Rendition.

## Debug

```go
func (c *Colorized) Debug() []string
```

Debug returns the accumulated debug trace messages.

## Footer

```go
func (c *Colorized) Footer(footers [][]string, ctx tw.Formatting)
```

Footer renders the table footer with configured colors and formatting.

## Header

```go
func (c *Colorized) Header(headers [][]string, ctx tw.Formatting)
```

Header renders the table header with configured colors and formatting.

## Line

```go
func (c *Colorized) Line(ctx tw.Formatting)
```

Line renders a horizontal row line with colored junctions and segments, skipping zero-width columns.

## Logger

```go
func (c *Colorized) Logger(logger *ll.Logger)
```

Logger sets the logger for the Colorized instance.

## Rendition

```go
func (c *Colorized) Rendition(newRendition tw.Rendition)
```

Rendition updates the parts of ColorizedConfig that correspond to tw.Rendition by merging the provided newRendition. Color-specific Tints are not modified.

## Reset

```go
func (c *Colorized) Reset()
```

Reset clears the renderer's internal state, including debug traces.

## Row

```go
func (c *Colorized) Row(row []string, ctx tw.Formatting)
```

Row renders a table data row with configured colors and formatting.

## Start

```go
func (c *Colorized) Start(w io.Writer) error
```

Start initializes the rendering process (no-op in this implementation).

## ColorizedConfig

```go
type ColorizedConfig struct {
	Borders   tw.Border   // Border visibility settings
	Settings  tw.Settings // Rendering behavior settings (e.g., separators, whitespace)
	Header    Tint        // Colors for header cells
	Column    Tint        // Colors for row cells
	Footer    Tint        // Colors for footer cells
	Border    Tint        // Colors for borders and lines
	Separator Tint        // Colors for column separators
	Symbols   tw.Symbols  // Symbols for table drawing (e.g., corners, lines)
}
```

ColorizedConfig holds configuration for the Colorized table renderer.

- `Borders: tw.Border`: Border visibility settings
- `Settings: tw.Settings`: Rendering behavior settings (e.g., separators, whitespace)
- `Header: Tint`: Colors for header cells
- `Column: Tint`: Colors for row cells
- `Footer: Tint`: Colors for footer cells
- `Border: Tint`: Colors for borders and lines
- `Separator: Tint`: Colors for column separators
- `Symbols: tw.Symbols`: Symbols for table drawing (e.g., corners, lines)

## Colors

```go
type Colors []color.Attribute
```

Colors is a slice of color attributes for use with fatih/color, such as color.FgWhite or color.Bold.

## HTML

```go
type HTML struct {
	// contains filtered or unexported fields
}
```

HTML renders tables in HTML format with customizable classes and content handling.

## Close

```go
func (h *HTML) Close() error
```

Close ensures all open HTML tags (\<table>, \<thead>, \<tbody>, \<tfoot>) are properly closed.

## Config

```go
func (h *HTML) Config() tw.Rendition
```

Config returns a Rendition representation of the current configuration.

## Debug

```go
func (h *HTML) Debug() []string
```

Debug returns the accumulated debug trace messages.

## Footer

```go
func (h *HTML) Footer(footers [][]string, ctx tw.Formatting)
```

Footer renders the \<tfoot> section with footer rows, supporting horizontal merges.

## Header

```go
func (h *HTML) Header(headers [][]string, ctx tw.Formatting)
```

Header renders the \<thead> section with header rows, supporting horizontal merges.

## Line

```go
func (h *HTML) Line(ctx tw.Formatting)
```

Line is a no-op for HTML rendering, as structural lines are handled by tags.

## Logger

```go
func (h *HTML) Logger(logger *ll.Logger)
```

## Reset

```go
func (h *HTML) Reset()
```

Reset clears the renderer's internal state, including debug traces and merge tracking.

## Row

```go
func (h *HTML) Row(row []string, ctx tw.Formatting)
```

Row renders a \<tr> element within \<tbody>, supporting horizontal and vertical merges.

## Start

```go
func (h *HTML) Start(w io.Writer) error
```

Start begins the HTML table rendering by opening the \<table> tag.

## HTMLConfig

```go
type HTMLConfig struct {
	EscapeContent  bool   // Whether to escape cell content
	AddLinesTag    bool   // Whether to wrap multiline content in <lines> tags
	TableClass     string // CSS class for <table>
	HeaderClass    string // CSS class for <thead>
	BodyClass      string // CSS class for <tbody>
	FooterClass    string // CSS class for <tfoot>
	RowClass       string // CSS class for <tr> in body
	HeaderRowClass string // CSS class for <tr> in header
	FooterRowClass string // CSS class for <tr> in footer
}
```

HTMLConfig defines settings for the HTML table renderer.

- `EscapeContent: bool`: Whether to escape cell content
- `AddLinesTag: bool`: Whether to wrap multiline content in \<lines> tags
- `TableClass: string`: CSS class for \<table>
- `HeaderClass: string`: CSS class for \<thead>
- `BodyClass: string`: CSS class for \<tbody>
- `FooterClass: string`: CSS class for \<tfoot>
- `RowClass: string`: CSS class for \<tr> in body
- `HeaderRowClass: string`: CSS class for \<tr> in header
- `FooterRowClass: string`: CSS class for \<tr> in footer

## Junction

```go
type Junction struct {
	// contains filtered or unexported fields
}
```

Junction handles rendering of table junction points (corners, intersections) with color support.

## GetSegment

```go
func (jr *Junction) GetSegment() string
```

GetSegment determines whether to render a colored horizontal line or an empty space based on merge states.

## RenderJunction

```go
func (jr *Junction) RenderJunction(leftColIdx, rightColIdx int) string
```

RenderJunction selects and colors the junction symbol between two adjacent columns based on merge states and table position.

## RenderLeft

```go
func (jr *Junction) RenderLeft() string
```

RenderLeft selects and colors the leftmost junction symbol for the current row line based on position and merges.

## RenderRight

```go
func (jr *Junction) RenderRight(lastColIdx int) string
```

RenderRight selects and colors the rightmost junction symbol for the row line based on position, merges, and last column index.

## JunctionContext

```go
type JunctionContext struct {
	Symbols       tw.Symbols
	Ctx           tw.Formatting
	ColIdx        int
	Logger        *ll.Logger
	BorderTint    Tint
	SeparatorTint Tint
}
```

- `Symbols: tw.Symbols`: 
- `Ctx: tw.Formatting`: 
- `ColIdx: int`: 
- `Logger: *ll.Logger`: 
- `BorderTint: Tint`: 
- `SeparatorTint: Tint`: 

## Markdown

```go
type Markdown struct {
	// contains filtered or unexported fields
}
```

Markdown renders tables in Markdown format with customizable settings.

## Close

```go
func (m *Markdown) Close() error
```

## Config

```go
func (m *Markdown) Config() tw.Rendition
```

Config returns the renderer's current configuration.

## Footer

```go
func (m *Markdown) Footer(footers [][]string, ctx tw.Formatting)
```

Footer renders the Markdown table footer.

## Header

```go
func (m *Markdown) Header(headers [][]string, ctx tw.Formatting)
```

Header renders the Markdown table header. Separator is deferred until body alignment is known.

## Line

```go
func (m *Markdown) Line(ctx tw.Formatting)
```

## Logger

```go
func (m *Markdown) Logger(logger *ll.Logger)
```

## Rendition

```go
func (m *Markdown) Rendition(config tw.Rendition)
```

## Reset

```go
func (m *Markdown) Reset()
```

Reset clears the renderer's internal state, including debug traces.

## Row

```go
func (m *Markdown) Row(row []string, ctx tw.Formatting)
```

Row renders a Markdown table data row. First row triggers deferred separator if pending.

## Start

```go
func (m *Markdown) Start(w io.Writer) error
```

## Ocean

```go
type Ocean struct {
	// contains filtered or unexported fields
}
```

Ocean is a streaming table renderer that writes ASCII tables.

## Close

```go
func (o *Ocean) Close() error
```

## Config

```go
func (o *Ocean) Config() tw.Rendition
```

## Footer

```go
func (o *Ocean) Footer(footers [][]string, ctx tw.Formatting)
```

## Header

```go
func (o *Ocean) Header(headers [][]string, ctx tw.Formatting)
```

## Line

```go
func (o *Ocean) Line(ctx tw.Formatting)
```

## Logger

```go
func (o *Ocean) Logger(logger *ll.Logger)
```

## Rendition

```go
func (o *Ocean) Rendition(config tw.Rendition)
```

## Row

```go
func (o *Ocean) Row(row []string, ctx tw.Formatting)
```

## Start

```go
func (o *Ocean) Start(w io.Writer) error
```

## OceanConfig

```go
type OceanConfig struct{}
```

OceanConfig defines configuration specific to the Ocean renderer.

## SVG

```go
type SVG struct {
	// contains filtered or unexported fields
}
```

SVG implements tw.Renderer for SVG output. Manages SVG element generation and merge tracking.

## Close

```go
func (s *SVG) Close() error
```

Close finalizes SVG rendering and writes output. Parameter w is the output w. Returns an error if writing fails.

## Config

```go
func (s *SVG) Config() tw.Rendition
```

Config returns the renderer's configuration. No parameters are required. Returns a Rendition with border and debug settings.

## Debug

```go
func (s *SVG) Debug() []string
```

Debug returns the renderer's debug trace. No parameters are required. Returns a slice of debug messages.

## Footer

```go
func (s *SVG) Footer(footers [][]string, ctx tw.Formatting)
```

Footer buffers footer lines for SVG rendering. Parameters include w (w), footers (lines), and ctx (formatting). No return value; stores data for later rendering.

## Header

```go
func (s *SVG) Header(headers [][]string, ctx tw.Formatting)
```

Header buffers header lines for SVG rendering. Parameters include w (w), headers (lines), and ctx (formatting). No return value; stores data for later rendering.

## Line

```go
func (s *SVG) Line(ctx tw.Formatting)
```

Line handles border rendering (ignored in SVG renderer). Parameters include w (w) and ctx (formatting). No return value; SVG borders are drawn in Close.

## Logger

```go
func (s *SVG) Logger(logger *ll.Logger)
```

## Reset

```go
func (s *SVG) Reset()
```

Reset clears the renderer's internal state. No parameters are required. No return value; prepares for new rendering.

## Row

```go
func (s *SVG) Row(rowLine []string, ctx tw.Formatting)
```

Row buffers a row line for SVG rendering. Parameters include w (w), rowLine (cells), and ctx (formatting). No return value; stores data for later rendering.

## Start

```go
func (s *SVG) Start(w io.Writer) error
```

Start initializes SVG rendering. Parameter w is the output w. Returns nil; prepares internal state.

## SVGConfig

```go
type SVGConfig struct {
	FontFamily              string  // e.g., "Arial, sans-serif"
	FontSize                float64 // Base font size in SVG units
	LineHeightFactor        float64 // Factor for line height (e.g., 1.2)
	Padding                 float64 // Padding inside cells
	StrokeWidth             float64 // Line width for borders
	StrokeColor             string  // Color for strokes (e.g., "black")
	HeaderBG                string  // Background color for header
	RowBG                   string  // Background color for rows
	RowAltBG                string  // Alternating row background color
	FooterBG                string  // Background color for footer
	HeaderColor             string  // Text color for header
	RowColor                string  // Text color for rows
	FooterColor             string  // Text color for footer
	ApproxCharWidthFactor   float64 // Char width relative to FontSize
	MinColWidth             float64 // Minimum column width
	RenderTWConfigOverrides bool    // Override SVG alignments with tablewriter
	Debug                   bool    // Enable debug logging
	ScaleFactor             float64 // Scaling factor for SVG
}
```

SVGConfig holds configuration for the SVG renderer. Fields include font, colors, padding, and merge rendering options. Used to customize SVG output appearance and behavior.

- `FontFamily: string`: e.g., "Arial, sans-serif"
- `FontSize: float64`: Base font size in SVG units
- `LineHeightFactor: float64`: Factor for line height (e.g., 1.2)
- `Padding: float64`: Padding inside cells
- `StrokeWidth: float64`: Line width for borders
- `StrokeColor: string`: Color for strokes (e.g., "black")
- `HeaderBG: string`: Background color for header
- `RowBG: string`: Background color for rows
- `RowAltBG: string`: Alternating row background color
- `FooterBG: string`: Background color for footer
- `HeaderColor: string`: Text color for header
- `RowColor: string`: Text color for rows
- `FooterColor: string`: Text color for footer
- `ApproxCharWidthFactor: float64`: Char width relative to FontSize
- `MinColWidth: float64`: Minimum column width
- `RenderTWConfigOverrides: bool`: Override SVG alignments with tablewriter
- `Debug: bool`: Enable debug logging
- `ScaleFactor: float64`: Scaling factor for SVG

## Tint

```go
type Tint struct {
	FG      Colors // Foreground color attributes
	BG      Colors // Background color attributes
	Columns []Tint // Per-column color settings
}
```

Tint defines foreground and background color settings for table elements, with optional per-column overrides.

- `FG: Colors`: Foreground color attributes
- `BG: Colors`: Background color attributes
- `Columns: []Tint`: Per-column color settings

## Apply

```go
func (t Tint) Apply(text string) string
```

Apply applies the Tint's foreground and background colors to the given text, returning the text unchanged if no colors are set.

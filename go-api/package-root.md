# github.com/olekukonko/tablewriter

## NewCSV

```go
func NewCSV(writer io.Writer, fileName string, hasHeader bool, opts ...Option) (*Table, error)
```

NewCSV Start A new table by importing from a CSV file Takes io.Writer and csv File name

## NewCSVReader

```go
func NewCSVReader(writer io.Writer, csvReader *csv.Reader, hasHeader bool, opts ...Option) (*Table, error)
```

NewCSVReader Start a New Table Writer with csv.Reader This enables customisation such as reader.Comma = ';' See [http://golang.org/src/pkg/encoding/csv/reader.go?s=3213:3671#L94](http://golang.org/src/pkg/encoding/csv/reader.go?s=3213:3671#L94)

## NewConfigBuilder

```go
func NewConfigBuilder() *ConfigBuilder
```

NewConfigBuilder creates a new ConfigBuilder with defaults

## NewTable

```go
func NewTable(w io.Writer, opts ...Option) *Table
```

NewTable creates a new table instance with specified writer and options. Parameters include writer for output and optional configuration options. Returns a pointer to the initialized Table instance.

## NewWriter

```go
func NewWriter(w io.Writer) *Table
```

NewWriter creates a new table with default settings for backward compatibility. It logs the creation if debugging is enabled.

## WithAlignment

```go
func WithAlignment(alignment tw.Alignment) Option
```

WithAlignment sets the default column alignment for the header, rows, and footer. Logs the change if debugging is enabled.

## WithAutoHide

```go
func WithAutoHide(state tw.State) Option
```

WithAutoHide enables or disables automatic hiding of columns with empty data rows. Logs the change if debugging is enabled.

## WithBehavior

```go
func WithBehavior(behavior tw.Behavior) Option
```

WithBehavior applies a behavior configuration to the table. Logs the change if debugging is enabled.

## WithBorders

```go
func WithBorders(borders tw.Border) Option
```

WithBorders configures the table's border settings by updating the renderer's border configuration. This function is deprecated and will be removed in a future version.

Deprecated: Use [WithRendition](#func-WithRendition) to configure border settings for renderers that support [tw.Renditioning](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Renditioning), or update the renderer's [tw.RenderConfig](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#RenderConfig) directly via its Config() method. This function has no effect if no renderer is set on the table.

Example migration:

	// Old (deprecated)
	table.Options(WithBorders(tw.Border{Top: true, Bottom: true}))
	// New (recommended)
	table.Options(WithRendition(tw.Rendition{Borders: tw.Border{Top: true, Bottom: true}}))

Parameters:

  - borders: The [tw.Border](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Border) configuration to apply to the renderer's borders.

Returns:

	An [Option] that updates the renderer's border settings if a renderer is set.
	Logs a debug message if debugging is enabled and a renderer is present.

## WithColumnMax

```go
func WithColumnMax(width int) Option
```

WithColumnMax sets a global maximum column width for the table in streaming mode. Negative values are ignored, and the change is logged if debugging is enabled.

## WithColumnWidths

```go
func WithColumnWidths(widths tw.Mapper[int, int]) Option
```

WithColumnWidths sets per-column widths for the table. Negative widths are removed, and the change is logged if debugging is enabled.

## WithCondition

```go
func WithCondition(cond *runewidth.Condition) Option
```

Deprecated: use WithEastAsian instead. WithCondition provides a way to set a custom global runewidth.Condition that will be used for all subsequent display width calculations by the twwidth (twdw) package.

The runewidth.Condition object allows for more fine-grained control over how rune widths are determined, beyond just toggling EastAsianWidth. This could include settings for ambiguous width characters or other future properties of runewidth.Condition.

## WithConfig

```go
func WithConfig(cfg Config) Option
```

WithConfig applies a custom configuration to the table by merging it with the default configuration.

## WithCounters

```go
func WithCounters(counters ...tw.Counter) Option
```

WithCounters enables line counting by wrapping the table's writer. If a custom counter (that implements tw.Counter) is provided, it will be used. If the provided counter is nil, a default tw.LineCounter will be used. The final count can be retrieved via the table.Lines() method after Render() is called.

## WithDebug

```go
func WithDebug(debug bool) Option
```

WithDebug enables or disables debug logging and adjusts the logger level accordingly. Logs the change if debugging is enabled.

## WithEastAsian

```go
func WithEastAsian(state tw.State) Option
```

WithEastAsian configures the global East Asian width calculation setting.

  - state=tw.On: Enables East Asian width calculations. CJK and ambiguous characters are typically measured as double width.
  - state=tw.Off: Disables East Asian width calculations. Characters are generally measured as single width, subject to Unicode standards.

This setting affects all subsequent display width calculations using the twdw package.

## WithFooter

```go
func WithFooter(footers []string) Option
```

WithFooter sets the table footers by calling the Footer method.

## WithFooterAlignmentConfig

```go
func WithFooterAlignmentConfig(alignment tw.CellAlignment) Option
```

WithFooterAlignmentConfig applies a footer alignment configuration to the table. Logs the change if debugging is enabled.

## WithFooterAutoFormat

```go
func WithFooterAutoFormat(state tw.State) Option
```

WithFooterAutoFormat enables or disables automatic formatting for footer cells. Logs the change if debugging is enabled.

## WithFooterAutoWrap

```go
func WithFooterAutoWrap(wrap int) Option
```

WithFooterAutoWrap sets the wrapping behavior for footer cells. Invalid wrap modes are ignored, and the change is logged if debugging is enabled.

## WithFooterCallbacks

```go
func WithFooterCallbacks(callbacks tw.CellCallbacks) Option
```

WithFooterCallbacks sets the callback configuration for footer cells. Logs the change if debugging is enabled.

## WithFooterConfig

```go
func WithFooterConfig(config tw.CellConfig) Option
```

WithFooterConfig applies a full footer configuration to the table. Logs the change if debugging is enabled.

## WithFooterControl

```go
func WithFooterControl(control tw.Control) Option
```

WithFooterControl sets the control behavior for the table footer. Logs the change if debugging is enabled.

## WithFooterFilter

```go
func WithFooterFilter(filter tw.CellFilter) Option
```

WithFooterFilter sets the filter configuration for footer cells. Logs the change if debugging is enabled.

## WithFooterMaxWidth

```go
func WithFooterMaxWidth(maxWidth int) Option
```

WithFooterMaxWidth sets the maximum content width for footer cells. Negative values are ignored, and the change is logged if debugging is enabled.

## WithFooterMergeMode

```go
func WithFooterMergeMode(mergeMode int) Option
```

Deprecated: Use a ConfigBuilder with .Footer().CellMerging().WithMode(...) instead. This option will be removed in a future version.

## WithFooterPaddingPerColumn

```go
func WithFooterPaddingPerColumn(padding []tw.Padding) Option
```

WithFooterPaddingPerColumn sets per-column padding for footer cells. Logs the change if debugging is enabled.

## WithHeader

```go
func WithHeader(headers []string) Option
```

WithHeader sets the table headers by calling the Header method.

## WithHeaderAlignment

```go
func WithHeaderAlignment(align tw.Align) Option
```

WithHeaderAlignment sets the text alignment for header cells. Invalid alignments are ignored, and the change is logged if debugging is enabled.

## WithHeaderAlignmentConfig

```go
func WithHeaderAlignmentConfig(alignment tw.CellAlignment) Option
```

WithHeaderAlignmentConfig applies a header alignment configuration to the table. Logs the change if debugging is enabled.

## WithHeaderAutoFormat

```go
func WithHeaderAutoFormat(state tw.State) Option
```

WithHeaderAutoFormat enables or disables automatic formatting for header cells. Logs the change if debugging is enabled.

## WithHeaderAutoWrap

```go
func WithHeaderAutoWrap(wrap int) Option
```

WithHeaderAutoWrap sets the wrapping behavior for header cells. Invalid wrap modes are ignored, and the change is logged if debugging is enabled.

## WithHeaderCallbacks

```go
func WithHeaderCallbacks(callbacks tw.CellCallbacks) Option
```

WithHeaderCallbacks sets the callback configuration for header cells. Logs the change if debugging is enabled.

## WithHeaderConfig

```go
func WithHeaderConfig(config tw.CellConfig) Option
```

WithHeaderConfig applies a full header configuration to the table. Logs the change if debugging is enabled.

## WithHeaderControl

```go
func WithHeaderControl(control tw.Control) Option
```

WithHeaderControl sets the control behavior for the table header. Logs the change if debugging is enabled.

## WithHeaderFilter

```go
func WithHeaderFilter(filter tw.CellFilter) Option
```

WithHeaderFilter sets the filter configuration for header cells. Logs the change if debugging is enabled.

## WithHeaderMaxWidth

```go
func WithHeaderMaxWidth(maxWidth int) Option
```

WithHeaderMaxWidth sets the maximum content width for header cells. Negative values are ignored, and the change is logged if debugging is enabled.

## WithHeaderMergeMode

```go
func WithHeaderMergeMode(mergeMode int) Option
```

Deprecated: Use a ConfigBuilder with .Header().CellMerging().WithMode(...) instead. This option will be removed in a future version.

## WithHeaderPaddingPerColumn

```go
func WithHeaderPaddingPerColumn(padding []tw.Padding) Option
```

WithHeaderPaddingPerColumn sets per-column padding for header cells. Logs the change if debugging is enabled.

## WithLineCounter

```go
func WithLineCounter() Option
```

WithLineCounter enables the default line counter. A new instance of tw.LineCounter is added to the table's list of counters. The total count can be retrieved via the table.Lines() method after Render() is called.

## WithLogger

```go
func WithLogger(logger *ll.Logger) Option
```

WithLogger sets a custom logger for the table and updates the renderer if present. Logs the change if debugging is enabled.

## WithMaxWidth

```go
func WithMaxWidth(width int) Option
```

WithMaxWidth sets a global maximum table width for the table. Negative values are ignored, and the change is logged if debugging is enabled.

## WithPadding

```go
func WithPadding(padding tw.Padding) Option
```

WithPadding sets the global padding for the header, rows, and footer. Logs the change if debugging is enabled.

## WithRenderer

```go
func WithRenderer(f tw.Renderer) Option
```

WithRenderer sets a custom renderer for the table and attaches the logger if present. Logs the change if debugging is enabled.

## WithRendererSettings

```go
func WithRendererSettings(settings tw.Settings) Option
```

WithRendererSettings updates the renderer's settings, such as separators and line styles. This function is deprecated and will be removed in a future version.

Deprecated: Use [WithRendition](#func-WithRendition) to update renderer settings for renderers that implement [tw.Renditioning](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Renditioning), or configure the renderer's [tw.Settings](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Settings) directly via its [tw.Renderer.Config](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Renderer.Config) method. This function has no effect if no renderer is set.

Example migration:

	// Old (deprecated)
	table.Options(WithRendererSettings(tw.Settings{Separator: "|"}))
	// New (recommended)
	table.Options(WithRendition(tw.Rendition{Settings: tw.Settings{Separator: "|"}}))

Parameters:

  - settings: The [tw.Settings](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Settings) configuration to apply to the renderer.

Returns:

	An [Option] that updates the renderer's settings if a renderer is set.
	Logs a debug message if debugging is enabled and a renderer is present.

## WithRendition

```go
func WithRendition(rendition tw.Rendition) Option
```

WithRendition allows updating the active renderer's rendition configuration by merging the provided rendition. If the renderer does not implement tw.Renditioning, a warning is logged. Logs the change if debugging is enabled.

## WithRowAlignment

```go
func WithRowAlignment(align tw.Align) Option
```

WithRowAlignment sets the text alignment for row cells. Invalid alignments are ignored, and the change is logged if debugging is enabled.

## WithRowAlignmentConfig

```go
func WithRowAlignmentConfig(alignment tw.CellAlignment) Option
```

WithRowAlignmentConfig applies a row alignment configuration to the table. Logs the change if debugging is enabled.

## WithRowAutoFormat

```go
func WithRowAutoFormat(state tw.State) Option
```

WithRowAutoFormat enables or disables automatic formatting for row cells. Logs the change if debugging is enabled.

## WithRowAutoWrap

```go
func WithRowAutoWrap(wrap int) Option
```

WithRowAutoWrap sets the wrapping behavior for row cells. Invalid wrap modes are ignored, and the change is logged if debugging is enabled.

## WithRowCallbacks

```go
func WithRowCallbacks(callbacks tw.CellCallbacks) Option
```

WithRowCallbacks sets the callback configuration for row cells. Logs the change if debugging is enabled.

## WithRowConfig

```go
func WithRowConfig(config tw.CellConfig) Option
```

WithRowConfig applies a full row configuration to the table. Logs the change if debugging is enabled.

## WithRowFilter

```go
func WithRowFilter(filter tw.CellFilter) Option
```

WithRowFilter sets the filter configuration for row cells. Logs the change if debugging is enabled.

## WithRowMaxWidth

```go
func WithRowMaxWidth(maxWidth int) Option
```

WithRowMaxWidth sets the maximum content width for row cells. Negative values are ignored, and the change is logged if debugging is enabled.

## WithRowMergeMode

```go
func WithRowMergeMode(mergeMode int) Option
```

Deprecated: Use a ConfigBuilder with .Row().CellMerging().WithMode(...) instead. This option will be removed in a future version.

## WithRowPaddingPerColumn

```go
func WithRowPaddingPerColumn(padding []tw.Padding) Option
```

WithRowPaddingPerColumn sets per-column padding for row cells. Logs the change if debugging is enabled.

## WithStreaming

```go
func WithStreaming(c tw.StreamConfig) Option
```

WithStreaming applies a streaming configuration to the table by merging it with the existing configuration. Logs the change if debugging is enabled.

## WithStringer

```go
func WithStringer(stringer interface{}) Option
```

WithStringer sets a custom stringer function for converting row data and clears the stringer cache. Logs the change if debugging is enabled.

## WithStringerCache

```go
func WithStringerCache() Option
```

WithStringerCache enables the default LRU caching for the stringer function. It initializes the cache with a default capacity if one does not already exist.

## WithStringerCacheCustom

```go
func WithStringerCacheCustom(cache twcache.Cache[reflect.Type, reflect.Value]) Option
```

WithStringerCacheCustom enables caching for the stringer function using a specific implementation. Passing nil disables caching entirely.

## WithSymbols

```go
func WithSymbols(symbols tw.Symbols) Option
```

WithSymbols sets the symbols used for drawing table borders and separators. The symbols are applied to the table's renderer configuration, if a renderer is set. If no renderer is set (target.renderer is nil), this option has no effect. .

## WithTableMax

```go
func WithTableMax(width int) Option
```

WithTableMax sets the maximum width of the entire table in characters. Negative values are ignored, and the change is logged if debugging is enabled. The width constrains the table's rendering, potentially causing text wrapping or truncation based on the configuration's wrapping settings (e.g., tw.WrapTruncate). If debug logging is enabled via WithDebug(true), the applied width is logged.

Deprecated: Use WithMaxWidth instead, which provides the same functionality with a clearer name and consistent naming across the package. For example:

	tablewriter.NewTable(os.Stdout, tablewriter.WithMaxWidth(80))

## WithTrimLine

```go
func WithTrimLine(state tw.State) Option
```

WithTrimLine sets whether empty visual lines within a cell are trimmed. Logs the change if debugging is enabled.

## WithTrimSpace

```go
func WithTrimSpace(state tw.State) Option
```

WithTrimSpace sets whether leading and trailing spaces are automatically trimmed. Logs the change if debugging is enabled.

## WithTrimTab

```go
func WithTrimTab(state tw.State) Option
```

WithTrimTab sets whether leading and trailing tab characters are automatically trimmed. Logs the change if debugging is enabled.

## WithWidths

```go
func WithWidths(width tw.CellWidth) Option
```

WithWidths sets per-column widths for the table. Negative widths are removed, and the change is logged if debugging is enabled.

## AlignmentConfigBuilder

```go
type AlignmentConfigBuilder struct {
	// contains filtered or unexported fields
}
```

AlignmentConfigBuilder configures alignment settings

## Build

```go
func (a *AlignmentConfigBuilder) Build() *ConfigBuilder
```

Build returns the parent ConfigBuilder

## WithGlobal

```go
func (a *AlignmentConfigBuilder) WithGlobal(align tw.Align) *AlignmentConfigBuilder
```

WithGlobal sets global alignment

## WithPerColumn

```go
func (a *AlignmentConfigBuilder) WithPerColumn(alignments []tw.Align) *AlignmentConfigBuilder
```

WithPerColumn sets per-column alignments

## Behavior

```go
type Behavior tw.Behavior
```

Behavior is an alias for [tw.Behavior](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Behavior) to configure table behavior settings. This type is deprecated and will be removed in a future version.

Deprecated: Use [tw.Behavior](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Behavior) directly to configure settings such as auto-hiding empty columns, trimming spaces, or controlling header/footer visibility.

Example migration:

	// Old (deprecated)
	var b tablewriter.Behavior = tablewriter.Behavior{AutoHide: tw.On}
	// New (recommended)
	var b tw.Behavior = tw.Behavior{AutoHide: tw.On}

## BehaviorConfigBuilder

```go
type BehaviorConfigBuilder struct {
	// contains filtered or unexported fields
}
```

BehaviorConfigBuilder configures behavior settings

## Build

```go
func (bb *BehaviorConfigBuilder) Build() *ConfigBuilder
```

Build returns the parent ConfigBuilder

## WithAutoHeader

```go
func (bb *BehaviorConfigBuilder) WithAutoHeader(state tw.State) *BehaviorConfigBuilder
```

WithAutoHeader enables/disables automatic header extraction for structs in Bulk.

## WithAutoHide

```go
func (bb *BehaviorConfigBuilder) WithAutoHide(state tw.State) *BehaviorConfigBuilder
```

WithAutoHide enables/disables auto-hide

## WithCompactMerge

```go
func (bb *BehaviorConfigBuilder) WithCompactMerge(state tw.State) *BehaviorConfigBuilder
```

WithCompactMerge enables/disables compact width optimization for merged cells

## WithFooterHide

```go
func (bb *BehaviorConfigBuilder) WithFooterHide(state tw.State) *BehaviorConfigBuilder
```

WithFooterHide enables/disables footer visibility

## WithHeaderHide

```go
func (bb *BehaviorConfigBuilder) WithHeaderHide(state tw.State) *BehaviorConfigBuilder
```

WithHeaderHide enables/disables header visibility

## WithTrimSpace

```go
func (bb *BehaviorConfigBuilder) WithTrimSpace(state tw.State) *BehaviorConfigBuilder
```

WithTrimSpace enables/disables trim space

## WithTrimTab

```go
func (bb *BehaviorConfigBuilder) WithTrimTab(state tw.State) *BehaviorConfigBuilder
```

WithTrimTab enables/disables trim tab

## ColumnConfigBuilder

```go
type ColumnConfigBuilder struct {
	// contains filtered or unexported fields
}
```

ColumnConfigBuilder configures column-specific settings

## Build

```go
func (c *ColumnConfigBuilder) Build() *ConfigBuilder
```

Build returns the parent ConfigBuilder

## WithAlignment

```go
func (c *ColumnConfigBuilder) WithAlignment(align tw.Align) *ColumnConfigBuilder
```

WithAlignment sets alignment for the column

## WithMaxWidth

```go
func (c *ColumnConfigBuilder) WithMaxWidth(width int) *ColumnConfigBuilder
```

WithMaxWidth sets max width for the column

## Config

```go
type Config struct {
	MaxWidth int
	Header   tw.CellConfig
	Row      tw.CellConfig
	Footer   tw.CellConfig
	Debug    bool
	Stream   tw.StreamConfig
	Behavior tw.Behavior
	Widths   tw.CellWidth
	Counter  tw.Counter
}
```

Config represents the table configuration

- `MaxWidth: int`: 
- `Header: tw.CellConfig`: 
- `Row: tw.CellConfig`: 
- `Footer: tw.CellConfig`: 
- `Debug: bool`: 
- `Stream: tw.StreamConfig`: 
- `Behavior: tw.Behavior`: 
- `Widths: tw.CellWidth`: 
- `Counter: tw.Counter`: 

## ConfigBuilder

```go
type ConfigBuilder struct {
	// contains filtered or unexported fields
}
```

ConfigBuilder provides a fluent interface for building Config

## Behavior

```go
func (b *ConfigBuilder) Behavior() *BehaviorConfigBuilder
```

Behavior returns a BehaviorConfigBuilder for behavior configuration

## Build

```go
func (b *ConfigBuilder) Build() Config
```

Build returns the built Config

## Footer

```go
func (b *ConfigBuilder) Footer() *FooterConfigBuilder
```

Footer returns a FooterConfigBuilder for footer configuration

## ForColumn

```go
func (b *ConfigBuilder) ForColumn(col int) *ColumnConfigBuilder
```

ForColumn returns a ColumnConfigBuilder for column-specific configuration

## Header

```go
func (b *ConfigBuilder) Header() *HeaderConfigBuilder
```

Header returns a HeaderConfigBuilder for header configuration

## Row

```go
func (b *ConfigBuilder) Row() *RowConfigBuilder
```

Row returns a RowConfigBuilder for row configuration

## WithAutoHide

```go
func (b *ConfigBuilder) WithAutoHide(state tw.State) *ConfigBuilder
```

WithAutoHide enables or disables automatic hiding of empty columns (ignored in streaming mode).

## WithDebug

```go
func (b *ConfigBuilder) WithDebug(debug bool) *ConfigBuilder
```

WithDebug enables/disables debug logging

## WithFooterAlignment

```go
func (b *ConfigBuilder) WithFooterAlignment(align tw.Align) *ConfigBuilder
```

WithFooterAlignment sets the text alignment for all footer cells. Invalid alignments are ignored.

## WithFooterAutoFormat

```go
func (b *ConfigBuilder) WithFooterAutoFormat(autoFormat tw.State) *ConfigBuilder
```

WithFooterAutoFormat enables or disables automatic formatting (e.g., title case) for footer cells.

## WithFooterAutoWrap

```go
func (b *ConfigBuilder) WithFooterAutoWrap(autoWrap int) *ConfigBuilder
```

WithFooterAutoWrap sets the wrapping behavior for footer cells (e.g., truncate, normal, break). Invalid wrap modes are ignored.

## WithFooterGlobalPadding

```go
func (b *ConfigBuilder) WithFooterGlobalPadding(padding tw.Padding) *ConfigBuilder
```

WithFooterGlobalPadding sets the global padding for all footer cells.

## WithFooterMaxWidth

```go
func (b *ConfigBuilder) WithFooterMaxWidth(maxWidth int) *ConfigBuilder
```

WithFooterMaxWidth sets the maximum content width for footer cells. Negative values are ignored.

## WithFooterMergeMode

```go
func (b *ConfigBuilder) WithFooterMergeMode(mergeMode int) *ConfigBuilder
```

Deprecated: Use .Footer().CellMerging().WithMode(...) instead. This method will be removed in a future version.

## WithHeaderAlignment

```go
func (b *ConfigBuilder) WithHeaderAlignment(align tw.Align) *ConfigBuilder
```

WithHeaderAlignment sets the text alignment for all header cells. Invalid alignments are ignored.

## WithHeaderAutoFormat

```go
func (b *ConfigBuilder) WithHeaderAutoFormat(autoFormat tw.State) *ConfigBuilder
```

WithHeaderAutoFormat enables or disables automatic formatting (e.g., title case) for header cells.

## WithHeaderAutoWrap

```go
func (b *ConfigBuilder) WithHeaderAutoWrap(autoWrap int) *ConfigBuilder
```

WithHeaderAutoWrap sets the wrapping behavior for header cells (e.g., truncate, normal). Invalid wrap modes are ignored.

## WithHeaderGlobalPadding

```go
func (b *ConfigBuilder) WithHeaderGlobalPadding(padding tw.Padding) *ConfigBuilder
```

WithHeaderGlobalPadding sets the global padding for all header cells.

## WithHeaderMaxWidth

```go
func (b *ConfigBuilder) WithHeaderMaxWidth(maxWidth int) *ConfigBuilder
```

WithHeaderMaxWidth sets the maximum content width for header cells. Negative values are ignored.

## WithHeaderMergeMode

```go
func (b *ConfigBuilder) WithHeaderMergeMode(mergeMode int) *ConfigBuilder
```

Deprecated: Use .Header().CellMerging().WithMode(...) instead. This method will be removed in a future version.

## WithMaxWidth

```go
func (b *ConfigBuilder) WithMaxWidth(width int) *ConfigBuilder
```

WithMaxWidth sets the maximum width for the entire table (0 means unlimited). Negative values are treated as 0.

## WithRowAlignment

```go
func (b *ConfigBuilder) WithRowAlignment(align tw.Align) *ConfigBuilder
```

WithRowAlignment sets the text alignment for all row cells. Invalid alignments are ignored.

## WithRowAutoFormat

```go
func (b *ConfigBuilder) WithRowAutoFormat(autoFormat tw.State) *ConfigBuilder
```

WithRowAutoFormat enables or disables automatic formatting for row cells.

## WithRowAutoWrap

```go
func (b *ConfigBuilder) WithRowAutoWrap(autoWrap int) *ConfigBuilder
```

WithRowAutoWrap sets the wrapping behavior for row cells (e.g., truncate, normal). Invalid wrap modes are ignored.

## WithRowGlobalPadding

```go
func (b *ConfigBuilder) WithRowGlobalPadding(padding tw.Padding) *ConfigBuilder
```

WithRowGlobalPadding sets the global padding for all row cells.

## WithRowMaxWidth

```go
func (b *ConfigBuilder) WithRowMaxWidth(maxWidth int) *ConfigBuilder
```

WithRowMaxWidth sets the maximum content width for row cells. Negative values are ignored.

## WithRowMergeMode

```go
func (b *ConfigBuilder) WithRowMergeMode(mergeMode int) *ConfigBuilder
```

Deprecated: Use .Row().CellMerging().WithMode(...) instead. This method will be removed in a future version.

## WithTrimSpace

```go
func (b *ConfigBuilder) WithTrimSpace(state tw.State) *ConfigBuilder
```

WithTrimSpace enables or disables automatic trimming of leading/trailing spaces. Ignored in streaming mode.

## WithTrimTab

```go
func (b *ConfigBuilder) WithTrimTab(state tw.State) *ConfigBuilder
```

WithTrimTab enables or disables automatic trimming of leading/trailing tabs. Useful for preserving indentation in code blocks while trimming other whitespace.

## FooterCallbacksBuilder

```go
type FooterCallbacksBuilder struct {
	// contains filtered or unexported fields
}
```

FooterCallbacksBuilder configures footer callbacks

## AddColumnCallback

```go
func (fc *FooterCallbacksBuilder) AddColumnCallback(callback func()) *FooterCallbacksBuilder
```

AddColumnCallback adds a callback function for a specific column in the footer

## Build

```go
func (fc *FooterCallbacksBuilder) Build() *FooterConfigBuilder
```

Build returns the parent FooterConfigBuilder

## WithGlobal

```go
func (fc *FooterCallbacksBuilder) WithGlobal(callback func()) *FooterCallbacksBuilder
```

WithGlobal sets the global callback function for the footer

## WithPerColumn

```go
func (fc *FooterCallbacksBuilder) WithPerColumn(callbacks []func()) *FooterCallbacksBuilder
```

WithPerColumn sets per-column callback functions for the footer

## FooterConfigBuilder

```go
type FooterConfigBuilder struct {
	// contains filtered or unexported fields
}
```

FooterConfigBuilder configures footer settings

## Alignment

```go
func (f *FooterConfigBuilder) Alignment() *AlignmentConfigBuilder
```

Alignment returns an AlignmentConfigBuilder for footer alignment

## Build

```go
func (f *FooterConfigBuilder) Build() *ConfigBuilder
```

Build returns the parent ConfigBuilder

## Callbacks

```go
func (f *FooterConfigBuilder) Callbacks() *FooterCallbacksBuilder
```

Callbacks returns a FooterCallbacksBuilder for footer callbacks

## Filter

```go
func (f *FooterConfigBuilder) Filter() *FooterFilterBuilder
```

Filter returns a FooterFilterBuilder for footer filtering

## Formatting

```go
func (f *FooterConfigBuilder) Formatting() *FooterFormattingBuilder
```

Formatting returns a FooterFormattingBuilder for footer formatting

## Merging

```go
func (f *FooterConfigBuilder) Merging() *FooterMergingBuilder
```

Merging returns a FooterMergingBuilder for configuring cell merging.

## Padding

```go
func (f *FooterConfigBuilder) Padding() *FooterPaddingBuilder
```

Padding returns a FooterPaddingBuilder for footer padding

## FooterFilterBuilder

```go
type FooterFilterBuilder struct {
	// contains filtered or unexported fields
}
```

FooterFilterBuilder configures footer filtering

## AddColumnFilter

```go
func (ff *FooterFilterBuilder) AddColumnFilter(filter func(string) string) *FooterFilterBuilder
```

AddColumnFilter adds a filter function for a specific column in the footer

## Build

```go
func (ff *FooterFilterBuilder) Build() *FooterConfigBuilder
```

Build returns the parent FooterConfigBuilder

## WithGlobal

```go
func (ff *FooterFilterBuilder) WithGlobal(filter func([]string) []string) *FooterFilterBuilder
```

WithGlobal sets the global filter function for the footer

## WithPerColumn

```go
func (ff *FooterFilterBuilder) WithPerColumn(filters []func(string) string) *FooterFilterBuilder
```

WithPerColumn sets per-column filter functions for the footer

## FooterFormattingBuilder

```go
type FooterFormattingBuilder struct {
	// contains filtered or unexported fields
}
```

FooterFormattingBuilder configures footer formatting

## Build

```go
func (ff *FooterFormattingBuilder) Build() *FooterConfigBuilder
```

Build returns the parent FooterConfigBuilder

## WithAlignment

```go
func (ff *FooterFormattingBuilder) WithAlignment(align tw.Align) *FooterFormattingBuilder
```

WithAlignment sets the text alignment for footer cells within the formatting configuration. This method is deprecated and will be removed in the next version.

Deprecated: Use [FooterConfigBuilder.Alignment](#method-FooterConfigBuilder-Alignment) with [AlignmentConfigBuilder.WithGlobal](#method-AlignmentConfigBuilder-WithGlobal) or [AlignmentConfigBuilder.WithPerColumn](#method-AlignmentConfigBuilder-WithPerColumn) to configure footer alignments. Alternatively, apply a complete [tw.CellAlignment](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#CellAlignment) configuration using [WithFooterAlignmentConfig](#func-WithFooterAlignmentConfig).

Example migration:

	// Old (deprecated)
	builder.Footer().Formatting().WithAlignment(tw.AlignRight)
	// New (recommended)
	builder.Footer().Alignment().WithGlobal(tw.AlignRight)
	// Or
	table.Options(WithFooterAlignmentConfig(tw.CellAlignment{Global: tw.AlignRight}))

Parameters:

  - align: The [tw.Align](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Align) value to set for footer cells. Valid values are [tw.AlignLeft](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignLeft), [tw.AlignRight](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignRight), [tw.AlignCenter](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignCenter), and [tw.AlignNone](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignNone). Invalid alignments are ignored.

Returns:

	The [FooterFormattingBuilder] instance for method chaining.

## WithAutoFormat

```go
func (ff *FooterFormattingBuilder) WithAutoFormat(autoFormat tw.State) *FooterFormattingBuilder
```

WithAutoFormat enables/disables auto formatting

## WithAutoWrap

```go
func (ff *FooterFormattingBuilder) WithAutoWrap(autoWrap int) *FooterFormattingBuilder
```

WithAutoWrap sets auto wrap mode

## WithMergeMode

```go
func (ff *FooterFormattingBuilder) WithMergeMode(mergeMode int) *FooterFormattingBuilder
```

Deprecated: Use .CellMerging().WithMode(...) instead. This method will be removed in a future version.

## FooterMergingBuilder

```go
type FooterMergingBuilder struct {
	// contains filtered or unexported fields
}
```

FooterMergingBuilder configures footer cell merging

## Build

```go
func (fm *FooterMergingBuilder) Build() *FooterConfigBuilder
```

Build returns the parent FooterConfigBuilder.

## ByColumnIndex

```go
func (fm *FooterMergingBuilder) ByColumnIndex(indices []int) *FooterMergingBuilder
```

ByColumnIndex sets specific columns to be merged by their index. If not called, merging applies to all columns.

## WithMode

```go
func (fm *FooterMergingBuilder) WithMode(mode int) *FooterMergingBuilder
```

WithMode sets the merge mode (e.g., tw.MergeHorizontal).

## FooterPaddingBuilder

```go
type FooterPaddingBuilder struct {
	// contains filtered or unexported fields
}
```

FooterPaddingBuilder configures footer padding

## AddColumnPadding

```go
func (fp *FooterPaddingBuilder) AddColumnPadding(padding tw.Padding) *FooterPaddingBuilder
```

AddColumnPadding adds padding for a specific column in the footer

## Build

```go
func (fp *FooterPaddingBuilder) Build() *FooterConfigBuilder
```

Build returns the parent FooterConfigBuilder

## WithGlobal

```go
func (fp *FooterPaddingBuilder) WithGlobal(padding tw.Padding) *FooterPaddingBuilder
```

WithGlobal sets global padding

## WithPerColumn

```go
func (fp *FooterPaddingBuilder) WithPerColumn(padding []tw.Padding) *FooterPaddingBuilder
```

WithPerColumn sets per-column padding

## HeaderCallbacksBuilder

```go
type HeaderCallbacksBuilder struct {
	// contains filtered or unexported fields
}
```

HeaderCallbacksBuilder configures header callbacks

## AddColumnCallback

```go
func (hc *HeaderCallbacksBuilder) AddColumnCallback(callback func()) *HeaderCallbacksBuilder
```

AddColumnCallback adds a callback function for a specific column in the header

## Build

```go
func (hc *HeaderCallbacksBuilder) Build() *HeaderConfigBuilder
```

Build returns the parent HeaderConfigBuilder

## WithGlobal

```go
func (hc *HeaderCallbacksBuilder) WithGlobal(callback func()) *HeaderCallbacksBuilder
```

WithGlobal sets the global callback function for the header

## WithPerColumn

```go
func (hc *HeaderCallbacksBuilder) WithPerColumn(callbacks []func()) *HeaderCallbacksBuilder
```

WithPerColumn sets per-column callback functions for the header

## HeaderConfigBuilder

```go
type HeaderConfigBuilder struct {
	// contains filtered or unexported fields
}
```

HeaderConfigBuilder configures header settings

## Alignment

```go
func (h *HeaderConfigBuilder) Alignment() *AlignmentConfigBuilder
```

Alignment returns an AlignmentConfigBuilder for header alignment

## Build

```go
func (h *HeaderConfigBuilder) Build() *ConfigBuilder
```

Build returns the parent ConfigBuilder

## Callbacks

```go
func (h *HeaderConfigBuilder) Callbacks() *HeaderCallbacksBuilder
```

Callbacks returns a HeaderCallbacksBuilder for header callbacks

## Filter

```go
func (h *HeaderConfigBuilder) Filter() *HeaderFilterBuilder
```

Filter returns a HeaderFilterBuilder for header filtering

## Formatting

```go
func (h *HeaderConfigBuilder) Formatting() *HeaderFormattingBuilder
```

Formatting returns a HeaderFormattingBuilder for header formatting

## Merging

```go
func (h *HeaderConfigBuilder) Merging() *HeaderMergingBuilder
```

Merging returns a HeaderMergingBuilder for configuring cell merging.

## Padding

```go
func (h *HeaderConfigBuilder) Padding() *HeaderPaddingBuilder
```

Padding returns a HeaderPaddingBuilder for header padding

## HeaderFilterBuilder

```go
type HeaderFilterBuilder struct {
	// contains filtered or unexported fields
}
```

HeaderFilterBuilder configures header filtering

## AddColumnFilter

```go
func (hf *HeaderFilterBuilder) AddColumnFilter(filter func(string) string) *HeaderFilterBuilder
```

AddColumnFilter adds a filter function for a specific column in the header

## Build

```go
func (hf *HeaderFilterBuilder) Build() *HeaderConfigBuilder
```

Build returns the parent HeaderConfigBuilder

## WithGlobal

```go
func (hf *HeaderFilterBuilder) WithGlobal(filter func([]string) []string) *HeaderFilterBuilder
```

WithGlobal sets the global filter function for the header

## WithPerColumn

```go
func (hf *HeaderFilterBuilder) WithPerColumn(filters []func(string) string) *HeaderFilterBuilder
```

WithPerColumn sets per-column filter functions for the header

## HeaderFormattingBuilder

```go
type HeaderFormattingBuilder struct {
	// contains filtered or unexported fields
}
```

HeaderFormattingBuilder configures header formatting

## Build

```go
func (hf *HeaderFormattingBuilder) Build() *HeaderConfigBuilder
```

Build returns the parent HeaderConfigBuilder

## WithAlignment

```go
func (hf *HeaderFormattingBuilder) WithAlignment(align tw.Align) *HeaderFormattingBuilder
```

WithAlignment sets the text alignment for header cells within the formatting configuration. This method is deprecated and will be removed in the next version.

Deprecated: Use [HeaderConfigBuilder.Alignment](#method-HeaderConfigBuilder-Alignment) with [AlignmentConfigBuilder.WithGlobal](#method-AlignmentConfigBuilder-WithGlobal) or [AlignmentConfigBuilder.WithPerColumn](#method-AlignmentConfigBuilder-WithPerColumn) to configure header alignments. Alternatively, apply a complete [tw.CellAlignment](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#CellAlignment) configuration using [WithHeaderAlignmentConfig](#func-WithHeaderAlignmentConfig).

Example migration:

	// Old (deprecated)
	builder.Header().Formatting().WithAlignment(tw.AlignCenter)
	// New (recommended)
	builder.Header().Alignment().WithGlobal(tw.AlignCenter)
	// Or
	table.Options(WithHeaderAlignmentConfig(tw.CellAlignment{Global: tw.AlignCenter}))

Parameters:

  - align: The [tw.Align](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Align) value to set for header cells. Valid values are [tw.AlignLeft](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignLeft), [tw.AlignRight](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignRight), [tw.AlignCenter](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignCenter), and [tw.AlignNone](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignNone). Invalid alignments are ignored.

Returns:

	The [HeaderFormattingBuilder] instance for method chaining.

## WithAutoFormat

```go
func (hf *HeaderFormattingBuilder) WithAutoFormat(autoFormat tw.State) *HeaderFormattingBuilder
```

WithAutoFormat enables/disables auto formatting

## WithAutoWrap

```go
func (hf *HeaderFormattingBuilder) WithAutoWrap(autoWrap int) *HeaderFormattingBuilder
```

WithAutoWrap sets auto wrap mode

## WithMergeMode

```go
func (hf *HeaderFormattingBuilder) WithMergeMode(mergeMode int) *HeaderFormattingBuilder
```

Deprecated: Use .CellMerging().WithMode(...) instead. This method will be removed in a future version.

## HeaderMergingBuilder

```go
type HeaderMergingBuilder struct {
	// contains filtered or unexported fields
}
```

HeaderMergingBuilder configures header cell merging

## Build

```go
func (hm *HeaderMergingBuilder) Build() *HeaderConfigBuilder
```

Build returns the parent HeaderConfigBuilder.

## ByColumnIndex

```go
func (hm *HeaderMergingBuilder) ByColumnIndex(indices []int) *HeaderMergingBuilder
```

ByColumnIndex sets specific columns to be merged by their index. If not called, merging applies to all columns.

## WithMode

```go
func (hm *HeaderMergingBuilder) WithMode(mode int) *HeaderMergingBuilder
```

WithMode sets the merge mode (e.g., tw.MergeHorizontal).

## HeaderPaddingBuilder

```go
type HeaderPaddingBuilder struct {
	// contains filtered or unexported fields
}
```

HeaderPaddingBuilder configures header padding

## AddColumnPadding

```go
func (hp *HeaderPaddingBuilder) AddColumnPadding(padding tw.Padding) *HeaderPaddingBuilder
```

AddColumnPadding adds padding for a specific column in the header

## Build

```go
func (hp *HeaderPaddingBuilder) Build() *HeaderConfigBuilder
```

Build returns the parent HeaderConfigBuilder

## WithGlobal

```go
func (hp *HeaderPaddingBuilder) WithGlobal(padding tw.Padding) *HeaderPaddingBuilder
```

WithGlobal sets global padding

## WithPerColumn

```go
func (hp *HeaderPaddingBuilder) WithPerColumn(padding []tw.Padding) *HeaderPaddingBuilder
```

WithPerColumn sets per-column padding

## Option

```go
type Option func(target *Table)
```

Option defines a function type for configuring a Table instance.

## RowCallbacksBuilder

```go
type RowCallbacksBuilder struct {
	// contains filtered or unexported fields
}
```

RowCallbacksBuilder configures row callbacks

## AddColumnCallback

```go
func (rc *RowCallbacksBuilder) AddColumnCallback(callback func()) *RowCallbacksBuilder
```

AddColumnCallback adds a callback function for a specific column in the rows

## Build

```go
func (rc *RowCallbacksBuilder) Build() *RowConfigBuilder
```

Build returns the parent RowConfigBuilder

## WithGlobal

```go
func (rc *RowCallbacksBuilder) WithGlobal(callback func()) *RowCallbacksBuilder
```

WithGlobal sets the global callback function for the rows

## WithPerColumn

```go
func (rc *RowCallbacksBuilder) WithPerColumn(callbacks []func()) *RowCallbacksBuilder
```

WithPerColumn sets per-column callback functions for the rows

## RowConfigBuilder

```go
type RowConfigBuilder struct {
	// contains filtered or unexported fields
}
```

RowConfigBuilder configures row settings

## Alignment

```go
func (r *RowConfigBuilder) Alignment() *AlignmentConfigBuilder
```

Alignment returns an AlignmentConfigBuilder for row alignment

## Build

```go
func (r *RowConfigBuilder) Build() *ConfigBuilder
```

Build returns the parent ConfigBuilder

## Callbacks

```go
func (r *RowConfigBuilder) Callbacks() *RowCallbacksBuilder
```

Callbacks returns a RowCallbacksBuilder for row callbacks

## Filter

```go
func (r *RowConfigBuilder) Filter() *RowFilterBuilder
```

Filter returns a RowFilterBuilder for row filtering

## Formatting

```go
func (r *RowConfigBuilder) Formatting() *RowFormattingBuilder
```

Formatting returns a RowFormattingBuilder for row formatting

## Merging

```go
func (r *RowConfigBuilder) Merging() *RowMergingBuilder
```

Merging returns a RowMergingBuilder for configuring cell merging.

## Padding

```go
func (r *RowConfigBuilder) Padding() *RowPaddingBuilder
```

Padding returns a RowPaddingBuilder for row padding

## RowFilterBuilder

```go
type RowFilterBuilder struct {
	// contains filtered or unexported fields
}
```

RowFilterBuilder configures row filtering

## AddColumnFilter

```go
func (rf *RowFilterBuilder) AddColumnFilter(filter func(string) string) *RowFilterBuilder
```

AddColumnFilter adds a filter function for a specific column in the rows

## Build

```go
func (rf *RowFilterBuilder) Build() *RowConfigBuilder
```

Build returns the parent RowConfigBuilder

## WithGlobal

```go
func (rf *RowFilterBuilder) WithGlobal(filter func([]string) []string) *RowFilterBuilder
```

WithGlobal sets the global filter function for the rows

## WithPerColumn

```go
func (rf *RowFilterBuilder) WithPerColumn(filters []func(string) string) *RowFilterBuilder
```

WithPerColumn sets per-column filter functions for the rows

## RowFormattingBuilder

```go
type RowFormattingBuilder struct {
	// contains filtered or unexported fields
}
```

RowFormattingBuilder configures row formatting

## Build

```go
func (rf *RowFormattingBuilder) Build() *RowConfigBuilder
```

Build returns the parent RowConfigBuilder

## WithAlignment

```go
func (rf *RowFormattingBuilder) WithAlignment(align tw.Align) *RowFormattingBuilder
```

WithAlignment sets the text alignment for row cells within the formatting configuration. This method is deprecated and will be removed in the next version.

Deprecated: Use [RowConfigBuilder.Alignment](#method-RowConfigBuilder-Alignment) with [AlignmentConfigBuilder.WithGlobal](#method-AlignmentConfigBuilder-WithGlobal) or [AlignmentConfigBuilder.WithPerColumn](#method-AlignmentConfigBuilder-WithPerColumn) to configure row alignments. Alternatively, apply a complete [tw.CellAlignment](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#CellAlignment) configuration using [WithRowAlignmentConfig](#func-WithRowAlignmentConfig).

Example migration:

	// Old (deprecated)
	builder.Row().Formatting().WithAlignment(tw.AlignLeft)
	// New (recommended)
	builder.Row().Alignment().WithGlobal(tw.AlignLeft)
	// Or
	table.Options(WithRowAlignmentConfig(tw.CellAlignment{Global: tw.AlignLeft}))

Parameters:

  - align: The [tw.Align](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Align) value to set for row cells. Valid values are [tw.AlignLeft](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignLeft), [tw.AlignRight](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignRight), [tw.AlignCenter](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignCenter), and [tw.AlignNone](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#AlignNone). Invalid alignments are ignored.

Returns:

	The [RowFormattingBuilder] instance for method chaining.

## WithAutoFormat

```go
func (rf *RowFormattingBuilder) WithAutoFormat(autoFormat tw.State) *RowFormattingBuilder
```

WithAutoFormat enables/disables auto formatting

## WithAutoWrap

```go
func (rf *RowFormattingBuilder) WithAutoWrap(autoWrap int) *RowFormattingBuilder
```

WithAutoWrap sets auto wrap mode

## WithMergeMode

```go
func (rf *RowFormattingBuilder) WithMergeMode(mergeMode int) *RowFormattingBuilder
```

Deprecated: Use .CellMerging().WithMode(...) instead. This method will be removed in a future version.

## RowMergingBuilder

```go
type RowMergingBuilder struct {
	// contains filtered or unexported fields
}
```

RowMergingBuilder configures row cell merging

## Build

```go
func (rm *RowMergingBuilder) Build() *RowConfigBuilder
```

Build returns the parent RowConfigBuilder.

## ByColumnIndex

```go
func (rm *RowMergingBuilder) ByColumnIndex(indices []int) *RowMergingBuilder
```

ByColumnIndex sets specific columns to be merged by their index. If not called, merging applies to all columns.

## WithMode

```go
func (rm *RowMergingBuilder) WithMode(mode int) *RowMergingBuilder
```

WithMode sets the merge mode (e.g., tw.MergeVertical, tw.MergeHierarchical).

## RowPaddingBuilder

```go
type RowPaddingBuilder struct {
	// contains filtered or unexported fields
}
```

RowPaddingBuilder configures row padding

## AddColumnPadding

```go
func (rp *RowPaddingBuilder) AddColumnPadding(padding tw.Padding) *RowPaddingBuilder
```

AddColumnPadding adds padding for a specific column in the rows

## Build

```go
func (rp *RowPaddingBuilder) Build() *RowConfigBuilder
```

Build returns the parent RowConfigBuilder

## WithGlobal

```go
func (rp *RowPaddingBuilder) WithGlobal(padding tw.Padding) *RowPaddingBuilder
```

WithGlobal sets global padding

## WithPerColumn

```go
func (rp *RowPaddingBuilder) WithPerColumn(padding []tw.Padding) *RowPaddingBuilder
```

WithPerColumn sets per-column padding

## Settings

```go
type Settings tw.Settings
```

Settings is an alias for [tw.Settings](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Settings) to configure renderer settings. This type is deprecated and will be removed in a future version.

Deprecated: Use [tw.Settings](https://pkg.go.dev/github.com/olekukonko/tablewriter/tw#Settings) directly to configure renderer settings, such as separators and line styles.

Example migration:

	// Old (deprecated)
	var s tablewriter.Settings = tablewriter.Settings{Separator: "|"}
	// New (recommended)
	var s tw.Settings = tw.Settings{Separator: "|"}

## Table

```go
type Table struct {
	// contains filtered or unexported fields
}
```

Table represents a table instance with content and rendering capabilities.

## Append

```go
func (t *Table) Append(rows ...interface{}) error
```

Append adds data to the current row being built for the table. This method always contributes to a single logical row in the table. To add multiple distinct rows, call Append multiple times (once for each row's data) or use the Bulk() method if providing a slice where each element is a row.

## Bulk

```go
func (t *Table) Bulk(rows interface{}) error
```

Bulk adds multiple rows from a slice to the table. If Behavior.AutoHeader is enabled, no headers set, and rows is a slice of structs, automatically extracts/sets headers from the first struct.

## Caption

```go
func (t *Table) Caption(caption tw.Caption) *Table
```

Caption sets the table caption (legacy method). Defaults to BottomCenter alignment, wrapping to table width. Use SetCaptionOptions for more control.

## Close

```go
func (t *Table) Close() error
```

Close finalizes the table stream. It requires the stream to be started (by calling NewStreamTable). It calls the renderer's Close method to render final elements (like the bottom border) and close the stream.

## Config

```go
func (t *Table) Config() Config
```

Config returns the current table configuration. No parameters are required. Returns the Config struct with current settings.

## Configure

```go
func (t *Table) Configure(fn func(cfg *Config)) *Table
```

Configure updates the table's configuration using a provided function. Parameter fn is a function that modifies the Config struct. Returns the Table instance for method chaining.

## Counters

```go
func (t *Table) Counters() []tw.Counter
```

Counters returns the slice of all active counter instances. This is useful when multiple counters are enabled. It must be called \*after\* Render().

## Debug

```go
func (t *Table) Debug() *bytes.Buffer
```

Debug retrieves the accumulated debug trace logs. No parameters are required. Returns a slice of debug messages including renderer logs.

## Footer

```go
func (t *Table) Footer(elements ...any)
```

Footer sets the table's footer content, padding to match column count. Parameter footers is a slice of strings for footer content. No return value. Footer sets the table's footer content. Parameter footers is a slice of strings for footer content. In streaming mode, this processes and stores the footer for rendering by Close().

## Header

```go
func (t *Table) Header(elements ...any)
```

Header sets the table's header content, padding to match column count. Parameter elements is a slice of strings for header content. No return value. In streaming mode, this processes and renders the header immediately.

## Lines

```go
func (t *Table) Lines() int
```

Lines returns the total number of lines rendered. This method is only effective if the WithLineCounter() option was used during table initialization and must be called \*after\* Render(). It actively searches for the default tw.LineCounter among all active counters. It returns -1 if the line counter was not enabled.

## Logger

```go
func (t *Table) Logger() *ll.Logger
```

Logger retrieves the table's logger instance. No parameters are required. Returns the ll.Logger instance used for debug tracing.

## Options

```go
func (t *Table) Options(opts ...Option) *Table
```

Options updates the table's Options using a provided function. Parameter opts is a function that modifies the Table struct. Returns the Table instance for method chaining.

## Render

```go
func (t *Table) Render() error
```

Render triggers the table rendering process to the configured writer. No parameters are required. Returns an error if rendering fails.

## Renderer

```go
func (t *Table) Renderer() tw.Renderer
```

Renderer retrieves the current renderer instance used by the table. No parameters are required. Returns the tw.Renderer interface instance.

## Reset

```go
func (t *Table) Reset()
```

Reset clears all data (headers, rows, footers, caption) and rendering state from the table, allowing the Table instance to be reused for a new table with the same configuration and writer. It does NOT reset the configuration itself (set by NewTable options or Configure) or the underlying io.Writer.

## Start

```go
func (t *Table) Start() error
```

Start initializes the table stream. In this streaming model, renderer.Start() is primarily called in NewStreamTable. This method serves as a safeguard or point for adding pre-rendering logic. Start initializes the table stream. It is the entry point for streaming mode. Requires t.config.Stream.Enable to be true. Returns an error if streaming is disabled or the renderer does not support streaming, or if called multiple times on the same stream.

## Trimmer

```go
func (t *Table) Trimmer(str string) string
```

Trimmer trims whitespace from a string based on the Table’s configuration. It conditionally applies trimming based on TrimSpace and TrimTab settings.

Behavior Matrix: - TrimSpace=On, TrimTab=On:   Uses strings.TrimSpace (removes all Unicode space including \\t). - TrimSpace=On, TrimTab=Off:  Removes spaces/newlines but PRESERVES tabs. - TrimSpace=Off, TrimTab=On:  Removes only tabs. - TrimSpace=Off, TrimTab=Off: Returns string unchanged.

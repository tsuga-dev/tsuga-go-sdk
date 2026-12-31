# InputGraphVisualizationGeomap

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Displays a world map, flat or as a globe. The map does not show data yet. | 
**Source** | **string** | Telemetry source queried by this aggregation: &#x60;logs&#x60;, &#x60;metrics&#x60;, &#x60;traces&#x60;, or &#x60;rum&#x60;. | 
**Queries** | [**[]InputAggregationQuery**](InputAggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. For dataSource \&quot;metrics\&quot;, each aggregate&#39;s &#x60;field&#x60; is the metric name, not an attribute; to count distinct values of an attribute use unique-count with field \&quot;&lt;metricName&gt;.context.&lt;attribute&gt;\&quot; (e.g. \&quot;system.cpu.utilization.context.host.name\&quot;). | 
**Formula** | Pointer to **string** | Formula referencing query outputs, such as &#x60;q1 + q2&#x60;, to compute derived results. Defaults to &#x60;q1&#x60;. Formulas may reference only submitted queries (&#x60;q1&#x60; through &#x60;qN&#x60;); undefined query references return 400. Only &#x60;+&#x60;, &#x60;-&#x60;, &#x60;*&#x60;, &#x60;/&#x60; and parentheses over query references and numbers are supported, with no functions such as &#x60;max()&#x60;. | [optional] 
**Aliases** | Pointer to [**InputGraphVisualizationTimeseriesPromqlAliases**](InputGraphVisualizationTimeseriesPromqlAliases.md) |  | [optional] 
**VisibleSeries** | Pointer to **[]bool** | Flags indicating whether each query or formula series is visible | [optional] 
**GroupBy** | Pointer to [**[]InputAggregationGroupBy**](InputAggregationGroupBy.md) | Nested grouping levels applied to aggregation results, outermost first (e.g. group by service, then by level within each service). Each level splits results further, so the response contains one result per unique combination of group values instead of one aggregated total. Defaults to an empty array (one ungrouped result) when omitted. | [optional] 
**Palette** | Pointer to **string** | Color palette of the sequential color scale | [optional] 
**LegendMode** | Pointer to **string** | What the widget shows beside the map: &#x60;table&#x60; shows the color legend and a table ranking the places by value, &#x60;legend-only&#x60; shows the color legend only, and &#x60;no-legend&#x60; shows neither. | [optional] 
**Location** | Pointer to **string** | &#x60;country&#x60; colors each country, from &#x60;geo.country.iso_code&#x60;. &#x60;coordinates&#x60; places each location, from &#x60;geo.location.lat&#x60; and &#x60;geo.location.lon&#x60;. Defaults to &#x60;country&#x60;. | [optional] 
**Projection** | Pointer to **string** | Draws the countries on a flat map or on a globe. Defaults to &#x60;flat&#x60;. | [optional] 
**InitialView** | Pointer to **string** | Area the map opens on: the whole world, the area of the data, or a continent. Defaults to &#x60;world&#x60;. | [optional] 
**ColorMode** | Pointer to **string** | &#x60;sequential&#x60; colors the countries along &#x60;palette&#x60;, from the lowest value to the highest. &#x60;diverging&#x60; colors them by &#x60;colorThresholds&#x60;. Defaults to &#x60;sequential&#x60;. | [optional] 
**ColorThresholds** | Pointer to [**[]InputGeomapColorThreshold**](InputGeomapColorThreshold.md) | Color bands of the diverging color scale, in any order | [optional] 
**ShouldShowCountryNames** | Pointer to **bool** | Shows the country names on the map. Defaults to true. | [optional] 
**ShouldShowGrid** | Pointer to **bool** | Shows the graticule and the poles. Defaults to false. | [optional] 
**HasInfiniteScroll** | Pointer to **bool** | Repeats the flat map horizontally, so it scrolls without end. Ignored on the globe. Defaults to false. | [optional] 

## Methods

### NewInputGraphVisualizationGeomap

`func NewInputGraphVisualizationGeomap(type_ string, source string, queries []InputAggregationQuery, ) *InputGraphVisualizationGeomap`

NewInputGraphVisualizationGeomap instantiates a new InputGraphVisualizationGeomap object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInputGraphVisualizationGeomapWithDefaults

`func NewInputGraphVisualizationGeomapWithDefaults() *InputGraphVisualizationGeomap`

NewInputGraphVisualizationGeomapWithDefaults instantiates a new InputGraphVisualizationGeomap object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *InputGraphVisualizationGeomap) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InputGraphVisualizationGeomap) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InputGraphVisualizationGeomap) SetType(v string)`

SetType sets Type field to given value.


### GetSource

`func (o *InputGraphVisualizationGeomap) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *InputGraphVisualizationGeomap) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *InputGraphVisualizationGeomap) SetSource(v string)`

SetSource sets Source field to given value.


### GetQueries

`func (o *InputGraphVisualizationGeomap) GetQueries() []InputAggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *InputGraphVisualizationGeomap) GetQueriesOk() (*[]InputAggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *InputGraphVisualizationGeomap) SetQueries(v []InputAggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *InputGraphVisualizationGeomap) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *InputGraphVisualizationGeomap) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *InputGraphVisualizationGeomap) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *InputGraphVisualizationGeomap) HasFormula() bool`

HasFormula returns a boolean if a field has been set.

### GetAliases

`func (o *InputGraphVisualizationGeomap) GetAliases() InputGraphVisualizationTimeseriesPromqlAliases`

GetAliases returns the Aliases field if non-nil, zero value otherwise.

### GetAliasesOk

`func (o *InputGraphVisualizationGeomap) GetAliasesOk() (*InputGraphVisualizationTimeseriesPromqlAliases, bool)`

GetAliasesOk returns a tuple with the Aliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliases

`func (o *InputGraphVisualizationGeomap) SetAliases(v InputGraphVisualizationTimeseriesPromqlAliases)`

SetAliases sets Aliases field to given value.

### HasAliases

`func (o *InputGraphVisualizationGeomap) HasAliases() bool`

HasAliases returns a boolean if a field has been set.

### GetVisibleSeries

`func (o *InputGraphVisualizationGeomap) GetVisibleSeries() []bool`

GetVisibleSeries returns the VisibleSeries field if non-nil, zero value otherwise.

### GetVisibleSeriesOk

`func (o *InputGraphVisualizationGeomap) GetVisibleSeriesOk() (*[]bool, bool)`

GetVisibleSeriesOk returns a tuple with the VisibleSeries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibleSeries

`func (o *InputGraphVisualizationGeomap) SetVisibleSeries(v []bool)`

SetVisibleSeries sets VisibleSeries field to given value.

### HasVisibleSeries

`func (o *InputGraphVisualizationGeomap) HasVisibleSeries() bool`

HasVisibleSeries returns a boolean if a field has been set.

### GetGroupBy

`func (o *InputGraphVisualizationGeomap) GetGroupBy() []InputAggregationGroupBy`

GetGroupBy returns the GroupBy field if non-nil, zero value otherwise.

### GetGroupByOk

`func (o *InputGraphVisualizationGeomap) GetGroupByOk() (*[]InputAggregationGroupBy, bool)`

GetGroupByOk returns a tuple with the GroupBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupBy

`func (o *InputGraphVisualizationGeomap) SetGroupBy(v []InputAggregationGroupBy)`

SetGroupBy sets GroupBy field to given value.

### HasGroupBy

`func (o *InputGraphVisualizationGeomap) HasGroupBy() bool`

HasGroupBy returns a boolean if a field has been set.

### GetPalette

`func (o *InputGraphVisualizationGeomap) GetPalette() string`

GetPalette returns the Palette field if non-nil, zero value otherwise.

### GetPaletteOk

`func (o *InputGraphVisualizationGeomap) GetPaletteOk() (*string, bool)`

GetPaletteOk returns a tuple with the Palette field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPalette

`func (o *InputGraphVisualizationGeomap) SetPalette(v string)`

SetPalette sets Palette field to given value.

### HasPalette

`func (o *InputGraphVisualizationGeomap) HasPalette() bool`

HasPalette returns a boolean if a field has been set.

### GetLegendMode

`func (o *InputGraphVisualizationGeomap) GetLegendMode() string`

GetLegendMode returns the LegendMode field if non-nil, zero value otherwise.

### GetLegendModeOk

`func (o *InputGraphVisualizationGeomap) GetLegendModeOk() (*string, bool)`

GetLegendModeOk returns a tuple with the LegendMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegendMode

`func (o *InputGraphVisualizationGeomap) SetLegendMode(v string)`

SetLegendMode sets LegendMode field to given value.

### HasLegendMode

`func (o *InputGraphVisualizationGeomap) HasLegendMode() bool`

HasLegendMode returns a boolean if a field has been set.

### GetLocation

`func (o *InputGraphVisualizationGeomap) GetLocation() string`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *InputGraphVisualizationGeomap) GetLocationOk() (*string, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *InputGraphVisualizationGeomap) SetLocation(v string)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *InputGraphVisualizationGeomap) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### GetProjection

`func (o *InputGraphVisualizationGeomap) GetProjection() string`

GetProjection returns the Projection field if non-nil, zero value otherwise.

### GetProjectionOk

`func (o *InputGraphVisualizationGeomap) GetProjectionOk() (*string, bool)`

GetProjectionOk returns a tuple with the Projection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjection

`func (o *InputGraphVisualizationGeomap) SetProjection(v string)`

SetProjection sets Projection field to given value.

### HasProjection

`func (o *InputGraphVisualizationGeomap) HasProjection() bool`

HasProjection returns a boolean if a field has been set.

### GetInitialView

`func (o *InputGraphVisualizationGeomap) GetInitialView() string`

GetInitialView returns the InitialView field if non-nil, zero value otherwise.

### GetInitialViewOk

`func (o *InputGraphVisualizationGeomap) GetInitialViewOk() (*string, bool)`

GetInitialViewOk returns a tuple with the InitialView field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialView

`func (o *InputGraphVisualizationGeomap) SetInitialView(v string)`

SetInitialView sets InitialView field to given value.

### HasInitialView

`func (o *InputGraphVisualizationGeomap) HasInitialView() bool`

HasInitialView returns a boolean if a field has been set.

### GetColorMode

`func (o *InputGraphVisualizationGeomap) GetColorMode() string`

GetColorMode returns the ColorMode field if non-nil, zero value otherwise.

### GetColorModeOk

`func (o *InputGraphVisualizationGeomap) GetColorModeOk() (*string, bool)`

GetColorModeOk returns a tuple with the ColorMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColorMode

`func (o *InputGraphVisualizationGeomap) SetColorMode(v string)`

SetColorMode sets ColorMode field to given value.

### HasColorMode

`func (o *InputGraphVisualizationGeomap) HasColorMode() bool`

HasColorMode returns a boolean if a field has been set.

### GetColorThresholds

`func (o *InputGraphVisualizationGeomap) GetColorThresholds() []InputGeomapColorThreshold`

GetColorThresholds returns the ColorThresholds field if non-nil, zero value otherwise.

### GetColorThresholdsOk

`func (o *InputGraphVisualizationGeomap) GetColorThresholdsOk() (*[]InputGeomapColorThreshold, bool)`

GetColorThresholdsOk returns a tuple with the ColorThresholds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColorThresholds

`func (o *InputGraphVisualizationGeomap) SetColorThresholds(v []InputGeomapColorThreshold)`

SetColorThresholds sets ColorThresholds field to given value.

### HasColorThresholds

`func (o *InputGraphVisualizationGeomap) HasColorThresholds() bool`

HasColorThresholds returns a boolean if a field has been set.

### GetShouldShowCountryNames

`func (o *InputGraphVisualizationGeomap) GetShouldShowCountryNames() bool`

GetShouldShowCountryNames returns the ShouldShowCountryNames field if non-nil, zero value otherwise.

### GetShouldShowCountryNamesOk

`func (o *InputGraphVisualizationGeomap) GetShouldShowCountryNamesOk() (*bool, bool)`

GetShouldShowCountryNamesOk returns a tuple with the ShouldShowCountryNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShouldShowCountryNames

`func (o *InputGraphVisualizationGeomap) SetShouldShowCountryNames(v bool)`

SetShouldShowCountryNames sets ShouldShowCountryNames field to given value.

### HasShouldShowCountryNames

`func (o *InputGraphVisualizationGeomap) HasShouldShowCountryNames() bool`

HasShouldShowCountryNames returns a boolean if a field has been set.

### GetShouldShowGrid

`func (o *InputGraphVisualizationGeomap) GetShouldShowGrid() bool`

GetShouldShowGrid returns the ShouldShowGrid field if non-nil, zero value otherwise.

### GetShouldShowGridOk

`func (o *InputGraphVisualizationGeomap) GetShouldShowGridOk() (*bool, bool)`

GetShouldShowGridOk returns a tuple with the ShouldShowGrid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShouldShowGrid

`func (o *InputGraphVisualizationGeomap) SetShouldShowGrid(v bool)`

SetShouldShowGrid sets ShouldShowGrid field to given value.

### HasShouldShowGrid

`func (o *InputGraphVisualizationGeomap) HasShouldShowGrid() bool`

HasShouldShowGrid returns a boolean if a field has been set.

### GetHasInfiniteScroll

`func (o *InputGraphVisualizationGeomap) GetHasInfiniteScroll() bool`

GetHasInfiniteScroll returns the HasInfiniteScroll field if non-nil, zero value otherwise.

### GetHasInfiniteScrollOk

`func (o *InputGraphVisualizationGeomap) GetHasInfiniteScrollOk() (*bool, bool)`

GetHasInfiniteScrollOk returns a tuple with the HasInfiniteScroll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasInfiniteScroll

`func (o *InputGraphVisualizationGeomap) SetHasInfiniteScroll(v bool)`

SetHasInfiniteScroll sets HasInfiniteScroll field to given value.

### HasHasInfiniteScroll

`func (o *InputGraphVisualizationGeomap) HasHasInfiniteScroll() bool`

HasHasInfiniteScroll returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



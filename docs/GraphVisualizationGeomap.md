# GraphVisualizationGeomap

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Displays a world map, flat or as a globe. The map does not show data yet. | 
**Source** | **string** | Telemetry source queried by this aggregation: &#x60;logs&#x60;, &#x60;metrics&#x60;, &#x60;traces&#x60;, or &#x60;rum&#x60;. | 
**Queries** | [**[]AggregationQuery**](AggregationQuery.md) | Aggregations that may be combined together in the same query. Each item is referenced from &#x60;formula&#x60; as q1, q2, and so on, in submission order. | 
**Formula** | Pointer to **string** | Formula referencing submitted query outputs, such as &#x60;q1 + q2&#x60;. References must be within &#x60;q1&#x60; through &#x60;qN&#x60; for the submitted queries. | [optional] 
**Aliases** | Pointer to [**GraphVisualizationTimeseriesPromqlAliases**](GraphVisualizationTimeseriesPromqlAliases.md) |  | [optional] 
**VisibleSeries** | Pointer to **[]bool** | Flags indicating whether each query or formula series is visible | [optional] 
**GroupBy** | Pointer to [**[]AggregationGroupBy**](AggregationGroupBy.md) | Nested grouping levels applied to the results, outermost first (e.g. group by service, then by level within each service). Each level splits results further, so the response contains one result per unique combination of group values. | [optional] 
**Palette** | Pointer to **string** | Color palette of the sequential color scale | [optional] 
**LegendMode** | Pointer to **string** | What the widget shows beside the map: &#x60;table&#x60; shows the color legend and a table ranking the places by value, &#x60;legend-only&#x60; shows the color legend only, and &#x60;no-legend&#x60; shows neither. | [optional] 
**Location** | Pointer to **string** | &#x60;country&#x60; colors each country, from &#x60;geo.country.iso_code&#x60;. &#x60;coordinates&#x60; places each location, from &#x60;geo.location.lat&#x60; and &#x60;geo.location.lon&#x60;. Defaults to &#x60;country&#x60;. | [optional] 
**Projection** | Pointer to **string** | Draws the countries on a flat map or on a globe. Defaults to &#x60;flat&#x60;. | [optional] 
**InitialView** | Pointer to **string** | Area the map opens on: the whole world, the area of the data, or a continent. Defaults to &#x60;world&#x60;. | [optional] 
**ColorMode** | Pointer to **string** | &#x60;sequential&#x60; colors the countries along &#x60;palette&#x60;, from the lowest value to the highest. &#x60;diverging&#x60; colors them by &#x60;colorThresholds&#x60;. Defaults to &#x60;sequential&#x60;. | [optional] 
**ColorThresholds** | Pointer to [**[]GeomapColorThreshold**](GeomapColorThreshold.md) | Color bands of the diverging color scale, in any order | [optional] 
**ShouldShowCountryNames** | Pointer to **bool** | Shows the country names on the map. Defaults to true. | [optional] 
**ShouldShowGrid** | Pointer to **bool** | Shows the graticule and the poles. Defaults to false. | [optional] 
**HasInfiniteScroll** | Pointer to **bool** | Repeats the flat map horizontally, so it scrolls without end. Ignored on the globe. Defaults to false. | [optional] 

## Methods

### NewGraphVisualizationGeomap

`func NewGraphVisualizationGeomap(type_ string, source string, queries []AggregationQuery, ) *GraphVisualizationGeomap`

NewGraphVisualizationGeomap instantiates a new GraphVisualizationGeomap object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGraphVisualizationGeomapWithDefaults

`func NewGraphVisualizationGeomapWithDefaults() *GraphVisualizationGeomap`

NewGraphVisualizationGeomapWithDefaults instantiates a new GraphVisualizationGeomap object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *GraphVisualizationGeomap) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GraphVisualizationGeomap) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GraphVisualizationGeomap) SetType(v string)`

SetType sets Type field to given value.


### GetSource

`func (o *GraphVisualizationGeomap) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *GraphVisualizationGeomap) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *GraphVisualizationGeomap) SetSource(v string)`

SetSource sets Source field to given value.


### GetQueries

`func (o *GraphVisualizationGeomap) GetQueries() []AggregationQuery`

GetQueries returns the Queries field if non-nil, zero value otherwise.

### GetQueriesOk

`func (o *GraphVisualizationGeomap) GetQueriesOk() (*[]AggregationQuery, bool)`

GetQueriesOk returns a tuple with the Queries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueries

`func (o *GraphVisualizationGeomap) SetQueries(v []AggregationQuery)`

SetQueries sets Queries field to given value.


### GetFormula

`func (o *GraphVisualizationGeomap) GetFormula() string`

GetFormula returns the Formula field if non-nil, zero value otherwise.

### GetFormulaOk

`func (o *GraphVisualizationGeomap) GetFormulaOk() (*string, bool)`

GetFormulaOk returns a tuple with the Formula field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormula

`func (o *GraphVisualizationGeomap) SetFormula(v string)`

SetFormula sets Formula field to given value.

### HasFormula

`func (o *GraphVisualizationGeomap) HasFormula() bool`

HasFormula returns a boolean if a field has been set.

### GetAliases

`func (o *GraphVisualizationGeomap) GetAliases() GraphVisualizationTimeseriesPromqlAliases`

GetAliases returns the Aliases field if non-nil, zero value otherwise.

### GetAliasesOk

`func (o *GraphVisualizationGeomap) GetAliasesOk() (*GraphVisualizationTimeseriesPromqlAliases, bool)`

GetAliasesOk returns a tuple with the Aliases field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAliases

`func (o *GraphVisualizationGeomap) SetAliases(v GraphVisualizationTimeseriesPromqlAliases)`

SetAliases sets Aliases field to given value.

### HasAliases

`func (o *GraphVisualizationGeomap) HasAliases() bool`

HasAliases returns a boolean if a field has been set.

### GetVisibleSeries

`func (o *GraphVisualizationGeomap) GetVisibleSeries() []bool`

GetVisibleSeries returns the VisibleSeries field if non-nil, zero value otherwise.

### GetVisibleSeriesOk

`func (o *GraphVisualizationGeomap) GetVisibleSeriesOk() (*[]bool, bool)`

GetVisibleSeriesOk returns a tuple with the VisibleSeries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisibleSeries

`func (o *GraphVisualizationGeomap) SetVisibleSeries(v []bool)`

SetVisibleSeries sets VisibleSeries field to given value.

### HasVisibleSeries

`func (o *GraphVisualizationGeomap) HasVisibleSeries() bool`

HasVisibleSeries returns a boolean if a field has been set.

### GetGroupBy

`func (o *GraphVisualizationGeomap) GetGroupBy() []AggregationGroupBy`

GetGroupBy returns the GroupBy field if non-nil, zero value otherwise.

### GetGroupByOk

`func (o *GraphVisualizationGeomap) GetGroupByOk() (*[]AggregationGroupBy, bool)`

GetGroupByOk returns a tuple with the GroupBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupBy

`func (o *GraphVisualizationGeomap) SetGroupBy(v []AggregationGroupBy)`

SetGroupBy sets GroupBy field to given value.

### HasGroupBy

`func (o *GraphVisualizationGeomap) HasGroupBy() bool`

HasGroupBy returns a boolean if a field has been set.

### GetPalette

`func (o *GraphVisualizationGeomap) GetPalette() string`

GetPalette returns the Palette field if non-nil, zero value otherwise.

### GetPaletteOk

`func (o *GraphVisualizationGeomap) GetPaletteOk() (*string, bool)`

GetPaletteOk returns a tuple with the Palette field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPalette

`func (o *GraphVisualizationGeomap) SetPalette(v string)`

SetPalette sets Palette field to given value.

### HasPalette

`func (o *GraphVisualizationGeomap) HasPalette() bool`

HasPalette returns a boolean if a field has been set.

### GetLegendMode

`func (o *GraphVisualizationGeomap) GetLegendMode() string`

GetLegendMode returns the LegendMode field if non-nil, zero value otherwise.

### GetLegendModeOk

`func (o *GraphVisualizationGeomap) GetLegendModeOk() (*string, bool)`

GetLegendModeOk returns a tuple with the LegendMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLegendMode

`func (o *GraphVisualizationGeomap) SetLegendMode(v string)`

SetLegendMode sets LegendMode field to given value.

### HasLegendMode

`func (o *GraphVisualizationGeomap) HasLegendMode() bool`

HasLegendMode returns a boolean if a field has been set.

### GetLocation

`func (o *GraphVisualizationGeomap) GetLocation() string`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *GraphVisualizationGeomap) GetLocationOk() (*string, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *GraphVisualizationGeomap) SetLocation(v string)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *GraphVisualizationGeomap) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### GetProjection

`func (o *GraphVisualizationGeomap) GetProjection() string`

GetProjection returns the Projection field if non-nil, zero value otherwise.

### GetProjectionOk

`func (o *GraphVisualizationGeomap) GetProjectionOk() (*string, bool)`

GetProjectionOk returns a tuple with the Projection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjection

`func (o *GraphVisualizationGeomap) SetProjection(v string)`

SetProjection sets Projection field to given value.

### HasProjection

`func (o *GraphVisualizationGeomap) HasProjection() bool`

HasProjection returns a boolean if a field has been set.

### GetInitialView

`func (o *GraphVisualizationGeomap) GetInitialView() string`

GetInitialView returns the InitialView field if non-nil, zero value otherwise.

### GetInitialViewOk

`func (o *GraphVisualizationGeomap) GetInitialViewOk() (*string, bool)`

GetInitialViewOk returns a tuple with the InitialView field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitialView

`func (o *GraphVisualizationGeomap) SetInitialView(v string)`

SetInitialView sets InitialView field to given value.

### HasInitialView

`func (o *GraphVisualizationGeomap) HasInitialView() bool`

HasInitialView returns a boolean if a field has been set.

### GetColorMode

`func (o *GraphVisualizationGeomap) GetColorMode() string`

GetColorMode returns the ColorMode field if non-nil, zero value otherwise.

### GetColorModeOk

`func (o *GraphVisualizationGeomap) GetColorModeOk() (*string, bool)`

GetColorModeOk returns a tuple with the ColorMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColorMode

`func (o *GraphVisualizationGeomap) SetColorMode(v string)`

SetColorMode sets ColorMode field to given value.

### HasColorMode

`func (o *GraphVisualizationGeomap) HasColorMode() bool`

HasColorMode returns a boolean if a field has been set.

### GetColorThresholds

`func (o *GraphVisualizationGeomap) GetColorThresholds() []GeomapColorThreshold`

GetColorThresholds returns the ColorThresholds field if non-nil, zero value otherwise.

### GetColorThresholdsOk

`func (o *GraphVisualizationGeomap) GetColorThresholdsOk() (*[]GeomapColorThreshold, bool)`

GetColorThresholdsOk returns a tuple with the ColorThresholds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColorThresholds

`func (o *GraphVisualizationGeomap) SetColorThresholds(v []GeomapColorThreshold)`

SetColorThresholds sets ColorThresholds field to given value.

### HasColorThresholds

`func (o *GraphVisualizationGeomap) HasColorThresholds() bool`

HasColorThresholds returns a boolean if a field has been set.

### GetShouldShowCountryNames

`func (o *GraphVisualizationGeomap) GetShouldShowCountryNames() bool`

GetShouldShowCountryNames returns the ShouldShowCountryNames field if non-nil, zero value otherwise.

### GetShouldShowCountryNamesOk

`func (o *GraphVisualizationGeomap) GetShouldShowCountryNamesOk() (*bool, bool)`

GetShouldShowCountryNamesOk returns a tuple with the ShouldShowCountryNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShouldShowCountryNames

`func (o *GraphVisualizationGeomap) SetShouldShowCountryNames(v bool)`

SetShouldShowCountryNames sets ShouldShowCountryNames field to given value.

### HasShouldShowCountryNames

`func (o *GraphVisualizationGeomap) HasShouldShowCountryNames() bool`

HasShouldShowCountryNames returns a boolean if a field has been set.

### GetShouldShowGrid

`func (o *GraphVisualizationGeomap) GetShouldShowGrid() bool`

GetShouldShowGrid returns the ShouldShowGrid field if non-nil, zero value otherwise.

### GetShouldShowGridOk

`func (o *GraphVisualizationGeomap) GetShouldShowGridOk() (*bool, bool)`

GetShouldShowGridOk returns a tuple with the ShouldShowGrid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShouldShowGrid

`func (o *GraphVisualizationGeomap) SetShouldShowGrid(v bool)`

SetShouldShowGrid sets ShouldShowGrid field to given value.

### HasShouldShowGrid

`func (o *GraphVisualizationGeomap) HasShouldShowGrid() bool`

HasShouldShowGrid returns a boolean if a field has been set.

### GetHasInfiniteScroll

`func (o *GraphVisualizationGeomap) GetHasInfiniteScroll() bool`

GetHasInfiniteScroll returns the HasInfiniteScroll field if non-nil, zero value otherwise.

### GetHasInfiniteScrollOk

`func (o *GraphVisualizationGeomap) GetHasInfiniteScrollOk() (*bool, bool)`

GetHasInfiniteScrollOk returns a tuple with the HasInfiniteScroll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasInfiniteScroll

`func (o *GraphVisualizationGeomap) SetHasInfiniteScroll(v bool)`

SetHasInfiniteScroll sets HasInfiniteScroll field to given value.

### HasHasInfiniteScroll

`func (o *GraphVisualizationGeomap) HasHasInfiniteScroll() bool`

HasHasInfiniteScroll returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



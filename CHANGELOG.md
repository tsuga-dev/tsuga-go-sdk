# Changelog

All notable changes to the SDK are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.17.0] - 2026-12-29

### Added

- `SyntheticTestsAPI` and `SyntheticVariablesAPI`: new APIs for synthetic tests (`CreateSyntheticTest`, `GetSyntheticTest`, `QuerySyntheticTests`, `UpdateSyntheticTest`, `DeleteSyntheticTest`) and the variables they use (`CreateSyntheticVariable`, `GetSyntheticVariable`, `QuerySyntheticVariables`, `UpdateSyntheticVariable`, `DeleteSyntheticVariable`).

## [1.16.4] - 2026-12-29

### Changed

- Upgraded `softprops/action-gh-release` from `v3.1.0` to `v3.1.1`.

## [1.16.3] - 2026-12-28

### Changed

- Upgraded `openapitools/openapi-generator-cli` from `7.28.0` to `7.29.0`.
- Upgraded `softprops/action-gh-release` from `v3.0.6` to `v3.1.0`.

## [1.16.2] - 2026-12-23

### Changed

- Upgraded `actions/create-github-app-token` from `f418cff` to `acaece7`.

## [1.16.1] - 2026-12-23

### Changed

- Upgraded `golangci/golangci-lint-action` from `v9` to `v10.0.0`.
- Upgraded `golangci/golangci-lint-action` from `v9.3.0` to `v10.0.0`.

## [1.16.0] - 2026-12-16

### Added

- `NotificationIntegrationSettingJiraServiceManagement` and `InputNotificationIntegrationJiraServiceManagementSetting`: Jira Service Management integrations, set by their `ApiKey`.
- `RuleTargetConfigJiraServiceManagement` and `RuleTargetInputJiraServiceManagement`: Jira Service Management destinations for notification rules and adaptive rules' fallback targets.
- `NotificationIntegrationSettingRootly` and `InputNotificationIntegrationRootlySetting`: Rootly integrations, set by their `Token`.
- `RuleTargetConfigRootly` and `RuleTargetInputRootly`: Rootly destinations for notification rules and adaptive rules' fallback targets.

## [1.15.0] - 2026-12-15

### Added

- `Links` on every monitor configuration and its `Input` variant: the custom links shown on the monitor's alert page, as a list of `MonitorLink` (`InputMonitorLink` in requests), one of `MonitorLinkLogs`, `MonitorLinkTraces`, `MonitorLinkLogPatterns`, `MonitorLinkMetrics`, `MonitorLinkDashboard`, `MonitorLinkService`, `MonitorLinkInfrastructure` or `MonitorLinkUrl`. On update, leaving `Links` unset keeps the monitor's links, and an empty list removes them.

## [1.14.0] - 2026-11-30

### Added

- `MonitorConfigurationPromql` and `InputMonitorConfigurationPromql`: threshold monitors over a PromQL `Query`, whose `Conditions` read the query's result as `q1`. Tsuga sets `Timeframe` from the query's longest range on save, so the input variant has none.

## [1.13.0] - 2026-10-28

### Added

- `MonitorConfigurationLog`, `MonitorConfigurationMetric`, `MonitorConfigurationTrace` and their `Input` variants: `ConsecutiveWindows`, the number of consecutive `Timeframe` windows that must all meet the conditions before the monitor alerts. Leave it unset or set it to 1 for single-window evaluation.

## [1.12.0] - 2026-10-15

### Added

- `AdaptiveNotificationRulesAPI`: new API for adaptive notification rules. On update, leave `MonitorIds` or `SloIds` unset to keep the current list, or send an empty list to clear it.

## [1.11.0] - 2026-10-15

### Added

- `MonitorFoldersAPI`: new API for monitor folders.
- `CreateMonitorRequest`, `UpdateMonitorRequest`: `FolderId`, filing the monitor into a monitor folder. On update, leave it unset to keep the current folder or set it to nil to remove it.
- `Monitor`: `FolderId`, the folder holding the monitor.
- `QueryMonitorsRequestFilters`: `FolderId`, restricting results to a folder, or to unfiled monitors when set to nil.

## [1.10.1] - 2026-10-12

### Changed

- Breaking: model names no longer depend on spec ordering. Request-side models are prefixed with `Input` and numbered response models lose their suffix.
- Request-side models used when creating or updating resources (old name → new name):
  - `AggregationGroupBy` → `InputAggregationGroupBy`
  - `AggregationQuery1` → `InputAggregationQuery`
  - `AllPublicTeams` → `InputAllPublicTeams`
  - `AllTeams` → `InputAllTeams`
  - `BurnRateAlert` → `InputBurnRateAlert`
  - `ConditionalFormatting` → `InputConditionalFormatting`
  - `CustomLink1` → `InputCustomLink`
  - `EventSloConfiguration` → `InputEventSloConfiguration`
  - `GaugeColorThreshold` → `InputGaugeColorThreshold`
  - `Graph` → `InputGraph`
  - `Graph1` → `InputGraph`
  - `GraphLayout` (as `UpdateDashboardGraphRequest.Layout`) → `UpdateDashboardGraphRequestLayout` (same fields)
  - `GraphVisualization` (the request oneOf, used by `Graph`, `Graph1` and `UpdateDashboardGraphRequest`) → `UpdateDashboardGraphRequestVisualization` (used by `InputGraph` and `UpdateDashboardGraphRequest`)
  - `ListDefaultSorting1` → `InputListDefaultSorting`
  - `MonitorAggregationQuery1` → `InputMonitorAggregationQuery`
  - `Normalizer` → `InputNormalizer`
  - `SloAggregationQuery` → `InputSloAggregationQuery`
  - `SloQueryFormula` → `InputSloQueryFormula`
  - `SpecificTeams` → `InputSpecificTeams`
  - `SpecificTeams1` → `InputSpecificTeams`
  - `TableColumn1` → `InputTableColumn`
  - `TableDefaultSorting1` → `InputTableDefaultSorting`
  - `Tag` → `InputTag`
  - `TelemetryTagPolicy` → `InputTelemetryTagPolicy`
  - `ThresholdAlert` → `InputThresholdAlert`
  - `ThresholdMarker` → `InputThresholdMarker`
  - `TimeSliceSloConfiguration` → `InputTimeSliceSloConfiguration`
  - `TsugaAssetTagPolicy` → `InputTsugaAssetTagPolicy`
  - `UpdateNotificationRuleRequestTeamsFilter` → `CreateNotificationRuleRequestTeamsFilter`
  - `WidgetListColumn1` → `InputWidgetListColumn`
- Response-side models that lost their numeric suffix (old name → new name):
  - `AggregationGroupBy1` → `AggregationGroupBy`
  - `BurnRateAlert1` → `BurnRateAlert`
  - `EventSloConfiguration1` → `EventSloConfiguration`
  - `Graph2` → `Graph`
  - `Graph1Layout` → `GraphLayout`
  - `Graph2Visualization` → `GraphVisualization`
  - `Normalizer1` → `Normalizer`
  - `SloQueryFormula1` → `SloQueryFormula`
  - `SpecificTeams2` → `SpecificTeams`
  - `Tag1` → `Tag`
  - `TelemetryTagPolicy1` → `TelemetryTagPolicy`
  - `ThresholdAlert1` → `ThresholdAlert`
  - `TimeSliceSloConfiguration1` → `TimeSliceSloConfiguration`
- Renamed oneOf members also rename the wrapper fields that hold them, for example `RuleTeamsFilter.SpecificTeams2` → `.SpecificTeams` and `UpdateSloRequestAlertsInnerConfiguration.BurnRateAlert` → `.InputBurnRateAlert`, and their convenience constructors, for example `SpecificTeams2AsRuleTeamsFilter` → `SpecificTeamsAsRuleTeamsFilter` and `TelemetryTagPolicy1AsTagPolicyConfiguration` → `TelemetryTagPolicyAsTagPolicyConfiguration`.

- Breaking: model types that no longer exist (see the renames above for replacements):
  - `AggregationGroupBy1`
  - `AggregationQuery1`
  - `BurnRateAlert1`
  - `CustomLink1`
  - `EventSloConfiguration1`
  - `Graph1`
  - `Graph1Layout`
  - `Graph2`
  - `Graph2Visualization`
  - `ListDefaultSorting1`
  - `MonitorAggregationQuery1`
  - `Normalizer1`
  - `SloAggregationQuery`
  - `SloQueryFormula1`
  - `SpecificTeams1`
  - `SpecificTeams2`
  - `TableColumn1`
  - `TableDefaultSorting1`
  - `Tag1`
  - `TelemetryTagPolicy1`
  - `ThresholdAlert1`
  - `TimeSliceSloConfiguration1`
  - `UpdateNotificationRuleRequestTeamsFilter`
  - `WidgetListColumn1`

## [1.10.0] - 2026-10-07

### Added

- `CreateMonitorRequest`, `UpdateMonitorRequest`: `PauseUntil`, snoozing the monitor until the given time. On update, leave it unset to keep the current snooze or set it to nil to clear it.

## [1.9.0] - 2026-09-22

### Added

- `SlosAPI`: new API for SLOs.

## [1.8.0] - 2026-09-21

### Added

- Dashboards: `DataNormalizerPercentFraction`, a percentage normalizer for values between 0 and 1.
- Dashboards: SLO and span list widget types.
- Dashboards: relative mode on group by.
- Dashboards: line style options on timeseries widgets.

## [1.7.0] - 2026-07-20

Releases up to and including v1.7.0 predate this changelog. See the
[GitHub releases](https://github.com/tsuga-dev/tsuga-go-sdk/releases) for their contents.

# Elexon source check — 2026-12-11

Specification: 2.2.1 → 2.3.1
Published specification changed: yes
Upstream GitHub YAML changed: yes

Source: https://dip-api-documentation.elexon.co.uk/api-specs/api-spec-2.3.1-resolved.json

## Schema changes
added: 0
removed: 0
changed: 4
- DI-959-Batch-ID
- DIPJournalRecord
- JournalEntry
- StatusMessageRequest

## Interface/event changes
- IF-001/PUB-001: InitialRegistration, ChangeOfSupplier
- IF-002/PUB-002: GainMPANInfo
- IF-003/PUB-003: MSDeAppRM, DSDeAppRM, ReverseMigNotification
- IF-004/PUB-004: CommsHubInfo
- IF-005/PUB-005: MeterInstall, MeterRemoval, MeterExchange, MeterUpdate, MeterHistoryUpdate
- IF-006/PUB-006: MeterInstall, MeterRemoval, MeterExchange, MeterUpdate, MeterHistoryUpdate
- IF-007/PUB-007: EnergisationStatusChange, EnergisationStatusFailure
- IF-008/PUB-008: EnergisationStatusChange
- IF-009/PUB-009: MPANDisconnection, MPANReconnection, CSSDeRegistration
- IF-013/PUB-013: ActivePowerDefaulted
- IF-014/PUB-014: ActivePowerRejected, ConsumptionOnDeEnergisedMPAN
- IF-015/PUB-015: ConsumptionReplay
- IF-016/PUB-016: ActivePower, ReactivePower, ActivePowerRejected, ActivePowerDefaulted, ConsumptionRequestRejected
- IF-018/PUB-018: AddressChg, GSPChg, DomPremInd, DUOSTariffIDChg, EnergyDirection, DCCEnrolment, MUMIndicator
- IF-019/PUB-019: LinkedImportExportCreate, LinkedImportExportAdd, LinkedImportExportRemove, RelatedCreate, RelatedAdd, RelatedRemove
- IF-020/PUB-020: LinkedImportExportCreate, LinkedImportExportAdd, LinkedImportExportRemove, RelatedCreate, RelatedAdd, RelatedRemove
- IF-021/PUB-021: ActivePower, ReactivePower
- IF-022/PUB-022: LSSPeriodData
- IF-023/PUB-023: LSSTotalsData
- IF-024/PUB-024: SN-Vacant, SN-NoComms, SN-RemoteEnabled, SN-RemoteDisabled, SN-SupplierAC, SN-OffPeakDec
- IF-025/PUB-025: ConsentGranularity, IHDInfo, SMSO, SSCandProfileClass
- IF-026/PUB-026: ConsentGranularity, IHDInfo, SMSO, SSCandProfileClass
- IF-027/PUB-027: ConsumptionAmendment
- IF-028/PUB-028: ConsumptionAmendment
- IF-031/PUB-031: MSApp, DSApp
- IF-032/PUB-032: MSAppInitialResp, DSAppInitialResp
- IF-033/PUB-033: MSAppSPRequest, DSAppSPRequest
- IF-034/PUB-034: MSAppSPResponse, DSAppSPResponse, SDS-MDRUpdate
- IF-035/PUB-035: MSAppAccepted, MSAppRejected, MSAppLapsed, DSAppAccepted, DSAppRejected, DSAppLapsed, IMS-SendMTD, SDS-MDROutcome, DCC-MDROutcome
- IF-036/PUB-036: MSAppActive, DSAppActive
- IF-037/PUB-037: MSDeApp, DSDeApp, MSDeAppUpdate, DSDeAppUpdate
- IF-038/PUB-038: DirectContractMSAdd, DirectContractDSAdd, DirectContractDSRemove, DirectContractMSRemove
- IF-039/PUB-039: DirectContractMSAdd, DirectContractDSAdd, DirectContractDSRemove, DirectContractMSRemove
- IF-040/PUB-040: AnnualConsumption
- IF-041/PUB-041: ReadingRemote, ReadingRemv, ReadingInstl, ReadingEnergisationChg, ReadingCOR, ReadingOnSite, ReadingCOS, DSEstimate, SupplierAgreedCOS, ReadingOverride
- IF-043/PUB-043: ConnectionTypeChange
- IF-044/PUB-044: MarketSegmentChange
- IF-045/PUB-045: InvalidMarketSegment, ConsentGranularityInvalid, NoMSAppointed, NoDSAppointed
- IF-047/PUB-047: ISD
- IF-050/PUB-050: MPANCreation, MPStatusChange, GreenDeal
- IF-051: EESRefresh
- IF-061/PUB-061: MDRStart
- IF-062/PUB-062: MDRStartResponse
- IF-063/PUB-063: MDRStop
- IF-064/PUB-064: MDRConsumption
- IF-065/PUB-065: ReadingRemote, MDRInstantaneous, MDRTOU, MDRConsumption

Business descriptions, routing, rejection guidance and release activation are not automatically updated.
GitHub YAML changes are a review signal; the published portal JSON remains the import source.
The highest stable specification advertised by the portal is selected. This does not establish its operational activation.
Checks completed before this pull request was created. Review the diff and merge manually to publish.

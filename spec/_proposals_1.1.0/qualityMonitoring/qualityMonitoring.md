# Quality Monitoring proposal

What to measure?
- count the number of provided records per interface and day

Where/How to store?
- dataStore, see [proposed schema](./dataStore_extendedSchema.yaml)
- cannot be part of interfaceMetadataList, as interfaceMetadataList gets overwritten constantly

When/How to measure?
- in p1CreateResultCc -> p1IterateAiPmSlices/p1IterateEcPmSlices
  - both iterate over all PM slices of the currently processed interface and determine the mostRecentPeriodEndTimes
  - when periodEndTimes are checked anyways, the date-counter in qualityStatistics can be increased according to the dates seen in periodEndTimes

Housekeeping:
- data should only be kept for a configurable retention period

How make data available?
- a new service
  /provide-quality-statistics
  - possible inputs:
    - deviceList
    - date: just return datav info for newer dates
  - what to return:
    - counts/% per interface
    - % per device


Possible extensions:
- currently: only uuid in the schema
- linkId + portId could be added
- lpName only in interfaceMetadataList, possibly also interesting
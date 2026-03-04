# Quality Monitoring - High Level Design proposal

## What to measure?
- how measure quality?
  - count how many records/timeslots have been served per day
    - per device/interface instance combination
    - 100% would be 96 records per interface instance per day
- data granularity:
  - provide data availability in % per interface instance
  - provide data availability in % per device as aggregation of related interface instance datav

design decision required:
- (a) shall datav only be measured for a single day (yesterday)?
- (b) shall datav be measured constantly?
      (i.e. also count the number of records that have already been delivered for the current day (this would not be a %))

## Process
- cyclic process (of embedYourself)
- traverse the dataStore
- for each device, read the resultCcs
  - iterate over the resultCcs and count the number of records per interface
  - store this information in the dataStore

- actual process depends on design decision from above:
  - (a) if datav is only measured for yesterday:
        - simply ignore all records, where the periodEndTimes are not from yesterday
  - (b) if datav is to be measured constantly:
        - have a per interface, which is simply increased everytime a new record is found
        - this requires to somehow track, which resultCcs have already been processed to ensure they are not counted again

-> proposal: implement (a)

## Maintain and provide the datav information
**Data storing**:
- the datav information can be stored in the dataStore
- the interfaceMetadata already contains all interfaces, BUT: it is overwritten constantly
- better: separate object IF data is to be served also by an own service
  - add an additional datav object for the device
  - it stored data for a configurable number of days
  - the data stored per interface is the number of records per day
  - IF datav info is only to be served for a single day (and that each day), then it might not be necessary to store that information
- p1MaintainDs possibly needs to be extended to cleanup of datav information

**Data provisioning**:
- Add a service /provide-data-quality-information
- this service reads the datav counters per device/interface
- and computes the %
  - per interface
  - per device

- alternative: this info could also be sent to Kafka

This service can be consumed by the App where we planned to gather the performance of all SDN apps.
But it could also be helpful for consumers.

## Synergies

To compute KPIs which are aggregated from 24h PM data (e.g. BH),
all resultCcs need to be traversed anyway --> data gathering for QM could be done in tandem!
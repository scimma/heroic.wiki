# Status and Capability
The TelescopeStatus or InstrumentCapability contain a date field (date a record is created). Both models may contain historical data. To get the "current" status or capability, retrieve the record with the latest date.

Neither model is mean to be updated or deleted by the API client.

See https://github.com/scimma/heroic/issues/6#issuecomment-2715825699

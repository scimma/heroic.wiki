Also see: [README.md](https://github.com/scimma/heroic/blob/main/README.md)

# Status and Capability
The TelescopeStatus or InstrumentCapability contain a date field (date a record is created). Both models may contain historical data. To get the "current" status or capability, retrieve the record with the latest date.

Neither model is mean to be updated or deleted by the API client.

See https://github.com/scimma/heroic/issues/6#issuecomment-2715825699

# Error handling
The API client should check the status of the HTTP response from its request.  Currently the response does not give much insight into the reason for an error.  That will change. 

Common problems with API request may include:
1. Object already exists
1. Payload is missing some required fields
1. Name, Id lengths are to long
1. other data validation issues

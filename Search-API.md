The Search API is the method for performing remote fetch requests. The URL for the Search API is

```POST /search/entityName```

# Search Parameters

The POST request can attach a serialized JSON object to filter the results. The JSON body (predicate) is optional, and all predicate parameters are optional. The JSON body encoding the Search Parameters uses the following schema:

    {
        "Predicate" : <JSON object representing the search predicate.>,
        "FetchLimit" : <The search request's fetch limit. Value for this key will be an unsigned integer.>
        "FetchOffset" : <The offset for the search request. Value for this key will be an unsigned integer.>
        "IncludesSubentities" : <Whether the search request should include subentities. Value for this key will be a Boolean. Defaults to false (if omitted).>
        "SortDescriptors" : <The descriptors the search request should use to sort the results. Value for this key will an array of JSON dictionaries representing sort descriptors.>
    }
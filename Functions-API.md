Sometimes accessing the properties of a entity isn't enough, and special methods are needed for data that needs to be computed on the server. Special functions can be defined that can return custom JSON values. The URL for the functions API is ```POST /entityName/resourceID/functionName```. JSON objects are used for input and output, and are optional.

Supported Response Codes:

    /** The function performed successfully */
    200
    
    /** The function recieved an invalid JSON object */
    400
    
    /** The function cannot be performed, possibly due to session permissions */
    403
    
    /** There was an internal error while performing the function */
    500
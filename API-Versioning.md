# API Version Increment
API Versioning is a necessity and yet a complex part of API evolution.
In general every effort should be made to keep APIs backward compatible. Hence API versioning consists of MAJOR version only.  
The Major version should be incremented when changes are made in a backward-incompatible way (breaking change), the change may negatively impact existing clients, such as:  
* Adding new required fields
* Changing the type of a field
* Removing fields
* Renaming fields or pathnames i.e. changing the URL format in the HTTP definition
* Changing an HTTP binding
* Changing payload structures
* Changing visible behavior of existing requests

Backward compatible i.e. non-breaking changes to API do not require a change in the API version number.         
These changes do not negatively impact existing clients, such as:  
* Adding optional fields to the request
* Adding fields to the response (an output-only resource field)
* Adding a value to an enum
* Adding new endpoints (e.g. adding a new method for an existing path)
* Adding an HTTP binding to a method

See [Semantic Versioning](https://semver.org/) & [Google Cloud API Versioning](https://cloud.google.com/apis/design/versioning).

# API Versioning Approaches
## API Versioning Using URI Path
In this approach API is part of the URI Path.
API versions apply to the API basepath, where basepath is the API base folder.
`<API-base-folder-name>/v<MajorVersion>/`    
Apply for credit card: URLs like: https://api.myco.com/credid-card/v1/apply  

Rationale:
* All resources under the API group in a business domain. When single resource changes, only that group version is incremented.
* Asserts mandatory version number
* Easy to use
  * Immediately visible
  * Browser friendly

### Who Uses It
* Google
* Facebook
* Twitter

### Pros
* Most popular approach to API versioning
* Version explicitly stated in the URI
* Enables version navigation and discover-ability
* Easy to share URL where user can easily consume API via browser
* Book-markable
### Cons
* Leads to multiple URIs for the same resource with different formatting (i.e. versions), which is against REST architecture principles (resource and hence resource identifier is one of the foundational building blocks of Web & REST)
  * New versions change resource name and location (even though underlying resource is same - same customer or same product)
* New versions break existing hyperlinks (book-markable but many bookmarks for same underlying resource!)
* Proliferation of URIs
* This approach has a pretty big footprint in the code base as introducing breaking changes implies branching the entire API i.e. a whole new tree of representations for the entire API.
* Version identifiers in the URI are also very inflexible. There is no way to simply evolve the API of a single Resource.

## API Versioning Using Content Negotiation
In this approach standard HTTP header `Accept` is used to specify API version by the client in the requesting. E.g.:  
* curl -X POST -H "Accept: application/json; version=1.0" https://xxx/api/customers
* curl -X GET -H "Accepts: application/json; version=2.0" https://xxx/api/products

### Who Uses It
### Pros
### Cons

## API Versioning Using Custom HTTP Header
### Who Uses It
### Pros
### Cons
## API Versioning Using Query Parameter
### Who Uses It
### Pros
### Cons
## Pros and Cons
| Versioning Strategy | Pros | Cons | Who Uses It |
| ------------------- | ---- | ---- | ----- |


# API Version Support & Retirement
When a new version is created, the next-oldest version should continue to be supported for some time (at least 6-12 months) to give time for developers to update their applications.  As retirement deadlines approach, frequent notice to developers should be given so that they are aware of the upcoming change.  Once an API is retired, requests to that API should return a 404 Not Found status (if the API is completely gone) or 400 Bad Request (if new, required parameters were introduced, or old parameters removed).

# The Client’s Perspective
From client’s perspective, the APIs are versioned at the endpoint level. The API version is included in the request depending on the approach chosen. If **Versioning with Content Negotiation** is used, the `Accept` header includes the version number.

The client only specifies the API’s major version number. When it receives the call, the API Gateway should route the call to the highest minor version for that major version.
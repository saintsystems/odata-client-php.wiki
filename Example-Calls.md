# Usage Examples

## Initialize the OData Client

```php
    use SaintSystems\OData;

    // Using the example OData service from odata.org
    $odataServiceUrl = 'http://services.odata.org/V4/TripPinService';
    $odataClient = new ODataClient($odataServiceUrl);

    // Need to authenticate the requests to the service? 
    // Pass in a Closure as the second argument
    // which will get passed the request object

    // Access token retrieved from an oauth
    $accessToken = 'abc';
    $odataClient = new ODataClient($odataServiceUrl, function($request) {
        $request->headers['Authorization'] = 'Bearer '.$accessToken;
    });
```

## Get a collection of items

```php
    // Retrieve all entities from the "People" Entity Set
    $people = $odataClient->from('People')->get();
```

## Get a specific item from a collection by ID
 
```php
    // Or retrieve a specific entity by the Entity ID/Key
    $person = $odataClient->from('People')->find('russellwhyte');
    echo "Hello, I am $person->FirstName ";
```

## Get only certain properties/columns from a collection

```php
    // Select only the "FirstName" and "LastName" properties
    $people = $odataClient->from('People')->select('FirstName','LastName')->get();
```

## Filter a collection

```php
    // Select only records whose FirstName = "Russell"
    $people = $odataClient->from('People')->where('FirstName','=','Russell')->get();

    // Omitting the "=" operator defaults to "=" operator (synonymous with the request above)
    $people = $odataClient->from('People')->where('FirstName','Russell')->get();
```
# Welcome to the cot-java-rest-sdk wiki!

# Developer Information

You can find information for developers in this section.

## Build the project

To run the integration tests you should now use 'mvn integration-test'

## Testing

The project uses following kind of tests
* Unit tests
* Integration tests (class suffix xyz**IT**.java) with 

In maven, 
* the goal `test` runs all unit tests,
* the goal `integration-test` runs unit and integration tests.

## Code Conventions/Style

* Write tests
* Keep it simple

## Error Handling

In case of errors in communication with Cloud of Things REST API, the [CotSdkException](https://github.com/marquies/cot-java-rest-sdk/blob/master/src/main/java/com/telekom/m2m/cot/restsdk/util/CotSdkException.java) should be used to wrap the original error or Exception.

An example usage can be found in [CloudOfThingsRestClient.doRequestWithIdResponse(..)](https://github.com/marquies/cot-java-rest-sdk/blob/master/src/main/java/com/telekom/m2m/cot/restsdk/CloudOfThingsRestClient.java)
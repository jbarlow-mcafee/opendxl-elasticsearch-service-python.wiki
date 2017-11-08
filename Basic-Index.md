This sample stores a document to an Elasticsearch server via the Elasticsearch
_Index_ API. The sample then retrieves the contents of the stored document
via a call to the Elasticsearch _Get_ API. The sample displays the results of
the _Index_ and _Get_ calls.

For more information on the Elasticsearch _Index_ API, see the
[Elasticsearch Python Index API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.index)
and [Elasticsearch REST Index API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html)
documentation.

### Sample Code

The majority of the sample code is shown below:

```python
# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()
    
    logger.info("Connected to DXL fabric.")
    
    # Create the index request
    request_topic = "{}/index".format(ELASTICSEARCH_API_TOPIC)
    index_request = Request(request_topic)
    
    # Set the payload for the index request
    MessageUtils.dict_to_json_payload(index_request, {
        "index": DOCUMENT_INDEX,
        "doc_type": DOCUMENT_TYPE,
        "id": DOCUMENT_ID,
        "body": {
            "message": "Hello from OpenDXL",
            "source": "Basic Index Example"}})
    
    # Send the index request
    index_response = client.sync_request(index_request, timeout=30)
    
    if index_response.message_type != Message.MESSAGE_TYPE_ERROR:
        # Display results for the index request
        index_response_dict = MessageUtils.json_payload_to_dict(index_response)
        print("Response to the index request:\n{}".format(
            MessageUtils.dict_to_json(index_response_dict, pretty_print=True)))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, index_response.error_message,
            index_response.error_code))
        exit(1)
    
    # Create the get request
    request_topic = "{}/get".format(ELASTICSEARCH_API_TOPIC)
    get_request = Request(request_topic)
    
    # Set the payload for the get request
    MessageUtils.dict_to_json_payload(get_request, {
        "index": DOCUMENT_INDEX,
        "doc_type": DOCUMENT_TYPE,
        "id": DOCUMENT_ID})
    
    # Send the get request
    get_response = client.sync_request(get_request, timeout=30)
    
    if get_response.message_type != Message.MESSAGE_TYPE_ERROR:
        # Display results for the get request
        get_response_dict = MessageUtils.json_payload_to_dict(get_response)
        print("Response to the get request:\n{}".format(
            MessageUtils.dict_to_json(get_response_dict, pretty_print=True)))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, get_response.error_message,
            get_response.error_code))
```

After connecting to the DXL fabric, a request message is created with a topic
that targets the "index" method of the Elasticsearch API DXL service.

The next step is to set the ``payload`` of the request message. The contents of
the payload include the ``index``, type (``doc_type``), and ``id`` at which to
store the document. The contents also include a ``dict`` representing the
``body`` of the document to store.

From the
[Elasticsearch Python Index API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.index)
documentation:

> Adds or updates a typed JSON document in a specific index, making it
searchable.

The next step is to perform a synchronous request via the DXL fabric. If the
response message is not an error, its contents are displayed.

To confirm that the document was stored properly, a second request message is
created with a topic that targets the "get" method of the Elasticsearch API DXL
service.

The next step is to set the _payload_ of the request message. The contents of
the payload include the _index_, type (_doc_type_), and _id_ of the
document to retrieve.

From the
[Elasticsearch Python Get API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.get)
documentation:

> Get a typed JSON document from the index based on its id.

The next step is to perform a synchronous request via the DXL fabric. If the
response message is not an error, its contents are displayed.

### Output

The output should appear similar to the following:

```
Response to the index request:
{
    "_id": "12345",
    "_index": "opendxl-elasticsearch-service-examples",
    "_shards": {
        "failed": 0,
        "successful": 2,
        "total": 2
    },
    "_type": "basic-example-doc",
    "_version": 1,
    "created": true,
    "result": "created"
}
Response to the get request:
{
    "_id": "12345",
    "_index": "opendxl-elasticsearch-service-examples",
    "_source": {
        "message": "Hello from OpenDXL",
        "source": "Basic Index Example"
    },
    "_type": "basic-example-doc",
    "_version": 1,
    "found": true
}
```

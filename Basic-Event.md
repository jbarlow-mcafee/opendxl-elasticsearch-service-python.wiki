This sample sends an event to a DXL broker. The DXL Elasticsearch service
receives a notification for the event and stores the payload into a document
on an Elasticsearch server. The sample then retrieves the contents of the stored document
via a call to the Elasticsearch _Get_ API. The sample displays the results of
the _Get_ call.

For more information on the Elasticsearch _Get_ API, see the
[Elasticsearch Python Get API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.get)
and [Elasticsearch REST Get API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-get.html)
documentation.

The majority of the sample code is shown below:

```python
# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    logger.info("Connected to DXL fabric.")

    # Create the event
    event = Event(EVENT_TOPIC)

    # Set the payload
    MessageUtils.dict_to_json_payload(event, {
        "event_id": DOCUMENT_ID,
        "message": "Hello from OpenDXL",
        "source": "Basic Event Example"})

    # Send the event
    client.send_event(event)

    # Create the get request
    request_topic = "{}/get".format(ELASTICSEARCH_API_TOPIC)
    req = Request(request_topic)

    # Set the payload for the get request
    MessageUtils.dict_to_json_payload(req, {
        "index": DOCUMENT_INDEX,
        "doc_type": DOCUMENT_TYPE,
        "id": DOCUMENT_ID})

    print("Waiting for event payload to be stored in Elasticsearch...")

    tries_remaining = 5
    # Send up to 5 requests to the elasticsearch DXL service to try to
    # retrieve the document that should be stored for the event.
    res = client.sync_request(req, timeout=30)
    while res.message_type == Message.MESSAGE_TYPE_ERROR and tries_remaining:
        tries_remaining -= 1
        time.sleep(2)
        res = client.sync_request(req, timeout=30)

    if res.message_type != Message.MESSAGE_TYPE_ERROR:
        # Display results for the get request
        res_dict = MessageUtils.json_payload_to_dict(res)
        print("Response to the get request:\n{}".format(
            MessageUtils.dict_to_json(res_dict, pretty_print=True)))
    else:
        print("Error invoking service with topic '{}': {} ({})".format(
            request_topic, res.error_message, res.error_code))
        if res.payload:
            # Display the payload in the error response
            res_dict = MessageUtils.json_payload_to_dict(res)
            print("Error payload:\n{}".format(
                MessageUtils.dict_to_json(res_dict, pretty_print=True)))
```

After connecting to the DXL fabric, an event is sent to the fabric.

Upon receipt of a notification for the event, the DXL Elasticsearch service
stores a corresponding document to the Elasticsearch server.

To confirm that the document was stored properly, a request message is created
with a topic that targets the "get" method of the Elasticsearch API DXL
service.

The next step is to set the _payload_ of the request message. The contents of
the payload include the _index_, type (_doc_type_), and _id_ of the
document to retrieve.

From the
[Elasticsearch Python Get API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.get)
documentation:

> Get a typed JSON document from the index based on its id.

The next step is to perform a synchronous request via the DXL fabric. Since the
process of storing the document to Elasticsearch is asynchronous to sending
the event, the "get" requests are repeated up to 5 times, with a delay of 2
seconds between requests, to allow some time for the document to be stored
before it can be retrieved. If the result after retries in getting the stored
document is not an error, the response from the successful "get" request is
displayed.

### Output

The output should appear similar to the following:

```
Waiting for event payload to be stored in Elasticsearch...
Response to the get request:
{
    "_id": "basic-event-example-id",
    "_index": "opendxl-elasticsearch-service-examples",
    "_source": {
        "event_id": "basic-event-example-id",
        "message": "Hello from OpenDXL",
        "source": "Basic Event Example"
    },
    "_type": "basic-event-example-doc",
    "_version": 1,
    "found": true
}
```

# codex_api_client.NamesApi

All URIs are relative to *http://localhost:8080/api/storage/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**publish_name**](NamesApi.md#publish_name) | **POST** /names | Publish a name record for the label and the CID.
[**refresh_name**](NamesApi.md#refresh_name) | **POST** /names/{nameKey}/refresh | Advertise the name record of the name key again.
[**resolve_name**](NamesApi.md#resolve_name) | **GET** /names/{nameKey} | Return the CID of the name key.
[**resolve_name_by_key**](NamesApi.md#resolve_name_by_key) | **GET** /names/{peerId}/{label} | Return the CID that the peer publishes for the label.
[**stop_publishing_name**](NamesApi.md#stop_publishing_name) | **DELETE** /names | Stop publishing the name record corresponding to the label.


# **publish_name**
> str publish_name(label, cid, seqnum=seqnum)

Publish a name record for the label and the CID.

### Example


```python
import codex_api_client
from codex_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080/api/storage/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = codex_api_client.Configuration(
    host = "http://localhost:8080/api/storage/v1"
)


# Enter a context with an instance of the API client
with codex_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = codex_api_client.NamesApi(api_client)
    label = 'label_example' # str | 
    cid = 'cid_example' # str | The dataset CID that the name record points to.
    seqnum = 0 # int | When it is 0 or missing, the node takes the current Unix time. (optional) (default to 0)

    try:
        # Publish a name record for the label and the CID.
        api_response = api_instance.publish_name(label, cid, seqnum=seqnum)
        print("The response of NamesApi->publish_name:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NamesApi->publish_name: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **label** | **str**|  | 
 **cid** | **str**| The dataset CID that the name record points to. | 
 **seqnum** | **int**| When it is 0 or missing, the node takes the current Unix time. | [optional] [default to 0]

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The name key |  -  |
**400** | Invalid label, CID or seqnum, or the seqnum is refused |  -  |
**403** | The Origin header is refused |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **refresh_name**
> refresh_name(name_key)

Advertise the name record of the name key again.

### Example


```python
import codex_api_client
from codex_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080/api/storage/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = codex_api_client.Configuration(
    host = "http://localhost:8080/api/storage/v1"
)


# Enter a context with an instance of the API client
with codex_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = codex_api_client.NamesApi(api_client)
    name_key = 'name_key_example' # str | 

    try:
        # Advertise the name record of the name key again.
        api_instance.refresh_name(name_key)
    except Exception as e:
        print("Exception when calling NamesApi->refresh_name: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name_key** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The name record is advertised again |  -  |
**400** | Invalid name key |  -  |
**403** | The Origin header is refused |  -  |
**404** | The DHT doesn&#39;t have a name record for the name key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolve_name**
> str resolve_name(name_key)

Return the CID of the name key.

### Example


```python
import codex_api_client
from codex_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080/api/storage/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = codex_api_client.Configuration(
    host = "http://localhost:8080/api/storage/v1"
)


# Enter a context with an instance of the API client
with codex_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = codex_api_client.NamesApi(api_client)
    name_key = 'name_key_example' # str | 

    try:
        # Return the CID of the name key.
        api_response = api_instance.resolve_name(name_key)
        print("The response of NamesApi->resolve_name:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NamesApi->resolve_name: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name_key** | **str**|  | 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The dataset CID of the name record |  -  |
**400** | Invalid name key |  -  |
**404** | The DHT doesn&#39;t have a name record for the name key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolve_name_by_key**
> str resolve_name_by_key(peer_id, label)

Return the CID that the peer publishes for the label.

### Example


```python
import codex_api_client
from codex_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080/api/storage/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = codex_api_client.Configuration(
    host = "http://localhost:8080/api/storage/v1"
)


# Enter a context with an instance of the API client
with codex_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = codex_api_client.NamesApi(api_client)
    peer_id = 'peer_id_example' # str | The peer ID of the publisher.
    label = 'label_example' # str | 

    try:
        # Return the CID that the peer publishes for the label.
        api_response = api_instance.resolve_name_by_key(peer_id, label)
        print("The response of NamesApi->resolve_name_by_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NamesApi->resolve_name_by_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **peer_id** | **str**| The peer ID of the publisher. | 
 **label** | **str**|  | 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The dataset CID of the name record |  -  |
**400** | Invalid peer ID or label |  -  |
**404** | The DHT doesn&#39;t have a name record for the name |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stop_publishing_name**
> stop_publishing_name(label)

Stop publishing the name record corresponding to the label.

### Example


```python
import codex_api_client
from codex_api_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost:8080/api/storage/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = codex_api_client.Configuration(
    host = "http://localhost:8080/api/storage/v1"
)


# Enter a context with an instance of the API client
with codex_api_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = codex_api_client.NamesApi(api_client)
    label = 'label_example' # str | 

    try:
        # Stop publishing the name record corresponding to the label.
        api_instance.stop_publishing_name(label)
    except Exception as e:
        print("Exception when calling NamesApi->stop_publishing_name: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **label** | **str**|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The name record is deleted |  -  |
**400** | Invalid label |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


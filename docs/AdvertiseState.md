# AdvertiseState


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cid** | **str** | Content Identifier as specified at https://github.com/multiformats/cid | 
**advertise** | **bool** | Whether the dataset is announced to the DHT and served to peers | 

## Example

```python
from codex_api_client.models.advertise_state import AdvertiseState

# TODO update the JSON string below
json = "{}"
# create an instance of AdvertiseState from a JSON string
advertise_state_instance = AdvertiseState.from_json(json)
# print the JSON string representation of the object
print(AdvertiseState.to_json())

# convert the object into a dict
advertise_state_dict = advertise_state_instance.to_dict()
# create an instance of AdvertiseState from a dict
advertise_state_from_dict = AdvertiseState.from_dict(advertise_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



This page to describe all the new features related to serialization in msrest 0.4.12. This is already tested with Autorest / SDK / CLI.

# Validation

## Overview

All models have now a `validate` method that return a list with the validation that fails:

From this class:
```python
        class TestObj(Model):

            _validation = {
                'name': {'min_length': 3},
            }                
            _attribute_map = {
                'name': {'key':'RestName', 'type':'str'},
            }
            
            def __init__(self, name):
                self.name = name
```
We can call validate directly:
```python
In [5]: obj = TestObj("ab")

In [7]: obj.validate()
Out[7]: [msrest.exceptions.ValidationError("Parameter 'name' must have length greater than 3.")]
```

This will recursively validate the entire model, and return the complete list.

## Risk

This was done during the serialization before, meaning this is a new walking tree algorithm.

# Serialization

All model now have two new methods: `serialize` and `to_dict`:
```python
In [11]: obj.serialize()
Out[11]: {'RestName': 'ab'}

In [12]: obj.as_dict()
Out[12]: {'name': 'ab'}
```

`serialize` will return the JSON for the Azure RestAPI. Which means this also trim readonly values. `as_dict` can be configured to:

- Change the key used using a callback that receive attribute name, attribute meta and value. `.` can be used to imply hierarchy
- Keep or not the read only values

Examples:
```python
In [13]: obj.as_dict(lambda attr, attr_desc, value: "prefix_"+attr)
Out[13]: {'prefix_name': 'ab'}

In [14]: obj.as_dict(lambda attr, attr_desc, value: "prefix."+attr)
Out[14]: {'prefix.name': 'ab'}
```
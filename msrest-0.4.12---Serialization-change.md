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

## Overview

All model now have two new methods: `serialize` and `to_dict`:
```python
In [11]: obj.serialize()
Out[11]: {'RestName': 'ab'}

In [12]: obj.as_dict()
Out[12]: {'name': 'ab'}
```

`serialize` will return the JSON for the Azure RestAPI. Which means this also trim readonly values. `as_dict` can be configured to:

- Change the key used using a callback that receive attribute name, attribute meta and value. A list can be used to imply hierarchy
- Keep or not the read only values

Examples:
```python
In [13]: obj.as_dict(lambda attr, attr_desc, value: "prefix_"+attr)
Out[13]: {'prefix_name': 'ab'}

In [15]: obj.as_dict(lambda attr, attr_desc, value: ["prefix", attr])
Out[15]: {'prefix': {'name': 'ab'}}
```

Three callbacks are available by default:

- attribute_transformer : just use the attribute name
- full_restapi_key_transformer : use RestAPI complete syntax and hierarchy (like serialize)
- last_restapi_key_transformer : use RestAPI syntax, but not hierarchy (flatten object, but RestAPI case, close to CLI `to_dict`)


## Risk

Low, since this is new methods. But the validation step was removed, and the serializer use now the `full_restapi_key_transformer` (but this is code extraction, not new code)

# Deserialization

## Overview

All model now have two new class methods: `deserialize` and `from_dict`:

```python
In [19]: a = TestObj.deserialize({'RestName': 'ab'}) ; print(type(a), a)
<class '__main__.TestObj'> {'name': 'ab'}

In [20]: a = TestObj.from_dict({'name': 'ab'}) ; print(type(a), a)
<class '__main__.TestObj'> {'name': 'ab'}
```
<!-- Start SDK Example Usage [usage] -->
```python
# Synchronous Example
from omkar_sdk import Omkar


with Omkar(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as omkar:

    res = omkar.addons.create_addon(lookup_key="<value>", name="<value>")

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asynchronous requests by importing asyncio.

```python
# Asynchronous Example
import asyncio
from omkar_sdk import Omkar

async def main():

    async with Omkar(
        api_key_auth="<YOUR_API_KEY_HERE>",
    ) as omkar:

        res = await omkar.addons.create_addon_async(lookup_key="<value>", name="<value>")

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->
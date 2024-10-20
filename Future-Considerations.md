# Future Considerations
***
## Current Challenge
One of the issues with our current design is that users can place any object on the pressure plate, not just smartphones. This can lead to the misuse of the intended functionality of our device. To address this, we need a more reliable method to ensure that only smartphones are recognized when placed on the pressure plate.

## Implementing NFC Tag Verification
We plan to implement an NFC tag within the pressure plate. The NFC tag will be programmed to recognize smartphone models. This ensures that only smartphones with compatible NFC tags are detected, preventing other objects from being mistakenly recognized.<br/>
Source: [NFC Forum, use cases](https://nfc-forum.org/learn/use-cases/)

## Qi Wireless Charging with Device Communication
We can leverage the Qi standard’s communication between the charger and the device to verify the presence of a smartphone. Non-compatible objects typically won't initiate the correct power communication process. This automatically filters out objects that do not support Qi wireless charging.<br/>
Source: [How Qi Works](https://www.wirelesspowerconsortium.com/knowledge-base/magnetic-induction/how-qi-works/)

***
References:<br/>
1. NFC Forum. (n.d.) _NFC is in Nearly Everything_ https://nfc-forum.org/learn/use-cases/
2. Wireless Power Consortium. (n.d.) _How Qi Works_ https://www.wirelesspowerconsortium.com/knowledge-base/magnetic-induction/how-qi-works/
## Parameters
The request parameters created, structured and validated in the [setParameters] method.

## Signature
The request's signature parameters must be sorted into the correct order otherwise the request will fail. Here is a guide to the [signing request].

The parameters needed for the Signature are found in these areas:

* [Sections class]
  * [signatureMethod]
  * [signatureVersion]
  * [feed]
    * This is derived from the Operation's respective Section name
  * [method] (this is overwritten in the Operation's class)
  * [endpoint]
    * This is derived by matching the ENV parameter "[AMAZON_COUNTRY]" to the corresponding array element in the marketplaces property of the Marketplaces class.
* Operation's parent Section
  * feedType
  * feedContent
  * versionDate
* Operation
  * method (this overwrites the Sections Class method property above)

[setParameters]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/APIParameters.php#L1545
[signing request]: http://docs.developer.amazonservices.com/en_US/dev_guide/DG_SigningQueryRequest.html
[Sections class]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/Sections/Sections.php#L11
[signatureMethod]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/Sections/Sections.php#L18
[signatureVersion]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/Sections/Sections.php#L19
[feed]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/Sections/Sections.php#L21
[method]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/Sections/Sections.php#L22
[endpoint]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/Sections/Sections.php#L25
[AMAZON_COUNTRY]: https://github.com/michaeljberry/AmazonMWSAPI/blob/bcbcf254882fd5159a8b7dd9fdb27c42f4c183e3/src/.env.example#L4
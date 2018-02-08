# REST WHOIS API
The team over at WhoisAPI.eu have built a web Application Programming Interface to expose the many high quality, low priced automation technologies offered. This repository houses an API library, exposing the services offered in a native and simple to use manner in PHP applications of all sizes. There are multiple services contained within the library including Internet protocol and Domain services. The REST API is well documented [here](https://whoisapi.eu/docs).

## Getting started
To get started requesting data from the API simply install the library using composer or download and included it in your working directory. Installation instructions can be located in the readme file contain within this repository. Once installed follow the example usage for a quick start guide. You will need to grab a free API key from WhoisAPI.eu in order to authenticate with their severs and offload the progressing rules and computation power to the WhoisAPI EU servers. 

[Register now for your FREE API key.](https://whoisapi.eu/register)

## Domain WHOIS API
The Domain WHOIS lookup section of the library connects with the cloud API to fetch fresh WHOIS data from the correct servers and will automatically parse the resulting data. The resulting parsed WHOIS data is transferred back to the client for use in [Json](https://www.json.org/) format. The provided wrapper will make that data available in an easy and simple to access format such as a multidimensional associative array. Domain WHOIS information is often used in Online Reputation Management, competitor research, domain research, and many other exciting applications.

## IP WHOIS API
The IP WHOIS lookup service provided by this library will accept an IP address and query the API servers on your behalf. The request, authentication, and response portions of communication are abstracted by the provided library. All you need to know is that you pass in your desired IP address to the instance of the library and you will receive back a cleanly formatted data set on success, or a gracefully handled error upon failure. IP WHOIS information is commonly utilised in customer analytics, cyber security, and cyber forensic work, among other applications.

## IP geolocation API
This library also includes a more targeted IP Geo-location service that not only provides the country and city of the client (from the given internet address) but also country meta-data. The extra information contains data such as the country calling codes, currencies, languages, capital cities and so on. A full list of the data returned can be found in the documentation of the service. Geolocation services can be used to improve user experiences, detect fraud, and segment audiences, among many other applications.

## Domain availability API
The availability of any domain name for registration can be asserted with through a single request to the API. Such data can be obtained in a similar fashion to the previously described services and pulls its avaiblity for the WHOIS database or rather, the lack of a WHOIS record for a given domain. Due to this we must state that such domain availability is not guaranteed to be 100% accurate. In our albeit anecdotal testing however, we have never come across a domain that demonstrated a false profit. Our availability API can be used for domain drop catching, brand research, competitor analysis, and ORM amongst many other applications.

## Support and contact
Support in both service and library is available to all users both free and those who pay. To contact us please visit our [dedicated support page](https://whoisapi.eu/contact) and please be sure to read through our [FAQ](https://whoisapi.eu/help) to see if your answer is there within. Bug reports, feature suggestions, and questions surrounding the programming language specific implementation are best submitted as an issue within the appropriate Github code repository. Any questions or unexpected behavior surrounding the REST API should be submitted via the support desk mentioned above. 

**Thanks for reading, we would love to hear about the cool applications you have for our APIs!**

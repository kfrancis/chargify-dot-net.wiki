# Basic Usage

To interact with the Chargify API, simply construct the ChargifyConnect client object.

````c#
using ChargifyNET;

var client = new ChargifyConnect(url: "https://<subdomain>.chargify.com", apiKey: "<api key>", password: "X") {
    ProtocolType = SecurityProtocolType.Tls12
};
var customers = client.GetCustomerList();
var customer = customers.Values.FirstOrDefault();
var customerSubscriptions = client.GetSubscriptionListForCustomer(customer.ChargifyID);
````

## Error Handling

Exceptions from Chargify may contain useful information specific to the call being made, so wrap your call in a try/catch and specifically catch the `ChargifyException`:

````c#
try {
    var newSubscription = client.CreateSubscription("missing_product_handle", customer.ChargifyID, paymentInfo);
} catch (ChargifyException ex) {
    Console.WriteLine(ex.Message);
    if (ex.ErrorMessages != null) Console.WriteLine(string.Join(", ", ex.ErrorMessages.Select(m => m.Message));
}
````
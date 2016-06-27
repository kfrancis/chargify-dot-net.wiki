# Components

### Allocating (Quantity-Based Components)

````c#
var allocationResult = client.CreateComponentAllocation(subscription.SubscriptionID, component.ComponentID, quantityToAllocate);
````

### Specific Allocation Details
````c#
var allocation = new ComponentAllocation() {
    Quantity = 1,
    Memo = "64GB Memory Upgrade",
    UpgradeScheme = ComponentUpgradeProrationScheme.Prorate_Delay_Capture,
    DowngradeScheme = ComponentDowngradeProrationScheme.No_Prorate
};
var result = client.CreateComponentAllocation(subscription.SubscriptionID, component.ComponentID, allocation);
````

### Get Allocation List
````c#
var currentAllocationResult = client.GetAllocationListForSubscriptionComponent(subscription.SubscriptionID, component.ComponentID);
````

## Usage (Metered Components)

* [API Metered Usage](https://docs.chargify.com/api-metered-usage)

### [Add/Create](https://docs.chargify.com/api-metered-usage#create)

````c#
var usageResult = client.AddUsage(subscription.SubscriptionID, component.ID, usageQuantity, usageDescription);
````

### [List](https://docs.chargify.com/api-metered-usage#list)

````c#
var result = client.GetComponentInfoForSubscription(subscription.SubscriptionID, componentID)
````
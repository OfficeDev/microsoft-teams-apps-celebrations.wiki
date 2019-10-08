## Assumptions

The estimate below assumes:
* 1 celebration/user
* Events evenly distributed throughout the year 

## SKU recommendations

The recommended SKUs for a production environment are:
* App Service: Standard (S1)

## Estimated load

**Number of function executions:** 3,751/month
* Preview: 1/day * 31 days = 31/month
* Notification: 1/hour * 24 hours/day * 31 days = 744/month
* Delivery: 4/hour * 24 hours/day * 31 days = 2,976/month

**Data storage:**
* 1 GB max
*Provisioned throughput of 600 RUs/s, shared across all collections

## Estimated cost

**IMPORTANT:** This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 7 October 2019, for the West US region.

Use the [Azure Pricing Calculator](https://azure.com/e/44a1de818703455089c9667618f80cee) to model different service tiers and usage patterns.

Resource                                    | Tier          | Load          | Monthly price
---                                         | ---           | ---           | --- 
Cosmos DB                                   | -             | 1GB, 600 RU/s | $35.71 + $0.25 = $35.96
Bot Channels Registration                   | F0            | N/A           | Free
App Service Plan                            | S1            | 744 hours     | $74.40
Application Insights                        | -             | < 5GB data    | (free up to 5 GB)
Azure Function                              | Dedicated     | 3,751 executions/month | $0
**Total**                                   |               |               | **$110.36**

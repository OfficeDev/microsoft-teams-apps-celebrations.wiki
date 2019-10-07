## Assumptions

The estimate below assumes:

## SKU recommendations

The recommended SKUs for a production environment are:

## Estimated load


## Estimated cost

**IMPORTANT:** This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 15 August 2019, for the West US 2 region.

Use the [Azure Pricing Calculator](https://azure.com/e/4ce8461223f440cf93db7760868fabcf) to model different service tiers and usage patterns.

Resource                                    | Tier          | Load          | Monthly price
---                                         | ---           | ---           | --- 
Storage account (Table)                     | Standard_LRS  | < 1GB data, 17,500 operations | $0.05 + $0.01 = $0.06
Bot Channels Registration                   | F0            | N/A           | Free
App Service Plan                            | S1            | 744 hours     | $74.40
App Service (Messaging Extension)           | -             |               | (charged to App Service Plan) 
Application Insights (Messaging Extension)  | -             | < 5GB data    | (free up to 5 GB)
App Service (Configuration)                 | -             |               |  (charged to App Service Plan)
Application Insights (Configuration)        | -             | < 5GB data    | (free up to 5 GB)
QnAMaker Cognitive Service                  | S0            |               | $10
Azure Search                                | B             |               | $75.14
App Service (QnAMaker)                      | F0            |               | (charged to App Service Plan)
Application Insights (QnAMaker)             | -             | < 5GB data    | (free up to 5 GB)
**Total**                                   |               |               | **$159.60**

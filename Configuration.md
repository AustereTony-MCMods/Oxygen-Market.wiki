To configure some parameters globally, the "trade.json" configuration file is used. It will be created in the ".minecraft/confg/oxygen/" folder after the first launch of the game. The parameters of this config are synchronized with the client when connected to the server.

_The type of value specified in brackets_

**Parameters**

"data_save_delay_minutes" (int) - 

Interval of data recording (active offers and sales history) in minutes. Data is recorded only when there is a change.

"max_offers_per_player" (int) -

The maximum number of active offers for a player. This value can be overridden by the privilege system.

"items_per_offer_max_amount" (int) -

The maximum number of items for a transaction. When set to "-1", the maximum stack size of the item will be used. This value can be overridden by the privilege system.

"price_max_value" (long) -

Maximum offer value. This value can be overridden by the privilege system.

"offer_expire_time_hours" (int) -

Offer expiration time in hours. After this time, the transaction will be canceled (during server restart) (the item will be returned to the owner).

"enable_sales_history" (boolean) -

Determines whether the sales history is active. If set to true, sale information will be recorded in the history and will be available to all players during the storage period of the record.

"enable_sales_history_sync" (boolean) - 

Determines whether the synchronization of purchase history with players is active. If set to true, the purchase history will be synchronized with all players.

"sales_history_expire_time_hours" (int) -

The storage time of the sale record in the history in hours. After this time, the record will be deleted (during server restart).

"offer_creation_fee_percent" (int) -

The offer creation fee as a percentage of the cost. This value can be overridden by the privilege system.

"offer_sale_fee_percent" (int) -

Commission for the sale of an item as a percentage of the cost. This value can be overridden by the privilege system.

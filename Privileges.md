# Oxygen: Trade Privileges

Privilege System general information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System)

Privileges added by **Market**:

 - "market:maxOffersPerPlayer" [id - 1000, type - BOOLEAN] - the maximum number of offers per player at a time
 - "market:marketAccess" [id - 1001, type - BOOLEAN] - the ability to access the trading menu
 - "market:salesHistoryAccess" [id - 1002, type - BOOLEAN] - the ability to access the global purchase history
 - "market:marketMenuOperatorOptions" [id - 1003, type - BOOLEAN] - the ability to use additional options for the operator in the trade menu (cancel/remove offers)
 - "market:itemsPerOfferMaxAmount" [id - 1010, type - BOOLEAN] - the maximum number of items that can be sold in one transaction
 - "market:priceMaxValue" [id - 1011, type - BOOLEAN] - maximum offer price
 - "market:offerCreationFeePercent" [id - 1020, type - BOOLEAN] - fee for creating an offer (percentage of the total price)
 - "market:offerSaleFeePercent" [id - 1021, type - BOOLEAN] - commission on the sale (percentage of the total price)
 
Privilege values override the corresponding configuration settings.
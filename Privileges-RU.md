# Привилегии Oxygen: Trade

Общие сведения о системе привилегий: [ссылка](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System-RU)

Привилегии, добавляемые Trade:

 - "trade:maxOffersPerPlayer" [id - 1000, type - BOOLEAN] - макимальное количество сделок на игрока
 - "trade:marketAccess" [id - 1001, type - BOOLEAN] - возможность доступа к меню торговли
    Если "false" игрок не сможет просматривать товары и совершать операции в меню торговли. По умолчанию все игроки имеют доступ к меню торговли.
 - "trade:salesHistoryAccess" [id - 1002, type - BOOLEAN] - возможность доступа к глобальной истории покупок
 - "trade:tradeMenuOperatorOptions" [id - 1003, type - BOOLEAN] - возможность использовать дополнительные опции для оператора в меню торговли (отмена/удаление сделок)
 - "trade:itemsPerOfferMaxAmount" [id - 1010, type - BOOLEAN] - максимальное количество предметов, которое можно продать за одну сделку
 - "trade:priceMaxValue" [id - 1011, type - BOOLEAN] - максимальная стоимость сделки
 - "trade:offerCreationFeePercent" [id - 1020, type - BOOLEAN] - денежный сбор за создание сделки (процент от стоимости)
 - "trade:offerSaleFeePercent" [id - 1021, type - BOOLEAN] - комиссия с продажи (процент от стоимости)
 
Значения привилегий переопределяют соответствующие параметры конфигурации.
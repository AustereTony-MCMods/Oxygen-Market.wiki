# Привилегии Oxygen: Trade

Общие сведения о системе привилегий: [ссылка](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privilege-System-RU)

Привилегии, добавляемые **Market**:

 - "market:maxOffersPerPlayer" [id - 1000, type - BOOLEAN] - макимальное количество сделок на игрока
 - "market:marketAccess" [id - 1001, type - BOOLEAN] - возможность доступа к меню торговли
    Если "false" игрок не сможет просматривать товары и совершать операции в меню торговли. По умолчанию все игроки имеют доступ к меню торговли.
 - "market:salesHistoryAccess" [id - 1002, type - BOOLEAN] - возможность доступа к глобальной истории покупок
 - "market:tradeMenuOperatorOptions" [id - 1003, type - BOOLEAN] - возможность использовать дополнительные опции для оператора в меню торговли (отмена/удаление сделок)
 - "market:itemsPerOfferMaxAmount" [id - 1010, type - BOOLEAN] - максимальное количество предметов, которое можно продать за одну сделку
 - "market:priceMaxValue" [id - 1011, type - BOOLEAN] - максимальная стоимость сделки
 - "market:offerCreationFeePercent" [id - 1020, type - BOOLEAN] - денежный сбор за создание сделки (процент от стоимости)
 - "market:offerSaleFeePercent" [id - 1021, type - BOOLEAN] - комиссия с продажи (процент от стоимости)
 
Значения привилегий переопределяют соответствующие параметры конфигурации.
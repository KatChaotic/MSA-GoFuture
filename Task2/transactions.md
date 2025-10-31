### <a name="_b7urdng99y53"></a>**Название задачи:** Таблица Saga-транзакций

[◀ Назад](/README.md)

## Транзакции

![](./gofuture-transations.drawio.png)

| Транзакция | Описание | Тип | Компенсаций | 
| --- | --- | --- | --- |
| **BookingCreated** | Пассажир начинает оформлять заказ | Компенсируемая | BookingCanceled |
| **BookingConfirmed** | Пассажир подтвердил поездку | Компенсируемая | BookingCanceled |
| **PaymentReservation** | Резервирование денег на банковском счету | Компенсируемая | PaymentReservationCanceled |
| **FraudDetection** | Обнаружение фрода | Повторяемая | |
| **DriverSearching** | Поиск водителя | Повторяемая | |
| **DriverAssigned** | Водитель назначен | Компенсируемая | DriverUnassigned |
| **DriverArrived** | Водитель прибыл на точку | Необратимая | |
| **RideStarted** | Поездка начата | Необратимая |  |
| **PaymentWithdraw** | Окончательное списание денег | Необратимая | |
| **PaymentRefund** | Возмещение средств | Необратимая |  |
| **BookingDebt** | Неудалось списать деньги, повторяет оплату позже | Повторяемая |  |
| **PromoCodeCreated** | Был создан промокод, т.к. не удалось произвести полноценный возврат | Компенсируемая | PromoCodeRejected |
| **RideCompleted** | Поездка была завершена | Необратимая |  |
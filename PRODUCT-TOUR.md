# Product tour

[Mahmoud Khairy](https://github.com/mahmoudkhairy159/mahmoudkhairy159) · Senior Full-Stack Developer

These examples use sample data. You can follow both workflows without signing in, entering payment information or submitting a reservation.

## CartJoin · One payment, separate shipments

A customer buys from two vendors. Each vendor ships independently, but the customer chooses delivery once and receives one invoice. The screen below compares a paid courier with free pickup. The preferred day is a request, so selecting it does not promise a delivery date.

| English | العربية |
| --- | --- |
| ![English shipping method and delivery day](https://raw.githubusercontent.com/mahmoudkhairy159/CartJoin-Client-Docs/b0c4db7dc00f4a95daf5221649be023969277119/public/screenshots/checkout-delivery-quote-en.webp) | ![اختيار طريقة الشحن وموعد التسليم بالعربية](https://raw.githubusercontent.com/mahmoudkhairy159/CartJoin-Client-Docs/b0c4db7dc00f4a95daf5221649be023969277119/public/screenshots/checkout-delivery-quote-ar.webp) |

**If stock changes before payment**, the Laravel transaction can roll back the whole order. The buyer can retry without paying for a partial basket. If the connection drops after an order is accepted, the Angular storefront can repeat the request with its original key to retrieve that invoice.

[Follow the checkout guide](https://github.com/mahmoudkhairy159/CartJoin-Client-Docs/blob/master/content/docs/en/features/checkout.mdx) · [Inspect the Angular retry tests](https://github.com/mahmoudkhairy159/CartJoin-Storefront-Frontend/blob/master/src/app/features/checkout/checkout.store.spec.ts) · [See the Laravel rollback tests](https://github.com/mahmoudkhairy159/CartJoin-Backend/blob/master/Modules/Invoice/Tests/Feature/CheckoutAtomicityTest.php)

## Miaadna

A family wants to book a photography session. Miaadna shows the studio’s available times in the Cairo time zone. Customers can choose a photographer or take the first available slot. The Arabic screen reads right to left, including the calendar and the staff choices.

<p align="center">
  <img src="assets/miaadna-booking-en.webp" width="260" alt="Miaadna booking page in English with a family session, photographer choices and available times">
  &nbsp;&nbsp;
  <img src="assets/miaadna-booking-ar.webp" width="260" alt="صفحة الحجز في ميعادنا لاختيار المصوّر ووقت جلسة تصوير عائلية">
</p>

[Try Miaadna](https://miaadna.com/en) · [English tour](https://miaadna.com/en/for/personal-calendar) · [العرض بالعربية](https://miaadna.com/ar/for/personal-calendar)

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

## Mi’ad · Same appointment, different language

A customer wants a photography session in Cairo. The calendar shows the studio’s local time. Switching from English to Arabic changes the reading direction, date labels and navigation. The booking still refers to the same time.

<p align="center">
  <img src="https://raw.githubusercontent.com/mahmoudkhairy159/Miad-Case-Study/5f5c90ce945a2d2729b5dde57abc2274a41c91f5/assets/booking-en.webp" width="260" alt="Mi’ad in English, showing a photography appointment in Cairo">
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/mahmoudkhairy159/Miad-Case-Study/5f5c90ce945a2d2729b5dde57abc2274a41c91f5/assets/booking-ar.webp" width="260" alt="صفحة حجز جلسة تصوير بتوقيت القاهرة">
</p>

**What if the booking confirmation never arrives?** The [standalone React example](https://github.com/mahmoudkhairy159/Miad-Case-Study#run-the-example) lets you simulate a lost response, switch languages and retry. The original receipt returns, and the appointment count stays at one. The [PostgreSQL test](https://github.com/mahmoudkhairy159/Miad-Case-Study/blob/main/tests/overlap.test.ts) explores a different problem, when two bookings overlap.

[English tour](https://commitserve.com/en/for/personal-calendar) · [العرض بالعربية](https://commitserve.com/ar/for/personal-calendar) · [Architecture and tests](https://github.com/mahmoudkhairy159/Miad-Case-Study)

![Mahmoud Khairy, Senior Full-Stack Developer](assets/mahmoud-khairy.png)

[**Download my CV**](https://raw.githubusercontent.com/mahmoudkhairy159/mahmoudkhairy159/master/Mahmoud_Khairy_Senior_Full_Stack_Developer_Public.pdf) · [LinkedIn](https://www.linkedin.com/in/mahmoud-khairy-753b841b4/) · [**Product tour**](https://github.com/mahmoudkhairy159/mahmoudkhairy159/blob/master/PRODUCT-TOUR.md) · [Explore CartJoin](https://platform-cart-join.mahmoud-khairy.com/en) · [Try Mi’ad](https://commitserve.com/en)

I build web applications in English and Arabic with **Laravel, Angular, React, Next.js and TypeScript**. I lead backend development at MENT’ECH, where I design APIs for mobile applications, review code and mentor developers. My independent work covers the full path from data modeling and interface design through testing and deployment.

Based in **Giza, Egypt**. Open to **Senior Full-Stack Developer** roles in Egypt and the Gulf, and to international remote teams.

## Selected engineering work

### CartJoin · One checkout across multiple vendors

A shopper pays once, while each vendor needs a separate order. I built the Angular storefront and dashboards, the Laravel API and the bilingual guides. I designed the checkout around recovery from stock changes and lost responses.

| What happens | How I handled it | Explore the code |
| --- | --- | --- |
| A shopper retries after losing the connection | Angular reuses the pending request key. Laravel checks it against the tenant and buyer before creating another order. | [Angular state](https://github.com/mahmoudkhairy159/CartJoin-Storefront-Frontend/blob/master/src/app/features/checkout/checkout.store.ts) · [Checkout service](https://github.com/mahmoudkhairy159/CartJoin-Backend/blob/master/Modules/Invoice/App/Services/CheckoutService.php) |
| Stock runs out at the second vendor | The API rolls back the invoice and vendor orders together. Payment starts after the transaction commits. | [Rollback and retry tests](https://github.com/mahmoudkhairy159/CartJoin-Backend/blob/master/Modules/Invoice/Tests/Feature/CheckoutAtomicityTest.php) |
| A vendor switches stores as a report loads | The dashboard cancels in-flight requests so late responses cannot replace the new store’s report. | [Workspace regression tests](https://github.com/mahmoudkhairy159/CartJoin-Vendor-Dashboard-Frontend/blob/master/src/app/features/reports/pages/report-view/report-workspace-snapshot-read-cancellation.spec.ts) |

[Laravel API](https://github.com/mahmoudkhairy159/CartJoin-Backend) · [Storefront](https://github.com/mahmoudkhairy159/CartJoin-Storefront-Frontend) · [Merchant onboarding](https://github.com/mahmoudkhairy159/CartJoin-Platform-Frontend) · [Admin](https://github.com/mahmoudkhairy159/CartJoin-Admin-Dashboard-Frontend) · [Tenant](https://github.com/mahmoudkhairy159/CartJoin-Tenant-Dashboard-Frontend) · [Vendor](https://github.com/mahmoudkhairy159/CartJoin-Vendor-Dashboard-Frontend) · [Product guides](https://github.com/mahmoudkhairy159/CartJoin-Client-Docs) · [MySQL lock check](https://github.com/mahmoudkhairy159/CartJoin-Backend/tree/master/tests/Integration/checkout-lock)

### Mi’ad · Appointment scheduling across time zones

I built a React and Next.js calendar that displays availability in each business’s local time. A Laravel API handles reservations, and PostgreSQL checks for overlapping appointments. The [public case study](https://github.com/mahmoudkhairy159/Miad-Case-Study) includes a standalone TypeScript example, a bilingual product tour and executable tests.

[Compare the English and Arabic screens](https://github.com/mahmoudkhairy159/Miad-Case-Study#the-same-booking-in-two-languages) · [Inspect the database constraint](https://github.com/mahmoudkhairy159/Miad-Case-Study/blob/main/example.sql) · [Run the example](https://github.com/mahmoudkhairy159/Miad-Case-Study#run-the-example)

### Laravel starters and e-commerce APIs

| Project | What to explore |
| --- | --- |
| [Modular API starter](https://github.com/mahmoudkhairy159/laravel-modular-api-starter) | Trace a localized FAQ request through Laravel 12 modules and explore separate JWT authentication for users and admins. |
| [Admin dashboard starter](https://github.com/mahmoudkhairy159/laravel-admin-dashboard-starter) | Manage accounts and multilingual settings in Blade, then read the settings through a versioned JSON API. |
| [Modular e-commerce API](https://github.com/mahmoudkhairy159/laravel-modular-ecommerce-api) | Follow an item from the catalog into the cart and through order creation across ten modules. |
| [Multivendor marketplace API](https://github.com/mahmoudkhairy159/laravel-multivendor-marketplace-api) | Compare customer, vendor and admin routes for product variants, stock, shipping and payments. |

### [Laravel Tasks](https://github.com/mahmoudkhairy159/laravel-tasks) · Four Laravel applications and a native PHP explorer

I built a [task management API](https://github.com/mahmoudkhairy159/laravel-tasks/tree/main/task-management-api) with separate roles for users and administrators and an [e-commerce API](https://github.com/mahmoudkhairy159/laravel-tasks/tree/main/daftra-ecommerce) that checks stock before checkout. The [real-time dashboard](https://github.com/mahmoudkhairy159/laravel-tasks/tree/main/realtime-dashboard) uses WebSockets to notify administrators when someone registers. The [personal to-do app](https://github.com/mahmoudkhairy159/laravel-tasks/tree/main/todo-app) uses Laravel’s scheduler to send email reminders.

I also built a [GitHub repository explorer](https://github.com/mahmoudkhairy159/laravel-tasks/tree/main/native-php-github-explorer) in plain PHP and JavaScript. It filters public repositories by language, creation date and star count without reloading the page.

## Professional projects

| Product | My contribution |
| --- | --- |
| [Edge Innovation Center](https://www.linkedin.com/in/edge-innovation-center-68276a156/) · [App Store](https://apps.apple.com/eg/app/edge-innovation-center/id6759037991) | Designed Laravel APIs for facility reservations at Edge Innovation Center and [Raya Smart Buildings](https://www.linkedin.com/company/raya-smart-buildings/). |
| [Real Deal Egypt](https://apps.apple.com/eg/app/real-deal-egypt/id6754966163) | Built Laravel services for live vehicle bidding, vendor inventory and subscriptions. |
| [Al-Ouf](https://apps.apple.com/eg/app/al-ouf/id6757753956) · [Driver app](https://apps.apple.com/eg/app/al-ouf-driver/id6754535640) | Built a multi-tenant fleet API with Laravel Octane and Swoole. |
| [Envirdian](https://www.envirdian.com/) | Integrated QR login, Skolon single sign-on and role-based access for Nordic schools. |
| [GeoFika](https://www.geofika.com/) | Developed a multilingual publishing backend for research, articles and events. |
| [Wardlin](https://wardlin.com/) · [Naya](https://nayauae.com/) | Built Wardlin’s Next.js and TypeScript portfolio site and integrated it with Laravel. Optimized Laravel features for Naya. |
| [Mushor Technology](https://mushor.com/) · [Alshawi Charity](https://alshawicharity.org.sa/) | Built a corporate website and a donation platform with Laravel and Vue.js. |
| [AbuDiyab Car Rental](https://www.rent.abudiyab.com.sa/) | Implemented bookings, payments and access controls with Angular and Laravel. |

## Tools I use

| Area | Technologies |
| --- | --- |
| Frontend | TypeScript, JavaScript, Angular, RxJS, React, Next.js, Vue.js, HTML, CSS |
| Backend | PHP, Laravel, Octane, Swoole, REST APIs, queues |
| Data | MySQL, PostgreSQL, Oracle Database, Redis |
| Testing and delivery | PHPUnit, Playwright, Docker, Kubernetes, GitLab CI/CD, GitHub Actions, AWS S3 |

## Experience

| Dates | Team | Role |
| --- | --- | --- |
| Aug 2025 – present | MENT’ECH | Senior Backend Developer |
| Nov 2023 – Dec 2026 | Wardlin | Senior Backend Developer, full-time until the transition to part-time in Aug 2025 |
| Jan 2025 – Aug 2025 | Tap | Backend Developer, remote contract |
| Mar 2023 – Jan 2025 | Mushor Technology | Backend Developer, remote part-time |
| Jan 2023 – Nov 2023 | AbuDiyab IT Services | Software Engineer |

**Cairo University** · B.Sc. in Computer Science, minor in Information Systems

[Contact me on LinkedIn](https://www.linkedin.com/in/mahmoud-khairy-753b841b4/) · [CV (PDF)](https://raw.githubusercontent.com/mahmoudkhairy159/mahmoudkhairy159/master/Mahmoud_Khairy_Senior_Full_Stack_Developer_Public.pdf)

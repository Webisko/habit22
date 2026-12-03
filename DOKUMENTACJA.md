# Dokumentacja techniczna projektu Habit22

Kompletna, żywa dokumentacja techniczna monorepo **Habit22** (`habit22-dev`), opracowana w standardzie 10 sekcji dla architektury **Astro + React Islands + Laravel + Filament CMS**.

> [!NOTE]
> Plik `CREDENTIALS_LOCAL.md` oraz pliki `.env` zawierające hasła i sekrety produkcyjne są celowo wykluczone z tej dokumentacji. Niniejszy dokument opisuje wyłącznie architekturę, strukturę kodu, kontrakty API oraz wymagane nazwy zmiennych środowiskowych.

---

## 1. Założenia, cel biznesowy i profil projektu

| Parametr | Wartość |
|---|---|
| **Klient / Marka** | **Habit22** ([habit22.eu](https://habit22.eu)) |
| **Kontakt marki** | `kontakt@habit22.eu` |
| **Realizacja techniczna** | **Webisko** (`admin@webisko.pl`) |
| **Branża i oferta** | Ręcznie szyte torby projektowe i akcesoria ze 100% naturalnego lnu oraz bawełny dla dziewiarek i rękodzielników |
| **Typ architektury** | **Headless E-Commerce (SSG + REST API + CMS)** |
| **Segmenty sprzedaży** | **D2C** (klienci indywidualni, goście i konta klientów) oraz **B2B** (firmy z NIP, GUS BIR / Biała Lista MF, VIES Reverse Charge, JDG uprzywilejowane) |
| **Rynki i języki** | Polska oraz rynki UE — pełna dwujęzyczność **PL** / **EN** |
| **Waluty** | **PLN** (domyślna) z obsługą wielowalutowości i przeliczników w backendzie |
| **Adresy docelowe** | Storefront: `https://habit22.eu` <br> Panel CMS i API: `https://panel.habit22.eu` *(subdomena oczekuje na delegację rekordu DNS `A` w kolejnym etapie wdrożenia)* |

### Profil oferty i logika domenowa marki
Flagową linię produktów Habit22 stanowią ręcznie szyte torby projektowe z usztywnianym dnem, trzema kieszeniami wewnętrznymi na druty i akcesoria oraz bawełnianymi taśmami nośnymi:
- **Kratka Vichy** (`H22-VICHY`, slug `kratka-vichy`) — kolekcja Gingham / Vichy,
- **Szałwiowa zieleń** (`H22-SAGE`, slug `szalwiowa-zielen`) — kolekcja Eucalyptus / Linen,
- **Głęboki granat** (`H22-NAVY`, slug `gleboki-granat`) — kolekcja Ginkgo / Navy.

Każdy model dostępny jest w trzech modułowych wariantach rozmiarowych (`22`, `33`, `44`) z osobnymi kodami SKU, cenami oraz stanami magazynowymi.

---

## 2. Stos technologiczny i architektura

### Warstwa frontendowa (katalog główny `/`)
Wersje zweryfikowane w `package.json` i `package-lock.json`:
- **Astro `7.4.13`** (`^7.3.2`) — generator statyczny (SSG), `ClientRouter` (View Transitions), integracje `@astrojs/react` (`^6.0.5`) i `@astrojs/sitemap` (`^3.7.4`).
- **React `19.3.1`** (`^19.3.0`) + `react-dom` — interaktywne wyspy (`client:load`, `client:idle`, `client:visible`).
- **Tailwind CSS `4.3.5`** (`^4.3.3`) z wtyczką `@tailwindcss/vite` (`4.3.5`) i `autoprefixer` (`^10.5.5`).
- **TypeScript `5.9.3`** (`^5.8.3`).
- **Nanostores `1.5.4`** (`^1.5.3`) + `@nanostores/persistent` (`^1.3.5`) + `@nanostores/react` (`^2.0.1`) — lekki stan koszyka (`habit22_cart`), sesji (`habit22_logged_in`, `habit22_profile`) i powiadomień toast.
- **Leaflet `1.9.4`** (`@types/leaflet ^1.9.22`) — darmowa, interaktywna mapa Paczkomatów InPost oparta o kafelki OpenStreetMap.
- **Motion `12.43.0`** — animacje interfejsu, modale oraz szuflada koszyka.
- **Lucide React `0.546.0`** — ikony UI; **`react-markdown` `^10.1.0`** + **`remark-gfm` `^4.0.1`** — renderowanie dokumentów prawnych z plików Markdown.

### Warstwa backendowa i CMS (`backend/`)
Wersje zweryfikowane w `backend/composer.json` i `backend/composer.lock`:
- **PHP `8.4.22`** (wymaganie minimalne w `composer.json`: `^8.3`).
- **Laravel Framework `v13.45.0`** (`^13.0`).
- **Filament CMS `v5.12.4`** (`^5.6`).
- **Livewire `v4.4.11`**.
- **Laravel Sanctum `v4.5.0`** (`^4.0`) — tokeny Bearer dla kont klientów.
- **Laravel Reverb `v1.14.0`** (`^1.10`) — WebSockets dla powiadomień w czasie rzeczywistym w panelu admina.
- **Filament Breezy `v3.2.9`** (`^3.2`) — profil administratora oraz weryfikacja dwuetapowa (2FA).
- **Spatie Laravel Translatable `6.14.1`** (`^6.14`) — tłumaczenia kolumn JSON (`pl`/`en`).
- **Spatie Laravel Backup `10.3.3`** (`^10.3`) — kopie zapasowe aplikacji i bazy danych.
- **Stripe PHP SDK `v20.3.2`** (`^20.2`) — obsługa sesji Checkout, zwrotów i weryfikacji webhooków.
- **Barryvdh Laravel DomPDF `v3.1.2`** (`^3.1`) oraz autorski `MinimalPdfGenerator` — generowanie faktur VAT i proform PDF.
- **Baza danych**: SQLite w trybie wydajnościowym WAL (`DB_JOURNAL_MODE=wal`, `DB_BUSY_TIMEOUT=5000`, `DB_SYNCHRONOUS=normal`), z zachowaniem pełnej zgodności z MySQL/MariaDB.

### Design system, kolorystyka, typografia i i18n
- **Układ kolorystyczny**:
  - **Storefront**: `Single-Mode` oparty na ciepłej palecie naturalnego lnu — tło `#FAF7F2`, tekst główny i przyciski `#2C2119`, hover `#1A140F`, powierzchnie pomocnicze `#EBE2D3` / `#E6DCC9`, tekst drugorzędny `#8C7C6D`.
  - **Panel Filament CMS**: domyślnie tryb jasny (`ThemeMode::Light` w `AdminPanelProvider.php`) z możliwością przełączenia na tryb ciemny (`darkMode()` + przełącznik w górnym pasku).
- **Czcionki (RODO Zero-Leak — hostowane lokalnie)**:
  - Storefront ładuje lokalne pliki `.woff2` z `public/fonts/fonts.css`: **`Jost`** (`--font-sans`, wagi `300`, `400`, `500`, `600`) oraz **`Playfair Display`** (`--font-serif`, wagi `400`, `500`, `600`). Brak odwołań do zewnętrznego Google Fonts CDN.
  - Panel Filament używa lokalnie serwowanego fontu **`Instrument Sans`** (`css/fonts.css`).
- **Wielojęzyczność (`i18n`)**:
  - Konfiguracja w `astro.config.mjs`: `defaultLocale: 'pl'`, `locales: ['pl', 'en']`, `prefixDefaultLocale: false` (wersja PL w katalogu głównym `/`, wersja EN pod `/en/`).
  - Mapa przetłumaczonych ścieżek (`ROUTE_MAP`) w `src/i18n/utils.ts` obsługuje m.in. `/kolekcja` ↔ `/en/shop`, `/o-marce` ↔ `/en/about`, `/dziennik` ↔ `/en/journal`, `/produkt/[slug]` ↔ `/en/product/[slug]`, `/zamowienie` ↔ `/en/checkout`, `/konto` ↔ `/en/account`, `/logowanie` ↔ `/en/login`.
- **Odporność budowania SSG (`apiClient.ts`)**:
  - Klient `src/data/apiClient.ts` komunikuje się z REST API z 2-sekundowym limitem czasu (`AbortController`) oraz obsługą wyjątków. W razie niedostępności backendu podczas `astro build` wykorzystywane są dane awaryjne z `src/data/products.ts` i `src/i18n/translations.ts`.

---

## 3. Struktura katalogów i kluczowych plików

```text
habit22-dev/
├── .github/workflows/deploy.yml          # Workflow CI/CD budujący statyczny dist/ dla GitHub Pages
├── astro.config.mjs                      # Konfiguracja Astro 7, i18n (pl/en), sitemap, Vite + Tailwind v4
├── package.json                          # Zależności i skrypty frontendu (dev, build, preview, lint)
├── DOKUMENTACJA.md                       # Niniejsza dokumentacja techniczna
├── public/                               # Zasoby statyczne kopiowane 1:1 do dist/
│   ├── .htaccess                         # Reguły Apache/LiteSpeed: HTTPS, non-www, blokada plików wrażliwych, cache
│   ├── fonts/                            # Lokalne fonty Jost i Playfair Display (.woff2 + fonts.css)
│   ├── llms.txt & llms-full.txt          # Pliki informacyjne dla modeli językowych
│   ├── robots.txt                        # Statyczny robots.txt warstwy frontendowej
│   ├── *.webp                            # Zdjęcia produktów, bohaterów i wpisów w formacie WebP
│   └── *.md                              # Regulaminy i polityki prywatności/cookies (PL i EN)
├── src/
│   ├── index.css                         # Tokeny @theme, reguły globalne, style checkboxów i animacji
│   ├── layouts/Layout.astro              # Główny układ: SEO, hreflang, JSON-LD, lokalne fonty, wyspy globalne
│   ├── components/                       # Komponenty Astro i wyspy React 19
│   │   ├── Header.tsx, Footer.astro, BackToTop.astro, CookieBanner.astro
│   │   ├── CartDrawer.tsx, CheckoutForm.tsx, InPostMapModal.tsx, OrderSummary.tsx
│   │   ├── FeaturedProduct.tsx, ProductPrice.tsx, ProductSelector.tsx
│   │   ├── LoginForm.tsx, AccountDetails.tsx, SetNewPasswordForm.tsx
│   │   └── MarkdownView.tsx, ToastContainer.tsx
│   ├── data/
│   │   ├── apiClient.ts                  # Bezpieczny klient REST API z timeoutem 2s i obsługą błędów
│   │   └── products.ts                   # Statyczny fallback katalogu produktów
│   ├── i18n/
│   │   ├── translations.ts               # Słowniki tekstów interfejsu oraz treści fallbackowych (PL/EN)
│   │   └── utils.ts                      # ROUTE_MAP, getLocalizedPath(), getAlternatePath()
│   ├── pages/                            # Strony Astro PL (/) oraz EN (/en/*), w tym dynamiczne [slug].astro
│   ├── stores/                           # Nanostores: auth.ts, cart.ts, currency.ts, toast.ts
│   ├── templates/                        # Współdzielone szablony podstron (Home, Shop, Product, Journal, FAQ, Contact, Policy, ThankYou)
│   └── types/api.ts                      # Kontrakty typów TypeScript dla odpowiedzi API
└── backend/                              # Aplikacja Laravel 13 + Filament 5 CMS
    ├── .env.example                      # Wzorzec konfiguracji zmiennych środowiskowych backendu
    ├── composer.json & composer.lock     # Zależności PHP (Laravel 13.45.0, Filament 5.12.4, Livewire 4.4.11)
    ├── bootstrap/app.php                 # Rejestracja tras i globalnych middleware (w tym alias ops.auth)
    ├── app/
    │   ├── Console/Commands/             # Komendy CLI (anulowanie zamówień, porzucone koszyki, subskrybenci)
    │   ├── Domain/                       # Logika domenowa: Admin, Analytics, Commerce (Accounting, Checkout, Enums, Fulfillment, Inventory, Logistics, Payments, Pricing), Communication, Customers, Imports, Operations, Storefront
    │   ├── Events/ & Listeners/ & Jobs/  # Zdarzenia (OrderPaid), kolejki (fakturowanie, newsletter, analityka, sitemap)
    │   ├── Filament/
    │   │   ├── Pages/                    # Kokpit (StoreDashboard), Analityka (AnalyticsOverview), Status systemu (OperationsHealth), Auth/*
    │   │   └── Resources/                # 26 zasobów CRUD pogrupowanych wg modułów
    │   ├── Http/
    │   │   ├── Controllers/Api/          # 36+ kontrolerów REST API (katalog, koszyk, checkout, B2B, webhooki, ops health)
    │   │   ├── Controllers/Admin/        # Eksporty CSV, etykiety PDF InPost/ORLEN, kolejność paska bocznego
    │   │   ├── Controllers/*.php         # SitemapController, RobotsController, OgImageController, NewsletterConfirm/Unsubscribe
    │   │   ├── Middleware/               # AddSecurityHeaders, AddNoindexHeaders, SetLocaleMiddleware, StoreMaintenanceMode, VerifyOpsToken
    │   │   └── Resources/                # Transformatory JsonResource (Product, Category, BlogPost, ContentPage, FaqItem)
    │   ├── Mail/ & Notifications/        # Szablony powiadomień e-mail (zamówienia, zwroty, Double Opt-In, back-in-stock)
    │   ├── Models/                       # 42 modele Eloquent
    │   ├── Observers/ & Policies/        # AuditLogObserver, ProductObserver, ProductVariantObserver, 22 polityki RBAC
    │   ├── Providers/Filament/           # AdminPanelProvider.php (konfiguracja panelu /admin, Breezy 2FA)
    │   └── Support/                      # StoreSettings, GusClient, ViesValidator, VatOssHelper, TaxHelper, MinimalPdfGenerator, JsonLdHelper, SitemapGenerator, ImageOptimizer
    ├── config/                           # shop.php, services.php, cors.php, filesystems.php itp.
    ├── database/
    │   ├── migrations/                   # 62 pliki migracji (57 tabel w aktywnej bazie SQLite)
    │   ├── factories/                    # Fabryki modeli dla testów
    │   └── seeders/                      # Habit22DatabaseSeeder, EmailTemplateSeeder, OrderRelationsSeeder
    ├── public/.htaccess                  # Przekierowanie /admin -> /admin/orders oraz front controller Laravel
    ├── routes/                           # api.php, web.php, console.php, channels.php
    └── tests/                            # 28 plików testów Feature + testy Unit (148 testów, 723 asercje)
```

---

## 4. Baza danych i modele Eloquent

W bazie SQLite (`backend/database/database.sqlite`) funkcjonuje **57 tabel** utworzonych przez **62 migracje** oraz **42 modele Eloquent** w `backend/app/Models/`.

> [!NOTE]
> Plik `.antigravity/schema.md` nie został jeszcze wygenerowany w tym repozytorium. Aktualny stan schematu został zweryfikowany bezpośrednio na podstawie migracji, modeli oraz struktury `database.sqlite`.

### Zestawienie głównych tabel i modeli

| Obszar | Tabele w bazie danych | Kluczowe modele i powiązania |
|---|---|---|
| **Katalog produktów** | `products`, `product_variants`, `product_options`, `product_option_values`, `product_variant_option_value`, `product_categories`, `product_product_category`, `product_attributes`, `product_attribute_product`, `product_attribute_product_category`, `product_price_histories`, `product_relations`, `product_bundle_items`, `product_custom_prices`, `product_reviews`, `back_in_stock_subscriptions` | `Product` (1:N warianty, opcje, historia cen, opinie, elementy pakietu; M:N kategorie, atrybuty, produkty powiązane), `ProductVariant`, `ProductCategory`, `ProductPriceHistory` |
| **Koszyk i sprzedaż** | `carts`, `cart_items`, `orders`, `order_items`, `order_fulfillment_actions`, `order_returns`, `order_return_items`, `coupons`, `payment_transactions`, `invoices` | `Cart` → `CartItem`; `Order` (N:1 `User`, N:1 `Coupon`, 1:N `OrderItem`, `OrderFulfillmentAction`, `PaymentTransaction`, `OrderReturn`, `Invoice`, morphMany `AdminActivityLog`) |
| **Klienci i dostęp** | `users`, `customer_profiles`, `customer_addresses`, `wishlists`, `personal_access_tokens`, `password_reset_tokens`, `breezy_sessions`, `passkeys` | `User` (1:1 `CustomerProfile`, 1:N `Order`, `CustomerAddress`, `OrderReturn`, `Wishlist`), `CustomerAddress` |
| **Treści, SEO i komunikacja** | `blog_posts`, `content_pages`, `faq_items`, `redirect_rules`, `contact_inquiries`, `newsletter_subscribers`, `newsletter_campaigns`, `email_templates`, `transactional_email_logs` | `BlogPost`, `ContentPage`, `FaqItem`, `RedirectRule`, `ContactInquiry`, `NewsletterSubscriber`, `NewsletterCampaign`, `EmailTemplate` |
| **System, analityka i zgodność** | `store_settings`, `cookie_consents`, `integration_logs`, `admin_activity_logs`, `analytics_events`, `analytics_daily_aggregates`, `jobs`, `job_batches`, `failed_jobs`, `cache`, `cache_locks`, `sessions`, `migrations` | `StoreSetting`, `CookieConsent`, `IntegrationLog`, `AdminActivityLog`, `AnalyticsEvent`, `AnalyticsDailyAggregate`, `FailedJob` |

### Kolumny JSON i wielojęzyczność (`spatie/laravel-translatable`)
- **Modele z tłumaczeniami JSON (`HasTranslations`)**:
  - `Product`: `name`, `short_description`, `description`
  - `ProductCategory`: `name`, `description`
  - `BlogPost`: `title`, `excerpt`, `content`
  - `ContentPage`: `title`, `excerpt`, `content`
- **Główne kolumny JSON (`array` cast)**:
  - `orders`: `billing_address`, `shipping_address`, `metadata` (z bezpiecznym łączeniem `array_replace_recursive` w zdarzeniu `saving` modelu `Order`).
  - `products`: `gallery_image_paths`, `manual_tags`, `metadata` (również z ochronnym `array_replace_recursive`).
  - `store_settings`: `shipping_methods`, `shipping_zones`, `exchange_rates`, `integrations`, `metadata` (m.in. konfiguracja brandingu i nawigacji Filamenta).

### Statusy zamówień (`OrderResource`)
- **Status zamówienia (`status`)**: `draft` (Szkic), `placed` (Złożone), `shipped` (Wysłane — automatycznie ustawia `shipped_at`, wystawia PDF faktury dla pobrań COD i wysyła powiadomienie wysyłkowe), `completed` (Zakończone), `cancelled` (Anulowane — automatycznie zwraca stany magazynowe wariantów/produktów/pakietów i inicjuje procedurę zwrotu płatności `refundOrder`).
- **Status płatności (`payment_status`)**: m.in. `pending` (Oczekuje), `paid` (Opłacone — wyzwala generowanie pliku PDF faktury, e-mail potwierdzający oraz zdarzenie `OrderPaid`), `refunded`.
- **Status realizacji (`fulfillment_status`)**: śledzi stan wykonania poszczególnych akcji fulfillmentowych (`OrderFulfillmentAction`).

### Zasady ochrony historii danych
- **Miękkie usuwanie (`SoftDeletes`)** wdrożone w migracji `2026_06_27_200000_add_soft_deletes_to_tables.php` na 8 kluczowych tabelach: `users`, `customer_profiles`, `products`, `orders`, `blog_posts`, `content_pages`, `coupons`, `order_returns`.
- **Blokada usuwania zamówień w CMS**: `OrderResource::canDelete()` zwraca `false`, co chroni ciągłość numeracji księgowej.
- **Integralność referencyjna**: historyczne odwołania z tabel sprzedażowych stosują `nullOnDelete()` (m.in. `orders.user_id`, `orders.coupon_id`, `order_items.product_id`), dzięki czemu usunięcie konta użytkownika, kuponu lub produktu nie niszczy danych historycznych zamówienia; elementy czysto podrzędne (np. `order_items.order_id`) używają `cascadeOnDelete()`.

---

## 5. Panel administracyjny Filament CMS (`/admin`)

Panel administracyjny jest konfigurowany przez `AdminPanelProvider.php` pod ścieżką z `FILAMENT_PATH` (domyślnie `/admin`, uwierzytelnianie sesyjne + opcjonalne 2FA z `filament-breezy` pod `/admin/moj-profil`, polskie trasy resetu hasła `/admin/odzyskiwanie-hasla/prosba` i `/admin/odzyskiwanie-hasla/reset`, tryb SPA oraz nasłuch zdarzeń Reverb). Reguła w `backend/public/.htaccess` przekierowuje wejście na `/admin` bezpośrednio do `/admin/orders` (lub zdefiniowanego `homeUrl` `/admin/kokpit`).

### Mapa stron i 26 zasobów Filamenta

| Grupa nawigacji | Zasób / Strona | Slug URL w `/admin/...` | Model / Funkcja |
|---|---|---|---|
| *(Główna)* | **Kokpit** (`StoreDashboard`) | `/admin/kokpit` | Dzisiejszy przychód, zamówienia, porzucone koszyki, nowi klienci |
| **Sklep i sprzedaż** | **Zamówienia** (`OrderResource`) | `/admin/zamowienia` | Obsługa zamówień, edycja pozycji, etykiety InPost/ORLEN, PDF, eksport CSV |
| **Sklep i sprzedaż** | **Zwroty** (`OrderReturnResource`) | `/admin/zwroty` | Zgłoszenia RMA, zatwierdzanie i kwoty zwrotu |
| **Sklep i sprzedaż** | **Faktury** (`InvoiceResource`) | `/admin/faktury` | Rejestr wystawionych faktur VAT i proform PDF |
| **Sklep i sprzedaż** | **Porzucone koszyki** (`AbandonedCartResource`) | `/admin/porzucone-koszyki` | Monitorowanie i odzyskiwanie niedokończonych koszyków |
| **Sklep i sprzedaż** | **Kupony** (`CouponResource`) | `/admin/kupony` | Kody rabatowe procentowe i kwotowe |
| **Katalog produktów** | **Produkty** (`ProductResource`) | `/admin/produkty` | Zakładki: *Podstawowe dane* (PL/EN), *Ceny i Logistyka*, *Warianty i Atrybuty*, *Media i Promocja*, *Powiązania*, *Zgodność i SEO* |
| **Katalog produktów** | **Kategorie produktów** (`ProductCategoryResource`) | `/admin/kategorie-produktow` | Hierarchia kategorii z sortowaniem i tłumaczeniami PL/EN |
| **Katalog produktów** | **Atrybuty produktów** (`ProductAttributeResource`) | `/admin/atrybuty-produktow` | Definicje cech i wartości wariantowych |
| **Katalog produktów** | **Opinie o produktach** (`ProductReviewResource`) | `/admin/opinie-o-produktach` | Moderacja i publikacja opinii klientów |
| **Katalog produktów** | **Powiadomienia o dostępności** (`BackInStockSubscriptionResource`) | `/admin/powiadomienia-o-dostepnosci` | Lista zapisów na powrót wyprzedanych produktów/rozmiarów |
| **Klienci i kontakt** | **Klienci** (`CustomerResource`) | `/admin/klienci` | Profile klientów, segmenty lojalnościowe/hurtowe, eksport CSV |
| **Klienci i kontakt** | **Zapytania** (`ContactInquiryResource`) | `/admin/zapytania-kontaktowe` | Zgłoszenia z formularza kontaktowego (w tym pola JSON `payload`) |
| **Klienci i kontakt** | **Newsletter** (`NewsletterSubscriberResource`) | `/admin/subskrybenci-newslettera` | Baza subskrybentów ze statusem Double Opt-In, eksport CSV |
| **Treści i marketing** | **Blog** (`BlogPostResource`) | `/admin/wpisy-na-blogu` | Wpisy Dziennika (PL/EN), okładki, bio autora, bibliografia E-E-A-T, SEO/OG |
| **Treści i marketing** | **Strony** (`ContentPageResource`) | `/admin/strony-statyczne` | Podstrony informacyjne i dokumenty prawne (PL/EN) |
| **Treści i marketing** | **FAQ** (`FaqItemResource`) | `/admin/faq` | Pytania i odpowiedzi pogrupowane tematycznie dla schematu `FAQPage` |
| **Treści i marketing** | **Kampanie newslettera** (`NewsletterCampaignResource`) | `/admin/kampanie-newslettera` | Edytor i kolejkowana wysyłka kampanii mailingowych |
| **Treści i marketing** | **Analityka sklepu** (`AnalyticsOverview`) | `/admin/analityka` | Agregaty 7-dniowe: odsłony, wizyty, konwersja Kasa → Zakup, źródła ruchu |
| **System i logi** | **Ustawienia** (`StoreSettingResource`) | `/admin/ustawienia` | Zakładki: *Wygląd i Menu*, *System i Poczta*, *SEO i Blog*, *E-commerce*, *Płatności i Dostawa*, *Księgowość i Opinie*, *Kursy i Zaawansowane*, *Zgodność z AI Act* |
| **System i logi** | **Użytkownicy** (`UserResource`) | `/admin/uzytkownicy` | Konta personelu z rolami RBAC (`admin`, `manager`, `employee`, `customer`) |
| **System i logi** | **Status systemu** (`OperationsHealth`) | `/admin/status-systemu` | Monitoring nieudanych zadań, maili, gotowości integracji i alertów P24/Stripe |
| **System i logi** | **Dziennik zmian** (`AdminActivityLogResource`) | `/admin/dziennik-aktywnosci` | Audytowy log zmian wykonywanych w panelu CMS |
| **System i logi** | **Integracje i webhooki** (`IntegrationLogResource`) | `/admin/dziennik-integracji` | Historia wywołań P24, Stripe, InPost, ORLEN i księgowości |
| **System i logi** | **Maile transakcyjne** (`TransactionalEmailLogResource`) | `/admin/wyslane-emaile` | Rejestr wysłanych wiadomości systemowych i ich statusów |
| **System i logi** | **Szablony e-mail** (`EmailTemplateResource`) | `/admin/szablony-wiadomosci` | Edycja treści wiadomości transakcyjnych |
| **System i logi** | **Zgody na cookies** (`CookieConsentResource`) | `/admin/zgody-na-ciasteczka` | Audytowy rejestr zgód RODO na pliki cookies |
| **System i logi** | **Przekierowania** (`RedirectRuleResource`) | `/admin/przekierowania` | Reguły przekierowań 301 (tworzone też automatycznie przy zmianie sluga) |
| **System i logi** | **Nieudane zadania** (`FailedJobResource`) | `/admin/nieudane-zadania` | Podgląd i ponawianie błędnych zadań z kolejki (`FailedJobRetryService`) |

### Kluczowe mechanizmy CMS
- **Zakładki językowe**: pola `name`/`title`, `short_description`/`excerpt` oraz `description`/`content` w produktach, kategoriach, wpisach blogowych i stronach mają osobne zakładki `Polski` i `English`.
- **SEO i OpenGraph**: obsługa `seo_title`, `seo_description`, flagi `is_noindex`, pola `og_image`, automatycznego tworzenia reguł `RedirectRule` 301 przy zmianie sluga (`ProductObserver` / model `Product`, `BlogPost`, `ContentPage`) z zapobieganiem łańcuchom przekierowań.
- **Pliki publiczne i prywatne**: w `backend/config/filesystems.php` dysk `public` korzysta ze zmiennych `FILESYSTEM_PUBLIC_ROOT` / `FILESYSTEM_PUBLIC_URL` (zdjęcia produktów, galeria, dokumenty GPSR, branding CMS), natomiast dysk `local` (`storage/app/private`) i `storage/app/invoices/` przechowują prywatne dokumenty (wygenerowane faktury PDF oraz zasoby cyfrowe niedostępne z poziomu publicznego docroota).
- **Publikacja szkiców**: katalog publiczny filtruje rekordy przez `Product::scopePublicCatalog()` wymagający jednocześnie `is_active = true`, `is_visible = true`, `is_purchasable = true` oraz `published_at <= now()` (lub `null`).

---

## 6. Moduły biznesowe, ścieżka zakupowa i logika działania

### Koszyk i wycena Zero-Trust
1. **Warstwa klienta (`src/stores/cart.ts`)**: koszyk przechowywany jest w `localStorage` pod kluczem `habit22_cart` (`CartDrawer.tsx`) i synchronizowany z backendem (`CartController`: `/api/cart`, `/api/cart/items`, automatyczne scalanie koszyka gościa z koszykiem konta po zalogowaniu).
2. **Kalkulacja serwerowa (`PricingEngine`, `POST /api/quote`)**: frontend nie decyduje o cenach końcowych — wszystkie pozycje, rabaty kuponowe, progi darmowej dostawy (`free_shipping_threshold`), stawki stref wysyłkowych oraz podatki wylicza backend.
3. **Cenniki segmentowe i indywidualne**: obsługiwane są segmenty `CustomerSegment` (`regular`, `staly_klient_5`, `staly_klient_8`, `hurt_30`) oraz indywidualne ceny `ProductCustomPrice` per użytkownik lub segment z ochroną mnożnika hurtowego (`wholesale_minimum_regular_price_multiplier`).

### Katalog, warianty, pakiety, Omnibus i Back-in-Stock
- **Warianty i pakiety**: obsługa wariantów rozmiarów (`22`, `33`, `44` z własnym SKU i stanem) oraz produktów typu `bundle` (`ProductBundleItem`), których dostępność wyliczana jest dynamicznie na podstawie stanów komponentów (`Product::getDynamicStockQuantity()`).
- **Dyrektywa Omnibus**: zapisy w `product_price_histories` przy każdej zmianie `regular_price_amount` lub `sale_price_amount` (dla produktu i wariantów); metoda `lowestPriceInLast30Days()` zwraca najniższą cenę z ostatnich 30 dni.
- **Powiadomienia o dostępności**: zapis na powiadomienie `POST /api/catalog/products/back-in-stock-subscribe` i automatyczna wysyłka `BackInStockMail` po uzupełnieniu stanu magazynowego (nadzorowana m.in. przez `ProductObserver` / `ProductVariantObserver`).

### Logistyka i dostawa
- **Mapa Paczkomatów InPost (`InPostMapModal.tsx`)**: bezpłatna mapa oparta o `Leaflet 1.9.4` + kafelki `OpenStreetMap` i publiczne API ShipX (`api-shipx-pl.easypack24.net/v1/points`), z wyszukiwaniem po mieście/ulicy/kodzie oraz geolokalizacją przeglądarki. Wybrany punkt (`delivery_point.id`, adres) zapisywany jest w metadanych zamówienia.
- **Strefy i dynamiczne stawki (`StoreSettings::shippingMethodForCountry`)**: obsługa stawek w zależności od kraju docelowego (`shipping_zones`), wagi koszyka (`weight`) i wartości zamówienia.
- **Etykiety nadawcze w CMS**: `InPostService` (InPost ShipX API + pobieranie PDF przez `InPostLabelController`) oraz `OrlenPaczkaService` (protokół SOAP + `OrlenPaczkaLabelController`).

### Płatności, B2B, podatki i księgowość
- **Bramki płatności (`PaymentSessionService`, `PaymentCallbackService`)**:
  - **Przelewy24**: rejestracja transakcji (`transaction/register`), weryfikacja (`transaction/verify`), zwroty (`transaction/refund`) oraz **Direct BLIK** (`payByBlikCode` / `transaction/byCode` z 6-cyfrowym kodem BLIK).
  - **Stripe**: sesje Checkout (`StripeApiClient`), płatności kartą, Apple Pay i Google Pay, automatyczne zwroty przy anulowaniu opłaconego zamówienia.
- **B2B i podatki transgraniczne**:
  - **Weryfikacja NIP (`GET /api/b2b/gus/{nip}`)**: odpytanie Białej Listy MF z automatycznym fallbackiem do GUS BIR SOAP (`GusClient`) i bezpiecznym `timeout_fallback` przy awarii rejestrów państwowych.
  - **VIES Reverse Charge (`ViesValidator`)**: weryfikacja unijnego VAT-UE dla firm z UE spoza Polski i zastosowanie stawki 0% (odwrotne obciążenie), z konfiguracją trybu ścisłego przy niedostępności VIES.
  - **VAT OSS i progi międzynarodowe (`VatOssHelper`, `TaxHelper`)**: naliczanie stawki VAT kraju konsumenta w UE dla B2C oraz obsługa progów podatkowych dla Wielkiej Brytanii (`<= 135 GBP`) i Norwegii (`<= 3000 NOK` na sztukę).
  - **MPP (Mechanizm Podzielonej Płatności)**: automatyczna adnotacja na dokumentach dla zamówień B2B w PLN o wartości od 15 000 zł.
  - **Przedsiębiorca uprzywilejowany**: obsługa flagi `is_privileged_entrepreneur` dla JDG dokonujących zakupu niezawodowego.
- **Fakturowanie i sterowniki księgowe**: wbudowany generator PDF (`BuiltInInvoiceDriver` + `MinimalPdfGenerator`) tworzący faktury VAT i proformy po opłaceniu (lub przy wysyłce paczki pobraniowej COD) oraz adaptery zewnętrzne: `FakturowniaDriver`, `IFirmaDriver`, `InFaktDriver`, `WFirmaDriver` uruchamiane asynchronicznie przez `SendOrderToAccountingJob`.

### Zgodność prawna, zwroty RMA, CRM, newsletter i analityka
- **Zwroty RMA (Dyrektywa 2023/2673)**: endpoint `POST /api/returns` obsługuje zarówno zalogowanych klientów, jak i gości (weryfikacja numeru zamówienia i e-maila), generuje potwierdzenie `OrderReturnConfirmationMail` na trwałym nośniku i blokuje wielokrotny zwrot tych samych sztuk produktu.
- **Zgody i RODO**: rozdzielne checkboxy w checkoucie (brak domyślnego zaznaczenia), rejestracja wersji regulaminu w `metadata` zamówienia, audyt zgód cookies (`POST /api/cookie-consents`), oświadczenie o treściach AI (`is_ai_generated`, `ai_disclosure_text`).
- **Newsletter Double Opt-In i CRM**: zapis `POST /api/newsletter/subscribe` wysyła link potwierdzający (`NewsletterDoubleOptInMail`), potwierdzenie aktywuje subskrypcję pod `/newsletter/confirm/{token}`, a wypis działa pod `/newsletter/unsubscribe/{email}` i `POST /api/newsletter/unsubscribe`. Moduł porzuconych koszyków (`RecoverAbandonedCarts`) automatycznie przypomina o niedokończonych szkicach.
- **First-party analityka**: lekkie przyjmowanie zdarzeń na `POST /api/analytics/events` (`ProcessAnalyticsEventJob`) i nocna agregacja do `analytics_daily_aggregates`.

---

## 7. Endpointy API, Webhooki i Bezpieczeństwo

### Lista tras REST API (`backend/routes/api.php`, prefiks `/api`)

| Metoda i ścieżka | Przeznaczenie | Limit (`throttle`) / Auth |
|---|---|---|
| `GET /_webisko-health` | Telemetria operacyjna Webisko Ops (wersje, DB, dysk, cron, błędy logów) | `throttle:30,1`, `ops.auth:health` (HMAC + Bearer) |
| `GET /health` | Podstawowy status API (`ok`), rozszerzone dane tylko dla zalogowanego admina | Publiczne / rozszerzenie dla admina |
| `GET /store/settings` | Publiczne ustawienia sklepu, waluta, metody dostawy | Publiczne |
| `GET /reviews/google` | Opinie Google + schema `LocalBusiness` z danymi NAP | Publiczne |
| `GET /catalog`, `GET /catalog/search/suggest` | Katalog produktów i podpowiedzi wyszukiwania | Publiczne |
| `GET /catalog/products/{slug}` | Szczegóły produktu (warianty, Omnibus, SEO/OG, GPSR) | Publiczne |
| `GET /catalog/products/{slug}/recommendations` | Produkty powiązane (upsell, cross-sell, podobne) | Publiczne |
| `GET /catalog/products/{slug}/reviews` | Zatwierdzone opinie o produkcie | Publiczne |
| `GET /inventory/{sku}` | Dostępność magazynowa dla danego SKU | Publiczne |
| `GET /content/map`, `/content/pages`, `/content/pages/{slug}` | Mapa treści i strony statyczne z metadanymi SEO | Publiczne |
| `GET /blog/posts`, `GET /blog/posts/{slug}` | Lista i szczegóły wpisów Dziennika (`BlogPosting` JSON-LD) | Publiczne |
| `GET /faq`, `GET /redirects/resolve` | Lista FAQ (`FAQPage` JSON-LD) i rozwiązywanie przekierowań 301 | Publiczne |
| `POST /analytics/events` | Rejestracja zdarzeń first-party analytics | `throttle:60,1` |
| `POST /auth/login`, `POST /auth/forgot-password` | Logowanie klienta (Sanctum) i prośba o reset hasła | `throttle:5,1` |
| `POST /auth/register`, `POST /auth/reset-password` | Rejestracja i ustawienie nowego hasła | `throttle:10,1` |
| `GET /auth/email/verify/{id}/{hash}` | Podpisana weryfikacja adresu e-mail klienta | `throttle:10,1`, `signed` |
| `POST /inquiries` | Formularz kontaktowy (z obsługą dynamicznego `payload` i honeypota) | `throttle:20,1` |
| `POST /newsletter/subscribe`, `POST /newsletter/unsubscribe` | Zapis Double Opt-In i wypis z newslettera | `throttle:20,1` |
| `POST /quote` | Kalkulacja cen koszyka, kuponu i dostawy na serwerze | `throttle:20,1` |
| `POST /catalog/products/{slug}/reviews` | Dodanie opinii o produkcie | `throttle:20,1` |
| `POST /returns` | Zgłoszenie zwrotu RMA (zalogowany lub gość) | `throttle:20,1` |
| `POST /cookie-consents` | Zapis audytowy preferencji cookies | `throttle:20,1` |
| `POST /catalog/products/back-in-stock-subscribe` | Zapis na powiadomienie o ponownej dostępności | `throttle:20,1` |
| `GET /cart`, `POST /cart/items`, `PUT/DELETE /cart/items/{itemId}` | Zarządzanie serwerowym koszykiem sesyjnym/użytkownika | `throttle:60,1` |
| `POST /checkout/draft`, `POST /checkout/place` | Zapis szkicu zamówienia (draft) oraz finalizacja zamówienia | `throttle:30,1` |
| `GET /checkout/orders/{number}` | Pobranie szczegółów zamówienia (Anti-IDOR) | `throttle:30,1` |
| `POST /checkout/orders/{number}/payment-session` | Inicjacja sesji płatności (Stripe / P24 / Direct BLIK) | `throttle:30,1` |
| `GET /b2b/gus/{nip}` | Wyszukiwanie danych firmy wg NIP (Biała Lista MF + GUS BIR) | `throttle:30,1` |
| `POST /integrations/stripe/payment-callback` | Webhook Stripe (`checkout.session.completed`) | Weryfikacja `STRIPE_SIGNATURE` |
| `POST /integrations/przelewy24/payment-callback` | Webhook Przelewy24 | Weryfikacja podpisu `sign` lub `X-Callback-Token` |
| `POST /auth/logout` | Wylogowanie (unieważnienie tokenu Sanctum) | `auth:sanctum` |
| `POST /auth/email/resend` | Ponowne wysłanie linku weryfikacyjnego | `auth:sanctum`, `throttle:5,1` |
| `GET /account/me`, `GET /account/orders` | Profil i historia zamówień klienta | `auth:sanctum`, `verified` |
| `apiResource /account/addresses` | Książka adresowa klienta | `auth:sanctum`, `verified` |
| `GET/POST/DELETE /account/wishlist` | Lista życzeń klienta | `auth:sanctum`, `verified` |
| `GET /account/returns`, `GET /account/returns/{orderReturn}` | Historia zgłoszeń RMA klienta | `auth:sanctum`, `verified` |

### Trasy webowe i techniczne (`backend/routes/web.php` oraz frontend `public/`)
- `GET /sitemap.xml` (`SitemapController`), `GET /robots.txt` (`RobotsController` — dynamicznie blokuje ścieżkę panelu `/admin`).
- `GET /og-image` (`OgImageController` — chronione `signed` i `throttle:30,1`).
- `GET /newsletter/confirm/{token}`, `GET /newsletter/unsubscribe/{email}`.
- Trasy panelu chronione `auth`: `/admin/exports/customers`, `/admin/exports/newsletter-subscribers`, `/admin/exports/orders`, `/admin/orders/{number}/inpost-label`, `/admin/orders/{number}/orlen-label`, `POST /admin/sidebar/save-order`.
- Pliki dla AI i wyszukiwarek na froncie: [`public/llms.txt`](file:///D:/Projekty/_KLIENCI/Habit22/habit22-dev/public/llms.txt) oraz `public/llms-full.txt`.

### Mechanizmy bezpieczeństwa i telemetria `/api/_webisko-health`
- **Telemetria Ops (`OpsHealthController` + `VerifyOpsToken`)**:
  - Działa w trybie **fail-closed**: jeśli zmienna `OPS_HEALTH_TOKEN` nie jest skonfigurowana na serwerze, endpoint zwraca `503`.
  - Wymaga jednoczesnego dostarczenia: nagłówka `Authorization: Bearer <OPS_HEALTH_TOKEN>`, znacznika czasu `X-Webisko-Timestamp` (ważnego w oknie ±300 sekund) oraz podpisu HMAC-SHA256 `X-Webisko-Signature` obliczonego z ciągu `<timestamp>.<METHOD>.</api/_webisko-health>.<body>`.
  - Zwraca wersje (`php`, `laravel`, `filament`, `livewire`, plus opcjonalnie `build-meta.json` z informacjami o froncie), status połączenia z bazą danych, wolne miejsce na dysku, czas ostatniego bicia serca crona (`storage/app/ops-cron-heartbeat.txt`) oraz liczbę błędów `ERROR`/`CRITICAL` z ostatnich 24h w `laravel.log`.
- **Anti-IDOR**:
  - `CheckoutOrderShowController` wymaga dla zalogowanego użytkownika zgodności `order.user_id === user.id` (lub roli admina), a dla gości wymusza zgodność adresu e-mail podanego w nagłówku `X-Order-Email` lub parametrze `email`.
  - `OrderReturnController::show()` sprawdza własność zwrotu (`user_id === Auth::id()`).
- **Antyspam Human-First**: formularze kontaktowy (`ContactInquiryController`) i newslettera (`NewsletterSubscribeController`) stosują ukryte pola pułapki (`hp_name`, `website`, `b_field`), zwracając botom ciche `200 OK` bez zapisu w bazie.
- **Weryfikacja webhooków (fail-closed)**:
  - Stripe odrzuca żądania z `500` przy braku `STRIPE_WEBHOOK_SECRET` oraz `400` przy niepoprawnym podpisie `STRIPE_SIGNATURE`; obsługuje replay/idempotentność z blokadą `lockForUpdate()`.
  - Przelewy24 weryfikuje podpis kryptograficzny powiadomienia (`notificationIsAuthentic`) lub nagłówek `X-Callback-Token` (`403` przy błędzie).
- **Nagłówki HTTP (`AddSecurityHeaders`)**: ustawiają `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, `Content-Security-Policy`, `COOP`, `CORP` oraz `Strict-Transport-Security` na połączeniach HTTPS.

---

## 8. Konfiguracja środowiska (`.env`), Integracje i Zadania Cron

### Zmienne środowiskowe frontendu (`.env.example` → `.env.local` / build produkcyjny)
- `APP_URL` — docelowy adres sklepu (np. `https://habit22.eu`).
- `PUBLIC_API_URL` — bazowy adres REST API backendu (np. `http://127.0.0.1:8022/api` lokalnie lub `https://panel.habit22.eu/api` produkcyjnie).

### Zmienne środowiskowe backendu (`backend/.env.example`)

| Grupa | Kluczowe zmienne | Przeznaczenie |
|---|---|---|
| **Rdzeń i bezpieczeństwo** | `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_INDEXABLE`, `FILAMENT_PATH`, `ALLOWED_ORIGINS`, `FRONTEND_URL`, `STOREFRONT_URL`, `SANCTUM_TOKEN_EXPIRATION`, `AUTH_PASSWORD_RESET_EXPIRE`, `ADD_SECURITY_HEADERS`, `CONTENT_SECURITY_POLICY`, `COOP_HEADER`, `CORP_HEADER`, `OPS_HEALTH_TOKEN` | Tryb pracy (`production` + `APP_DEBUG=false`), CORS, ścieżka panelu, tokeny Sanctum, nagłówki bezpieczeństwa i autoryzacja telemetrii `/api/_webisko-health` |
| **Baza, sesje, kolejki** | `DB_CONNECTION=sqlite`, `DB_BUSY_TIMEOUT=5000`, `DB_JOURNAL_MODE=wal`, `DB_SYNCHRONOUS=normal`, `SESSION_DRIVER=database`, `SESSION_ENCRYPT=true`, `SESSION_SECURE_COOKIE=true`, `SESSION_SAME_SITE=strict`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database` | Wydajność SQLite WAL, szyfrowane sesje i kolejka zadań w bazie |
| **Poczta i bezpieczeństwo dev** | `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `MAIL_REDIRECT_TO` | Konfiguracja SMTP; `MAIL_REDIRECT_TO` przekierowuje wszystkie maile na skrzynkę testową w środowiskach nieprodukcyjnych |
| **Płatności** | `PRZELEWY24_ENABLED`, `PRZELEWY24_MERCHANT_ID`, `PRZELEWY24_POS_ID`, `PRZELEWY24_CRC`, `PRZELEWY24_API_KEY`, `PRZELEWY24_API_BASE_URL`, `PRZELEWY24_REDIRECT_BASE_URL`, `PRZELEWY24_CALLBACK_TOKEN`, `STRIPE_ENABLED`, `STRIPE_KEY`, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET` | Bramki Przelewy24 (w tym Direct BLIK) oraz Stripe |
| **Logistyka** | `INPOST_ORGANIZATION_ID`, `INPOST_TOKEN`, `INPOST_SANDBOX`, `INPOST_SENDER_*`, `ORLEN_PACZKA_PARTNER_ID`, `ORLEN_PACZKA_PARTNER_KEY`, `ORLEN_PACZKA_SANDBOX`, `ORLEN_PACZKA_SENDER_*` | Nadawanie paczek i pobieranie etykiet ShipX oraz ORLEN Paczka |
| **Księgowość** | `ACCOUNTING_FAKTUROWNIA_*`, `ACCOUNTING_IFIRMA_*`, `ACCOUNTING_INFAKT_*`, `ACCOUNTING_WFIRMA_*` | Integracje z zewnętrznymi systemami fakturowania |
| **Analityka, opinie, SEO** | `ANALYTICS_ENABLED`, `ANALYTICS_ACCEPTED_ENVIRONMENTS`, `GOOGLE_PLACES_*`, `ABANDONED_CART_ENABLED`, `ABANDONED_CART_HOURS_THRESHOLD`, `TRACK_REDIRECT_HITS` | First-party analytics, Google Places API, porzucone koszyki i statystyki przekierowań |
| **WebSockets (Reverb)** | `BROADCAST_CONNECTION`, `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME`, `VITE_REVERB_*` | Powiadomienia na żywo w panelu CMS |

### Harmonogram zadań Cron (`backend/routes/console.php`)
Na serwerze produkcyjnym należy uruchamiać co minutę standardowy dispatcher Laravela (`* * * * * php artisan schedule:run >> /dev/null 2>&1`), który obsługuje zdefiniowane zadania:

| Komenda | Częstotliwość | Opis działania |
|---|---|---|
| `queue:work --stop-when-empty` | Co minutę | Przetwarza kolejkę zadań (maile, faktury, analityka, kampanie) bez utrzymywania stałego daemona |
| `ops:heartbeat` | Co godzinę | Zapisuje znacznik czasu w `storage/app/ops-cron-heartbeat.txt` dla `/api/_webisko-health` |
| `app:recover-abandoned-carts` | Co godzinę | Wykrywa porzucone szkice zamówień i wysyła powiadomienia odzyskiwania |
| `app:cancel-unpaid-orders` | Co godzinę | Anuluje przeterminowane, nieopłacone zamówienia i przywraca stany magazynowe |
| `app:aggregate-analytics-daily` | Codziennie o `02:15` | Agreguje surowe zdarzenia analityczne do `analytics_daily_aggregates` |
| `app:generate-sitemap` | Codziennie o `03:30` | Generuje aktualny plik `sitemap.xml` |
| `app:cleanup-price-history` | Codziennie | Usuwa wpisy historii cen Omnibus starsze niż 90 dni |
| `app:cleanup-abandoned-carts` | Codziennie | Czyści archiwalne dane porzuconych koszyków |
| `app:cleanup-pending-subscribers` | Co tydzień | Usuwa niepotwierdzone zapisy newslettera Double Opt-In |

Dodatkowe komendy administracyjne CLI dostępne w `routes/console.php`: `app:make-admin-user`, `app:import-shop-json`, `app:import-google-reviews-snapshot`.

---

## 9. Wdrożenie produkcyjne (Deployment, Serwer, SSH, Backup)

### Docelowa topologia hostingowa (LiteSpeed / Apache, np. DirectAdmin)
Aplikacja przystosowana jest do rozdzielonego wdrożenia w dwóch subdomenach/katalogach:
- **`habit22.eu/public_html/`**: statyczny zrzut wygenerowany przez `npm run build` z katalogu `dist/` wraz z plikiem [`public/.htaccess`](file:///D:/Projekty/_KLIENCI/Habit22/habit22-dev/public/.htaccess) (wymuszenie HTTPS i braku `www`, blokada plików `.env`/`.sqlite`/`.log`/`.git`/`composer.*`/`package*.json`, kompresja `mod_deflate`, brak cache dla HTML oraz roczny `immutable` cache dla assetów JS/CSS/WebP/WOFF2).
- **`panel.habit22.eu/`**: backend Laravel + Filament CMS umieszczony w katalogu aplikacji poza publicznym `DocumentRoot`, natomiast `panel.habit22.eu/public_html/` wskazuje na `backend/public/` (z [`backend/public/.htaccess`](file:///D:/Projekty/_KLIENCI/Habit22/habit22-dev/backend/public/.htaccess) i dowiązaniem symbolicznym `storage -> ../app/storage/app/public`).

> [!IMPORTANT]
> **Status DNS na dzień 3 grudnia 2026 r.**: domena panelu i API **`panel.habit22.eu`** oczekuje na ustawienie rekordu **DNS `A`** w kolejnym etapie wdrożenia. W repozytorium skonfigurowano również workflow [`.github/workflows/deploy.yml`](file:///D:/Projekty/_KLIENCI/Habit22/habit22-dev/.github/workflows/deploy.yml) budujący statyczny katalog `dist/` w Node 22 dla GitHub Pages.

### Procedura bezpiecznego wdrożenia produkcyjnego
1. **Obowiązkowy backup przed zmianami**:
   - Wykonaj kopię zapasową bazy `backend/database/database.sqlite` (z uwzględnieniem plików `-wal` i `-shm`, najlepiej przez `sqlite3 ... ".backup ..."` lub `php artisan backup:run` z `spatie/laravel-backup`) oraz archiwum `storage/app/`.
2. **Wdrożenie backendu (`panel.habit22.eu`)**:
   - Wgraj zaktualizowane pliki backendu (z pominięciem `.env` i `database/database.sqlite`).
   - Zainstaluj zależności produkcyjne: `composer install --no-dev --optimize-autoloader`.
   - Uruchom migracje bazy danych: `php artisan migrate --force`.
   - Upewnij się, że istnieje symlink: `php artisan storage:link`.
   - Odśwież pamięć podręczną Laravela: `php artisan optimize:clear` oraz `php artisan optimize` (i `php artisan filament:optimize` jeśli używane).
3. **Wdrożenie frontendu (`habit22.eu`)**:
   - Ustaw produkcyjną zmienną `PUBLIC_API_URL="https://panel.habit22.eu/api"` i wykonaj `npm ci && npm run build`.
   - Prześlij zawartość `dist/` do `public_html` domeny `habit22.eu` z zachowaniem `.htaccess`.
4. **Weryfikacja powdrożeniowa**:
   - Sprawdź `GET /api/health` (oczekiwane `{"status":"ok",...}`).
   - Sprawdź telemetrię `GET /api/_webisko-health` z podpisanym żądaniem HMAC (weryfikacja wersji Laravel/Filament/Livewire, stanu bazy, miejsca na dysku i świeżości `ops:heartbeat`).
   - Zweryfikuj działanie płatności, formularzy oraz panelu `/admin`.

---

## 10. Rejestr zmian (Changelog) i Status Testów

### Rejestr zmian (Changelog)

- **3 grudnia 2026 r. — Aktualizacja bezpieczeństwa zależności, telemetria Ops i dokumentacja**:
  - Zaktualizowano kluczowe zależności backendu do bezpiecznych wydań: **`Laravel 13.45.0`**, **`Filament 5.12.4`**, **`Livewire 4.4.11`** (wraz z **`Laravel Sanctum 4.5.0`**, **`Laravel Reverb 1.14.0`**, **`Filament Breezy 3.2.9`**, **`stripe/stripe-php 20.3.2`**).
  - Potwierdzono **0 znanych podatności (`0 CVE`)** poleceniem `composer audit`.
  - Udokumentowano wdrożony endpoint telemetrii **`GET /api/_webisko-health`** (`OpsHealthController` + middleware `VerifyOpsToken` + komenda harmonogramu `ops:heartbeat` zapisująca heartbeat crona).
  - Odnotowano bieżący status wdrożenia: subdomena **`panel.habit22.eu`** oczekuje na konfigurację rekordu **DNS `A`** w kolejnym etapie wdrożenia.
  - Utworzono kompletną dokumentację techniczną `DOKUMENTACJA.md` zgodną ze standardem 10 sekcji.
- **Etap wcześniejszy — Audyt pełnego stosu (`project-audit-master`) i integracja Headless**:
  - Zbudowano kompletny sklep e-commerce Habit22 (Astro 7 + React 19 Islands + Tailwind v4 + Laravel 13 + Filament 5 CMS).
  - Wdrożono zgodność prawną PL/UE (Omnibus 30 dni, RMA 2023/2673, RODO Zero-Leak z lokalnymi fontami, VAT OSS, VIES Reverse Charge, MPP, Biała Lista MF / GUS BIR, GPSR), płatności Przelewy24 (z Direct BLIK) i Stripe, mapę Paczkomatów InPost (Leaflet + OSM) oraz integracje logistyczne InPost ShipX / ORLEN Paczka.

### Status testów i audytu bezpieczeństwa

Poniższe wyniki zostały zweryfikowane bezpośrednio w środowisku roboczym projektu **3 grudnia 2026 r.** na PHP `8.4.22`:

| Weryfikacja | Polecenie | Wynik |
|---|---|---|
| **Zestaw testów PHPUnit / Laravel** | `cd backend && php artisan test` | **PASS — 148 passed (723 assertions)**, czas wykonania `26.32s` |
| **Audyt podatności PHP (Composer)** | `cd backend && composer audit` | **PASS — `0 CVE`** (`No security vulnerability advisories found.`) |

#### Zakres zaliczonych zestawów testowych (`148` testów w `backend/tests/`)
- **Telemetria i bezpieczeństwo**: `OpsHealthEndpointTest`, `SecurityTest`, `RolesAndPermissionsTest`.
- **Ścieżka zakupowa i katalog**: `Habit22StoreFlowTest`, `CatalogTest`, `CartTest`, `CheckoutTest`, `ProductBundlesTest`, `CustomerSpecificPricingTest`, `BackInStockTest`, `RecommendationsAndSearchSuggestionsTest`, `StoreSettingsTest`, `HealthTest`.
- **Płatności i fakturowanie**: `StripePaymentTest`, `BlikDirectTest`, `BuiltInInvoicingTest`, `OrderExportTest`.
- **Podatki, B2B i zgodność prawna**: `ComplianceTest`, `B2bGusControllerTest`, `VatOssAndMppTest`, `ViesReverseChargeTest`.
- **Logistyka, SEO, CRM i komunikacja**: `DynamicShippingRatesTest`, `SeoTest`, `FaqTest`, `ContactInquiryTest`, `NewsletterDoubleOptInTest`, `AbandonedCartRecoveryTest`, `ExampleTest`.

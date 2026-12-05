# DukaanOS

A barcode-based Point of Sale (PoS) system for small grocery stores and corner shops, built with C++17 and Qt 6 for the Software Engineering course. Developed in three increments and completed in December 2026.

## Features

Users sign in from `Data/Users.txt` and get the dashboard for their role. The role shown in the header is read-only; log out to switch users.

| Page | Access | Purpose |
|---|---|---|
| Login | Everyone | Sign in with a username and password; passwords are stored as salted hashes |
| Dashboard | Cashier, Manager | Role-based actions and today's orders and paid sales |
| New Order | Cashier | Add items by camera scan, barcode image upload or typing; hold the order or check out with cash, card or wallet; optional special discount (0–8%) |
| Held Orders | Cashier | Resume or discard on-hold orders, each shown at what it would cost if paid today |
| Scan Product | Cashier, Manager | Scan a barcode and view the product's details |
| Order History | Cashier, Manager | Search orders, view and download bills as PDF, and edit orders (a paid order within 7 days of payment, with manager approval) |
| Products | Manager | Add products (with a generated barcode and barcode image), edit price, tax, discount and stock, delete products, and view the low-stock list |
| Categories | Manager | Add and search product categories; a barcode's first two digits are its category id |
| Season Management | Manager | Add and edit seasonal discounts and switch them on or off |
| Reports | Manager | Incomplete and completed orders, cash sales (daily, weekly, monthly, yearly or a chosen period), all sales, top 10 most sold items and top 10 items by remaining stock |
| Cashier Accounts | Manager | Create cashier logins |

The app has light and dark themes.

## Team

| Name | Responsibility |
|---|---|
| Shoaib Ul Hassan | UI, final integration, AuthService login and dashboard role routing |
| Umar Khan | Product features/data and user repository; product search, add/edit price, discount and stock, low-stock list, and Users.txt reading. Increment 3: product categories and the Categories page, top 10 and sales reports |
| Zain Ul Abideen | Order storage, order/bill IDs, POS barcode scanner adapter, barcode encoding/image generation and image-file handling. Increment 3: order editing and order reports |
| Anas | Payment processing, including card payments. Increment 3: seasonal discounts and the Season Management page |
| Abdul Ahad | Bill generation/storage and order checkout flow (coordinating payment with Anas) |

Shoaib led the team, coordinated integration and shared interfaces, and merged all pull requests. Shared work (record codec, tests, documentation and bug fixes) was split across all five members.

## Getting Started (Windows)

**Requirements:** Git and a Qt 6 MinGW 64-bit installation with the Widgets and Multimedia components. CMake, Ninja, and the matching MinGW compiler can be detected from the Qt installation.

1. Clone the repository.
2. Run `.\run.bat` from the project folder. It configures and builds the app, deploys the Qt runtime, and opens the UI.

If Qt is installed outside `C:\Qt`, set `QT_ROOT` to its folder or `QT_PREFIX_PATH` to the kit's `mingw_64` folder. If the matching compiler is not detected automatically, set `MINGW_ROOT` to its folder.

To build an installer, run `run.bat --package`, then open `DukaanOS.iss` in Inno Setup and compile it to create `dist\DukaanOS-Setup.exe`. The script installs per-user (no administrator access required). Existing files in the installed `Data` folder are kept during upgrades and uninstall so sales and inventory data are not replaced by the sample files or deleted.

The `Data` folder ships with sample data: 27 products in 9 categories, past orders and bills, held orders and three seasons. The sample accounts are for local testing only; do not use real or reused passwords.

## Project Structure

```
DukaanOS/
├── main.cpp
├── CMakeLists.txt       # App, PosLogic library and test targets
├── run.bat              # Build and run on Windows
├── DukaanOS.iss         # Inno Setup installer script
├── .github/workflows/
│   └── ci.yml           # Windows CI for pull requests
├── BarCode/
│   ├── common/          # Shared Image class
│   ├── encoder/         # Digits to Code 39 patterns
│   ├── generator/       # Patterns to barcode image
│   ├── scanner/         # Image to run widths
│   ├── camera/          # Live camera capture
│   ├── decoder/         # Run widths to digits
│   └── tests/           # Barcode round-trip test
├── POS/                 # Business logic (PosLogic library)
│   ├── bill/            # Bill records, storage and calculations
│   ├── category/        # Product categories (PCategory.txt)
│   ├── checkout/        # Checkout and cart totals
│   ├── common/          # Record codec, ID generation, data file paths
│   ├── order/           # Order records, storage, editing and order reports
│   ├── payment/         # Cash, card and wallet payment methods
│   ├── product/         # Product records, barcodes and stock
│   ├── report/          # Top 10 and sales reports
│   ├── scanner/         # PoS adapter for the camera barcode scanner
│   ├── season/          # Seasonal discounts (Seasons.txt)
│   ├── user/            # User records and login authentication
│   └── tests/           # Unit and data-format tests
├── ui/
│   ├── assets/          # App icons and page images
│   ├── pages/           # One source file per page
│   ├── pos/             # Legacy login window (not used by the app)
│   ├── tests/           # UI test
│   ├── theme.cpp/.h     # Light and dark themes
│   └── ui.cpp/.h        # Integrates pages into the main window
└── Data/                # The eight data files below
    └── barcodes/        # Product barcode images
```

Pages handle display and input, services hold business rules, and repositories read and write files.

## Data Files

One record per line, fields separated by a space, each line ending with `#`. Names use `_` instead of spaces, and an empty optional field is written as `-`. Money values have exactly 2 decimals.

| File | Fields |
|---|---|
| PCategory.txt | category id (2 digits), category name, category acronym |
| Product.txt | id, barcode (category id + 4-digit sequence), acronym (max 8), name, unit, unit price, tax (PKR), discount per unit, available quantity, barcode image path, category id |
| Order.txt | order id (8 digits), date, time, customer name, contact, status, payment amount, payment mode, merchant |
| OrderDetail.txt | order id, product id, barcode, quantity |
| Bill.txt | bill id (9 digits), customer name, order id, total without tax, total tax, total discount, total payable, amount received, balance returned, status, seasonal discount amount, special discount amount, date, time |
| BillDetail.txt | bill id, product acronym, unit price without tax, quantity, discount on the line (discount per unit × quantity) |
| Seasons.txt | start date, end date, discount percentage, isActive (true/false) |
| Users.txt | username, password, role |

Order status: `on-hold`, `paid`, `archived` (an archived order is a discarded held order). Payment mode: `cash`, `card`, `wallet`.

Business rules:

- A bill's seasonal discount comes from the active season whose dates include the bill date.
- The special discount is 0% to 8% with up to 2 decimals; it is applied after product and seasonal discounts.
- The quantity sold must be less than the available stock; stock is reduced at checkout.
- An on-hold order can be edited without approval. A paid order can be edited within 7 days of payment, with manager approval (a manager editing from their own dashboard is not asked again); its bill is updated in place, keeping its bill id, date and time. Older paid orders cannot be edited.
- In the incomplete-orders report and on Held Orders, a held order is shown at what it would cost if paid today (current prices and seasonal discount). Order.txt keeps 0.00 for it until it is paid.
- `Users.txt` stores passwords as salted PBKDF2-HMAC-SHA-256 hashes. Plaintext passwords are upgraded after a successful login.

## Testing

All 20 tests run with CTest:

- **Logic:** PosStarterTest, UserAuthTest, BillCheckoutTest, ZainRequirementsTest, OrderRepositoryTest, CategoryTest, ReportTest, SeasonServiceTest
- **Barcodes:** CameraScannerTest (encoder, generator, scanner and decoder round trip)
- **Data files:** DataFilesTest and the FileFormat tests, which check every file in `Data/` against the formats above
- **UI:** UiSmokeTest

Run them locally with `ctest --test-dir build/<configured-build-directory> --output-on-failure`.

Every pull request to `main` runs the build and all 20 tests on Windows through GitHub Actions (`.github/workflows/ci.yml`); the workflow can also be started by hand.

## Known Limitations

- Data is stored in text files with no file locking, so two terminals must not share one `Data` folder.
- Checkout writes the order, bill and stock one after another; if a write fails partway, the files can disagree.
- Because the quantity sold must be less than the stock, the last unit of a product cannot be sold.
- A product's name, acronym and unit cannot be edited after it is added.
- If a product is deleted after an order is held, that item is left out when the order is valued or resumed.
- Camera scanning depends on light and angle; uploading a barcode image is the fallback.

## Future Improvements

Ideas recorded as open GitHub issues:

- Faster compilation and start-up (#121)
- Voice billing in Urdu (#137)
- Customer habit prediction with WhatsApp messages (#138)
- Cashier fraud detection (#139)
- Smart upsell prompts at checkout (#140)
- Automatic discounts for items close to expiry (#141)
- Randomly generated barcodes within a category (#142)
- Tax as a configurable percentage, renamed to GST (#143)

## How We Worked

Each member worked on a `feature/<name>` branch, merged the latest `main` into it, and opened a pull request. Shoaib merged pull requests into `main`, and the CI check ran on each one. Manual tests such as camera hardware, PDF appearance and end-to-end sales were done separately before each demo.

## License

Released under the terms of the `LICENSE` file.

# Wallet (Flutter)

A personal finance app to track income, expenses and bills, set a monthly budget, and see where your money goes. Everything is stored **locally** (Hive), so it works offline with no account. Supports **English and Arabic (RTL)**, light and dark themes, and phone / tablet / desktop layouts.

> On first launch the app loads demo data so you can explore it. Clear it from **Profile → Reset data**.

## Features

- **Home:** balance card (Main / Guest accounts, hide balance), monthly income and expenses, budget progress, upcoming bills.
- **Transactions:** add income, expense or transfer with a custom keypad, edit / delete with Undo, search, and a budget alert once you pass 50% of your monthly budget.
- **Bills:** recurring bills, overdue / upcoming lists, and paying a bill creates an expense (with Undo).
- **Analytics:** week / month / year view with bar and pie charts, top categories and daily average.
- **Profile:** monthly budget, initial balance, currency, dark mode, language, CSV export, reset data.

Amounts are stored as integer cents, so there are no floating point errors.

## Tech stack

`flutter_bloc` (Cubit) · `go_router` · `hive` · `get_it` + `injectable` · `fl_chart` · `intl` (ARB localization) · `flutter_screenutil` · `google_fonts` · `freezed` · `mocktail`

## Architecture

Organised by feature, with business logic in use cases and repositories.

```
lib/
├── core/        # data, DI, models, router, theme, shared widgets
├── features/    # home, transactions, bills, analytics, accounts, profile
└── l10n/        # English and Arabic ARB files
```

```
UI ──► Cubit ──► Use case ──► Repository ──► Hive
```

## Getting started

Requires Flutter (Dart `^3.10.4`).

```bash
git clone https://github.com/basmaali2124-collab/Wallet.git
cd Wallet
flutter pub get
flutter run
```

Generated files are already committed. If you change an `@injectable` or `@freezed` class, run `dart run build_runner build --delete-conflicting-outputs`.

Run the tests with `flutter test`.

## Screenshots

| Home | Transactions | Add Transaction |
| ---- | ------------ | --------------- |
| ![Home](screen_shot/home.jpg) | ![Transactions](screen_shot/transactions.jpg) | ![Add Transaction](screen_shot/add_transaction.jpg) |

| Add Bill | Bill Details | Bills |
| -------- | ------------ | ----- |
| ![Add Bill](screen_shot/add_bill.jpg) | ![Bill Details](screen_shot/bill_details.jpg) | ![Bills](screen_shot/bills.jpg) |

| Analytics | Profile | Arabic (RTL) |
| --------- | ------- | ------------ |
| ![Analytics](screen_shot/analytics.jpg) | ![Profile](screen_shot/profile.jpg) | ![Arabic](screen_shot/arabic.jpg) |

**Screen Recording:** [🎬 Watch Demo](https://drive.google.com/file/d/1MCDi85SbD5wN8WVMJWQmvZApOyOvrsor/view?usp=drive_link)

## Author

Basma Ali
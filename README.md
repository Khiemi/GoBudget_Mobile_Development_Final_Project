# GoBudget

GoBudget is a responsive Flutter starter for a personal budget-tracking app. It
includes a splash and welcome flow, login and sign-up screens, a sample balance
dashboard, swipeable wallet carousel, and five navigation destinations: Home,
Wallet, Add, Notifications, and History. A profile preview is available from
the dashboard avatar.

The app runs in demo mode without a backend. Transactions can be created,
searched, filtered, edited, and deleted; wallet transfers validate balances and
update the dashboard. Transactions, wallet balances, and profile budget
settings are saved locally in SQLite. On web, SQLite runs through WebAssembly
and stores its database in the browser's IndexedDB. Data stays on the current
device or browser and is not synced to an account or cloud service. Login and
social sign-in do not authenticate against a service.

## Run the app

```shell
flutter pub get
flutter run
```

Run in Chrome:

```shell
flutter run -d chrome
```

Create a web release build:

```shell
flutter build web --release
```

The SQLite web worker and WebAssembly runtime are included in `web/`. If the
`sqflite_common_ffi_web` dependency is upgraded, regenerate them with:

```shell
dart run sqflite_common_ffi_web:setup
```

The GoBudget logo asset is in `assets/images/`.

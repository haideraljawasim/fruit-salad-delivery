# Fruit Salad Delivery

A Flutter app for ordering fruit-salad combos. You tell the app your first name, browse combos by category, add them to your basket, check out and follow your order's delivery status. The menu is loaded from Supabase.

<p align="center">
  <img src="docs/demo.gif" alt="Ordering a fruit salad from start to finish" width="260">
</p>

<p align="center">
  <img src="docs/home.png" alt="Home screen with combos and categories" width="200">
  &nbsp;
  <img src="docs/details.png" alt="Combo details" width="200">
  &nbsp;
  <img src="docs/basket.png" alt="Basket" width="200">
</p>

> The demo above was recorded with sample data and Google's Noto emoji images, because the original Supabase project is no longer online.

## Screens

1. **Welcome:** "Get The Freshest Fruit Salad Combo".
2. **First name:** you enter your first name, which is saved on the device with Hive, so the home screen can greet you.
3. **Home:** a greeting, the "Recommended Combo" list, and category tabs that load the meals for each category.
4. **Details:** the combo's photo, price, quantity buttons, what one pack contains, a description, and "Add to basket".
5. **My Basket:** every item with its quantity and price, the total, and checkout.
6. **Order completed:** "Congratulations!!!", with buttons to track the order or keep shopping.
7. **Delivery status:** the steps from "Order Taken" to "Order Received".

## Architecture

The code follows clean-architecture layers:

```
lib/
  domain/        entities (Meal, Category, CartItem, User) and repository interfaces
  data/          repository implementations: Supabase for meals, Hive for the user, in-memory for the cart
  presentation/  screens, each with a Cubit and a State, plus shared components and navigation
  di/            dependency setup with get_it
```

- **State:** each screen has a Cubit from `flutter_bloc` that emits a State object.
- **Navigation:** `go_router`, with a meal-details route that takes the meal id.
- **Dependency injection:** `get_it`, set up in `lib/di/AppModule.dart`.

## Tech stack

- Flutter (Dart SDK 3.9)
- `flutter_bloc` for state
- `supabase_flutter` for the menu data
- `hive` and `hive_flutter` for saving the user on the device
- `go_router` for navigation
- `get_it` for dependency injection
- `flutter_svg` for icons

## Run it

### 1. Set up Supabase

Create a Supabase project with two tables:

| Table | Columns |
|---|---|
| `categories` | `id` (int), `name` (text) |
| `meals` | `id` (int), `title` (text), `description` (text), `image_url` (text), `price` (numeric), `ingredients` (text array), `category_id` (int) |

The "Recommended Combo" list shows the meals whose `category_id` is `3`.

Then put your project URL and publishable (anon) key in `lib/di/AppModule.dart`:

```dart
await Supabase.initialize(
  url: 'YOUR_SUPABASE_URL',
  anonKey: 'YOUR_SUPABASE_ANON_KEY',
);
```

Turn on Row Level Security for both tables and allow read access, because the key ships inside the app.

### 2. Run the app

```bash
flutter pub get
flutter run
```

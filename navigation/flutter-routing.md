# Flutter Routing Skill

Generic skill for implementing declarative routing in Flutter applications using `go_router`.

## Architecture

Routing is centralized in a dedicated `routes/` directory:

```
routes/
├── app_router.dart          # GoRouter configuration and route definitions
├── app_route_names.dart     # Route name constants (used with goNamed)
└── app_route_paths.dart     # Route path constants (URL patterns)
```

## Route Names vs Route Paths

Separate constants for names and paths keeps navigation type-safe and refactor-friendly.

```dart
// app_route_names.dart — logical identifiers for goNamed()
class AppRouteNames {
  AppRouteNames._();

  static const String login = 'auth';
  static const String dashboard = 'dashboard';
  static const String productDetail = 'productDetail';
}

// app_route_paths.dart — URL path patterns
class AppRoutePaths {
  AppRoutePaths._();

  static const String login = '/auth';
  static const String dashboard = '/dashboard';
  static const String productDetail = '/product/:id';
}
```

Rules:
- Private constructor (`._()`) to prevent instantiation
- Names are short identifiers; paths are URL-style strings
- Use path parameters (`:id`) for resource identifiers
- Use query parameters for optional/filter data

## Router Configuration

```dart
class AppRouter {
  AppRouter._();

  static GoRouter create({
    required GlobalKey<NavigatorState> navigatorKey,
    List<NavigatorObserver> observers = const [],
  }) {
    return GoRouter(
      navigatorKey: navigatorKey,
      initialLocation: AppRoutePaths.splash,
      observers: observers,
      routes: _routes,
      errorBuilder: (context, state) => ErrorScreen(error: state.error),
    );
  }

  static final List<RouteBase> _routes = [
    GoRoute(
      name: AppRouteNames.splash,
      path: AppRoutePaths.splash,
      builder: (context, state) => const SplashScreen(),
    ),
    // ... more routes
  ];
}
```

Rules:
- Router is a static utility class — no instance state
- Pass `navigatorKey` from a global shared file for programmatic navigation
- Add `NavigatorObserver`s for analytics, debugging (e.g., Chucker in staging)
- Always provide an `errorBuilder` for unmatched routes

## Route Registration Patterns

### Simple screen

```dart
GoRoute(
  name: AppRouteNames.login,
  path: AppRoutePaths.login,
  builder: (context, state) => const LoginScreen(),
),
```

### Screen with BLoC provider

```dart
GoRoute(
  name: AppRouteNames.splash,
  path: AppRoutePaths.splash,
  builder: (context, state) => BlocProvider(
    create: (_) => SplashBloc(),
    child: const SplashScreen(),
  ),
),
```

### Screen with path parameters

```dart
GoRoute(
  name: AppRouteNames.productDetail,
  path: AppRoutePaths.productDetail, // '/product/:id'
  builder: (context, state) {
    final id = state.pathParameters['id'] ?? '';
    return ProductDetailScreen(productId: id);
  },
),
```

### Screen with query parameters

```dart
GoRoute(
  name: AppRouteNames.otp,
  path: AppRoutePaths.otp,
  builder: (context, state) {
    final q = state.uri.queryParameters;
    return OtpScreen(
      uuid: q['uuid'] ?? '',
      mobile: q['mobile'] ?? '',
    );
  },
),
```

### Custom page transitions

```dart
GoRoute(
  name: AppRouteNames.onboarding,
  path: AppRoutePaths.onboarding,
  pageBuilder: (context, state) => CustomTransitionPage(
    key: state.pageKey,
    child: const OnboardingScreen(),
    transitionDuration: const Duration(milliseconds: 600),
    reverseTransitionDuration: const Duration(milliseconds: 300),
    transitionsBuilder: (context, animation, secondaryAnimation, child) {
      return FadeTransition(opacity: animation, child: child);
    },
  ),
),
```

### Nested routes (shell route)

```dart
ShellRoute(
  builder: (context, state, child) => DashboardShell(child: child),
  routes: [
    GoRoute(
      name: AppRouteNames.home,
      path: AppRoutePaths.home,
      builder: (context, state) => const HomeTab(),
    ),
    GoRoute(
      name: AppRouteNames.profile,
      path: AppRoutePaths.profile,
      builder: (context, state) => const ProfileTab(),
    ),
  ],
),
```

## Navigation from Code

### Named navigation (preferred)

```dart
// Push a named route
context.goNamed(AppRouteNames.dashboard);

// With query parameters
context.goNamed(
  AppRouteNames.otp,
  queryParameters: {'uuid': uuid, 'mobile': mobile},
);

// With path parameters
context.goNamed(
  AppRouteNames.productDetail,
  pathParameters: {'id': productId},
);
```

### Push vs Go

| Method | Behavior |
|---|---|
| `context.go('/path')` | Replaces the entire navigation stack |
| `context.push('/path')` | Pushes on top of current stack |
| `context.goNamed('name')` | Same as `go` but uses route name |
| `context.pushNamed('name')` | Same as `push` but uses route name |
| `context.pop()` | Pops the top route |
| `context.pop(result)` | Pops with a return value |

Rules:
- Use `go` for top-level navigation (login → dashboard, splash → onboarding)
- Use `push` for drill-down navigation (list → detail)
- Use `pop` to go back
- Always use named variants (`goNamed`, `pushNamed`) over raw paths for type safety

## Build Variant Routing

When routes differ between build variants (staging vs production):

```dart
static GoRouter routerFor(BuildVariant variant) {
  final observers = <NavigatorObserver>[
    routeObserver,
    if (variant == BuildVariant.staging) debugObserver,
  ];

  return GoRouter(
    observers: observers,
    routes: [
      GoRoute(
        path: '/',
        builder: (context, state) {
          if (variant == BuildVariant.staging) {
            return const EnvironmentSelectionScreen();
          }
          return const SplashScreen();
        },
      ),
      // ... shared routes
    ],
  );
}
```

## Route Guards / Redirects

```dart
GoRouter(
  redirect: (context, state) {
    final isLoggedIn = authService.isLoggedIn;
    final isOnLoginPage = state.matchedLocation == AppRoutePaths.login;

    if (!isLoggedIn && !isOnLoginPage) return AppRoutePaths.login;
    if (isLoggedIn && isOnLoginPage) return AppRoutePaths.dashboard;
    return null; // no redirect
  },
  routes: [...],
);
```

## Adding a New Route — Checklist

1. Add route name constant to `app_route_names.dart`
2. Add route path constant to `app_route_paths.dart`
3. Add `GoRoute` entry in `app_router.dart`
4. If the screen needs a BLoC, wrap with `BlocProvider` in the builder
5. If using query/path params, extract them from `state` in the builder
6. If custom transition is needed, use `pageBuilder` with `CustomTransitionPage`

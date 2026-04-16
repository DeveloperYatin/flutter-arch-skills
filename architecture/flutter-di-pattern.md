# Flutter Dependency Injection Pattern Skill

Generic skill for implementing dependency injection in Flutter projects — covering both lightweight manual DI and service locator approaches.

## DI Strategies in Flutter

| Approach | When to use | Examples |
|---|---|---|
| **Constructor injection** | Default for BLoCs, use cases, repositories | Pass dependencies via constructor params |
| **Factory functions** | Per-feature wiring without a global container | `createFeatureBloc()` in `_dependencies.dart` |
| **Service locator** | App-wide singletons (preferences, analytics, API client) | Custom `AppDI`, `get_it`, or similar |
| **InheritedWidget / Provider** | Widget-tree scoped dependencies | `BlocProvider`, `RepositoryProvider` |

## Constructor Injection (Preferred)

The primary DI mechanism. Every class declares its dependencies as constructor parameters.

```dart
class LoginBloc extends BaseBloc<LoginEvent, LoginState> {
  final LoginUserUseCase _loginUserUseCase;
  final GoogleLoginUseCase _googleLoginUseCase;

  LoginBloc({
    required LoginUserUseCase loginUserUseCase,
    required GoogleLoginUseCase googleLoginUseCase,
  }) : _loginUserUseCase = loginUserUseCase,
       _googleLoginUseCase = googleLoginUseCase,
       super(const LoginState());
}
```

Rules:
- Use `required` named parameters for mandatory dependencies
- Store as `final` private fields (prefix with `_`)
- Never use `late` for injected dependencies — they must be available at construction time
- Prefer interfaces (abstract classes) over concrete types for testability

## Factory Functions (Feature-Level Wiring)

Each feature module has a `<feature>_dependencies.dart` file that wires the dependency graph:

```dart
// feature_dependencies.dart

FeatureRepositoryImpl _createRepository() {
  return FeatureRepositoryImpl(
    remoteDataSource: FeatureRemoteDataSourceImpl(),
    mapper: FeatureMapper(),
  );
}

FeatureBloc createFeatureBloc() {
  final repository = _createRepository();
  return FeatureBloc(
    loadItemsUseCase: LoadItemsUseCase(repository: repository),
    deleteItemUseCase: DeleteItemUseCase(repository: repository),
  );
}
```

Rules:
- One public factory per BLoC/Cubit the feature exposes
- Internal helpers (repository, data source) can be private functions
- The screen calls the factory in `getBlocInstance()`:
  ```dart
  @override
  FeatureBloc getBlocInstance() => createFeatureBloc();
  ```
- Factory functions create fresh instances each time — no hidden singletons
- If a dependency is shared across features, register it in the service locator instead

## Service Locator (App-Wide Singletons)

For dependencies that live for the entire app lifetime (preferences, API client, analytics):

```dart
// Lightweight manual container
class AppDI {
  static T register<T>(T obj, {String? instanceName, bool override = false});
  static T get<T>({String? instanceName});
  static void unregister<T>({String? instanceName});
  static bool isRegistered<T>({String? instanceName});
  static Future<void> clear();
}
```

### Registration (during app initialization)

```dart
// In AppInitializer or main()
await PreferenceManager.instance.initialize();
AppDI.register<PreferenceManager>(PreferenceManager.instance);
AppDI.register<AnalyticsService>(AnalyticsService());
```

### Retrieval

```dart
final prefs = AppDI.get<PreferenceManager>();
```

### Rules
- Register singletons early in the app lifecycle (before `runApp` or in `AppInitializer`)
- Use `override: true` only in tests or hot-restart scenarios
- Implement `Disposable` interface for objects that need cleanup:
  ```dart
  abstract class Disposable {
    void dispose();
  }
  ```
- `AppDI.clear()` disposes all `Disposable` objects before clearing the map
- Use named instances when you need multiple registrations of the same type:
  ```dart
  AppDI.register<ApiClient>(productionClient, instanceName: 'production');
  AppDI.register<ApiClient>(stagingClient, instanceName: 'staging');
  ```

## Widget-Tree Scoped DI

For dependencies scoped to a subtree (a screen, a tab, a dialog):

```dart
// BlocProvider scopes a BLoC to the widget subtree
BlocProvider<FeatureBloc>(
  create: (_) => createFeatureBloc(),
  child: const FeatureScreen(),
)

// RepositoryProvider for sharing a repository across child widgets
RepositoryProvider<FeatureRepository>(
  create: (_) => createFeatureRepository(),
  child: const FeatureScreen(),
)

// MultiBlocProvider for multiple BLoCs
MultiBlocProvider(
  providers: [
    BlocProvider(create: (_) => AppBloc()..add(const LoadSavedConfig())),
    BlocProvider(create: (_) => ThemeBloc()),
  ],
  child: const MyApp(),
)
```

Rules:
- `BlocProvider` automatically closes the BLoC when the widget is disposed
- Never close a BLoC manually if it's managed by `BlocProvider`
- Use `BlocProvider.value` only when passing an existing BLoC to a new route (e.g., dialog, bottom sheet)
- Access via `context.read<T>()` (one-time) or `context.watch<T>()` (reactive)

## Choosing the Right Approach

```
Is it app-wide and lives forever?
  → Service locator (AppDI.register)

Is it feature-specific and created per screen?
  → Factory function + BlocProvider

Is it shared between parent and child widgets?
  → RepositoryProvider or BlocProvider.value

Is it a direct dependency of a class?
  → Constructor injection (always)
```

## Testing with DI

Constructor injection makes testing straightforward:

```dart
// Create mock
class MockLoginUseCase extends Mock implements LoginUserUseCase {}

// Inject mock
final bloc = LoginBloc(
  loginUserUseCase: MockLoginUseCase(),
  googleLoginUseCase: MockGoogleLoginUseCase(),
);
```

For service locator dependencies in tests:

```dart
setUp(() {
  AppDI.register<PreferenceManager>(MockPreferenceManager(), override: true);
});

tearDown(() async {
  await AppDI.clear();
});
```

## Anti-Patterns

- **Static access everywhere**: `SomeService.instance.doThing()` scattered across code makes testing hard. Prefer injecting via constructor
- **God DI file**: one massive file registering everything. Keep wiring per-feature
- **Circular dependencies**: A depends on B, B depends on A. Break the cycle with an interface or event-based communication
- **Registering BLoCs in service locator**: BLoCs are screen-scoped, not app-scoped. Use `BlocProvider`, not `AppDI`
- **Late initialization**: using `late final` for dependencies that should be constructor-injected

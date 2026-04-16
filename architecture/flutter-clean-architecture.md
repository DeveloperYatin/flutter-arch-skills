# Flutter Clean Architecture Skill

Generic skill for building features in a Flutter project that follows Clean Architecture with BLoC pattern.

## Architecture Layers

Every feature is organized into three layers with strict dependency rules:

```
UI → Domain ← Data
```

- **UI** depends on **Domain** (uses entities, calls use cases)
- **Data** depends on **Domain** (implements repository interfaces)
- **Domain** depends on nothing (pure Dart, no Flutter imports in entities/use cases)

## Feature Module Structure

When creating a new feature, scaffold this folder structure:

```
modules/<feature_name>/
├── data/
│   ├── api/
│   │   ├── data_source/
│   │   │   ├── <feature>_remote_data_source.dart       # Abstract interface
│   │   │   └── <feature>_remote_data_source_impl.dart   # Implementation
│   │   ├── mapper/
│   │   │   └── <feature>_mapper.dart                    # DTO → Entity mappers
│   │   └── model/
│   │       └── <feature>_response.dart                  # API response DTOs
│   └── repository/
│       └── <feature>_repository_impl.dart               # Implements domain interface
├── domain/
│   ├── entities/
│   │   └── <feature>_entity.dart                        # Domain models
│   ├── repository/
│   │   └── <feature>_repository.dart                    # Abstract repository interface
│   └── use_case/
│       └── <action>_use_case.dart                       # One class per business action
├── ui/
│   ├── view/
│   │   └── <feature>_screen.dart                        # Screen widgets
│   ├── view_model/
│   │   ├── events/
│   │   │   └── <feature>_event.dart                     # BLoC events
│   │   ├── states/
│   │   │   └── <feature>_state.dart                     # BLoC states
│   │   └── <feature>_bloc.dart                          # BLoC implementation
│   └── widgets/
│       └── <feature>_widget.dart                        # Feature-specific widgets
└── <feature>_dependencies.dart                          # Factory functions for DI wiring
```

## Layer Rules

### Domain Layer
- Contains **entities**, **repository interfaces** (abstract classes), and **use cases**
- Entities are plain Dart classes — no framework annotations, no JSON serialization
- Repository interfaces define the contract; they return a typed response wrapper (success/error sealed class)
- Each use case has a single `execute()` method that calls one repository method and converts the response

### Data Layer
- **Data source** (abstract + impl): makes raw API calls, returns network response wrappers
- **Model / DTO**: JSON-serializable classes matching API response shape. Use `fromJson` factory constructors
- **Mapper**: converts DTOs to domain entities. Keep mapping logic here, not in repository
- **Repository impl**: implements the domain interface. Calls data source, uses mapper, wraps result in repository response type

### UI Layer
- **View**: screen widgets. Extend the project's base widget class if one exists. Provide BLoC instance, define `getBuildWidget`, `listenState`, `onScreenReady`
- **View model (BLoC)**: extends base BLoC. Register event handlers in constructor via `on<Event>`. Inject use cases through constructor. Emit states, never call repositories directly
- **Events**: extend base event class with Equatable. One class per user action
- **States**: extend base state class with Equatable. Use a status enum pattern (`initial`, `loading`, `success`, `failure`) plus data fields

## Response Flow Pattern

The architecture uses a layered response conversion pattern:

```
Network Response → Repository Response → UseCase Response → BLoC State
```

Each layer has its own sealed class hierarchy:
- **Network**: `NetworkSuccessResponse | NetworkServerError | NetworkConnectionError | NetworkUnknownError`
- **Repository**: `RepositorySuccessResponse | RepositoryServerError | RepositoryConnectionError | RepositoryUnknownError`
- **UseCase**: `UseCaseSuccessResponse | UseCaseServerError | UseCaseConnectionError | UseCaseUnknownError`

Use converter functions to transform between layers:
- `networkResponseToRepositoryResponseConverter()` in repository impl
- `repositoryResponseToUseCaseResponseConverter()` in use case

## BLoC Conventions

- BLoC class extends `BaseBloc<EventType, StateType>`
- Register all event handlers in the constructor using `on<SpecificEvent>(handler)`
- Use cases are injected via constructor, stored as private final fields
- Handle all response branches in event handlers: success, server error, connection error, unknown
- Dispose controllers and subscriptions in `close()`
- UI controllers (TextEditingController, FocusNode) live in the BLoC, not the widget

## Dependency Wiring

Each feature has a `<feature>_dependencies.dart` file at the module root with factory functions:

```dart
// Example pattern
FeatureRepositoryImpl createFeatureRepository() {
  return FeatureRepositoryImpl(
    remoteDataSource: FeatureRemoteDataSourceImpl(),
    mapper: FeatureMapper(),
  );
}

FeatureBloc createFeatureBloc() {
  final repository = createFeatureRepository();
  return FeatureBloc(
    someUseCase: SomeUseCase(repository: repository),
    anotherUseCase: AnotherUseCase(repository: repository),
  );
}
```

The screen's `getBlocInstance()` calls the factory function from this file.

## Naming Conventions

| Item | Pattern | Example |
|---|---|---|
| Feature folder | `snake_case` | `login_register/` |
| BLoC class | `PascalCaseBloc` | `LoginBloc` |
| Event class | `PascalCaseEvent` | `LoginSendOtpRequested` |
| State class | `PascalCaseState` | `LoginState` |
| Use case class | `VerbNounUseCase` | `LoginUserUseCase` |
| Repository interface | `PascalCaseRepository` | `LoginRegisterRepository` |
| Repository impl | `PascalCaseRepositoryImpl` | `LoginRegisterRepositoryImpl` |
| Data source interface | `PascalCaseRemoteDataSource` | `LoginRegisterRemoteDataSource` |
| Data source impl | `PascalCaseRemoteDataSourceImpl` | `LoginRegisterRemoteDataSourceImpl` |
| Mapper | `PascalCaseMapper` | `LoginMapper` |
| Screen widget | `PascalCaseScreen` | `LoginScreen` |
| Dependencies file | `<feature>_dependencies.dart` | `login_register_dependencies.dart` |

## Checklist for New Features

1. Define domain entities first (what data does this feature work with?)
2. Define repository interface (what operations are needed?)
3. Create API models/DTOs matching the API response
4. Implement data source with API calls
5. Create mapper (DTO → entity)
6. Implement repository (calls data source, maps, wraps response)
7. Create use cases (one per action, calls repository, converts response)
8. Define BLoC events and states
9. Implement BLoC (inject use cases, handle events, emit states)
10. Build screen widget using base widget pattern
11. Create dependencies file with factory functions
12. Register route if this is a new screen

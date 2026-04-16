# Flutter BLoC Pattern Skill

Generic skill for implementing the BLoC (Business Logic Component) pattern in Flutter applications using `flutter_bloc`.

## Core Concepts

BLoC separates business logic from UI. The flow is:

```
User Action → Event → BLoC → State → UI Rebuild
```

- **Events**: immutable objects describing what happened (user tapped, data loaded, etc.)
- **States**: immutable objects describing the current UI condition
- **BLoC**: receives events, runs logic, emits new states

## BLoC vs Cubit

| Use BLoC when | Use Cubit when |
|---|---|
| Complex event-driven flows | Simple state changes |
| Need event transformers or debouncing | Direct method calls suffice |
| Multiple events trigger different logic paths | Few, straightforward actions |
| Traceability of events matters | Lightweight screens or components |

## Event Design

Events should be past-tense or request-style names describing what the user did:

```dart
// Good — descriptive, one per user action
class LoginSendOtpRequested extends BaseEvent { ... }
class ProfilePhotoChanged extends BaseEvent { ... }
class CartItemRemoved extends BaseEvent { ... }

// Bad — vague, imperative
class LoadData extends BaseEvent { ... }
class ButtonClicked extends BaseEvent { ... }
```

Rules:
- Extend the project's base event class (which extends Equatable)
- Override `props` for equality — include all fields that affect identity
- Keep events flat. Carry only the data needed to process the action
- One event class per distinct user action or system trigger

## State Design

Use a **status enum + data fields** pattern:

```dart
enum FeatureStatus { initial, loading, success, failure }

class FeatureState extends BaseState {
  final FeatureStatus status;
  final String? errorMessage;
  final SomeEntity? data;

  const FeatureState({
    this.status = FeatureStatus.initial,
    this.errorMessage,
    this.data,
  });

  @override
  List<Object?> get props => [status, errorMessage, data];
}
```

Rules:
- Extend the project's base state class (which extends Equatable)
- Use a single state class with a status enum, not multiple state subclasses (unless the project convention differs)
- All fields should be nullable or have defaults so the initial state is trivial to construct
- Override `props` with every field that should trigger a rebuild when changed
- Use `copyWith` if the state has many fields

## BLoC Implementation

```dart
class FeatureBloc extends BaseBloc<FeatureEvent, FeatureState> {
  final SomeUseCase _someUseCase;

  FeatureBloc({required SomeUseCase someUseCase})
      : _someUseCase = someUseCase,
        super(const FeatureState()) {
    on<FeatureLoadRequested>(_onLoadRequested);
    on<FeatureItemSelected>(_onItemSelected);
  }

  Future<void> _onLoadRequested(
    FeatureLoadRequested event,
    Emitter<FeatureState> emit,
  ) async {
    emit(FeatureState(status: FeatureStatus.loading));

    final result = await _someUseCase.execute(event.param);

    if (result is UseCaseSuccessResponse) {
      emit(FeatureState(status: FeatureStatus.success, data: result.data));
    } else if (result is UseCaseServerError) {
      emit(FeatureState(status: FeatureStatus.failure, errorMessage: result.message));
    } else if (result is UseCaseConnectionError) {
      emit(FeatureState(status: FeatureStatus.failure, errorMessage: 'No internet connection'));
    } else {
      emit(FeatureState(status: FeatureStatus.failure, errorMessage: 'Something went wrong'));
    }
  }
}
```

Rules:
- Register all handlers in the constructor with `on<Event>`
- Inject dependencies (use cases) through the constructor as private final fields
- Never import or call repositories directly — always go through use cases
- Handle every response branch (success, server error, connection error, unknown)
- UI controllers (TextEditingController, FocusNode, ScrollController) live in the BLoC
- Dispose controllers and cancel subscriptions in `close()`

## Connecting BLoC to UI

### With Base Widget (project-specific)

If the project has a `BaseWidget<BlocType, StateType>` pattern:

```dart
class FeatureScreen extends BaseWidget<FeatureBloc, FeatureState> {
  @override
  FeatureBloc getBlocInstance() => createFeatureBloc(); // from dependencies file

  @override
  void onInitWidget(BuildContext context, TickerProvider ticker, FeatureBloc bloc) {
    // Initialize animation controllers, etc.
  }

  @override
  void onScreenReady(BuildContext context, FeatureBloc bloc) {
    bloc.add(const FeatureLoadRequested());
  }

  @override
  void listenState(BuildContext context, FeatureBloc bloc, FeatureState state) {
    if (state.status == FeatureStatus.failure && state.errorMessage != null) {
      // Show snackbar or dialog
    }
  }

  @override
  Widget getBuildWidget(BuildContext context, FeatureBloc bloc, FeatureState state, bool isLandscape) {
    return switch (state.status) {
      FeatureStatus.loading => const Center(child: CircularProgressIndicator()),
      FeatureStatus.success => _buildContent(state.data!),
      FeatureStatus.failure => _buildError(state.errorMessage),
      _ => const SizedBox.shrink(),
    };
  }
}
```

### Without Base Widget (standard flutter_bloc)

```dart
class FeatureScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => createFeatureBloc()..add(const FeatureLoadRequested()),
      child: BlocConsumer<FeatureBloc, FeatureState>(
        listener: (context, state) {
          // Side effects: navigation, snackbars, dialogs
        },
        builder: (context, state) {
          // Return widget tree based on state
        },
      ),
    );
  }
}
```

## BLoC-to-BLoC Communication

When one BLoC needs to react to another:
- Use `BlocListener` in the widget tree to bridge events between BLoCs
- Or pass a stream/callback from a shared service
- Never inject one BLoC into another directly

## Testing BLoCs

```dart
// Pattern for BLoC tests
blocTest<FeatureBloc, FeatureState>(
  'emits [loading, success] when load succeeds',
  build: () {
    when(() => mockUseCase.execute(any())).thenAnswer(
      (_) async => UseCaseSuccessResponse(data: testEntity),
    );
    return FeatureBloc(someUseCase: mockUseCase);
  },
  act: (bloc) => bloc.add(const FeatureLoadRequested()),
  expect: () => [
    const FeatureState(status: FeatureStatus.loading),
    FeatureState(status: FeatureStatus.success, data: testEntity),
  ],
);
```

## Common Pitfalls

- **Emitting after close**: check `isClosed` before emitting in async callbacks, or use `emit` only inside `on<>` handlers
- **Missing Equatable props**: if a field is not in `props`, state changes for that field won't trigger rebuilds
- **Fat BLoCs**: if a BLoC has 10+ event handlers, consider splitting into multiple BLoCs
- **Business logic in UI**: if you're writing `if/else` chains in `builder`, that logic likely belongs in the BLoC
- **Forgetting to handle all response types**: always handle success, server error, connection error, and unknown

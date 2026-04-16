# Flutter Testing Skill

Generic skill for writing unit, BLoC, and widget tests in Flutter projects.

## Test Directory Structure

Mirror the `lib/` structure under `test/`:

```
test/
├── unit/
│   ├── bloc/
│   │   └── <feature>_bloc_test.dart
│   ├── domain/
│   │   ├── use_case/
│   │   │   └── <action>_use_case_test.dart
│   │   └── model/
│   │       └── <entity>_test.dart
│   ├── data/
│   │   ├── repository/
│   │   │   └── <feature>_repository_impl_test.dart
│   │   └── mapper/
│   │       └── <feature>_mapper_test.dart
│   ├── utils/
│   │   └── <utility>_test.dart
│   └── extensions/
│       └── <extension>_test.dart
├── widget/
│   └── <widget>_test.dart
└── helpers/
    ├── mocks.dart              # Shared mock classes
    └── test_data.dart          # Shared test fixtures
```

## Dependencies

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  bloc_test: ^9.0.0       # blocTest helper for BLoC testing
  mocktail: ^1.0.0         # Mock generation without codegen
```

## Unit Tests

### Testing a Use Case

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockFeatureRepository extends Mock implements FeatureRepository {}

void main() {
  late MockFeatureRepository mockRepository;
  late LoadItemsUseCase useCase;

  setUp(() {
    mockRepository = MockFeatureRepository();
    useCase = LoadItemsUseCase(repository: mockRepository);
  });

  group('LoadItemsUseCase', () {
    test('returns success when repository succeeds', () async {
      // Arrange
      when(() => mockRepository.getItems(any(), any())).thenAnswer(
        (_) async => RepositorySuccessResponse(data: [testItem]),
      );

      // Act
      final result = await useCase.execute(page: 1, limit: 10);

      // Assert
      expect(result, isA<UseCaseSuccessResponse>());
      verify(() => mockRepository.getItems(1, 10)).called(1);
    });

    test('returns server error when repository fails', () async {
      when(() => mockRepository.getItems(any(), any())).thenAnswer(
        (_) async => RepositoryServerError(message: 'Not found'),
      );

      final result = await useCase.execute(page: 1, limit: 10);

      expect(result, isA<UseCaseServerError>());
    });
  });
}
```

### Testing a Mapper

```dart
void main() {
  late FeatureMapper mapper;

  setUp(() {
    mapper = FeatureMapper();
  });

  group('FeatureMapper', () {
    test('maps DTO to entity correctly', () {
      final dto = FeatureResponseDto(id: 1, name: 'Test', status: 1);
      final entity = mapper.toEntity(dto);

      expect(entity.id, 1);
      expect(entity.name, 'Test');
      expect(entity.isAvailable, true);
    });

    test('handles null fields with defaults', () {
      final dto = FeatureResponseDto();
      final entity = mapper.toEntity(dto);

      expect(entity.id, 0);
      expect(entity.name, '');
      expect(entity.isAvailable, false);
    });
  });
}
```

## BLoC Tests

Use `bloc_test` package with `blocTest` helper:

```dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockLoadItemsUseCase extends Mock implements LoadItemsUseCase {}

void main() {
  late MockLoadItemsUseCase mockUseCase;

  setUp(() {
    mockUseCase = MockLoadItemsUseCase();
  });

  group('FeatureBloc', () {
    // Test initial state
    test('initial state is correct', () {
      final bloc = FeatureBloc(loadItemsUseCase: mockUseCase);
      expect(bloc.state, isA<FeatureState>());
      expect(bloc.state.status, FeatureStatus.initial);
      bloc.close();
    });

    // Test success path
    blocTest<FeatureBloc, FeatureState>(
      'emits [loading, success] when load succeeds',
      build: () {
        when(() => mockUseCase.execute(page: any(named: 'page'), limit: any(named: 'limit')))
            .thenAnswer((_) async => UseCaseSuccessResponse(data: [testItem]));
        return FeatureBloc(loadItemsUseCase: mockUseCase);
      },
      act: (bloc) => bloc.add(const FeatureLoadRequested()),
      expect: () => [
        isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.loading),
        isA<FeatureState>()
            .having((s) => s.status, 'status', FeatureStatus.success)
            .having((s) => s.items?.length, 'items length', 1),
      ],
      verify: (_) {
        verify(() => mockUseCase.execute(page: any(named: 'page'), limit: any(named: 'limit'))).called(1);
      },
    );

    // Test error path
    blocTest<FeatureBloc, FeatureState>(
      'emits [loading, failure] when load fails with server error',
      build: () {
        when(() => mockUseCase.execute(page: any(named: 'page'), limit: any(named: 'limit')))
            .thenAnswer((_) async => UseCaseServerError(message: 'Server error'));
        return FeatureBloc(loadItemsUseCase: mockUseCase);
      },
      act: (bloc) => bloc.add(const FeatureLoadRequested()),
      expect: () => [
        isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.loading),
        isA<FeatureState>()
            .having((s) => s.status, 'status', FeatureStatus.failure)
            .having((s) => s.errorMessage, 'error', 'Server error'),
      ],
    );

    // Test connection error
    blocTest<FeatureBloc, FeatureState>(
      'emits [loading, failure] on connection error',
      build: () {
        when(() => mockUseCase.execute(page: any(named: 'page'), limit: any(named: 'limit')))
            .thenAnswer((_) async => UseCaseConnectionError(DioExceptionType.connectionTimeout));
        return FeatureBloc(loadItemsUseCase: mockUseCase);
      },
      act: (bloc) => bloc.add(const FeatureLoadRequested()),
      expect: () => [
        isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.loading),
        isA<FeatureState>()
            .having((s) => s.status, 'status', FeatureStatus.failure)
            .having((s) => s.errorMessage, 'error', contains('internet')),
      ],
    );

    // Test exception handling
    blocTest<FeatureBloc, FeatureState>(
      'emits [loading, failure] when exception is thrown',
      build: () {
        when(() => mockUseCase.execute(page: any(named: 'page'), limit: any(named: 'limit')))
            .thenThrow(Exception('Unexpected'));
        return FeatureBloc(loadItemsUseCase: mockUseCase);
      },
      act: (bloc) => bloc.add(const FeatureLoadRequested()),
      expect: () => [
        isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.loading),
        isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.failure),
      ],
    );

    // Test bloc closes cleanly
    test('closes stream when disposed', () async {
      final bloc = FeatureBloc(loadItemsUseCase: mockUseCase);
      await bloc.close();
      expect(bloc.isClosed, true);
    });
  });
}
```

## blocTest Anatomy

```dart
blocTest<BlocType, StateType>(
  'description of what this test verifies',

  // Create the BLoC instance. Set up mocks before returning.
  build: () => FeatureBloc(useCase: mockUseCase),

  // Optional: seed an initial state before acting
  seed: () => FeatureState(status: FeatureStatus.success, items: []),

  // Trigger the event(s) to test
  act: (bloc) => bloc.add(const SomeEvent()),

  // Expected state sequence (order matters)
  expect: () => [
    isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.loading),
    isA<FeatureState>().having((s) => s.status, 'status', FeatureStatus.success),
  ],

  // Optional: verify mock interactions
  verify: (_) {
    verify(() => mockUseCase.execute()).called(1);
    verifyNoMoreInteractions(mockUseCase);
  },

  // Optional: custom timeout
  wait: const Duration(milliseconds: 500),
);
```

## Mock Patterns with mocktail

```dart
// Create a mock
class MockFeatureRepository extends Mock implements FeatureRepository {}

// Stub a method
when(() => mock.someMethod(any())).thenAnswer((_) async => result);

// Stub to throw
when(() => mock.someMethod(any())).thenThrow(Exception('error'));

// Verify a call was made
verify(() => mock.someMethod(any())).called(1);

// Verify no interactions
verifyNoMoreInteractions(mock);

// Register fallback values for custom types (required for any() with non-primitive types)
setUpAll(() {
  registerFallbackValue(FakeFeatureEntity());
});
```

## Test Coverage Targets

| Layer | What to test | Priority |
|---|---|---|
| **BLoC** | Every event → state transition, all response branches, edge cases | High |
| **Use Case** | Correct delegation to repository, response conversion | Medium |
| **Mapper** | DTO → entity mapping, null handling, edge values | Medium |
| **Repository** | Response conversion, error handling | Medium |
| **Utilities** | Pure functions, extensions, helpers | Medium |
| **Widgets** | Critical user flows, form validation | Lower (harder to maintain) |

## Running Tests

```bash
# Run all tests
flutter test

# Run a specific test file
flutter test test/unit/bloc/feature_bloc_test.dart

# Run with coverage
flutter test --coverage

# Run tests matching a name pattern
flutter test --name "emits.*loading"
```

## Common Pitfalls

- **Not closing BLoCs in tests**: always call `bloc.close()` in standalone tests, or let `blocTest` handle it
- **Missing `registerFallbackValue`**: mocktail requires fallback values for `any()` matchers with custom types
- **Testing implementation, not behavior**: test what states are emitted, not internal method calls
- **Flaky async tests**: use `blocTest`'s `wait` parameter or `await Future.delayed` for debounced events
- **Shared mutable state**: use `setUp` to create fresh mocks for each test — never share mock instances across tests

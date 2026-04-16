# Flutter Repository Pattern Skill

Generic skill for implementing the Repository pattern in Flutter Clean Architecture projects.

## Purpose

The repository sits between the domain layer and the data layer. It:
- Abstracts data sources (remote API, local DB, cache) behind a clean interface
- Converts raw data (DTOs) into domain entities
- Wraps results in typed response objects so callers never deal with raw exceptions

## Structure

```
data/
├── api/
│   ├── data_source/
│   │   ├── feature_remote_data_source.dart        # Abstract interface
│   │   └── feature_remote_data_source_impl.dart    # API calls
│   ├── mapper/
│   │   └── feature_mapper.dart                     # DTO → Entity
│   └── model/
│       └── feature_response_dto.dart               # JSON models
└── repository/
    └── feature_repository_impl.dart                # Implements domain interface

domain/
├── entities/
│   └── feature_entity.dart                         # Clean domain model
└── repository/
    └── feature_repository.dart                     # Abstract interface
```

## Step-by-Step Implementation

### 1. Define the Domain Entity

Plain Dart class. No JSON annotations, no framework dependencies.

```dart
class Product {
  final int id;
  final String name;
  final double price;
  final bool isAvailable;

  const Product({
    required this.id,
    required this.name,
    required this.price,
    required this.isAvailable,
  });
}
```

### 2. Define the Repository Interface (Domain Layer)

Abstract class in `domain/repository/`. Returns the project's response wrapper type.

```dart
abstract class ProductRepository {
  Future<RepositoryResponse> getProducts(int page, int limit);
  Future<RepositoryResponse> getProductById(int id);
  Future<RepositoryResponse> createProduct(String name, double price);
}
```

Rules:
- Method signatures use primitive types or domain entities as parameters
- Return type is always the response wrapper (e.g., `RepositoryResponse`, `Either`, `Result`)
- No data-layer imports (no Dio, no JSON, no DTOs)

### 3. Create the API Response DTO (Data Layer)

Matches the JSON shape from the API. Lives in `data/api/model/`.

```dart
class ProductResponseDto {
  final int? id;
  final String? name;
  final double? price;
  final int? status;

  ProductResponseDto({this.id, this.name, this.price, this.status});

  factory ProductResponseDto.fromJson(Map<String, dynamic> json) {
    return ProductResponseDto(
      id: json['id'] as int?,
      name: json['name'] as String?,
      price: (json['price'] as num?)?.toDouble(),
      status: json['status'] as int?,
    );
  }
}
```

Rules:
- All fields nullable — APIs can return unexpected shapes
- `fromJson` factory constructor for deserialization
- `toJson` method only if needed for request bodies
- No domain logic — this is a pure data transfer object

### 4. Create the Mapper (Data Layer)

Converts DTOs to domain entities. Lives in `data/api/mapper/`.

```dart
class ProductMapper {
  Product toEntity(ProductResponseDto dto) {
    return Product(
      id: dto.id ?? 0,
      name: dto.name ?? '',
      price: dto.price ?? 0.0,
      isAvailable: dto.status == 1,
    );
  }

  List<Product> toEntityList(List<dynamic> jsonList) {
    return jsonList
        .map((json) => toEntity(ProductResponseDto.fromJson(json)))
        .toList();
  }
}
```

Rules:
- Handle null/missing fields with sensible defaults
- Transform API-specific values into domain concepts (e.g., `status: 1` → `isAvailable: true`)
- Keep it stateless — mapper is a pure function wrapper

### 5. Create the Data Source (Data Layer)

Abstract interface + implementation. Lives in `data/api/data_source/`.

```dart
// Abstract
abstract class ProductRemoteDataSource {
  Future<NetworkResponse> getProducts(int page, int limit);
  Future<NetworkResponse> getProductById(int id);
  Future<NetworkResponse> createProduct(Map<String, dynamic> data);
}

// Implementation
class ProductRemoteDataSourceImpl implements ProductRemoteDataSource {
  @override
  Future<NetworkResponse> getProducts(int page, int limit) async {
    return await communicationManager.get(
      baseUrl: environmentManager.getBaseUrl(),
      urlEndPoint: '/api/products',
      headers: _getDefaultHeaders(),
      queryParams: {'page': page, 'limit': limit},
    );
  }

  // ... other methods
}
```

Rules:
- Returns raw network response wrapper — no parsing here
- Handles header construction, URL building, request body formatting
- One method per API endpoint
- No business logic — just HTTP plumbing

### 6. Implement the Repository (Data Layer)

Ties everything together. Lives in `data/repository/`.

```dart
class ProductRepositoryImpl implements ProductRepository {
  final ProductRemoteDataSource _remoteDataSource;
  final ProductMapper _mapper;

  ProductRepositoryImpl({
    required ProductRemoteDataSource remoteDataSource,
    required ProductMapper mapper,
  }) : _remoteDataSource = remoteDataSource,
       _mapper = mapper;

  @override
  Future<RepositoryResponse> getProducts(int page, int limit) async {
    final networkResponse = await _remoteDataSource.getProducts(page, limit);
    return networkResponseToRepositoryResponseConverter(
      networkResponse,
      convertResponseData: (success) async {
        final list = success.data['items'] as List? ?? [];
        final products = _mapper.toEntityList(list);
        return RepositorySuccessResponse(data: products);
      },
    );
  }
}
```

Rules:
- Constructor injection for data source and mapper
- Use the project's response converter functions
- Parse JSON, map to entities, wrap in success response
- Let the converter handle error cases automatically
- If the API returns non-standard error shapes, provide a custom `convertServerErrorData` callback

## Response Conversion Chain

```
DataSource returns NetworkResponse
    ↓ networkResponseToRepositoryResponseConverter()
Repository returns RepositoryResponse
    ↓ repositoryResponseToUseCaseResponseConverter()
UseCase returns UseCaseResponse
    ↓ pattern match in BLoC
BLoC emits State
```

Each converter handles the error mapping automatically. You only write the success path.

## Adding a Local Data Source

When a feature needs caching or offline support:

```
data/
├── api/
│   └── data_source/
│       ├── feature_remote_data_source.dart
│       └── feature_remote_data_source_impl.dart
├── local/
│   └── data_source/
│       ├── feature_local_data_source.dart
│       └── feature_local_data_source_impl.dart
└── repository/
    └── feature_repository_impl.dart   # Coordinates remote + local
```

The repository impl decides the caching strategy (cache-first, network-first, etc.).

## Checklist

- [ ] Domain entity is a plain Dart class with no external dependencies
- [ ] Repository interface is in `domain/repository/` with no data-layer imports
- [ ] DTO fields are all nullable with `fromJson` factory
- [ ] Mapper handles null fields with defaults
- [ ] Data source returns raw network response, no parsing
- [ ] Repository impl uses converter functions for response wrapping
- [ ] Dependencies file has factory function to wire everything together

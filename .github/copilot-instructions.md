# ScoutMena Flutter App - AI Coding Agent Instructions

## Project Overview
ScoutMena is a digital talent discovery platform for football players, scouts, and coaches. Built with Flutter, targeting iOS/Android with bilingual support (English/Arabic).

## Architecture

### Clean Architecture + BLoC Pattern
```
Presentation (BLoC) → Domain (UseCase) → Data (Repository) → Network (ApiClient)
```

**Critical: Always follow this layered structure:**
- **Domain Layer** (`domain/`): Entities (business logic), repositories (interfaces), use cases
  - Entities contain computed properties and validation logic
  - Use cases handle single business operations with validation
  - Repositories define contracts only (no implementation)
- **Data Layer** (`data/`): Models (JSON serialization), repository implementations
  - Models extend Equatable, map to/from entities
  - Repository implementations use `@LazySingleton(as: RepositoryInterface)`
- **Presentation Layer** (`presentation/`): BLoC (state management), screens, widgets
  - BLoCs use `@injectable` and inject use cases via constructor
  - Events trigger use cases, states reflect operation results

### Feature Structure
Each feature in `lib/features/` follows this exact structure:
```
feature_name/
├── data/
│   ├── models/           # JSON serialization
│   └── repositories/     # API implementations
├── domain/
│   ├── entities/         # Business logic + validation
│   ├── repositories/     # Interfaces only
│   └── usecases/         # Single-responsibility operations
└── presentation/
    ├── bloc/             # State management
    ├── pages/            # Full-screen widgets
    └── widgets/          # Reusable components
```

## Dependency Injection (Injectable + GetIt)

**Critical: Never manually register dependencies in `injection.dart`**
- Use `@injectable`, `@lazySingleton`, or `@LazySingleton(as: Interface)` annotations
- After adding new classes with annotations, run: `dart run build_runner build --delete-conflicting-outputs`
- The `injection.config.dart` file is auto-generated; never edit it manually
- Access dependencies via `getIt<Type>()` or inject in constructors

Example repository registration:
```dart
@LazySingleton(as: PlayerProfileRepository)
class PlayerProfileRepositoryImpl implements PlayerProfileRepository { ... }
```

Example use case registration:
```dart
@injectable
class GetPlayerProfileUseCase {
  final PlayerProfileRepository repository;
  GetPlayerProfileUseCase(this.repository);
}
```

## Backend Integration

### API Communication
- **Base URL:** `https://scoutmena.com/api/v1` (see `lib/core/constants/api_constants.dart`)
- **Authentication:** Firebase ID tokens auto-injected via `ApiClient` interceptor
- **HTTP Client:** Dio with `PrettyDioLogger` for debugging
- All API endpoints defined in `ApiConstants` class

### Repository Pattern
Repositories return:
- `Either<Failure, T>` (using dartz) for operations that can fail
- `Future<EntityType?>` for operations where null indicates "not found"
- Throw exceptions only for unexpected errors

Common failures: `ServerFailure`, `NetworkFailure`, `AuthenticationFailure`, `ValidationFailure`

### Response Structure
Backend responses follow:
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}
```

## State Management (BLoC)

### Event-Driven Pattern
1. UI dispatches events: `context.read<MyBloc>().add(MyEvent())`
2. BLoC handles events in handlers: `on<MyEvent>(_onMyEvent)`
3. Emit states: `emit(MyState(data))` or `emit(MyErrorState(message))`
4. UI listens via `BlocBuilder`, `BlocListener`, or `BlocConsumer`

### State Handling Best Practices
- Always emit loading states before async operations
- Use `BlocListener` for side effects (navigation, snackbars)
- Use `BlocBuilder` for UI updates
- Auto-reload after mutations: dispatch `LoadProfile()` after create/update/delete

Example state flow:
```dart
on<CreateProfile>((event, emit) async {
  emit(ProfileLoading());
  final result = await createUseCase(params);
  result.fold(
    (failure) => emit(ProfileError(failure.message)),
    (profile) => emit(ProfileCreated(profile)),
  );
});
```

## Localization (EasyLocalization)

- Translation files: `assets/translations/{en,ar}.json`
- Usage: `'key'.tr()` or `'key'.tr(args: ['value'])`
- Initialize in `main.dart` before `runApp()`
- Add new keys to both `en.json` and `ar.json` simultaneously
- Keys are nested JSON, access via dot notation: `'profile.edit.title'.tr()`

## Firebase Integration

### Services Used
- **Authentication:** Google, Facebook, Apple Sign-In (via `FirebaseService`)
- **Push Notifications:** FCM tokens registered at `POST /device/register`
- **OTP:** Handled by Infobip via backend (NOT Firebase Phone Auth)

### Social Login Flow
1. User signs in with provider (Google/Facebook/Apple)
2. Get Firebase credential → `FirebaseService.signInWithGoogle()`
3. Get Firebase ID token → `user.getIdToken()`
4. Send to backend: `POST /auth/firebase-login`
5. Backend validates token and returns user data

## Common Development Workflows

### Adding a New Feature
1. Create feature structure: `data/`, `domain/`, `presentation/`
2. Define entity in `domain/entities/` with validation logic
3. Create repository interface in `domain/repositories/`
4. Create use cases in `domain/usecases/` (one per operation)
5. Implement repository in `data/repositories/` with `@LazySingleton`
6. Create BLoC in `presentation/bloc/` with events/states
7. Run `dart run build_runner build --delete-conflicting-outputs`
8. Add route in `lib/app/routes.dart`
9. Register route in `main.dart`'s `MaterialApp`

### Code Generation Commands
```bash
# Dependency injection
dart run build_runner build --delete-conflicting-outputs

# Watch mode (auto-rebuild on save)
dart run build_runner watch --delete-conflicting-outputs

# Format Dart files
flutter format lib/

# Analyze code
flutter analyze
```

### Running the App
```bash
# List devices
flutter devices

# Run on specific device
flutter run -d <device_id>

# Release build
flutter build apk --release
flutter build ios --release
```

## Code Conventions

### Naming
- Files: `snake_case.dart`
- Classes: `PascalCase` (e.g., `PlayerProfileBloc`)
- Variables/Functions: `camelCase`
- Private members: prefix with `_`
- Constants: `camelCase` or `SCREAMING_SNAKE_CASE` for compile-time constants

### Entity Validation
Entities contain business logic. Example from `CoachProfileEntity`:
```dart
bool get isComplete => firstName.isNotEmpty && lastName.isNotEmpty && ...;
int get completionPercentage => _calculateCompletionScore();
String get experienceLevel => /* categorize years of experience */;
```

### Use Case Validation
Use cases validate inputs before calling repositories:
```dart
if (firstName.trim().isEmpty) {
  throw ValidationException('First name is required');
}
```

### UI Error Handling
Always handle loading/error/success states:
```dart
BlocConsumer<MyBloc, MyState>(
  listener: (context, state) {
    if (state is MyError) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(state.message)),
      );
    }
  },
  builder: (context, state) {
    if (state is MyLoading) return CircularProgressIndicator();
    if (state is MyLoaded) return MyWidget(state.data);
    return SizedBox.shrink();
  },
)
```

## Theme & UI

- **Theme:** Dark mode default, toggle via `ThemeCubit` (saved to `SharedPreferences`)
- **Fonts:** Tomorrow (English), Cairo (Arabic)
- **Theme files:** `lib/core/themes/app_themes.dart`, `lib/core/themes/app_text_styles.dart`
- **Color scheme:** Defined in `AppThemes.darkTheme` and `AppThemes.lightTheme`

## Testing Notes

- Tests are minimal (only `widget_test.dart` exists)
- When adding tests, follow BLoC testing patterns with `bloc_test` package
- Mock repositories for use case tests, mock use cases for BLoC tests

## Important Files

- **API Client:** `lib/core/network/api_client.dart` (Dio setup, interceptors)
- **DI Config:** `lib/injection.dart` (manual registrations), `lib/injection.config.dart` (generated)
- **Routes:** `lib/app/routes.dart` (route constants)
- **Main Entry:** `lib/main.dart` (Firebase init, localization, DI setup)
- **Error Types:** `lib/core/error/failures.dart`
- **Services:** `lib/core/services/` (Firebase, Auth, Notification, etc.)

## Documentation References

- Architecture details: `BACKEND_INTEGRATION_COMPLETE.md`
- Firebase setup: `FIREBASE_SETUP.md`
- Recent changes: `TODO_IMPLEMENTATION_SUMMARY.md`, `RELEASE_NOTES.md`
- Coach module example: `docs/PHASE_5_COMPLETE_COACH_MODULE.md`

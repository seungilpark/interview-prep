# Flutter 2025 Complete Developer Guide

## Table of Contents
1. [Flutter Fundamentals](#fundamentals)
2. [Widgets & Widget Lifecycle](#widgets)
3. [State Management](#state-management)
4. [Navigation & Routing](#navigation)
5. [Null Safety](#null-safety)
6. [Async Programming](#async)
7. [Testing Flutter Apps](#testing)
8. [Performance & Best Practices](#performance)
9. [Interview Questions](#interview-questions)

---

## Flutter Fundamentals {#fundamentals}

### Flutter Architecture

**Flutter** is Google's open-source UI framework for building beautiful, natively compiled applications for mobile, web, and desktop from a single codebase using Dart.

**Why Flutter?**
- Single codebase for iOS, Android, Web, macOS, Windows, Linux
- Hot reload for rapid development
- Rich built-in widget library
- Strong performance (60/120 fps)
- Growing ecosystem

### Project Structure

```
my_flutter_app/
├── lib/
│   ├── main.dart
│   ├── screens/
│   ├── widgets/
│   ├── models/
│   ├── services/
│   └── utils/
├── test/
├── pubspec.yaml
├── pubspec.lock
├── android/
├── ios/
├── web/
└── windows/
```

### Basic App Setup

```dart
// main.dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My App',
      theme: ThemeData(
        primarySwatch: Colors.blue,
        useMaterial3: true,
      ),
      home: const HomePage(),
      routes: {
        '/details': (context) => const DetailsPage(),
      },
    );
  }
}
```

---

## Widgets & Widget Lifecycle {#widgets}

### Stateless vs Stateful Widgets

**Stateless Widget** - Immutable, no internal state changes:
```dart
class WelcomeScreen extends StatelessWidget {
  const WelcomeScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Welcome')),
      body: const Center(child: Text('Hello, Flutter!')),
    );
  }
}
```

**Stateful Widget** - Can change state during lifetime:
```dart
class CounterScreen extends StatefulWidget {
  const CounterScreen({Key? key}) : super(key: key);

  @override
  State<CounterScreen> createState() => _CounterScreenState();
}

class _CounterScreenState extends State<CounterScreen> {
  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text('Count:'),
            Text('$_counter', style: Theme.of(context).textTheme.headlineMedium),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _counter++),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### Widget Lifecycle

For **StatefulWidget**, the lifecycle is:

```
1. createState() - Create State instance
    ↓
2. initState() - Initialize state (called once)
    ↓
3. didChangeDependencies() - Dependencies changed
    ↓
4. build() - Build widget (called frequently)
    ↓
5. didUpdateWidget() - Parent widget changed
    ↓
6. dispose() - Cleanup resources (final)
```

**Key Lifecycle Methods:**

```dart
class LifecycleDemo extends StatefulWidget {
  const LifecycleDemo({Key? key}) : super(key: key);

  @override
  State<LifecycleDemo> createState() => _LifecycleDemoState();
}

class _LifecycleDemoState extends State<LifecycleDemo>
    with WidgetsBindingObserver {
  late AnimationController _controller;

  @override
  void initState() {
    super.initState();
    // Called once when widget inserted into tree
    // Initialize controllers, streams, subscriptions
    _controller = AnimationController(duration: const Duration(seconds: 1));
    _controller.forward();
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    // Called after initState and when dependencies change
    // Access InheritedWidget, Theme, MediaQuery here
    final theme = Theme.of(context);
  }

  @override
  void didUpdateWidget(LifecycleDemo oldWidget) {
    super.didUpdateWidget(oldWidget);
    // Called when parent widget changes configuration
    // Compare oldWidget and widget properties
    if (oldWidget.title != widget.title) {
      // Handle change
    }
  }

  @override
  Widget build(BuildContext context) {
    // Called frequently - keep pure and fast
    // No side effects in build()
    return Scaffold(
      appBar: AppBar(title: const Text('Lifecycle')),
    );
  }

  @override
  void dispose() {
    // Called when State permanently removed
    // Clean up: close streams, cancel subscriptions, dispose controllers
    _controller.dispose();
    super.dispose();
  }
}
```

### Hot Reload

Hot reload reloads code without losing state:
```bash
# Save file while app is running - changes appear instantly
# Hot reload works for:
# - Widget UI changes
# - Style changes
# - New methods/variables

# Hot reload doesn't work for:
# - main() or initState()
# - App-wide state changes
# - New app routes
```

---

## State Management {#state-management}

### SetState (Simple State)

Good for: Single widget state, simple logic

```dart
class SimpleCounter extends StatefulWidget {
  const SimpleCounter({Key? key}) : super(key: key);

  @override
  State<SimpleCounter> createState() => _SimpleCounterState();
}

class _SimpleCounterState extends State<SimpleCounter> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Count: $_count'),
        ElevatedButton(
          onPressed: () {
            setState(() {
              _count++;
            });
          },
          child: const Text('Increment'),
        ),
      ],
    );
  }
}
```

### Provider Pattern

Popular, simple, reactive state management:

```dart
// Add to pubspec.yaml
// provider: ^6.0.0

// Create a provider
class CounterProvider with ChangeNotifier {
  int _count = 0;

  int get count => _count;

  void increment() {
    _count++;
    notifyListeners();
  }

  void decrement() {
    _count--;
    notifyListeners();
  }
}

// Use in main.dart
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (context) => CounterProvider(),
      child: const MyApp(),
    ),
  );
}

// Consume in widget
class CounterWidget extends StatelessWidget {
  const CounterWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Consumer<CounterProvider>(
      builder: (context, provider, child) {
        return Column(
          children: [
            Text('Count: ${provider.count}'),
            ElevatedButton(
              onPressed: () => provider.increment(),
              child: const Text('Increment'),
            ),
          ],
        );
      },
    );
  }
}
```

### GetX State Management

Lightweight, complete solution (state + routing + DI):

```dart
// pubspec.yaml
// get: ^4.6.0

// Create controller
class CounterController extends GetxController {
  final count = 0.obs; // Observable reactive value

  void increment() => count++;
  void decrement() => count--;
}

// In main.dart
void main() {
  runApp(const MyApp());
  // GetX doesn't need provider setup
}

// Use in widget
class CounterScreen extends StatelessWidget {
  const CounterScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    final controller = Get.put(CounterController());

    return Scaffold(
      appBar: AppBar(title: const Text('GetX Counter')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Obx(
              () => Text(
                'Count: ${controller.count}',
                style: const TextStyle(fontSize: 24),
              ),
            ),
            const SizedBox(height: 20),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(
                  onPressed: () => controller.increment(),
                  child: const Text('Increment'),
                ),
                const SizedBox(width: 10),
                ElevatedButton(
                  onPressed: () => controller.decrement(),
                  child: const Text('Decrement'),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

### BLoC Pattern

Best for: Large apps, complex logic, testability:

```dart
// pubspec.yaml
// bloc: ^8.0.0
// flutter_bloc: ^8.0.0

// Define events
abstract class CounterEvent {}
class IncrementEvent extends CounterEvent {}
class DecrementEvent extends CounterEvent {}

// Define states
abstract class CounterState {}
class CounterInitial extends CounterState {}
class CounterUpdated extends CounterState {
  final int count;
  CounterUpdated(this.count);
}

// Create BLoC
class CounterBloc extends Bloc<CounterEvent, CounterState> {
  int _count = 0;

  CounterBloc() : super(CounterInitial()) {
    on<IncrementEvent>((event, emit) {
      _count++;
      emit(CounterUpdated(_count));
    });

    on<DecrementEvent>((event, emit) {
      _count--;
      emit(CounterUpdated(_count));
    });
  }
}

// Use in widget
class CounterScreen extends StatelessWidget {
  const CounterScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (context) => CounterBloc(),
      child: const CounterView(),
    );
  }
}

class CounterView extends StatelessWidget {
  const CounterView({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('BLoC Counter')),
      body: Center(
        child: BlocBuilder<CounterBloc, CounterState>(
          builder: (context, state) {
            if (state is CounterUpdated) {
              return Text('Count: ${state.count}');
            }
            return const Text('Count: 0');
          },
        ),
      ),
      floatingActionButton: Row(
        mainAxisAlignment: MainAxisAlignment.end,
        children: [
          FloatingActionButton(
            onPressed: () => context.read<CounterBloc>().add(IncrementEvent()),
            child: const Icon(Icons.add),
          ),
          const SizedBox(width: 10),
          FloatingActionButton(
            onPressed: () => context.read<CounterBloc>().add(DecrementEvent()),
            child: const Icon(Icons.remove),
          ),
        ],
      ),
    );
  }
}
```

### Riverpod (Modern Approach)

Reactive, type-safe state management:

```dart
// pubspec.yaml
// flutter_riverpod: ^2.0.0

// Define provider
final counterProvider = StateNotifierProvider<CounterNotifier, int>((ref) {
  return CounterNotifier();
});

class CounterNotifier extends StateNotifier<int> {
  CounterNotifier() : super(0);

  void increment() => state++;
  void decrement() => state--;
}

// Use with Consumer widget
class CounterScreen extends ConsumerWidget {
  const CounterScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Count: $count'),
            ElevatedButton(
              onPressed: () => ref.read(counterProvider.notifier).increment(),
              child: const Text('Increment'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## Navigation & Routing {#navigation}

### Named Routes

```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      initialRoute: '/',
      routes: {
        '/': (context) => const HomePage(),
        '/details': (context) => const DetailsPage(),
        '/settings': (context) => const SettingsPage(),
      },
    );
  }
}

// Navigate using route name
Navigator.pushNamed(context, '/details');
Navigator.pushReplacementNamed(context, '/home');
```

### Passing Data Between Routes

```dart
// Navigate with arguments
Navigator.pushNamed(
  context,
  '/details',
  arguments: {'id': 1, 'title': 'Product'},
);

// Receive arguments
class DetailsPage extends StatelessWidget {
  const DetailsPage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    final args = ModalRoute.of(context)!.settings.arguments as Map;
    final id = args['id'];
    final title = args['title'];

    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: Center(child: Text('ID: $id')),
    );
  }
}
```

### GetX Navigation

```dart
// With GetX, no need for context
Get.toNamed('/details', arguments: {'id': 1});
Get.back();
Get.offNamed('/home'); // Replace current route
```

---

## Null Safety {#null-safety}

### Non-Nullable by Default

```dart
// Non-nullable (cannot be null)
String name = 'John'; // ✅
String name = null; // ❌ Compile error

// Nullable (can be null)
String? name = 'John'; // ✅
String? name = null; // ✅

// Accessing nullable values
String? email;
print(email?.length); // Safe navigation operator
print(email?.toUpperCase() ?? 'No email'); // Null coalescing
```

### Null Safety in Widgets

```dart
// Conditional widgets
children: [
  const Text('Header'),
  if (condition) const Text('Conditional'),
  if (user != null) UserCard(user: user),
  ...conditionalList, // Spread with collection-if
],

// Collection-if for complex conditions
<Widget>[
  const Header(),
  if (isLoggedIn)
    const DashboardContent()
  else
    const LoginForm(),
]

// Null-coalescing for defaults
title = user?.name ?? 'Guest';
age = person?.age ?? 0;
```

### Late Keyword

```dart
// Declare non-nullable variable initialized later
class UserService {
  late User currentUser;

  void loadUser() {
    currentUser = User.fromJson(jsonData);
    // Now currentUser is initialized
  }
}

// Use assert to guarantee initialization
assert(currentUser != null);
```

---

## Async Programming {#async}

### Futures

```dart
// Future represents async result
Future<String> fetchData() async {
  await Future.delayed(const Duration(seconds: 1));
  return 'Data loaded';
}

// Using FutureBuilder in UI
class DataScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return FutureBuilder<String>(
      future: fetchData(),
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const CircularProgressIndicator();
        }
        if (snapshot.hasError) {
          return Text('Error: ${snapshot.error}');
        }
        return Text('Data: ${snapshot.data}');
      },
    );
  }
}
```

### Streams

```dart
// Stream provides continuous data
Stream<int> countStream() async* {
  for (int i = 0; i < 10; i++) {
    await Future.delayed(const Duration(seconds: 1));
    yield i;
  }
}

// Using StreamBuilder in UI
class CounterStream extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return StreamBuilder<int>(
      stream: countStream(),
      builder: (context, snapshot) {
        if (snapshot.hasData) {
          return Text('Count: ${snapshot.data}');
        }
        return const Text('Waiting...');
      },
    );
  }
}
```

### Handling Async Errors

```dart
Future<void> loadData() async {
  try {
    final response = await http.get(Uri.parse('https://api.example.com/data'));
    if (response.statusCode == 200) {
      final data = jsonDecode(response.body);
      print(data);
    } else {
      throw Exception('Failed to load data');
    }
  } on SocketException {
    print('Network error');
  } on FormatException {
    print('Invalid response format');
  } catch (e) {
    print('Unknown error: $e');
  } finally {
    print('Operation complete');
  }
}
```

---

## Testing Flutter Apps {#testing}

### Unit Tests

```dart
// test/counter_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/models/counter.dart';

void main() {
  group('Counter', () {
    late Counter counter;

    setUp(() {
      counter = Counter();
    });

    test('initial count is 0', () {
      expect(counter.count, 0);
    });

    test('increment increases count', () {
      counter.increment();
      expect(counter.count, 1);
    });

    test('decrement decreases count', () {
      counter.decrement();
      expect(counter.count, -1);
    });
  });
}
```

### Widget Tests

```dart
// test/widgets/button_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Button increments counter', (WidgetTester tester) async {
    // Build the widget
    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: Center(
            child: FloatingActionButton(
              onPressed: () {},
              child: const Icon(Icons.add),
            ),
          ),
        ),
      ),
    );

    // Find widget
    expect(find.byIcon(Icons.add), findsOneWidget);

    // Tap button
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();
  });
}
```

### Integration Tests

```dart
// integration_test/app_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('Full app flow', (WidgetTester tester) async {
    app.main();
    await tester.pumpAndSettle();

    // Test complete user flow
    expect(find.byType(FloatingActionButton), findsOneWidget);
    await tester.tap(find.byIcon(Icons.add));
    await tester.pumpAndSettle();
    expect(find.text('1'), findsOneWidget);
  });
}
```

---

## Performance & Best Practices {#performance}

### Performance Tips

```dart
// 1. Use const constructors
const Text('Hello') // Reusable instance
Text('Hello') // New instance every rebuild

// 2. Avoid rebuilds with RepaintBoundary
RepaintBoundary(
  child: ExpensiveWidget(),
)

// 3. Use keys to preserve state
ListView(
  children: [
    for (var item in items)
      ItemWidget(key: ValueKey(item.id), item: item),
  ],
)

// 4. Lazy load with ListView.builder
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemTile(items[index]),
)

// 5. Offload expensive work
Future(() => complexCalculation()).then((result) {
  setState(() => _result = result);
});
```

### Memory Management

```dart
// Clean up resources in dispose
@override
void dispose() {
  _controller.dispose();
  _subscription.cancel();
  _scrollController.dispose();
  super.dispose();
}

// Use try-finally for cleanup
Future<void> loadData() async {
  try {
    // Load data
  } finally {
    // Always cleanup
  }
}
```

---

## Interview Questions {#interview-questions}

**Q: What's the difference between StatelessWidget and StatefulWidget?**

A: StatelessWidget is immutable and doesn't hold state. StatefulWidget can change its appearance dynamically in response to state changes via setState(). Use StatelessWidget when nothing changes, StatefulWidget when properties need to be modified.

**Q: Explain widget rebuilds in Flutter.**

A: When setState() is called or parent widget rebuilds, Flutter reexecutes the build() method. Flutter uses a tree diffing algorithm to determine minimal UI updates. Using const constructors and proper keys helps optimize rebuilds.

**Q: What's the purpose of BuildContext?**

A: BuildContext is a reference to the location of a widget in the widget tree. It's used to find parent widgets, access themes, navigate, and manage dependencies.

**Q: How do you handle navigation in Flutter?**

A: Use Navigator with named routes or push/pop. Pass arguments through route settings. GetX provides simpler context-free navigation with Get.to() and Get.toNamed().

**Q: What is null safety and why is it important?**

A: Null safety prevents null reference errors at compile-time by making variables non-nullable by default. Use ? to mark nullable types, ?? for null coalescing, and ?. for safe navigation.

---

## Best Practices Checklist

- [ ] Use const constructors for performance
- [ ] Dispose controllers and subscriptions
- [ ] Use FutureBuilder/StreamBuilder for async
- [ ] Implement proper error handling
- [ ] Use meaningful widget keys for lists
- [ ] Keep build methods pure and fast
- [ ] Use hot reload effectively
- [ ] Test widgets, not just logic
- [ ] Lazy load expensive widgets
- [ ] Document complex widgets
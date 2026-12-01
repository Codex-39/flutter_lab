# flutter_lab
 
# USER INTERFACE DESIGN USING FLUTTER LAB

## EXPERIMENT 1(a): Install Flutter and Dart SDK

### Aim
To install and configure Flutter and Dart SDK for developing mobile applications.

### Description
Flutter is an open-source UI framework developed by Google. It is used to develop applications for Android, iOS, web and desktop using a single codebase.

Dart is the programming language used by Flutter.

**Steps to install Flutter:**
1. Download the Flutter SDK from https://flutter.dev.
2. Extract the downloaded Flutter SDK.
3. Add the Flutter `bin` folder to the system PATH.
4. Install Android Studio.
5. Install Flutter and Dart plugins in Android Studio.
6. Open the terminal and execute:

```bash
flutter doctor
```

7. Check whether all required tools are installed.
8. Create a Flutter project:

```bash
flutter create my_app
```

9. Move into the project folder:

```bash
cd my_app
```

10. Run the application:

```bash
flutter run
```

### Program

```dart
void main() {
  print("Flutter and Dart SDK Installed Successfully");
}
```

---

## EXPERIMENT 1(b): Write a simple Dart program to understand language basics

### Aim
To write a simple Dart program and understand variables, data types and operators.

### Description
Dart is an object-oriented programming language used in Flutter development.

It supports different data types such as:
- int – Stores integer values.
- double – Stores decimal values.
- String – Stores text.
- bool – Stores true or false values.

Variables are used to store data, and operators are used to perform calculations.

### Program

```dart
void main() {
  int a = 10;
  int b = 20;

  int sum = a + b;

  double price = 50.5;
  String name = "Flutter";
  bool status = true;

  print("Name: $name");
  print("First Number: $a");
  print("Second Number: $b");
  print("Sum: $sum");
  print("Price: $price");
  print("Status: $status");
}
```

---

## EXPERIMENT 2(a): Explore various Flutter widgets

### Aim
To explore and implement different Flutter widgets such as Text, Image and Container.

### Description
Widgets are the basic building blocks of a Flutter application. Every element in Flutter is represented using a widget.

Some commonly used widgets are:

1. Text – Displays text on the screen.
2. Image – Displays images.
3. Container – Creates a box with styling.
4. Icon – Displays icons.
5. ElevatedButton – Creates a clickable button.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(
        title: Text("Flutter Widgets"),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              "Welcome to Flutter",
              style: TextStyle(fontSize: 22),
            ),

            SizedBox(height: 20),

            Container(
              height: 100,
              width: 200,
              color: Colors.blue,
              child: Center(
                child: Text(
                  "Container Widget",
                  style: TextStyle(color: Colors.white),
                ),
              ),
            ),

            SizedBox(height: 20),

            Icon(Icons.home, size: 50, color: Colors.green),

            ElevatedButton(
              onPressed: () {
                print("Button Clicked");
              },
              child: Text("Click Me"),
            ),
          ],
        ),
      ),
    ),
  ));
}
```

---

## EXPERIMENT 2(b): Implement different layout structures using Row, Column and Stack widgets

### Aim
To implement different layout structures using Row, Column and Stack widgets in Flutter.

### Description
Flutter provides layout widgets to arrange UI elements.

1. Row – Arranges widgets horizontally.
2. Column – Arranges widgets vertically.
3. Stack – Places widgets on top of one another.

These widgets help to design attractive and organized user interfaces.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: Text("Layout Widgets")),
      body: Column(
        children: [
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
              Icon(Icons.home, size: 40),
              Icon(Icons.person, size: 40),
              Icon(Icons.settings, size: 40),
            ],
          ),

          SizedBox(height: 30),

          Text("Column Layout",
              style: TextStyle(fontSize: 20)),

          SizedBox(height: 20),

          Stack(
            alignment: Alignment.center,
            children: [
              Container(
                height: 150,
                width: 150,
                color: Colors.blue,
              ),
              Text(
                "Flutter",
                style: TextStyle(
                    color: Colors.white, fontSize: 25),
              ),
            ],
          ),
        ],
      ),
    ),
  ));
}
```

---

## EXPERIMENT 3(a): Design a responsive UI that adapts to different screen sizes

### Aim
To design a responsive user interface that adapts to different screen sizes.

### Description
Responsive UI means designing an application that adjusts its layout according to the device screen size.

Flutter provides widgets like MediaQuery and LayoutBuilder to create responsive applications.

MediaQuery helps to obtain screen width and height. Based on these values, the UI can change its size and arrangement.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: ResponsivePage()));
}

class ResponsivePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    double width = MediaQuery.of(context).size.width;

    return Scaffold(
      appBar: AppBar(title: Text("Responsive UI")),
      body: Center(
        child: Container(
          width: width * 0.8,
          height: 150,
          color: width < 600 ? Colors.blue : Colors.green,
          child: Center(
            child: Text(
              width < 600 ? "Mobile Screen" : "Large Screen",
              style: TextStyle(
                  fontSize: 24, color: Colors.white),
            ),
          ),
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 3(b): Implement media queries and breakpoints for responsiveness

### Aim
To implement MediaQuery and breakpoints for creating responsive Flutter applications.

### Description
MediaQuery provides information about the device screen size, orientation and other display properties.

Breakpoints are screen-width values used to change the layout.

For example:
- Mobile: Width below 600 pixels.
- Tablet: Width from 600 to 900 pixels.
- Desktop: Width above 900 pixels.

Using breakpoints, the application can display different layouts for different devices.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: BreakpointPage()));
}

class BreakpointPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    double width = MediaQuery.of(context).size.width;

    return Scaffold(
      appBar: AppBar(title: Text("Breakpoints")),
      body: Center(
        child: width < 600
            ? Text("Mobile Layout",
                style: TextStyle(fontSize: 25))
            : width < 900
                ? Text("Tablet Layout",
                    style: TextStyle(fontSize: 30))
                : Text("Desktop Layout",
                    style: TextStyle(fontSize: 35)),
      ),
    );
  }
}
```

---

## EXPERIMENT 4(a): Set up navigation between different screens using Navigator

### Aim
To implement navigation between different screens using the Navigator widget.

### Description
Navigator is used to move between different screens in a Flutter application.

Two important methods are:

1. Navigator.push() – Opens a new screen.
2. Navigator.pop() – Returns to the previous screen.

It helps users move from one page to another easily.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: FirstPage()));
}

class FirstPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("First Screen")),
      body: Center(
        child: ElevatedButton(
          child: Text("Go to Second Screen"),
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => SecondPage(),
              ),
            );
          },
        ),
      ),
    );
  }
}

class SecondPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Second Screen")),
      body: Center(
        child: ElevatedButton(
          child: Text("Go Back"),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 4(b): Implement navigation with named routes

### Aim
To implement screen navigation using named routes in Flutter.

### Description
Named routes are used to navigate between screens using route names instead of directly creating page objects every time.

The routes are defined inside the MaterialApp widget.

Navigator.pushNamed() is used to open a screen, and Navigator.pop() is used to return to the previous screen.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    initialRoute: '/',
    routes: {
      '/': (context) => HomePage(),
      '/second': (context) => SecondPage(),
    },
  ));
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Home Page")),
      body: Center(
        child: ElevatedButton(
          child: Text("Next Page"),
          onPressed: () {
            Navigator.pushNamed(context, '/second');
          },
        ),
      ),
    );
  }
}

class SecondPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Second Page")),
      body: Center(
        child: ElevatedButton(
          child: Text("Back"),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 5(a): Learn about Stateful and Stateless widgets

### Aim
To understand and implement StatelessWidget and StatefulWidget in Flutter.

### Description
Flutter has two main types of widgets.

**1. StatelessWidget**

- It does not maintain any changing state.
- Its UI remains the same unless its inputs change.
- Example: Text and Icon.

**2. StatefulWidget**

- It maintains a changing state.
- Its UI can be updated during execution.
- It uses setState() to update the screen.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: MyPage()));
}

class MyPage extends StatefulWidget {
  @override
  State<MyPage> createState() => _MyPageState();
}

class _MyPageState extends State<MyPage> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Stateful Widget")),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text("This is a Stateless Text Widget"),

            Text("Count: $count",
                style: TextStyle(fontSize: 25)),

            ElevatedButton(
              onPressed: () {
                setState(() {
                  count++;
                });
              },
              child: Text("Increase"),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 5(b): Implement state management using setState and Provider

### Aim
To implement state management in Flutter using setState and Provider.

### Description
State management is used to manage and update the data of an application.

**1. setState():**
- Used inside StatefulWidget.
- Updates the UI when a variable changes.
- Suitable for simple applications.

**2. Provider:**
- Used to share data between different widgets.
- Helps manage application state.
- Suitable for larger applications.

Add the Provider dependency in pubspec.yaml:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.2
```

### Program (Using Provider)

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => Counter(),
      child: MaterialApp(home: HomePage()),
    ),
  );
}

class Counter extends ChangeNotifier {
  int count = 0;

  void increase() {
    count++;
    notifyListeners();
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Provider Example")),
      body: Center(
        child: Consumer<Counter>(
          builder: (context, counter, child) {
            return Text(
              "Count: ${counter.count}",
              style: TextStyle(fontSize: 25),
            );
          },
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          context.read<Counter>().increase();
        },
        child: Icon(Icons.add),
      ),
    );
  }
}
```

---

## EXPERIMENT 6(a): Create custom widgets for specific UI elements

### Aim
To create reusable custom widgets for specific UI elements in Flutter.

### Description
Custom widgets are user-defined widgets created to perform specific tasks.

They help to:
- Reuse code.
- Reduce repetition.
- Improve readability.
- Maintain a consistent UI design.

A custom widget can be created by extending StatelessWidget or StatefulWidget.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: MyPage()));
}

class MyButton extends StatelessWidget {
  final String title;

  MyButton({required this.title});

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () {
        print("$title Clicked");
      },
      child: Text(title),
    );
  }
}

class MyPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Custom Widget")),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            MyButton(title: "Login"),
            MyButton(title: "Register"),
            MyButton(title: "Submit"),
          ],
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 6(b): Apply styling using themes and custom styles

### Aim
To apply themes and custom styles to Flutter UI elements.

### Description
Themes are used to maintain a consistent appearance throughout an application.

Flutter provides ThemeData to define:
- Primary colors.
- Background colors.
- Text styles.
- Button styles.
- AppBar styles.

Custom styles can also be applied using TextStyle and other styling properties.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    theme: ThemeData(
      primarySwatch: Colors.blue,
      scaffoldBackgroundColor: Colors.white,
      appBarTheme: AppBarTheme(
        backgroundColor: Colors.blue,
        foregroundColor: Colors.white,
      ),
      textTheme: TextTheme(
        bodyLarge: TextStyle(
          fontSize: 22,
          color: Colors.black,
        ),
      ),
    ),
    home: MyPage(),
  ));
}

class MyPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Theme Example")),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              "Welcome to Flutter",
              style: TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
                color: Colors.blue,
              ),
            ),
            SizedBox(height: 20),
            ElevatedButton(
              onPressed: () {},
              child: Text("Submit"),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 7(a): Design a form with various input fields

### Aim
To design a form using different input fields in Flutter.

### Description
Forms are used to collect information from users.

Flutter provides different input widgets such as:
- TextField – Accepts text input.
- TextFormField – Accepts input with validation support.
- Checkbox – Allows selecting options.
- Radio – Allows selecting one option.
- DropdownButton – Displays a list of options.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: FormPage()));
}

class FormPage extends StatefulWidget {
  @override
  State<FormPage> createState() => _FormPageState();
}

class _FormPageState extends State<FormPage> {
  bool agree = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Student Form")),
      body: Padding(
        padding: EdgeInsets.all(20),
        child: Column(
          children: [
            TextField(
              decoration: InputDecoration(
                labelText: "Name",
                border: OutlineInputBorder(),
              ),
            ),

            SizedBox(height: 15),

            TextField(
              keyboardType: TextInputType.emailAddress,
              decoration: InputDecoration(
                labelText: "Email",
                border: OutlineInputBorder(),
              ),
            ),

            SizedBox(height: 15),

            TextField(
              keyboardType: TextInputType.number,
              decoration: InputDecoration(
                labelText: "Age",
                border: OutlineInputBorder(),
              ),
            ),

            CheckboxListTile(
              title: Text("I Agree"),
              value: agree,
              onChanged: (value) {
                setState(() {
                  agree = value!;
                });
              },
            ),

            ElevatedButton(
              onPressed: () {
                print("Form Submitted");
              },
              child: Text("Submit"),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 7(b): Implement form validation and error handling

### Aim
To implement form validation and error handling in Flutter applications.

### Description
Form validation is used to check whether the information entered by the user is correct.

For example:
- Name should not be empty.
- Email should contain a valid email format.
- Password should contain at least 6 characters.

Flutter provides Form, TextFormField and GlobalKey to validate form data.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: ValidationPage()));
}

class ValidationPage extends StatelessWidget {
  final _formKey = GlobalKey<FormState>();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Form Validation")),
      body: Padding(
        padding: EdgeInsets.all(20),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                decoration: InputDecoration(
                  labelText: "Enter Name",
                ),
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return "Please enter your name";
                  }
                  return null;
                },
              ),

              TextFormField(
                decoration: InputDecoration(
                  labelText: "Enter Password",
                ),
                obscureText: true,
                validator: (value) {
                  if (value == null || value.length < 6) {
                    return "Password must be 6 characters";
                  }
                  return null;
                },
              ),

              SizedBox(height: 20),

              ElevatedButton(
                onPressed: () {
                  if (_formKey.currentState!.validate()) {
                    ScaffoldMessenger.of(context).showSnackBar(
                      SnackBar(content: Text("Form Submitted")),
                    );
                  }
                },
                child: Text("Submit"),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 8(a): Add animations to UI elements using Flutter's animation framework

### Aim
To add animations to UI elements using Flutter's animation framework.

### Description
Animations are used to make the user interface attractive and interactive.

Flutter provides an animation framework to create smooth movements and visual effects.

Common animation widgets include:
- AnimatedContainer.
- AnimatedOpacity.
- AnimatedAlign.
- AnimatedBuilder.

Animations improve the user experience by making UI changes smooth.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: AnimationPage()));
}

class AnimationPage extends StatefulWidget {
  @override
  State<AnimationPage> createState() => _AnimationPageState();
}

class _AnimationPageState extends State<AnimationPage> {
  double size = 100;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Animation Example")),
      body: Center(
        child: AnimatedContainer(
          duration: Duration(seconds: 1),
          height: size,
          width: size,
          color: Colors.blue,
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            size = size == 100 ? 200 : 100;
          });
        },
        child: Icon(Icons.play_arrow),
      ),
    );
  }
}
```

---

## EXPERIMENT 8(b): Experiment with different types of animations (Fade, Slide, etc.)

### Aim
To implement different types of animations such as Fade and Slide animations in Flutter.

### Description
Flutter supports different types of animations.

1. Fade Animation – Gradually changes the visibility of an element.
2. Slide Animation – Moves an element from one position to another.
3. Scale Animation – Changes the size of an element.
4. Rotation Animation – Rotates an element.

These animations make applications more attractive.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: MyAnimation()));
}

class MyAnimation extends StatefulWidget {
  @override
  State<MyAnimation> createState() => _MyAnimationState();
}

class _MyAnimationState extends State<MyAnimation> {
  bool show = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Fade Animation")),
      body: Center(
        child: AnimatedOpacity(
          opacity: show ? 1.0 : 0.0,
          duration: Duration(seconds: 2),
          child: Container(
            height: 150,
            width: 150,
            color: Colors.blue,
            child: Center(
              child: Text(
                "Flutter",
                style: TextStyle(
                    color: Colors.white, fontSize: 25),
              ),
            ),
          ),
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            show = !show;
          });
        },
        child: Icon(Icons.animation),
      ),
    );
  }
}
```

---

## EXPERIMENT 9(a): Fetch data from a REST API

### Aim
To fetch data from a REST API using Flutter.

### Description
REST API is used to communicate between an application and a server.

Flutter uses the HTTP package to send requests and receive data from APIs.

The GET method is used to retrieve information from a server.

Add the HTTP dependency in pubspec.yaml:

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.2
```

### Program

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(MaterialApp(home: ApiPage()));
}

class ApiPage extends StatefulWidget {
  @override
  State<ApiPage> createState() => _ApiPageState();
}

class _ApiPageState extends State<ApiPage> {
  Future<void> fetchData() async {
    final response = await http.get(
      Uri.parse('https://jsonplaceholder.typicode.com/posts/1'),
    );

    if (response.statusCode == 200) {
      var data = jsonDecode(response.body);
      print(data);
    } else {
      print("Failed to load data");
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("REST API")),
      body: Center(
        child: ElevatedButton(
          onPressed: fetchData,
          child: Text("Fetch Data"),
        ),
      ),
    );
  }
}
```

---

## EXPERIMENT 9(b): Display the fetched data in a meaningful way in the UI

### Aim
To display data fetched from a REST API in a meaningful way using Flutter widgets.

### Description
After fetching data from an API, it can be displayed using widgets such as ListView, Text and Card.

FutureBuilder is used to handle asynchronous data.

It displays:
- Loading indicator while data is loading.
- Error message if data fetching fails.
- API data when the request is successful.

### Program

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(MaterialApp(home: PostPage()));
}

class PostPage extends StatelessWidget {
  Future<List<dynamic>> fetchPosts() async {
    final response = await http.get(
      Uri.parse('https://jsonplaceholder.typicode.com/posts'),
    );

    if (response.statusCode == 200) {
      return jsonDecode(response.body);
    } else {
      throw Exception("Failed to load posts");
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("API Data")),
      body: FutureBuilder<List<dynamic>>(
        future: fetchPosts(),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return Center(child: CircularProgressIndicator());
          }

          if (snapshot.hasError) {
            return Center(child: Text("Error loading data"));
          }

          final posts = snapshot.data!;

          return ListView.builder(
            itemCount: posts.length,
            itemBuilder: (context, index) {
              return Card(
                child: ListTile(
                  title: Text(posts[index]['title']),
                  subtitle: Text(posts[index]['body']),
                ),
              );
            },
          );
        },
      ),
    );
  }
}
```

---

## EXPERIMENT 10(a): Write unit tests for UI components

### Aim
To write unit and widget tests for UI components in Flutter.

### Description
Testing is used to check whether an application works correctly.

Flutter supports different types of testing:

1. Unit Testing – Tests individual functions or methods.
2. Widget Testing – Tests individual UI widgets.
3. Integration Testing – Tests the complete application.

Widget testing is useful for checking whether UI elements are displayed correctly and respond to user actions.

### Program

Create a file named `test/widget_test.dart`.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('Check Text and Button',
      (WidgetTester tester) async {

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: Column(
            children: [
              Text("Hello Flutter"),
              ElevatedButton(
                onPressed: () {},
                child: Text("Click Me"),
              ),
            ],
          ),
        ),
      ),
    );

    expect(find.text("Hello Flutter"), findsOneWidget);
    expect(find.text("Click Me"), findsOneWidget);

    await tester.tap(find.text("Click Me"));
    await tester.pump();
  });
}
```

Run the test using:

```bash
flutter test
```

---

## EXPERIMENT 10(b): Use Flutter's debugging tools to identify and fix issues

### Aim
To use Flutter debugging tools to identify and fix errors in an application.

### Description
Debugging is the process of finding and correcting errors in a program.

Flutter provides several debugging tools:

1. Debug Console – Displays error messages and output.
2. Flutter DevTools – Helps inspect application performance and widgets.
3. Breakpoints – Pause program execution at a particular line.
4. Debug Print – Displays messages in the console.
5. Flutter Inspector – Examines the widget tree.

Debugging helps developers find errors and improve application performance.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(home: DebugPage()));
}

class DebugPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    debugPrint("Application Started");

    return Scaffold(
      appBar: AppBar(title: Text("Debugging Example")),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            int a = 10;
            int b = 20;

            int sum = a + b;

            debugPrint("First Number: $a");
            debugPrint("Second Number: $b");
            debugPrint("Sum: $sum");

            assert(sum == 30);
          },
          child: Text("Check Output"),
        ),
      ),
    );
  }
}
```

Run the application in debug mode and check the Debug Console for the output.

---

# END OF FLUTTER LAB EXPERIMENTS

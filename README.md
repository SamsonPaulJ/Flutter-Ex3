import 'package:flutter/material.dart';

void main() {
  runApp(const CalorieTrackerApp());
}

class CalorieTrackerApp extends StatelessWidget {
  const CalorieTrackerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Calorie Tracker App',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.green),
        useMaterial3: true,
      ),
      home: const CalorieHomePage(),
    );
  }
}

class CalorieHomePage extends StatefulWidget {
  const CalorieHomePage({super.key});

  @override
  State<CalorieHomePage> createState() => _CalorieHomePageState();
}

class _CalorieHomePageState extends State<CalorieHomePage> {
  final List<Map<String, dynamic>> _foodItems = [
    {
      "name": "Apple",
      "calories": 95,
      "image":
          "https://cdn-icons-png.flaticon.com/512/415/415733.png"
    },
    {
      "name": "Banana",
      "calories": 105,
      "image":
          "https://cdn-icons-png.flaticon.com/512/415/415732.png"
    },
    {
      "name": "Chapati",
      "calories": 120,
      "image":
          "https://cdn-icons-png.flaticon.com/512/1046/1046844.png"
    },
    {
      "name": "Rice (1 cup)",
      "calories": 200,
      "image":
          "https://cdn-icons-png.flaticon.com/512/590/590836.png"
    },
    {
      "name": "Milk (1 glass)",
      "calories": 150,
      "image":
          "https://cdn-icons-png.flaticon.com/512/1046/1046784.png"
    },
  ];

  int _currentIndex = 0;
  int _totalCalories = 0;
  bool _added = false;

  void _addCalories(int calories) {
    if (_added) return;
    setState(() {
      _totalCalories += calories;
      _added = true;
    });
  }

  void _nextItem() {
    setState(() {
      _added = false;
      if (_currentIndex < _foodItems.length - 1) {
        _currentIndex++;
      } else {
        _showSummaryDialog();
      }
    });
  }

  void _resetTracker() {
    setState(() {
      _currentIndex = 0;
      _totalCalories = 0;
      _added = false;
    });
    Navigator.pop(context);
  }

  void _showSummaryDialog() {
    showDialog(
      context: context,
      barrierDismissible: false,
      builder: (context) => AlertDialog(
        title: const Text("Tracking Completed!"),
        content: Text("Total calories consumed: $_totalCalories kcal"),
        actions: [
          TextButton(
            onPressed: _resetTracker,
            child: const Text("Restart Tracker"),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    final food = _foodItems[_currentIndex];

    return Scaffold(
      appBar: AppBar(
        title: const Text("Calorie Tracker"),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        actions: [
          Padding(
            padding: const EdgeInsets.all(12.0),
            child: Center(
              child: Text(
                "Total: $_totalCalories kcal",
                style:
                    const TextStyle(fontWeight: FontWeight.bold, fontSize: 16),
              ),
            ),
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            Text(
              "Item ${_currentIndex + 1} of ${_foodItems.length}",
              style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w500),
            ),
            const SizedBox(height: 20),

            // Food Image
            Center(
              child: Image.network(
                food["image"],
                height: 120,
              ),
            ),

            const SizedBox(height: 20),

            // Food Name
            Text(
              food["name"],
              style: const TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 8),

            Text(
              "${food["calories"]} kcal",
              style: const TextStyle(fontSize: 18, color: Colors.grey),
            ),
            const SizedBox(height: 30),

            // Add Calories Button
            ElevatedButton.icon(
              icon: const Icon(Icons.add_circle_outline),
              onPressed: _added ? null : () => _addCalories(food["calories"]),
              label: const Text("Add to Tracker"),
            ),

            const Spacer(),

            // Next Button
            ElevatedButton(
              onPressed: _added ? _nextItem : null,
              child: Text(_currentIndex == _foodItems.length - 1
                  ? "Finish Tracking"
                  : "Next Item"),
            ),
          ],
        ),
      ),
    );
  }
}

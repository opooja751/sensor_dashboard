# sensor_dashboard
// lib/main.dart
// ignore_for_file: prefer_final_fields, curly_braces_in_flow_control_structures, deprecated_member_use

import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart' show rootBundle;

void main() {
  runApp(const SensorDashboardApp());
}

class SensorDashboardApp extends StatelessWidget {
  const SensorDashboardApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Sensor Dashboard',
      theme: ThemeData(primarySwatch: Colors.indigo),
      home: const DashboardPage(),
      debugShowCheckedModeBanner: false,
    );
  }
}

// --- Data model
class SensorReading {
  final DateTime timestamp;
  final String region;
  final double value;
  SensorReading({
    required this.timestamp,
    required this.region,
    required this.value,
  });
}

// --- Dashboard Page
class DashboardPage extends StatefulWidget {
  const DashboardPage({super.key});
  @override
  State<DashboardPage> createState() => _DashboardPageState();
}

class _DashboardPageState extends State<DashboardPage> {
  List<SensorReading> _allData = [];
  List<SensorReading> _streamedData = [];
  Timer? _timer;
  int _streamIndex = 0;
  String _selectedRegion = 'All';
  bool _isPlaying = false;

  // Insight variables
  double _rollingAvg = 0.0;
  bool _hasAnomaly = false;
  double _anomalyThreshold = 0.0;

  // Chatbot history
  List<Map<String, String>> _chatHistory = [];

  @override
  void initState() {
    super.initState();
    _loadCsv();
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  Future<void> _loadCsv() async {
    // loads CSV from assets. Expected CSV header: timestamp,region,value
    final raw = await rootBundle.loadString('assets/data/sensor_data.csv');
    final lines = raw
        .split('\n')
        .map((s) => s.trim())
        .where((s) => s.isNotEmpty)
        .toList();

    // skip header if present
    int start = 0;
    if (lines.isNotEmpty && lines[0].toLowerCase().contains('timestamp'))
      start = 1;

    final parsed = <SensorReading>[];
    for (int i = start; i < lines.length; i++) {
      final parts = lines[i].split(',');
      if (parts.length < 3) continue;
      try {
        final ts =
            DateTime.tryParse(parts[0].trim()) ??
            DateTime.now().add(Duration(seconds: i));
        final region = parts[1].trim();
        final value = double.tryParse(parts[2].trim()) ?? 0.0;
        parsed.add(SensorReading(timestamp: ts, region: region, value: value));
      } catch (e) {
        // skip malformed line
      }
    }

    setState(() {
      _allData = parsed;
      // compute a simple threshold base: mean + 2*std
      _computeStaticThreshold();
    });
  }

  void _computeStaticThreshold() {
    if (_allData.isEmpty) {
      _anomalyThreshold = double.infinity;
      return;
    }
    final values = _allData.map((e) => e.value).toList();
    final mean = values.reduce((a, b) => a + b) / values.length;
    final variance =
        values.map((v) => (v - mean) * (v - mean)).reduce((a, b) => a + b) /
        values.length;
    final std = sqrt(variance);
    _anomalyThreshold = mean + 2 * std; // simple
  }

  void _startStream({int intervalMs = 800}) {
    if (_allData.isEmpty) return;
    _isPlaying = true;
    _timer?.cancel();
    _timer = Timer.periodic(Duration(milliseconds: intervalMs), (_) {
      if (_streamIndex >= _allData.length) {
        _timer?.cancel();
        setState(() {
          _isPlaying = false;
        });
        return;
      }
      setState(() {
        final next = _allData[_streamIndex++];
        _streamedData.add(next);
        // cap history to last 200 points
        if (_streamedData.length > 200) _streamedData.removeAt(0);
        _applyInsightLogic();
      });
    });
  }

  void _pauseStream() {
    _timer?.cancel();
    setState(() {
      _isPlaying = false;
    });
  }

  void _resetStream() {
    _timer?.cancel();
    setState(() {
      _streamedData.clear();
      _streamIndex = 0;
      _rollingAvg = 0.0;
      _hasAnomaly = false;
      _isPlaying = false;
    });
  }

  // --- Basic AI Insight: rolling average + anomaly detection (hand-coded)
  void _applyInsightLogic({int windowSize = 10}) {
    // pick values filtered by selected region
    final filtered = _selectedRegion == 'All'
        ? _streamedData
        : _streamedData.where((r) => r.region == _selectedRegion).toList();

    if (filtered.isEmpty) {
      _rollingAvg = 0.0;
      _hasAnomaly = false;
      return;
    }

    // compute rolling average of last windowSize
    final recent = filtered.length <= windowSize
        ? filtered
        : filtered.sublist(filtered.length - windowSize);
    final avg =
        recent.map((e) => e.value).reduce((a, b) => a + b) / recent.length;
    _rollingAvg = avg;

    // simple anomaly rule: last value > precomputed threshold OR > avg * 1.5
    final lastValue = filtered.last.value;
    _hasAnomaly = lastValue > _anomalyThreshold || lastValue > avg * 1.5;
  }

  List<String> get _regions {
    final set = <String>{'All'};
    for (var r in _allData) set.add(r.region);
    return set.toList();
  }

  List<SensorReading> get _filteredStream {
    return _selectedRegion == 'All'
        ? List.from(_streamedData)
        : _streamedData.where((e) => e.region == _selectedRegion).toList();
  }

  // Chatbot logic (rule-based)
  void _handleChatQuery(String query) {
    final q = query.toLowerCase();
    String resp =
        "Sorry, I don't know that. Try: 'What was the peak reading?', 'Were there any anomalies?', 'What is the current average?'";
    if (q.contains('peak')) {
      final data = _filteredStream;
      if (data.isEmpty)
        resp = "No data yet.";
      else {
        final peak = data.reduce((a, b) => a.value > b.value ? a : b);
        resp =
            "Peak reading: ${peak.value.toStringAsFixed(2)} at ${peak.timestamp.toIso8601String()} (region ${peak.region})";
      }
    } else if (q.contains('anomal') || q.contains('any anomalies')) {
      if (_filteredStream.isEmpty)
        resp = "No data yet.";
      else {
        // a simple detection: check any data point > threshold
        final anomalies = _filteredStream
            .where((d) => d.value > _anomalyThreshold)
            .toList();
        if (anomalies.isEmpty)
          resp = "No anomalies detected so far for the selected region.";
        else {
          resp =
              "Detected ${anomalies.length} anomalies. Example: value ${anomalies.last.value.toStringAsFixed(2)} at ${anomalies.last.timestamp.toIso8601String()}";
        }
      }
    } else if (q.contains('average') || q.contains('current average')) {
      if (_filteredStream.isEmpty)
        resp = "No data yet.";
      else {
        final avg =
            _filteredStream.map((e) => e.value).reduce((a, b) => a + b) /
            _filteredStream.length;
        resp =
            "Current average (selected region): ${avg.toStringAsFixed(2)} (based on ${_filteredStream.length} points)";
      }
    }
    setState(() {
      _chatHistory.add({'q': query, 'a': resp});
    });
  }

  // UI builders
  @override
  Widget build(BuildContext context) {
    final filtered = _filteredStream;
    final last = filtered.isNotEmpty ? filtered.last : null;
    return Scaffold(
      appBar: AppBar(title: const Text('Sensor Dashboard (Simple)')),
      body: Padding(
        padding: const EdgeInsets.all(10.0),
        child: Column(
          children: [
            // Controls: play / pause / reset & region dropdown
            Row(
              children: [
                ElevatedButton.icon(
                  icon: Icon(_isPlaying ? Icons.pause : Icons.play_arrow),
                  label: Text(_isPlaying ? 'Pause' : 'Play'),
                  onPressed: () {
                    if (_isPlaying)
                      _pauseStream();
                    else
                      _startStream();
                  },
                ),
                const SizedBox(width: 8),
                OutlinedButton.icon(
                  icon: const Icon(Icons.replay),
                  label: const Text('Reset'),
                  onPressed: _resetStream,
                ),
                const SizedBox(width: 12),
                const Text('Region:'),
                const SizedBox(width: 8),
                DropdownButton<String>(
                  value: _selectedRegion,
                  items: _regions
                      .map((r) => DropdownMenuItem(value: r, child: Text(r)))
                      .toList(),
                  onChanged: (v) {
                    if (v == null) return;
                    setState(() {
                      _selectedRegion = v;
                      _applyInsightLogic();
                    });
                  },
                ),
                const SizedBox(width: 12),
                const Text('Rolling Avg:'),
                const SizedBox(width: 6),
                Text(
                  _rollingAvg.toStringAsFixed(2),
                  style: const TextStyle(fontWeight: FontWeight.bold),
                ),
                const Spacer(),
                _hasAnomaly
                    ? const Icon(Icons.warning, color: Colors.red)
                    : const Icon(Icons.check, color: Colors.green),
              ],
            ),
            const SizedBox(height: 12),

            // Main dashboard grid
            Expanded(
              child: Row(
                children: [
                  // Left: chart
                  Expanded(
                    flex: 3,
                    child: Card(
                      elevation: 3,
                      child: Padding(
                        padding: const EdgeInsets.all(8.0),
                        child: Column(
                          children: [
                            Row(
                              children: [
                                const Text(
                                  'Live chart',
                                  style: TextStyle(
                                    fontSize: 16,
                                    fontWeight: FontWeight.bold,
                                  ),
                                ),
                                const Spacer(),
                                Text('Points: ${filtered.length}'),
                              ],
                            ),
                            const SizedBox(height: 8),
                            Expanded(
                              child: Container(
                                padding: const EdgeInsets.all(6),
                                child: CustomPaint(
                                  painter: LineChartPainter(
                                    filtered.map((e) => e.value).toList(),
                                  ),
                                  child: Container(),
                                ),
                              ),
                            ),
                            const SizedBox(height: 8),
                            // numeric history (compact)
                            SizedBox(
                              height: 60,
                              child: ListView(
                                scrollDirection: Axis.horizontal,
                                children: filtered.reversed
                                    .take(12)
                                    .map(
                                      (e) => Container(
                                        width: 100,
                                        margin: const EdgeInsets.symmetric(
                                          horizontal: 4,
                                        ),
                                        padding: const EdgeInsets.all(6),
                                        decoration: BoxDecoration(
                                          borderRadius: BorderRadius.circular(
                                            6,
                                          ),
                                          color: e.value > _anomalyThreshold
                                              ? Colors.red.shade100
                                              : Colors.grey.shade100,
                                        ),
                                        child: Column(
                                          crossAxisAlignment:
                                              CrossAxisAlignment.start,
                                          children: [
                                            Text(
                                              e.value.toStringAsFixed(2),
                                              style: const TextStyle(
                                                fontWeight: FontWeight.bold,
                                              ),
                                            ),
                                            Text(
                                              '${e.timestamp.hour}:${e.timestamp.minute}:${e.timestamp.second}',
                                              style: const TextStyle(
                                                fontSize: 11,
                                              ),
                                            ),
                                            Text(
                                              e.region,
                                              style: const TextStyle(
                                                fontSize: 11,
                                              ),
                                            ),
                                          ],
                                        ),
                                      ),
                                    )
                                    .toList(),
                              ),
                            ),
                          ],
                        ),
                      ),
                    ),
                  ),

                  const SizedBox(width: 10),
                  // Right: current reading, insights, and chatbot
                  Expanded(
                    flex: 2,
                    child: Column(
                      children: [
                        Card(
                          elevation: 3,
                          child: Padding(
                            padding: const EdgeInsets.all(10.0),
                            child: Column(
                              children: [
                                const Text(
                                  'Current Reading',
                                  style: TextStyle(fontWeight: FontWeight.bold),
                                ),
                                const SizedBox(height: 8),
                                last == null
                                    ? const Text('No data yet.')
                                    : Column(
                                        children: [
                                          Text(
                                            last.value.toStringAsFixed(2),
                                            style: const TextStyle(
                                              fontSize: 28,
                                              fontWeight: FontWeight.bold,
                                            ),
                                          ),
                                          Text(
                                            'At ${last.timestamp.toIso8601String()}',
                                            style: const TextStyle(
                                              fontSize: 12,
                                            ),
                                          ),
                                          Text(
                                            'Region: ${last.region}',
                                            style: const TextStyle(
                                              fontSize: 12,
                                            ),
                                          ),
                                        ],
                                      ),
                                const SizedBox(height: 10),
                                const Divider(),
                                Row(
                                  children: [
                                    const Text(
                                      'Anomaly threshold',
                                      style: TextStyle(fontSize: 12),
                                    ),
                                    const Spacer(),
                                    Text(
                                      _anomalyThreshold.isFinite
                                          ? _anomalyThreshold.toStringAsFixed(2)
                                          : '—',
                                    ),
                                  ],
                                ),
                                const SizedBox(height: 6),
                                Row(
                                  children: [
                                    const Text(
                                      'Rolling avg (last N):',
                                      style: TextStyle(fontSize: 12),
                                    ),
                                    const Spacer(),
                                    Text(_rollingAvg.toStringAsFixed(2)),
                                  ],
                                ),
                                const SizedBox(height: 6),
                                if (_hasAnomaly)
                                  Container(
                                    padding: const EdgeInsets.all(8),
                                    decoration: BoxDecoration(
                                      color: Colors.red.shade100,
                                      borderRadius: BorderRadius.circular(6),
                                    ),
                                    child: Row(
                                      children: const [
                                        Icon(Icons.warning, color: Colors.red),
                                        SizedBox(width: 8),
                                        Expanded(
                                          child: Text(
                                            'Anomaly detected! Latest point is unusually high.',
                                          ),
                                        ),
                                      ],
                                    ),
                                  )
                                else
                                  Container(
                                    padding: const EdgeInsets.all(8),
                                    decoration: BoxDecoration(
                                      color: Colors.green.shade50,
                                      borderRadius: BorderRadius.circular(6),
                                    ),
                                    child: Row(
                                      children: const [
                                        Icon(
                                          Icons.check_circle,
                                          color: Colors.green,
                                        ),
                                        SizedBox(width: 8),
                                        Expanded(
                                          child: Text(
                                            'No anomaly detected (so far).',
                                          ),
                                        ),
                                      ],
                                    ),
                                  ),
                              ],
                            ),
                          ),
                        ),
                        const SizedBox(height: 10),

                        // Chatbot card
                        Expanded(
                          child: Card(
                            elevation: 3,
                            child: Padding(
                              padding: const EdgeInsets.all(8.0),
                              child: Column(
                                children: [
                                  const Text(
                                    'Rule-based Chatbot',
                                    style: TextStyle(
                                      fontWeight: FontWeight.bold,
                                    ),
                                  ),
                                  const SizedBox(height: 8),
                                  Expanded(
                                    child: ListView(
                                      children: _chatHistory
                                          .map(
                                            (m) => Column(
                                              crossAxisAlignment:
                                                  CrossAxisAlignment.stretch,
                                              children: [
                                                Align(
                                                  alignment:
                                                      Alignment.centerLeft,
                                                  child: Container(
                                                    padding:
                                                        const EdgeInsets.all(8),
                                                    margin:
                                                        const EdgeInsets.symmetric(
                                                          vertical: 6,
                                                        ),
                                                    decoration: BoxDecoration(
                                                      color:
                                                          Colors.grey.shade200,
                                                      borderRadius:
                                                          BorderRadius.circular(
                                                            6,
                                                          ),
                                                    ),
                                                    child: Text(m['q'] ?? ''),
                                                  ),
                                                ),
                                                Align(
                                                  alignment:
                                                      Alignment.centerRight,
                                                  child: Container(
                                                    padding:
                                                        const EdgeInsets.all(8),
                                                    margin:
                                                        const EdgeInsets.only(
                                                          bottom: 6,
                                                        ),
                                                    decoration: BoxDecoration(
                                                      color:
                                                          Colors.indigo.shade50,
                                                      borderRadius:
                                                          BorderRadius.circular(
                                                            6,
                                                          ),
                                                    ),
                                                    child: Text(m['a'] ?? ''),
                                                  ),
                                                ),
                                              ],
                                            ),
                                          )
                                          .toList(),
                                    ),
                                  ),
                                  const SizedBox(height: 8),
                                  Row(
                                    children: [
                                      ElevatedButton(
                                        onPressed: () => _handleChatQuery(
                                          'What was the peak reading?',
                                        ),
                                        child: const Text(
                                          'What was the peak reading?',
                                        ),
                                      ),
                                      const SizedBox(width: 6),
                                      ElevatedButton(
                                        onPressed: () => _handleChatQuery(
                                          'Were there any anomalies?',
                                        ),
                                        child: const Text(
                                          'Were there any anomalies?',
                                        ),
                                      ),
                                    ],
                                  ),
                                  const SizedBox(height: 6),
                                  Row(
                                    children: [
                                      ElevatedButton(
                                        onPressed: () => _handleChatQuery(
                                          'What is the current average?',
                                        ),
                                        child: const Text(
                                          'What is the current average?',
                                        ),
                                      ),
                                      const SizedBox(width: 6),
                                      Expanded(
                                        child: TextField(
                                          decoration: const InputDecoration(
                                            hintText:
                                                'Type custom query (peak / anomalies / average)',
                                          ),
                                          onSubmitted: (t) {
                                            _handleChatQuery(t);
                                          },
                                        ),
                                      ),
                                    ],
                                  ),
                                ],
                              ),
                            ),
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// --- Custom painter for a simple line chart
class LineChartPainter extends CustomPainter {
  final List<double> values;
  LineChartPainter(this.values);

  @override
  void paint(Canvas canvas, Size size) {
    final paintLine = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = 2.0
      ..color = Colors.indigo;

    final paintGrid = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = 0.5
      ..color = Colors.grey.withOpacity(0.3);

    // draw simple grid
    final hLines = 4;
    for (int i = 0; i <= hLines; i++) {
      final y = size.height * (i / hLines);
      canvas.drawLine(Offset(0, y), Offset(size.width, y), paintGrid);
    }

    if (values.isEmpty) return;

    final maxV = values.reduce(max);
    final minV = values.reduce(min);

    final span = (maxV - minV) == 0 ? 1.0 : (maxV - minV);
    final step = size.width / (values.length - 1).clamp(1, double.infinity);

    final path = Path();
    for (int i = 0; i < values.length; i++) {
      final x = step * i;
      final normalized = (values[i] - minV) / span;
      final y = size.height - normalized * size.height;
      if (i == 0)
        path.moveTo(x, y);
      else
        path.lineTo(x, y);
    }
    canvas.drawPath(path, paintLine);

    // draw dots
    final dotPaint = Paint()
      ..style = PaintingStyle.fill
      ..color = Colors.indigo;
    for (int i = 0; i < values.length; i++) {
      final x = step * i;
      final normalized = (values[i] - minV) / span;
      final y = size.height - normalized * size.height;
      canvas.drawCircle(Offset(x, y), 2.5, dotPaint);
    }
  }

  @override
  bool shouldRepaint(covariant LineChartPainter oldDelegate) =>
      oldDelegate.values != values;
}

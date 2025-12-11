# FJS
School academic 
import 'package:flutter/material.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'student.dart';
import 'package:path_provider/path_provider.dart';
import 'package:pdf/widgets.dart' as pw;
import 'package:printing/printing.dart';
import 'dart:io';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Hive.initFlutter();
  Hive.registerAdapter(StudentAdapter());
  await Hive.openBox<Student>('studentsBox');
  runApp(FortressApp());
}

class FortressApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Fortress School App',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: StudentListPage(),
    );
  }
}

Map<String, int> feeStructure = {
  'PP2': 4500,
  'Grade 1': 5500,
  'Grade 2': 5500,
  'Grade 3': 5500,
  'Grade 4': 6500,
  'Grade 5': 6500,
  'Grade 6': 6500,
  'Grade 7': 7500,
  'Grade 8': 7500,
  'Grade 9': 7500,
};

class StudentListPage extends StatefulWidget {
  @override
  _StudentListPageState createState() => _StudentListPageState();
}

class _StudentListPageState extends State<StudentListPage> {
  final _formKey = GlobalKey<FormState>();
  String? fullName;
  String? parentName;
  String? grade;
  String searchQuery = '';

  Box<Student> get studentsBox => Hive.box<Student>('studentsBox');

  void addStudent() {
    if (_formKey.currentState!.validate()) {
      _formKey.currentState!.save();
      int fee = feeStructure[grade!]!;
      studentsBox.add(Student(
        fullName: fullName!,
        parentName: parentName!,
        grade: grade!,
        fee: fee,
      ));
      _formKey.currentState!.reset();
      fullName = null;
      parentName = null;
      grade = null;
      Navigator.pop(context);
    }
  }

  void _showAddStudentDialog() {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('Add Student'),
        content: Form(
          key: _formKey,
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              TextFormField(
                decoration: InputDecoration(labelText: 'Full Name'),
                validator: (value) => value!.isEmpty ? 'Enter name' : null,
                onSaved: (value) => fullName = value,
              ),
              TextFormField(
                decoration: InputDecoration(labelText: 'Parent Name'),
                validator: (value) => value!.isEmpty ? 'Enter parent name' : null,
                onSaved: (value) => parentName = value,
              ),
              DropdownButtonFormField<String>(
                decoration: InputDecoration(labelText: 'Grade'),
                items: feeStructure.keys
                    .map((grade) => DropdownMenuItem(value: grade, child: Text(grade)))
                    .toList(),
                onChanged: (value) => grade = value,
                validator: (value) => value == null ? 'Select grade' : null,
              ),
            ],
          ),
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: Text('Cancel')),
          ElevatedButton(onPressed: addStudent, child: Text('Add')),
        ],
      ),
    );
  }

  void recordPayment(Student student) {
    int? amountPaid;
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('Record Payment for ${student.fullName}'),
        content: TextFormField(
          keyboardType: TextInputType.number,
          decoration: InputDecoration(labelText: 'Amount Paid'),
          onChanged: (value) => amountPaid = int.tryParse(value),
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: Text('Cancel')),
          ElevatedButton(
            onPressed: () {
              if (amountPaid != null && amountPaid! <= student.balance) {
                student.paid += amountPaid!;
                student.save();
                Navigator.pop(context);
              } else {
                ScaffoldMessenger.of(context).showSnackBar(
                  SnackBar(content: Text('Invalid amount')),
                );
              }
            },
            child: Text('Save'),
          )
        ],
      ),
    );
  }

  void editStudent(Student student) {
    fullName = student.fullName;
    parentName = student.parentName;
    grade = student.grade;

    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('Edit Student'),
        content: Form(
          key: _formKey,
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              TextFormField(
                initialValue: fullName,
                decoration: InputDecoration(labelText: 'Full Name'),
                validator: (value) => value!.isEmpty ? 'Enter name' : null,
                onSaved: (value) => fullName = value,
              ),
              TextFormField(
                initialValue: parentName,
                decoration: InputDecoration(labelText: 'Parent Name'),
                validator: (value) => value!.isEmpty ? 'Enter parent name' : null,
                onSaved: (value) => parentName = value,
              ),
              DropdownButtonFormField<String>(
                value: grade,
                decoration: InputDecoration(labelText: 'Grade'),
                items: feeStructure.keys
                    .map((g) => DropdownMenuItem(value: g, child: Text(g)))
                    .toList(),
                onChanged: (value) => grade = value,
                validator: (value) => value == null ? 'Select grade' : null,
              ),
            ],
          ),
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: Text('Cancel')),
          ElevatedButton(
            onPressed: () {
              if (_formKey.currentState!.validate()) {
                _formKey.currentState!.save();
                student.fullName = fullName!;
                student.parentName = parentName!;
                student.grade = grade!;
                student.fee = feeStructure[grade!]!;
                student.save();
                _formKey.currentState!.reset();
                Navigator.pop(context);
              }
            },
            child: Text('Save'),
          ),
        ],
      ),
    );
  }

  void deleteStudent(Student student) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('Delete ${student.fullName}?'),
        content: Text('Are you sure you want to remove this student?'),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: Text('Cancel')),
          ElevatedButton(
            onPressed: () {
              student.delete();
              Navigator.pop(context);
            },
            child: Text('Delete'),
          ),
        ],
      ),
    );
  }

  void exportCSV() async {
    List<List<String>> rows = [
      ['Name', 'Parent', 'Grade', 'Fee', 'Paid', 'Balance']
    ];
    for (var s in studentsBox.values) {
      rows.add([s.fullName, s.parentName, s.grade, s.fee.toString(), s.paid.toString(), s.balance.toString()]);
    }
    String csv = rows.map((e) => e.join(',')).join('\n');
    final dir = await getApplicationDocumentsDirectory();
    final file = File('${dir.path}/students_report.csv');
    await file.writeAsString(csv);
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('CSV Exported to ${file.path}')));
  }

  void exportPDF() async {
    final pdf = pw.Document();
    pdf.addPage(
      pw.Page(
        pageFormat: PdfPageFormat.a4,
        build: (pw.Context context) {
          return pw.Column(
            children: [
              pw.Text('Fortress School Student Report', style: pw.TextStyle(fontSize: 24)),
              pw.SizedBox(height: 20),
              pw.Table.fromTextArray(
                context: context,
                headers: ['Name', 'Parent', 'Grade', 'Fee', 'Paid', 'Balance'],
                data: studentsBox.values.map((s) => [s.fullName, s.parentName, s.grade, s.fee, s.paid, s.balance]).toList(),
              ),
            ],
          );
        },
      ),
    );
    await Printing.layoutPdf(onLayout: (format) => pdf.save());
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: TextField(
          decoration: InputDecoration(hintText: 'Search students...', border: InputBorder.none),
          onChanged: (value) => setState(() => searchQuery = value),
        ),
        actions: [
          IconButton(icon: Icon(Icons.picture_as_pdf), onPressed: exportPDF),
          IconButton(icon: Icon(Icons.download), onPressed: exportCSV),
        ],
      ),
      body: ValueListenableBuilder(
        valueListenable: studentsBox.listenable(),
        builder: (context, Box<Student> box, _) {
          final filteredStudents = box.values.where((s) =>
              s.fullName.toLowerCase().contains(searchQuery.toLowerCase()) ||
              s.grade.toLowerCase().contains(searchQuery.toLowerCase())
          ).toList();

          return ListView.builder(
            itemCount: filteredStudents.length,
            itemBuilder: (context, index) {
              final s = filteredStudents[index];
              return ListTile(
                title: Text(s.fullName),
                subtitle: Text('${s.grade} - Fee: ${s.fee} Paid: ${s.paid} Balance: ${s.balance}'),
                trailing: Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    IconButton(icon: Icon(Icons.payment), onPressed: () => recordPayment(s)),
                    IconButton(icon: Icon(Icons.edit), onPressed: () => editStudent(s)),
                    IconButton(icon: Icon(Icons.delete), onPressed: () => deleteStudent(s)),
                  ],
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _showAddStudentDialog,
        child: Icon(Icons.add),
      ),
    );
  }
}

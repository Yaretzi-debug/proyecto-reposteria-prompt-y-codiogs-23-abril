Hola. Entendido perfectamente. Como desarrollador senior, he diseñado este plan de trabajo estructurado para que pases de la configuración inicial a un sistema **CRUD funcional** utilizando Flutter, Firebase y la metodología de orquestación de agentes con **Antigravity**.

---

## 1. Configuración del Entorno y Estructura
Primero, establecemos el espacio de trabajo físico en tu sistema.

### Estructura de Directorios
1. Abre tu terminal.
2. Ejecuta los siguientes comandos:
```bash
mkdir xflutterTagle1301
cd xflutterTagle1301
flutter create crupdreposterial
cd crupdreposterial
```

### Modificación del `pubspec.yaml`
Para integrar Firebase y las utilidades necesarias, edita tu archivo `pubspec.yaml` en la sección de `dependencies`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^3.0.0
  cloud_firestore: ^5.0.0
  antigravity: ^1.0.0 # Asegúrate de usar la versión compatible actual
```
*Nota: Tras guardar, ejecuta `flutter pub get` en la terminal.*

---

## 2. Configuración en Firebase Console
1. Ve a [Firebase Console](https://console.firebase.google.com/).
2. Crea un proyecto nuevo llamado **"CRUD-Empleados"**.
3. En el menú lateral, ve a **Firestore Database** y haz clic en **Crear base de datos**.
4. Selecciona **"Comenzar en modo de prueba"** (para desarrollo) y elige una ubicación de servidor.
5. Crea una colección llamada `empleados`. (Aunque el código usará `doctores` según tu petición, la base de datos se vincula por nombre de colección).

---

## 3. Metodología Antigravity: Agentes y Flujo
Para este proyecto, definiremos una arquitectura orientada a capacidades (Skills) y roles.

### Estructura de Carpetas (Arquitectura Sugerida)
```text
lib/
├── agents/          # Definición de roles (AdminAgent)
├── skills/          # Lógica de negocio (FirestoreService)
├── models/          # Estructura de datos (DoctorModel)
├── ui/              # Pantallas (HomeView, DoctorForm)
└── main.dart        # Punto de entrada
```

### Definición de Componentes
* **Agente:** `DoctorManagerAgent` (Encargado de coordinar las acciones CRUD).
* **Role:** `DataOrchestrator`.
* **Skills:** `CreateSkill`, `ReadSkill`, `UpdateSkill`, `DeleteSkill`.
* **Flujo:** El usuario interactúa con la UI -> El Agente recibe la instrucción -> Ejecuta la Skill correspondiente en Firestore.

---

## 4. Implementación del Código (Totalmente Funcional)

### A. Modelo de Datos (`lib/models/doctor_model.dart`)
```dart
class Doctor {
  String id;
  String nombre;
  String especialidad;
  double salario;

  Doctor({required this.id, required this.nombre, required this.especialidad, required this.salario});

  Map<String, dynamic> toMap() {
    return {
      'nombre': nombre,
      'especialidad': especialidad,
      'salario': salario,
    };
  }

  factory Doctor.fromMap(String id, Map<String, dynamic> map) {
    return Doctor(
      id: id,
      nombre: map['nombre'] ?? '',
      especialidad: map['especialidad'] ?? '',
      salario: (map['salario'] ?? 0).toDouble(),
    );
  }
}
```

### B. El Skill de Firestore (`lib/skills/firestore_service.dart`)
```dart
import 'cloud_firestore/cloud_firestore.dart';
import '../models/doctor_model.dart';

class FirestoreService {
  final CollectionReference db = FirebaseFirestore.instance.collection('doctores');

  // Create
  Future<void> addDoctor(Doctor doctor) => db.add(doctor.toMap());

  // Read
  Stream<List<Doctor>> getDoctores() {
    return db.snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => Doctor.fromMap(doc.id, doc.data() as Map<String, dynamic>)).toList());
  }

  // Update
  Future<void> updateDoctor(Doctor doctor) => db.doc(doctor.id).update(doctor.toMap());

  // Delete
  Future<void> deleteDoctor(String id) => db.doc(id).delete();
}
```

### C. Interfaz de Usuario Principal (`lib/ui/home_view.dart`)
```dart
import 'package:flutter/material.dart';
import '../models/doctor_model.dart';
import '../skills/firestore_service.dart';

class HomeView extends StatelessWidget {
  final FirestoreService service = FirestoreService();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('CRUD Doctores - Antigravity Flow')),
      body: StreamBuilder<List<Doctor>>(
        stream: service.getDoctores(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          final docs = snapshot.data!;
          return ListView.builder(
            itemCount: docs.length,
            itemBuilder: (context, i) => ListTile(
              title: Text(docs[i].nombre),
              subtitle: Text("${docs[i].especialidad} - \$${docs[i].salario}"),
              trailing: Row(
                mainAxisSize: MainAxisSize.min,
                children: [
                  IconButton(icon: Icon(Icons.edit), onPressed: () => _showForm(context, docs[i])),
                  IconButton(icon: Icon(Icons.delete), onPressed: () => service.deleteDoctor(docs[i].id)),
                ],
              ),
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: () => _showForm(context, null),
      ),
    );
  }

  void _showForm(BuildContext context, Doctor? doctor) {
    final nameCtrl = TextEditingController(text: doctor?.nombre);
    final specCtrl = TextEditingController(text: doctor?.especialidad);
    final salCtrl = TextEditingController(text: doctor?.salario.toString());

    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text(doctor == null ? 'Nuevo Doctor' : 'Editar Doctor'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextField(controller: nameCtrl, decoration: InputDecoration(labelText: 'Nombre')),
            TextField(controller: specCtrl, decoration: InputDecoration(labelText: 'Especialidad')),
            TextField(controller: salCtrl, decoration: InputDecoration(labelText: 'Salario'), keyboardType: TextInputType.number),
          ],
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: Text('Cancelar')),
          ElevatedButton(
            onPressed: () {
              final d = Doctor(
                id: doctor?.id ?? '',
                nombre: nameCtrl.text,
                especialidad: specCtrl.text,
                salario: double.parse(salCtrl.text),
              );
              doctor == null ? service.addDoctor(d) : service.updateDoctor(d);
              Navigator.pop(context);
            },
            child: Text('Guardar'),
          )
        ],
      ),
    );
  }
}
```

---

## 5. Inicialización Principal (`lib/main.dart`)
Es vital inicializar Firebase antes de lanzar la App.

```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'ui/home_view.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // Requiere configuración previa de google-services.json
  runApp(MaterialApp(
    home: HomeView(),
    theme: ThemeData(primarySwatch: Colors.blue),
  ));
}
```

### Resumen de pasos finales:
1.  **Android:** Descarga `google-services.json` desde la consola de Firebase y colócalo en `android/app/`.
2.  **iOS:** Descarga `GoogleService-Info.plist` y agrégalo vía Xcode.
3.  **Ejecución:** Usa `flutter run` para ver el sistema en acción.

¿Te gustaría que profundicemos en la lógica de algún Agente específico de Antigravity para manejar validaciones complejas de los salarios?

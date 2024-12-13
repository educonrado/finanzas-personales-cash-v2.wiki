## Introducción
Este documento describe la arquitectura del sistema para la aplicación de finanzas personales, destacando el uso de Firebase como la tecnología backend seleccionada y GitHub Pages para el alojamiento del frontend con Vue.js. Se incluyen las razones de esta elección, la estructura de los componentes y las configuraciones necesarias para su implementación.

## Decisión de Arquitectura

### Firebase vs Supabase
Basándonos en el análisis comparativo entre Firebase y Supabase, se ha decidido utilizar Firebase por las siguientes razones:
- **Base de Datos NoSQL**: Firebase Firestore se adapta mejor a las necesidades de una base de datos flexible y escalable.
- **Métodos de Autenticación**: Firebase Authentication ofrece métodos de autenticación variados y maduros, incluyendo Google, Facebook, Twitter, y más.
- **Escalabilidad**: Ambos servicios ofrecen un plan gratuito generoso y la capacidad de escalar a medida que la aplicación crece.
- **Capacidad de Almacenamiento Gratuito**: Ambos comparten la misma capacidad de almacenamiento gratuito.

## Componentes del Sistema
1. **Frontend**:
   - **Alojamiento**: GitHub Pages
   - **Framework**: Vue.js

2. **Backend**:
   - **Autenticación**: Firebase Authentication
   - **Base de Datos**: Firestore
   - **Hosting**: Firebase Hosting (solo para backend si es necesario)
   - **Funciones en la Nube**: Firebase Cloud Functions

## Configuración de Firebase
### Autenticación
```javascript
import firebase from 'firebase/app';
import 'firebase/auth';

const firebaseConfig = {
  apiKey: "TU_API_KEY",
  authDomain: "TU_DOMINIO",
  projectId: "TU_ID_PROYECTO",
  storageBucket: "TU_STORAGE_BUCKET",
  messagingSenderId: "TU_MESSAGING_SENDER_ID",
  appId: "TU_APP_ID"
};

firebase.initializeApp(firebaseConfig);

const provider = new firebase.auth.GoogleAuthProvider();
firebase.auth().signInWithPopup(provider)
  .then((result) => {
    console.log(result.user);
  })
  .catch((error) => {
    console.error(error);
  }); 
```
### Base de datos
```javascript
import firebase from 'firebase/app';
import 'firebase/firestore';

const db = firebase.firestore();

const userId = firebase.auth().currentUser.uid;

db.collection('usuarios').doc(userId).set({
  nombre: "Juan",
  email: "juan@example.com",
  transacciones: []
});
```

### Diagrama de Arquitectura
```plaintext
|-- Frontend (GitHub Pages)
|   |-- Vue.js
|
|-- Backend (Firebase)
|   |-- Firebase Authentication
|   |-- Firestore Database
|   |-- Firebase Hosting (opcional para backend)
|   |-- Firebase Cloud Functions (opcional)
```


### Reglas de Seguridad
```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    match /usuarios/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Escalabilidad y Costos

**Plan Gratuito**: Firebase ofrece un plan gratuito generoso que cubre las necesidades iniciales del proyecto.

**Monetización**: A medida que los usuarios aumenten, se puede implementar un modelo de suscripción para cubrir los costos adicionales de almacenamiento y uso de recursos.

**Alertas de Costos**: Configurar alertas en Firebase para monitorear el uso y los costos.


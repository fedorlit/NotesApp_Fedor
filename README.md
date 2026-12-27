<h1 align="center">Notes App</h1>

<p align="center">Aplicación de notas minimalista para Android, con almacenamiento local en Room.</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Room" src="https://img.shields.io/badge/Room-4479A1?style=for-the-badge&logo=sqlite&logoColor=white">
  <img alt="MVVM" src="https://img.shields.io/badge/MVVM-FF6F00?style=for-the-badge&logoColor=white">
</p>

## Demo

<div align="center">

https://github.com/user-attachments/assets/bb434adc-655e-4a12-9522-4e832083ea6d

</div>

| Lista de notas | Nueva nota |
| :---: | :---: |
| <img src="NotesScreen.jpeg" width="260" alt="Lista de notas"> | <img src="AddNoteScreen.jpeg" width="260" alt="Pantalla para añadir una nota"> |

## Funciones

- Crear y eliminar notas con título y descripción.
- Ordenar por fecha o por título con un toque.
- Las notas se guardan en el dispositivo, sin conexión.

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Interfaz | Jetpack Compose |
| Persistencia | Room |
| Estado | `StateFlow` y Kotlin Flow |
| Arquitectura | MVVM con eventos de interfaz (`NotesEvent`) |
| Navegación | Navigation Compose |

## Estructura

```
data/          Note (entidad), NoteDao y NotesDatabase
presentation/  pantallas, NotesViewModel, estado y eventos
```

## Cómo ejecutarlo

```bash
git clone https://github.com/fedorlit/NotesApp_Fedor.git
```

Ábrelo en Android Studio, espera a la sincronización de Gradle y ejecuta `app`. Requiere Android 7.0 (API 24) o superior.

## Autor

**Fedor Litvinov** · [GitHub](https://github.com/fedorlit) · [Portfolio](https://fedorlitvinov.com)

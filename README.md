# Sastrería Casa Daniel: app Android

Aplicación Android para administrar los clientes y las prendas de una sastrería. Los datos se guardan en el teléfono con SQLite.

## Funcionalidades

- **Clientes:** registrar, consultar, editar y eliminar (cédula, nombre, apellido, teléfono, dirección y correo).
- **Prendas:** registrar las prendas de cada cliente con tipo, color, marca, cantidad, fecha de ingreso y fecha de entrega.
- Ver las prendas de un cliente.

## Tecnologías

Java · Android SDK 28 (mínimo Android 4.0.3, API 15) · SQLite · Android Support Library · Gradle

## Estructura

```
app/src/main/java/com/example/misastreria/
├── MainActivity … Main6Activity   Pantallas de la app
├── AdminSQLiteOpenHelper.java      Creación y acceso a la base de datos
└── entidades/                      Modelos Cliente y Prenda
```

## Cómo ejecutarlo

1. Abre el proyecto en Android Studio.
2. Espera a que Gradle sincronice las dependencias.
3. Ejecútalo en un emulador o en un teléfono con depuración USB.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)

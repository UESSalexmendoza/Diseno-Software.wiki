# 🔄 Diagrama de Actividades – Solicitud de Intercambio

Este documento representa el **flujo de actividades** que realiza un estudiante dentro de la plataforma **Trueque de Libros entre Estudiantes** para llevar a cabo una solicitud de intercambio, desde el inicio de sesión hasta la recepción de una respuesta por parte del propietario del libro.

---

## 🎯 Objetivo

Modelar el flujo principal del proceso de intercambio de libros, identificando las acciones del estudiante solicitante, el propietario del libro y el sistema.

---

## 👥 Actores Involucrados

- Estudiante solicitante  
- Estudiante propietario del libro  
- Sistema (procesamiento y notificaciones)

---

## 🧩 Flujo General de Actividades

```text
Inicio
 ↓
[Estudiante inicia sesión]
 ↓
[Busca y visualiza libro disponible]
 ↓
[Selecciona "Solicitar Intercambio"]
 ↓
[Ingresa mensaje y datos de devolución]
 ↓
[Sistema valida y guarda la solicitud en estado pendiente]
 ↓
[Propietario inicia sesión y visualiza solicitudes]
 ↓
[Selecciona solicitud pendiente]
 ↓
┌──────────────────────┐
│ ¿Aceptar o rechazar? │
└────┬──────────┬──────┘
     ↓          ↓
 [Aceptar]  [Rechazar]
     ↓          ↓
[Sistema actualiza estado de solicitud]
     ↓
[Sistema notifica al solicitante]
     ↓
[Estudiante revisa respuesta]
 ↓
Fin

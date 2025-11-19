# QR Attendance System

Sistema de asistencia escolar basado en códigos QR dinámicos, diseñado para registrar entradas por aula tanto de estudiantes como de docentes para ser visto y controlados por los administradores

## 🎯 Objetivo

Automatizar el registro de asistencia en la Universidad Nacional de las Ciencas Dr "Humberto Fernandez Moran" mediante escaneo de QR, con control por parte de docentes y visualización por administradores.

## 🧱 Componentes

- **Generador de QR dinámico**: cambia cada 10 segundos por aula.
- **Página de escaneo**: estudiantes se autentican y registran asistencia.
- **Perfil docente**: valida sesiones y supervisa registros.
- **Backend**: API REST para validar, registrar y consultar asistencia.
- **Panel administrativo**: visualiza listas por aula y exporta reportes.

## 🛠️ Tecnologías

- Python (Flask, qrcode, Pillow)
- HTML/CSS/JS o React
- SQLite / PostgreSQL
- Streamlit / Django Admin

## 📦 Estructura del proyecto
 
qr-attendance-system/
README.md/
requirements.txt/
docs/
    architecture.md/
backend/
frontend/
qr_generator/
database/

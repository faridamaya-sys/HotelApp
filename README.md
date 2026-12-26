# HotelApp - Sistema de Hospedaje de Hotel

Proyecto de Programación Avanzada (ACA) - Equipo de 3 integrantes.

## Descripción
Aplicación de escritorio en C# (Windows Forms) para gestionar habitaciones, clientes, reservas y reportes de ocupación de un hotel, con autenticación por roles y base de datos SQL Server.

## Tecnologías
- C# / Windows Forms
- SQL Server (LocalDB)
- ADO.NET (consultas parametrizadas)

## Base de datos
Nombre: `hotel_db`

Script de creación: `Database/01_CrearBD.sql`

## Credenciales de prueba
- Administrador: `admin` / `admin123`
- Recepcionista: `recepcion` / `recepcion123`

## Estructura
- `Database/` scripts SQL
-  acceso a datos
-  lógica
- Interfaz
- `Reportes/` generación automática de reportes

## Reglas de trabajo
- Rama principal: `main`
- Ramas: `rama-ui`, `rama-bd`, `rama-seguridad`
- Antes de programar: `git pull origin main`
- Integrar por Pull Request.
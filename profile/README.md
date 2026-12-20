# TechCup Fútbol

> ⚠️ Estado: ***FINALIZADO*** Versión académica

**Gestión del torneo semestral de fútbol de la Escuela Colombiana de Ingeniería**

Organiza el torneo de los programas de Ingeniería de Sistemas, Inteligencia Artificial, Ciberseguridad y Estadística: equipos, inscripciones, partidos y tabla de posiciones.

## El problema

El torneo reúne estudiantes, graduados, profesores, personal administrativo y familiares, que arman equipos, se inscriben y juegan partidos. Llevar equipos, invitaciones, alineaciones y resultados a mano hace difícil organizarlo y consultar cómo va.

## La propuesta

Una plataforma donde los capitanes crean sus equipos e invitan jugadores, el organizador administra el torneo y los partidos, y la tabla de posiciones se calcula a partir de los resultados.

## Arquitectura

```mermaid
flowchart LR
    U[Jugador, capitán u organizador] --> FE[TECHCUP-FUTBOL-FrontEnd]
    FE -->|REST con JWT| BE[TECHCUP-FUTBOL-BackEnd-SpringBoot]
    BE --> PG[(PostgreSQL)]
    IMG[TECHCUP-FUTBOL-Database-and-image-service] --> MG[(MongoDB)]
```

La API principal está en [TECHCUP-FUTBOL-BackEnd-SpringBoot](https://github.com/CodeForge-DOSW/TECHCUP-FUTBOL-BackEnd-SpringBoot). El servicio de imágenes se hizo aparte y no quedó conectado a la API. El código del frontend está en la rama `develop` de [TECHCUP-FUTBOL-FrontEnd](https://github.com/CodeForge-DOSW/TECHCUP-FUTBOL-FrontEnd/tree/develop), y [TECHCUP-FUTBOL-BackEnd](https://github.com/CodeForge-DOSW/TECHCUP-FUTBOL-BackEnd/tree/develop) tiene la primera versión, con los requerimientos y los diagramas de casos de uso.

## Tecnologías

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## Roles

| Rol | Qué puede hacer |
|---|---|
| Jugador (estudiante, graduado, profesor, personal administrativo o familiar) | Registrarse, recibir invitaciones y unirse a un equipo |
| Capitán | Crear y administrar su equipo |
| Organizador | Administrar el torneo y sus partidos |
| Árbitro | Consultar los partidos que va a arbitrar |
| Administrador | Control total del sistema |

## Limitaciones conocidas

- El frontend y la primera versión del backend nunca se unieron a `main`: su código está en `develop`.
- El servicio de imágenes no está conectado a la API principal.

## Autores

LAURA CATALINA HERRERA CORREA  
* [JUAN ESTEBAN CRUZ RICO](https://github.com/Cruz-Juan-r)
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* [JUAN JOSÉ LAVERDE RÍOS](https://github.com/juanlaverde777)
* [BRAYAN LOAIZA LEAL](https://github.com/brloa05)
* [JUAN MANUEL VILLEGAS MEDINA](https://github.com/juanmavill)

Desarrollo y Operaciones Software (DOSW-3 LEC y DOSW-301 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios en Ingeniería de Software y Ciencias de la Computación  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-1

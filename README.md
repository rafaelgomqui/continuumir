# ContinuumIR

Coordinación de crisis, respuesta guiada y recuperación ordenada de servicios. Proyecto del módulo de Incidentes de Ciberseguridad (Curso de Especialización en Ciberseguridad), IES La Marisma, curso 2026-2027.

Cuando una empresa sufre un ransomware o una caída grave, el correo, el chat interno y el directorio de usuarios dejan de ser fiables. ContinuumIR permite coordinar la crisis fuera de la red afectada, guiar la respuesta con playbooks ejecutables y recuperar los servicios en el orden que marcan sus dependencias reales.

## Estado

Fase F1 (Kick-Off y definición de requisitos). Todavía no hay código ejecutable: el repositorio contiene la documentación de arranque del proyecto y un playbook de ejemplo.

## Los cinco bloques

1. Playbooks ejecutables en grafo: tareas paralelas, decisiones condicionales y tiempos límite.
2. Sala de crisis con cifrado de extremo a extremo: el servidor no puede leer los mensajes.
3. Mapa de dependencias: impacto en cascada y bloqueo de restauraciones fuera de orden.
4. Medidas temporales con fecha de caducidad.
5. Bitácora inmutable encadenada por hash, simulacros e informe post-incidente.

## Estructura

```
continuumir/
├── docs/        Documento de Inicio de Proyecto (DIP) y diagramas
├── client/      PWA React + TypeScript (a partir de F4)
├── server/      API NestJS, tiempo real y workers (a partir de F3)
├── playbooks/   Playbooks declarativos en YAML y su esquema
└── deploy/      Docker Compose y Caddy (a partir de F2)
```

## Stack previsto

React + TypeScript + Vite (PWA), Cytoscape.js, libsodium.js, NestJS sobre Node.js 22, PostgreSQL 16, Redis 7 con BullMQ, passkeys (WebAuthn) y TOTP, Docker Compose detrás de Caddy en un servidor externo a la red corporativa.

## Autor

Rafael Gómez Quintero. ContinuumIR es un proyecto individual.

## Flujo de trabajo Git

- Una rama por tarea del WBS: `feature/3.3-motor-playbooks`, `docs/1.4-requisitos`.
- Mensajes de commit con el formato `tipo(ámbito): descripción`.
- Cada versión del DIP queda registrada en el historial del repositorio.

## Aviso

Todos los datos de prueba del proyecto son ficticios. ContinuumIR no sustituye a las plataformas oficiales de notificación de incidentes (INCIBE-CERT, CCN-CERT).

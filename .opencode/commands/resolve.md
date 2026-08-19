---
description: Resuelve una issue de Linear: crea rama, implementa y hace commit
agent: linear-resolver
subtask: true
---
Resuelve la issue de Linear con ID: $ARGUMENTS

## Instrucciones

1. Usa las herramientas de Linear MCP para obtener los detalles completos de la issue "$ARGUMENTS"
2. Crea una rama de git con el formato feat/{id}-slug-del-titulo
3. Investiga la estructura del proyecto existente
4. Implementa la solucion descrita en la issue
5. Haz commit siguiendo el estandar Conventional Commits
6. Reporta el resultado

## Contexto del proyecto
!`git log --oneline -5`
!`git status`

## Estructura actual
!`dir /b`

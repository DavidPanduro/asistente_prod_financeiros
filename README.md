# 🤖 Asistente Inteligente para Asesoría de Productos Financieros
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/362bab01-4c41-449d-8934-9a4f0c2e6abd" />

## Descripción

Este proyecto implementa un asistente inteligente basado en Inteligencia Artificial Generativa para asesorar a clientes en la selección de productos financieros.

El sistema utiliza un agente ReAct desarrollado con LangChain, herramientas personalizadas para consultar un catálogo de productos financieros, memoria persistente mediante PostgreSQL y observabilidad con LangSmith.

---

## Objetivos

- Recomendar productos financieros según el perfil del cliente.
- Consultar información de productos.
- Comparar productos financieros.
- Explicar características de cada producto.
- Mantener memoria conversacional.
- Registrar la ejecución del agente mediante LangSmith.

---

## Arquitectura

```
Usuario
        │
        ▼
 Agente ReAct
        │
        ▼
 Herramientas
        │
        ▼
 Catálogo de Productos
        │
        ▼
 PostgreSQL (Memoria)
        │
        ▼
     Respuesta
```

---

## Tecnologías utilizadas

- Python
- LangChain
- OpenAI GPT
- PostgreSQL
- LangGraph
- LangSmith
- Pandas

---

## Herramientas implementadas

- consultar_producto()
- listar_productos()
- validar_ingreso()
- recomendar_producto()
- comparar_productos()
- explicar_producto()

---

## Funcionalidades

- Consulta de productos financieros.
- Recomendación personalizada.
- Comparación entre productos.
- Explicación detallada de productos.
- Memoria persistente.
- Conversación multi-turno.
- Observabilidad mediante LangSmith.

---

## Controles implementados

- Solicitud del ingreso mensual cuando es necesario.
- Manejo de productos inexistentes.
- Validación mediante herramientas.
- Respuestas exclusivamente en español.
- Manejo de errores.

---

## Casos de prueba

Durante la validación del sistema se realizaron pruebas de:

- Recomendación de tarjetas.
- Comparación de productos.
- Consulta de información.
- Manejo de errores.
- Memoria conversacional.
- Recuperación de conversaciones.

---

## Resultados

El agente fue capaz de:

- Utilizar correctamente las herramientas.
- Mantener memoria conversacional mediante PostgreSQL.
- Recuperar conversaciones existentes.
- Explicar recomendaciones utilizando únicamente información del catálogo.
- Registrar todas las ejecuciones mediante LangSmith.

---

## Trabajos futuros

- Integración con APIs bancarias.
- Autenticación de clientes.
- Recomendaciones mediante Machine Learning.
- Implementación de interfaz web.
- Integración con bases de datos corporativas.

---

## Autor

David Vasquez Panduro

Especialización en Ciencia de Datos, Deep Learning, Inteligencia Artificial Generativa

Universidad Federal de Pernambuco (UFPE)

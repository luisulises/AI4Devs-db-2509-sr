Analiza el schema.prisma actual.
Objetivo: expandirlo para soportar un sistema de recruiting/hiring completo basado en este ERD (lo pego a continuación).

Tareas:
1) Identifica qué modelos nuevos deben agregarse.
2) Define relaciones entre modelos existentes y nuevos (especialmente Candidate).
3) Propón enums necesarios y justifica su uso.
4) Identifica constraints e índices críticos.
NO escribas aún el schema final, solo dame el plan técnico.

--

Implementa en schema.prisma los nuevos modelos para el sistema de recruiting, respetando el schema existente.

Requisitos estrictos:
- NO modificar Candidate, Education, WorkExperience, Resume (solo agregar relaciones si es necesario).
- Agrega los modelos:
  Company, Employee, Position, InterviewFlow, InterviewStep, InterviewType, Application, Interview.
- Usa enums Prisma para:
  EmployeeRole, PositionStatus, ApplicationStatus, EmploymentType, InterviewResult.
- Relaciones correctas con @relation y FKs explícitas.
- Índices con @@index en todas las FKs.
- Uniques:
  - Employee.email
  - Application @@unique([positionId, candidateId])
  - InterviewStep @@unique([interviewFlowId, orderIndex])
- Tipos:
  - Textos largos → @db.Text
  - Dinero → Decimal
Devuélveme SOLO el código del schema.prisma actualizado.

--
Contexto:
Este proyecto ya tiene Prisma inicializado.
Existe un prisma/schema.prisma con los modelos:
Candidate, Education, WorkExperience y Resume (NO deben modificarse ni eliminarse).

Objetivo:
Extender el schema para soportar un sistema completo de recruiting/hiring.

Tareas:
1) Agrega los modelos:
   Company, Employee, Position, InterviewFlow, InterviewStep, InterviewType, Application, Interview.
2) Define enums Prisma necesarios (roles, status, employment type, interview result).
3) Conecta Candidate con Application (1-N).
4) Agrega índices y uniques según buenas prácticas:
   - employee.email UNIQUE
   - @@unique([positionId, candidateId])
   - @@unique([interviewFlowId, orderIndex])
   - índices en todas las FKs
5) Usa tipos correctos:
   - textos largos → @db.Text
   - salario → Decimal
NO ejecutes migraciones.
Devuélveme SOLO el contenido final del schema.prisma.

---


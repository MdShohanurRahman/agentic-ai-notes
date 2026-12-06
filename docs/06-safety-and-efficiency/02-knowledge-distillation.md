# Knowledge Distillation

**One-line definition:** Knowledge distillation trains a smaller “student” model to mimic a larger “teacher” model so you keep much of the behavior at lower cost.

## Why it matters for agents

Agents make many model calls. A distilled student can handle frequent cheap steps while a larger teacher handles rare hard cases.

## Analogy

A senior expert (teacher) coaches a junior (student). The junior becomes fast and affordable for everyday work.

## Diagram

```mermaid
flowchart LR
  teacher[Large_teacher_model] -->|soft_targets_or_demonstrations| student[Smaller_student_model]
  data[Training_inputs] --> teacher
  data --> student
```

## What gets transferred

Not just final labels, but often richer signals:

- teacher answers
- teacher distributions / rationales (depending on method)
- demonstration trajectories for tasks

## Concrete example

Teacher: large model that classifies support tickets very well.  
Student: small model distilled on millions of teacher-labeled examples.  
Production: student classifies 95% of tickets; escalate uncertain ones to the large model.

## Benefits

- Lower latency
- Lower inference cost
- Easier local/edge deployment
- Potentially better privacy posture if self-hosted

## Limits

- Student usually cannot fully match teacher on hardest tasks
- Bad teacher behavior can be copied
- Still needs evaluation

## Common mistakes

- Distilling once and never re-checking quality after product changes
- Expecting distillation to add new private knowledge (use RAG for that)
- Confusing distillation with quantization

## Quick check

Q: Does distillation compress the file format of weights, or transfer behavior to a smaller model?  
A: It transfers behavior to a smaller model. Quantization compresses numeric precision.

## Next

→ [Quantization](03-quantization.md)

[Back to roadmap](../00-roadmap.md)

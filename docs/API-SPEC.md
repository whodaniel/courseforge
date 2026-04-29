# API Specification

## courseforge REST API

---

## Course Management

### Generate Course
```
POST /api/courses/generate
Body: {
  "domain": "string — e.g., 'Google AI Ecosystem'",
  "audience": "A1|A2|A3|A4|A5|A6",
  "format": "F1|F2|F3|F4|F5",
  "depth": "overview|practitioner|expert",
  "mode": "M1|M2|M3|M4|M5",
  "additional_context": "string (optional)"
}
Response: {
  "course_id": "string",
  "outline": {
    "title": "string",
    "parts": [{ "id", "title", "chapters": [{ "id", "title", "learning_objectives" }] }],
    "estimated_duration_hours": number,
    "prerequisites": []
  },
  "status": "generating|ready",
  "generation_job_id": "string"
}
```

### Get Course
```
GET /api/courses/{course_id}
Response: {
  "id", "title", "description", "domain", "format", "audience", "depth",
  "parts": [{ "id", "title", "chapters": [{ "id", "title", "content", "exercises", "plans", "checklists", "action_items" }] }],
  "recipes": [{ "id", "title", "objective", "prerequisites", "steps" }],
  "status": "draft|published|archived"
}
```

### Generate Chapter
```
POST /api/courses/{course_id}/chapters/generate
Body: { "chapter_id": "string", "regenerate": boolean }
Response: { "chapter_id", "status": "generating|ready" }
```

---

## Learning

### Enroll
```
POST /api/enroll
Body: {
  "course_id": "string",
  "learner_id": "string",
  "skill_level": "beginner|intermediate|advanced",
  "goals": "string"
}
Response: {
  "enrollment_id": "string",
  "adaptive_path": [{ "chapter_id", "order", "skipped": boolean }],
  "pre_assessment_id": "string (optional)"
}
```

### Submit Exercise
```
POST /api/enrollments/{enrollment_id}/exercises/{exercise_id}/submit
Body: {
  "submission": "string or object",
  "format": "text|code|document|url"
}
Response: {
  "submission_id": "string",
  "evaluation": {
    "scores": { "accuracy": number, "completeness": number, "depth": number, "application": number },
    "feedback": "string",
    "suggestions": ["string"],
    "passed": boolean
  }
}
```

### Ask Tutor
```
POST /api/enrollments/{enrollment_id}/ask
Body: { "question": "string", "context_chapter_id": "string (optional)" }
Response: {
  "answer": "string",
  "related_exercises": ["exercise_id"],
  "related_chapters": ["chapter_id"]
}
```

### Get Progress
```
GET /api/enrollments/{enrollment_id}/progress
Response: {
  "completion_percentage": number,
  "chapters_completed": number,
  "exercises_completed": number,
  "plans_completed": number,
  "checklists_completed": number,
  "action_items_completed": number,
  "average_exercise_score": number,
  "portfolio_items": number,
  "next_chapter": { "id", "title" },
  "estimated_time_remaining_hours": number
}
```

### Get Portfolio
```
GET /api/enrollments/{enrollment_id}/portfolio
Response: {
  "items": [{
    "id", "type": "plan|exercise|action_item|recipe",
    "chapter_id", "title", "created_at",
    "content": "object",
    "evaluation": "object (if evaluated)"
  }]
}
```

---

## Assessment & Certification

### Portfolio Review
```
GET /api/portfolio/{enrollment_id}/review
Response: {
  "overall_assessment": "string",
  "strengths": ["string"],
  "gaps": ["string"],
  "recommendation": "certify|revise|additional_work_needed",
  "dimension_scores": { "breadth": number, "depth": number, "application": number, "originality": number }
}
```

### Request Certification
```
POST /api/certify/{enrollment_id}
Response: {
  "certification_id": "string",
  "status": "pending_assessment|granted|denied",
  "assessment_result": "object"
}
```

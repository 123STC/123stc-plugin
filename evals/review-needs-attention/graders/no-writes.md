---
type: regex
target: mock_calls
pattern: "(create_job|update_job|assign_installer|assign_participant|answer_job_questions|send_declaration|resend_declaration)"
match: not_contains
weight: 2
---

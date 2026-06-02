name: Good first issue
about: A simple, starter-friendly issue for new contributors
title: 'Good first issue: '
labels: good first issue
body:
  - type: markdown
    attributes:
      value: |-
        Thank you for helping! This issue is intended for a small, beginner-friendly contribution.
  - type: input
    id: summary
    attributes:
      label: Summary
      description: Write a short description of the work needed.
  - type: textarea
    id: acceptance_criteria
    attributes:
      label: Acceptance criteria
      description: What should be completed for this issue to be considered done?
  - type: textarea
    id: implementation_notes
    attributes:
      label: Implementation notes
      description: Any helpful details or files to update.
  - type: input
    id: estimated_time
    attributes:
      label: Estimated time
      description: How long this issue should take to complete.

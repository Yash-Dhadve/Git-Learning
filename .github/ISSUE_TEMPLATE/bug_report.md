name: Bug report
about: Create a report to help us improve this project
title: 'Bug: '
labels: bug
body:
  - type: markdown
    attributes:
      value: |-
        Please describe the bug and the steps to reproduce it.
  - type: textarea
    id: steps_to_reproduce
    attributes:
      label: Steps to reproduce
      description: Describe what you did and what happened.
  - type: input
    id: expected_behavior
    attributes:
      label: Expected behavior
  - type: input
    id: actual_behavior
    attributes:
      label: Actual behavior
  - type: textarea
    id: additional_context
    attributes:
      label: Additional context
      description: Add any screenshots, logs, or links to help explain the issue.

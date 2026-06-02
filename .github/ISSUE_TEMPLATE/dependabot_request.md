name: Dependabot request
about: Request a Dependabot configuration or update support
title: 'Dependabot: '
labels: automation, dependabot
body:
  - type: markdown
    attributes:
      value: |-
        Use this template to request a Dependabot workflow, security update, or dependency review.
  - type: dropdown
    id: ecosystem
    attributes:
      label: Ecosystem
      options:
        - npm
        - pip
        - github-actions
        - docker
        - other
  - type: input
    id: dependency
    attributes:
      label: Dependency name
      description: The package or action you want Dependabot to monitor.
  - type: textarea
    id: reason
    attributes:
      label: Why this update is needed
      description: Explain the motivation.

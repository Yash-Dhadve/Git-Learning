name: Feature request
about: Suggest an improvement or new feature
title: 'Feature: '
labels: enhancement
body:
  - type: markdown
    attributes:
      value: |-
        Describe the feature or improvement you would like to see.
  - type: input
    id: motivation
    attributes:
      label: Motivation
      description: Why would this feature be useful?
  - type: textarea
    id: proposed_solution
    attributes:
      label: Proposed solution
      description: Describe how you would implement it.
  - type: textarea
    id: alternatives
    attributes:
      label: Alternatives considered
      description: Mention other approaches you considered.

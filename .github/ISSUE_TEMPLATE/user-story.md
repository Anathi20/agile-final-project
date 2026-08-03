---
name: User Story
about: Create a user story
title: "[USER STORY]"
labels: ""
assignees: ""

---

**As a** customer

**I need** the ability to create a product

**So that** new products can be added to the catalog

### Details and Assumptions

* Products are stored in the product catalog.
* Each product has a unique identifier.

### Acceptance Criteria

```gherkin
Given the product catalog is available
When I submit valid product details
Then the new product should be added to the catalog successfully
```

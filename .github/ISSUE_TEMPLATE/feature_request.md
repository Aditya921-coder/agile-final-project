---
name: Feature request
about: Suggest an idea for this project
title: ''
labels: ''
assignees: ''

---

Feature : Need the ability to retrieve a product from the catalog.
  As a Product Owner
  I need the ability to retrieve a product from the catalog.
  So that products remain organized and retrievable

  Scenario: A new product is retrieved
    Given I am logged in my account
    And I go in the products page
    When i click on the search product button
    Then the product should be shown in the catalog
    And i should be able to see the product and its finer details

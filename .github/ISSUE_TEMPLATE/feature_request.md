---
name: Feature request
about: Suggest an idea for this project
title: ''
labels: ''
assignees: ''

---

Feature : Need the ability to create a product in the catalog.
  As a Product Owner
  I need the ability to create a product in the catalog.
  So that the product catalog remains up-to-date

  Scenario: A new product is to be added in the product catalog
    Given I am logged in my account
    And I go to the products page
    When I click on the add product button
    Then the product should be added to the product catalog
    And the product should be shown in the catalog

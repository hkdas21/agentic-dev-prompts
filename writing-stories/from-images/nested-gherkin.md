# Acceptance criteria – nested Gherkin example

> The image paths below are illustrative. In a real story they point to screen images in `.results/screens/`.

**GIVEN** a learner is viewing a course page that shows the number of seats left and an `Enrol` button:

![Course page before enrolling, showing "4 seats left" and the Enrol button](../screens/course-details.png)

- **WHEN** the learner clicks `Enrol`, **THEN**
  - the `Enrol` button shows a spinner and is disabled
  - the rest of the page stays visible and readable

    ![Course page while enrolment is being processed, with a spinner on the Enrol button](../screens/course-enrolling.png)

  - **WHEN** the enrolment succeeds, **THEN**
    - a confirmation banner reads "You're enrolled"
    - the seats-left count goes down by one
    - the `Enrol` button changes to `Cancel enrolment`

      ![Course page after enrolling, with the confirmation banner and the Cancel enrolment button](../screens/course-enrolled.png)

  - **WHEN** the course filled up before the request completed, **THEN** an error message explains that the course is full and the `Enrol` button is enabled again:

    ![Course page showing the "This course is full" error message](../screens/course-full-error.png)

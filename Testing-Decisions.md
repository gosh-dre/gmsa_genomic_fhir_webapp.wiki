As this project involves taking user input through a form and submitting it to the FHIR API (a platform by which we can access and manage electronic health records), there are several areas which need to be tested to ensure secure and appropriate functioning. These can largely be broken down into those for the user-facing end (the form and website) and the API side.

The tests for this project are split into those for `loinc`, the `reports` and the `FHIR API`. Underlying these is the `setUpTests.ts` file, which is responsible for setting up the test environment. In the sections below we'll outline what each is responsible for.

setUpTests.ts
------

This file can be broken into two parts:

The first section is responsible for sending a query to the FHIR API after the API starts, before each test. This is to ensure the API is ready to be interacted with; negating the opportunity for the API to be unresponsive when running tests.

The second section is responsible for setting a global `beforeEach` function. This resets any mocks (a function which simulates another function/object) and apply a `fetch` mock if there are certain elements in the request. This processes the request information and translates it into the correct format: a table with the corresponding symbols.

loinc
------
The tests for loinc can be found in `src/code_systems/loinc.test.ts`.

Loinc is a set of standards that is responsible for standardising healthcare codes across laboratory and clinical systems, the two tests in this file check that:
1. the codes don't change when requested and 
2. the correct values are returned.


Report tests
------
These tests cover unit and end-to-end functionality. They can be found in `src/components/reports`.

The variant tests emulate the variant page of the form and check this section functions as expected - with no duplicates shown (to reduce clutter and confusion on the page) and genes are selected via props rather than direct assignment. We want to avoid duplication with genes in general as these values should have a one to many relationship (one gene, many people).

Similarly for the fieldset tests, they check that validation and submission of the form functions as expected by emulating user interaction.

The `formValidation.test.tsx` file contains tests checking each form field that requires validation responds appropriately to valid and invalid inputs.

The `ReportForm.test.tsx` file contains tests checking the overall behaviour of the report form and interacts more directly with the API than the other report tests. The three tests in this file check that:
1. The error modal should be triggered if something is wrong with the database or the submission, in this case we duplicate a practitioner and on submission, an error modal displays the cause of the error.
2. Both the forms for with and without variants trigger a success alert on submission.


FHIR API
------
These tests cover requests made to the API and the information returned. They can be found in `src/fhir/api.test.ts`.

To ensure correct processing of the requests, we first clear the database and then check it is indeed empty.
We also check that when submitting information (a bundle) to create a patient, the patient is created in the database with the correct identifier by querying the API.
Two tests check the API side of the form validation - that they are valid and also contain the correct information.
Another test checks that following patient creation, the patient's details can be updated and they persist as the only version.



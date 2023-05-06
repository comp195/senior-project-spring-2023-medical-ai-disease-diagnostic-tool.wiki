# Unit Tests for Electron Application:
For unit tests in Electron, you can use a testing framework like Spectron or WebDriverIO. These frameworks provide an easy-to-use API for interacting with your application and automating tests.

# Data Process and How it Works:
For the heart disease prediction model, the data must be sanitized and transformed to be between zero and one. This involves filling any null or unknown data with the data sets median. The machine learning model uses a dense layer and a sigmoid layer to predict the likelihood of heart disease based on the input data.

# Usability Testing Plan for Heart Disease Prediction Model:

* Introduction:
The purpose of this usability test is to evaluate the user interface and experience of the heart disease prediction model. The goal is to gather feedback from users to improve the model and provide better service to patients.

* Participants:
Participants must be at least 18 years old and have familiarity with using web or desktop applications.

# Test Cases:

* Predicting Heart Disease: Participants will enter their personal information into the model and interpret the output to understand their likelihood of heart disease.
* Input Validation: Participants will intentionally enter incorrect or invalid data to see how the application handles the input.
* User Interface and Design: Participants will provide feedback on the overall design and layout of the model, including colors, font, size, and placement of elements.


# Data Analysis:
Feedback gathered during testing will be analyzed to identify common themes and areas for improvement. Results of the usability testing will be used to make updates to the heart disease prediction model to improve user-friendliness and effectiveness.

# Limitations:
It's important to ensure compliance with all laws and regulations around data privacy and protection when working with patient data. Anonymized or synthetic data may be used for testing purposes to protect patient privacy.



# Electron application process and How it works:

* As part of our application development process, we need to ensure that our electron application for heart disease prediction is thoroughly tested to ensure that it is functioning as expected. In particular, we need to add unit tests to test the communication between the data input, Python code, and clean data. This report outlines the steps we will take to add these unit tests.

* Step 1: Create unit tests for Python functions
The first step is to create unit tests for the Python functions that handle the data processing. This involves using a testing framework like unit-test or pytest to write and run tests for each function. The tests should cover all possible scenarios, including edge cases and invalid input, to ensure that the functions are working as expected.

* Step 2: Test the HTML form
The next step is to create unit tests for the HTML form that collects user input. This involves using a JavaScript testing framework like Jest or Mocha to write and run tests for the form. The tests should cover all possible scenarios, including edge cases and invalid input, to ensure that the form is working as expected.

* Step 3: Test the communication between Python and HTML
The third step is to test the communication between Python and HTML. This involves using a library like Selenium to simulate user interactions with the HTML form and check that the correct data is sent to the Python code. Additionally, a Python testing framework like pytest can be used to test the communication from the Python side. These tests should ensure that data is correctly passed between the HTML form and Python code, and that any errors or issues are caught early in the development process.

* Step 4: Test the clean data
Finally, unit tests should be created to ensure that the data is cleaned properly and that there are no null or unknown values in the data. These tests can be written using a Python testing framework and should cover all possible scenarios, including edge cases and invalid input, to ensure that the data is clean and ready for use in the machine learning model.

# Conclusion:
By following these steps, we can ensure that our electron application for heart disease prediction is thoroughly tested and free of errors. The unit tests will cover all aspects of the data processing, communication, and clean data, and will help us catch any issues early in the development process. This will allow us to deliver a high-quality, reliable application to our users.

# Application 
[my-electron-app.zip](https://github.com/comp195/senior-project-spring-2023-medical-ai-disease-diagnostic-tool/files/11410887/my-electron-app.zip)


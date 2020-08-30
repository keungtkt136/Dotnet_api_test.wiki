# Welcome to the Qual IT Practical Assessment

## Assessment - Brief

Session 1 of the Practical Assessment uses dotNET/Specflow/RESTSharp to evaluate your ability with the following:

- Taking an existing automation framework and applying it to a new situation
- Adding BDD / SpecFlow test to an existing framework
- Applying your experience with C# dotNET 
- Applying your experience with REST API testing  
- Using good practice approaches to test automation (e.g. code conventions, DAMP/DRY coding, etc)

You should complete the list of tasks below. 
You may confirm requirements or clarify your understanding with you assessment facilitator (they won't give you the answers though).

## Tasks

1. Fork & clone this repository (please use the supplied GitHub credentials)
2. Execute the example to ensure it runs smoothly.
3. Extend the framework by adding the following scenario (you may wish to reword):
    - Given I am using Google Maps API
    - When I search for the closest petrol station (from the same location in the example)
    - Then I should receive the name (which is the same as the first result from the list of 20 in the
      example)
4. Execute the modified and ensure an error free run
5. Commit the change as though you were working as part of a larger team
6. Finally push changes back to Git
7. Create a Pull Request for your changes back to this repository

## About this Framework 

This dotNET automation framework runs from inside Visual Studio.

You will need to install the SpecFlow Visual Studio Extension to see and run the
tests from the Test Explorer window

## Framework pre-requisites 

Don't worry about this if you are taking the assessment, the VM supplied will meet these

This project requires the following:

- Visual Studio 2019 Community
- Specflow VS extension (installed per user)
- Git client (or use Visual Studio built-in GIT integration)
- Google API Key (provided in framework)
## 1. Project Summary

Which three features did you choose?

What does each feature do in your final project?

    1.  Recipe Management: Search By ingredient 
            This feature lets you search the listy of recipes by inputting an ingredient and the recipes with that ingredient will be returned to you 

    2.  Meal Planning: Random meal selection
            This feature lets you randomly pick a meal from the list of recipes and returns it to you

    3.  Grocery / Calculations: Scale recipes by serving
            This feature will let you pick a recipe and input a serving size and alter the ingredients to match the serving size that was entered (default serving size is 4)

---

## 2. Feature Challenge

Which feature was the most difficult to implement?

What specifically made it challenging?

    The recipe scaling feature was proabbly the most difficult because I had to figure out whether I wanted to change the data file or just output the new serving size and keep the data file the same. For simplicity reasons I just made sure to not alter the data file just in case it would've added unnecessary bugs. I also had to figure out how to loop over the ingredients inside the recipes dictionary and I had to problem solve because of the dictionary inside of a dictionary. 

---

## 3. Git Workflow

Identify one branch and one pull request that best represent your development process.

What work happened there, and why did you separate that work from `main`?

    One branch i used was the feature/search-by-ingredient branch. I used this branch to develop the feature on so I wasnt directly changing the code on the main branch. Branches are good for when you are working on a project with multiple people becase they do a great job of avoiding merge conflicts so people can work on diffrent parts of the code all at once. 

---

## 4. Commit Quality

Identify one commit from your history that you think is especially good.

What makes it a useful commit?

    One commit that was meaningful to me was #9ca8f8d which updated the main menu to include the scale recipe feature and also added error handling to that feature. 

---

## 5. Testing Confidence

Which test gives you the most confidence in your project?

Why?

    I would say that the test_scale_recipe_quantities function gives me the most confidence because it uses a fixture and parameterization to test multiple inputs and also uses the fixture to reduce unnecesary lines of code. 

---

## 6. Testing Curveball

Your entire test suite passes, but a user reports that one of your features is broken.

How could both things be true?

    The test could be testing the wrong behavior of the function and still pass because the test could've been created poorly. 

---

## 7. Regression

Describe one bug, mistake, or unintended behavior that your tests caught during development.

What test exposed it?

    My orginal plan for one of my issues created was to make sure that an empty recipes list was handled by displaying a message. When I ended up coding it I handled it by returning an empty list. My test I created for that function caught that error. I went back and changed my original issue because I ended up deciding that i actully did want it to return an empty list insetad of an error message. That was for the first checkpoint but when i went back and added error handling during the second portion i ended up using my original plan and handled the error with a message. 

---

## 8. Docker

What problem does your Docker setup solve that `requirements.txt` alone does not?

    The requirments file only lists what packages need to be installed. The docker file makes an enviornment that the program can run on by installing the requirments and running the app. Anyone that builds the image of the container can run the app the same way, that way there are no issues when running on diffferent computers

---

## 9. Docker Curveball

Your project works correctly on your computer but fails inside Docker.

What are two things you would investigate first, and why?

    One thing i would check for is that the requirements file gets downlaoded correctly when initializing the container. I would also make sure all of the packages are in the requirements folder. I would also make sure that no unintendid files are in the docker ignore. 

---

## 10. Continuous Integration

Explain what happens from the moment you push a commit to GitHub until your GitHub Actions workflow finishes.

    In the workflow folder whenever i push a commit it sees that i have either just pushed or pulled and starts to run the pythoin tests and other instructions i have given it. in this project that includes downloading requirements and installing python. If all of those things are done correctly then it shows a green check in my actions tab

---

## 11. CI Curveball

What does a green CI result prove about your project?

What does it **not** prove?

    It proves that all tests pass in a clean enviornment that works on all computers.
    It doesnt prove that the project is bug free and only coveres what my tests cover. 

---

## 12. AI-Assisted Development

Describe one AI suggestion you accepted or adapted during the project.

How did you verify that the suggestion was appropriate?

    AI helped me figure out the logic for iterating between the ingredients for the serving size function. I made sure to go through the code and understand how it was working and ran manual tests to make sure it worked right as well. 

---

## 13. AI Judgment

Describe one AI suggestion that you rejected, changed significantly, or would not trust without further verification.

Why?

    When I was using AI to help me with the scaling recipe funtction it suggested that we rewrite the data foile to store the new serving information. I rejectged this because I wanted to keep the project simple and not worry about any bugs that could occur due to file changing and file IO. 

---

## 14. Security & Privacy

Identify one security or privacy risk you checked for in your project.

What did you do to reduce that risk?

    There is no sensitive information in config.json like passwords or personal information. gitignore and dockerignore keep unnecessary info out of the repo. 

---

## 15. Professional Handoff

Imagine another developer clones your repository tomorrow and you are unavailable to help them.

What parts of your repository would help them understand, run, test, and continue the project?

    The readme describes how to setup and run the app including how to run it in docker to make sure that it is reproducable on all machines and not jst mine. It also explains what features there are and how run all the tests to make sure that they are all working. 
---

## 16. Final Self-Assessment

What part of the project are you most proud of?

If you had one additional week, what would you improve first and why?

    I am most proud of the scaling recipe feature because it deals a lot with backend coding and how data is being manipulated behind the scenes. I also like how organized I was with git and github and using meaningful commits and branches to develope the project like an actual software engineer would. 
    If I had another week I would probably add a new feature or two and go along the weekly meal planning route so it could be a little more useful. 
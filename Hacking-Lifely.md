In order to hack Lifely , you will first need to open the web console in your browser.
Then you will only have to input Javascript code in order to hack the game.


***

# Important Game Variables

**NOTE : ** Some of the following variables might break the game and hence its advised to use them in a sensible manner. 


## Value Based Variables
* money
* user.age (In months not years, so user.age = 12 represents 1 year)
* health
* intellect
* looks
* morale
* user.salary
* user.name
* user.country (May break the game if an unknown county is the value)
* total_budget
* total_student_loan
* jail_months_spent
* karma (No use yet)


## Boolean Based Variables
* is_student
* is_jailed
* has_job
* has_disease



## Hack Example

Enter the script given below to start hacking - 

`
hack = setInterval(function(){
    let add_money = randint(1000,3000);
    money = money + add_money;
    message("Added "+add_money+"$ using hacks");
    display();
},1000);
`


Enter the script given below to stop the hack given above - 

`
clearInterval(hack);
`


***

# Important Game Functions

* display()  - Updates the main values on the webpage
* message() - Prints the given message in the game console
* random_country() - Returns **1** random country
* random_name() - Returns **1** random name
* age_events() - Runs aged based events. This function is ran when the "AGE MORE" button is clicked
* thief_encounter()
* human_event()
* monthly_budget()
* modify_budget()
* randint(x,y) - Returns an integer between x and y included



***


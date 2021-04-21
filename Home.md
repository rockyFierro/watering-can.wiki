# ☝️ Proposal

---

- What problem does your app solve?

Ensuring that all your plants are consistently watered is actually pretty difficult. Water My Plants is an app that helps to solve those problems. 
With an easy to use interface for creating a plant watering schedule tailored to each individual plant, **Water My Plants** will remind users when it's time to feed that foliage and quench your plants' thirst.

- Be as specific as possible; how does your app solve the problem?

Creating a todo list specific to the frequency of watering plants

- What is the mission statement?

Helps users keep their plants alive.

# 💡 Features

---

- What features are required for your minimum viable product?

1. `user` can sign-up / create an account by providing a unique `username`, a valid mobile `phoneNumber` and a `password`. 

2. `user` can login to an authenticated session using the credentials provided at account creation / signup.

3. Authenticated `user` can Create, Update and Delete a `plant` object. At a minimum, each `plant` must have the following properties: 
    - `id`: Integer
    - `nickname`: String
    - `species` : String
    - `h2oFrequency`: Type determined by implementation
    - `image`: (optional)

4. Authenticated `user` can view a list of created `plants`.  A `plant` can be deleted or selected to present `user` with a detail view where `user` can then update any property of the selected `plant`. 

5. Authenticated `user` can update their `phoneNumber` and `password`.

6. Authenticated `user` can update their `phoneNumber` and `password`.

- What features may you wish to put in a future release?
Photo 
Timer

- What do the top 3 similar apps do for their users?

Reminders - allows users to write a task and set a time they want to accomplish it by.
Alarm Clock - set times for task


# 🛠 Frameworks - Libraries

reactstrap
redux
express
knex


- What 3rd party frameworks/libraries are you considering using?

- Do the APIs you need require you to contact them to gain access?

- Are you required to pay to use said API(s)?

# 🧮  For Data Scientists

---

- Describe the established data source with at least rough data able to be provided on day one.
- Write a description for what the data science problem is. What uncertainty or prediction are you trying to discover? How could this data be used to find a solution to this problem?
- What kind of target output can you deliver to the Web/UX/iOS teams to work with? Is it in JSON format or something else?

# 🎯 Target Audience

---

- Who is your target audience? Be specific.
- What feedback have you gotten from potential users?
- Have you validated this problem and your solution with a target audience? Describe how.

---

# 🔑 Prototype Key Feature(s)

---

- How long do you think it will take to implement these features?

two weeks

- Do you anticipate working on stretch functionality after completion of a Minimal Viable Product?

yes

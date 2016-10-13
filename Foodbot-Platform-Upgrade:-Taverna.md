**PROPOSAL:** 

To upgrade Foodbot to a platform that organisations/teams (not just Andela Lagos) can setup and integrate with their internal communication tools (e.g Slack, HipChat, Gmail, etc) to manage their food/catering menu and review system. The new platform should be robust enough to cater for at least the general needs of most teams.

**REQUIREMENTS:**
 
Any organisation can set up and manage their food menu/review system.  At least in the foreseeable future, individual organisations will be responsible for hosting and maintaining their own instances of the application and database. The onus is on us to provide adequate guides and documentation for them to do this.
Organisations with teams in different locations e.g Andela Lagos, Nairobi and New York, should be able to create different meal timetables for each team/location. This timetables may be managed by one or multiple admins depending on the organisation's requirements.
The platform should be decoupled into several component services which may be apps in their own right but communicate with one another using RESTful (JSON) protocols. These components include but are not limited to:
Core Service API: A service that implements all the main data models and business logic for the platform, exposing them to the other components as RESTful API endpoints.
Team Web Client: Basically a front-end dashboard for team admins to sign up/sign in, create their teams and manage their preferences and integrations; manage their teams’ menu cycles, meals and dishes; analyze feedback/ratings to get actionable insight, etc.
Integration Services: These are apps or Bots that integrate with the popular enterprise communication tools (we can start with Slack and build integrations for other tools in the future) connecting them to the foodbot core service. Team admins should be able to add, manage and configure the integration services they want to use from the web client.

**ENTITIES AND DEFINITIONS:**

**Timetable**

A timetable is the central entity or model of the platform. It represents/encapsulates the entire structure and scheduling of meals, menu-items, dishes, courses, options etc, served at a location, to a team or the entire organisation. A timetable may be created for each location/department of the organisation whose feeding requirements need to be managed separately from others. 
Timetables in Taverna are best suited for cafeteria systems where the menu is repeated after a period of time. This period, measured in days, is known as the cycle_length of the timetable. For better context, Andela Lagos’ timetable has a cycle length of 14 days (2 weeks) after which the food schedule is repeated. In this case, 

Monday of the first week is Cycle Day 1, 
Friday of the first week is Cycle Day 5,
Sunday of the first week is Cycle Day 7.  
Monday of the second week is Cycle Day 8, 
Friday of the second week is Cycle Day 12, 
Sunday of the second week is Cycle Day 14.
Monday of the third week is Cycle Day 1 (again).
Note that meals may not be served on some cycle days e.g during weekends in Andela Lagos. The admin simply does not schedule any menu items on these days.
A property, current_cycle_day is associated with a timetable to keep track of the particular day of the cycle that marks ‘today’. This property should be auto-updated on a daily basis for each timetable and may also be adjusted by an admin to correct for shifts or changes in the timetable cycle.

**UserProfile**

A UserProfile is extra information about users that are not built into Django's default user model. Example can be google user id, facebook id, etc.

**User**

A user is anyone with access to the application. The user who creates the team account is referred to as the super-admin. He/She can invite other users to become admins by associating them with one or more timetables, giving them the ability to manage those timetables based on the level of privileges set.

**MenuItem**

A MenuItem represents the particular meal combination option that is to be served on a given cycle-day of a particular timetable. For example, the combination of coconut rice and chicken for main course and ice-cream for dessert served as Option 1 for lunch on Cycle-Day 2 on Andela Lagos timetable. MenuItem is closely related to dishes and courses explained below.

**Meal**

A Meal represents one of the occasions during the day that food is scheduled to be served. For example breakfast, lunch, dinner, tea-break, snack-break, etc.

**MealOption**

A MealOption represents one of several alternative course/dish combinations to be served during a given meal. For example, we could hypothetically have 3 options for breakfast on Cycle Day 4 of the Andela Lagos timetable. These could be:
OPTION 1 : Jollof Rice with Moin-Moin served with peppered chicken/beef as the main dish. Cake for dessert.
OPTION 2 : Spaghetti with chicken/fish and salad as the main dish. Shawarma for dessert.
OPTION 3 : Semovita/Amala with Egusi/Ewedu served with assorted meat as the main dish. Ice cream for dessert.

**Course**

A Course represents the particular dish served as one of the successive parts of a meal option. For example, the appetiser, main course, or dessert served as part of Breakfast Option 1 on Cycle Day 2 of the Andela Lagos timetable.

**Dish**

A dish represents the actual food served as a given course under an option of a meal on a cycle day in a timetable. For example, Coconut rice garnished with fish stew and chicken or just  Ice-cream.

**Review**

A Review represents the review submitted by users about the particular MenuItem (i.e the combination of the meal and meal option) that they had on a particular day of the cycle.

**Weekday**

Weekday simply represents a day of the week e.g Monday, Tuesday, Saturday etc. The relationship between weekdays and a timetable specifies which days of the week meals can be scheduled to be served. If a weekday is active for a given timetable, meals can be scheduled to be served on that particular day and the reverse is the case when that weekday is inactive. For example, Mondays through Fridays are the active days for Andela Lagos timetable, while Saturdays and Sundays are the inactive days (meals cannot be scheduled nor served on those days).

**Event**

An event represents a date or range of dates to which a specific action can be assigned. For example, during Christmas when members of the organisation go on break, an event (spanning the entire festive period) can be created and assigned a block action to prevent food scheduling or user ratings during that period.


![ERD DIAGRAM](https://www.lucidchart.com/publicSegments/view/a6700c03-e82e-4194-88bc-d48b7cc85f81/image.jpeg)
# Introduction

Main entities are the schedule, activities and preferences which are a formulation of user 
preference for an activity or for the overall schedule to have certain properties. Preferences 
are expressed by a schedule description as well as activity descriptions. 

# Data Model

## Activities

For every type of activity there must be an activity provider implementing the ActivityProvider 
interface. This interface declares two methods, getProperties and getActivities. 
 
Figure 1: Class diagram for ActivityProvider 

Figure 2: Class diagram for PropertySpecification 

Figure 3: Class diagram for ScheduleDescription, ActivityDescription, PropertyDescription 
and ValueDescription

## Preferences

Preferences are expressed by a schedule description and a number of activity descriptions. 

### Schedule description

Properties of the schedule description are start and end date, time and location as well as a 
sequence of groups of activity descriptions. From every group there is exactly one activity to 
be chosen for the resulting schedule.

### Activity, property and value description

An activity description has a notion of the type of activity that is described by it as well as a 
list of property descriptions and an optional weight that can be used to value one type of 
activity higher than another (e.g. a majority wants to see a movie but a minority still insists to 
consider going to the theater). 
 
A property description has a notion of the name of the property as well as a list of value 
descriptions and an optional weight that can be used to value one property higher than 
another (e.g. the movie genre should have more importance than the rating or even the 
price). 
 
A value description has a notion of the value and an optional weight that can be used to 
value one value of the described property over another (e.g. a majority wants to see an 
action movie but a minority still insists to consider seeing a romantic comedy). 
 
In a previous version votes were considered part of the preference model. This is no longer 
the case since we have agreed on a possible voting process not being part of the 
application. It makes no difference whether or not the preferences that are fed into the 
program were determined in a voting. Nevertheless the result of a possible voting can be 
taken into consideration by entering corresponding weights. 

# Algorithm

The overall flow of information is divided into two phases, discovery and optimization. During 
discovery user input is used to find relevant information from external data sources. Later 
during optimization user input is used to filter the previously retrieved information and to 
compose an optimal schedule from it.

## Discovery Phase

The schedule description as the primary expression of user preference consist primarily of a 
number of activity descriptions. The objective of the discovery phase is to find and retrieve 
all activities from external data sources that are relevant to the descriptions provided. The 
retrieval of instance data for an activity description we call expansion of the later. In order to 
compose a schedule it is then necessary to find all combinations of the activities retrieved. 
This we call combination. In the following the processes of expansion and combination are 
described in more detail. 
 
Figure 4: Sequence diagram for discovery phase

### Expansion

**In:​** Activity description 

**Out:​** Set of activities

**Example:​** Given the following activity descriptions the following set of activities retrieved 
from external sources through their respective APIs is a possible result of expansion: 
 
ActivityDescription for CinemaActivity

* Genre 
  * Comedy (weighted 8) 
  * OR Action (weighted 3) 
* AND Language 
  * English (weighted 5) 
  * OR French (weighted 2) 
  * OR German (weighted 4) 

ActivityDescription for TheaterActivity

* Language 
  * English (weighted 7) 
  * OR German (weighted 4) 

Result: 

* James Bond at Zoopalast 
* Irrational Man at Cinema Paris 
* Hamlet at Schillertheater 

### Combination

**In:​** List of N sets of activities 

**Out:​** Set of N­-tuples containing one activity from each list. The result of this is the set of all 
possible schedules. It is not yet decided whether this is already checked for plausibility (e.g. 
no overlapping activities) or may contain implausible schedules that are filtered out during 
optimization. 

**Example:​** Given the following sets of activities the following set of tuples is the result of 
combination: 
 
1. Options for first activity 
  * James Bond at Zoopalast 
  * Irrational Man at Cinema Paris 
  * Hamlet at Schillertheater 
2. Options for second activity 
  * Mc Donald’s 
  * Burger King 

Result: 

* James Bond at Zoopalast, Mc Donald’s 
* James Bond at Zoopalast, Burger King 
* Irrational Man at Cinema Paris, Mc Donald’s 
* Irrational Man at Cinema Paris, Burger King 
* Hamlet at Schillertheater, Mc Donald’s 
* Hamlet at Schillertheater, Burger King 

## Optimization Phase

The objective of the optimization phase is to find those schedules that are ranking highest in 
respect to the described user preferences.  

### Utility and cost

In order to do that we use the concept of utility and cost. Utility and cost are expressions of 
the strength of desirable and undesirable aspects of the schedule or an activity. 
 
For each possible schedule utility and cost is calculated as a weighted sum of the utilities 
and costs of all its activities. The greater the ratio of utility divided by cost is, the higher a 
schedule ranks. 
 
For an activity utility and cost are calculated by comparing it to an activity description as an 
expression of user preference. For every property with discrete values the actual value is 
compared to the list of described values and for every match the described weight of the 
matched value is added to the utility and multiplied by the weight of the property. 

For properties with continuous values a linear function is composed from the activity 
description. It takes an actual value as its input and returns a valuation between 0 and 1. Let 
M be the maximum acceptable value given by the user then the function is constructed such 
that it runs through (0, 0) and (M, 1). For actual values below 0 it returns 0 and for actual 
values above M it returns 1. 
 
Examples of cost:

1. Duration for transportation, Preference expressed by description for continuous property "max. duration"
2. Price for cinema, Preference expressed by description for continuous property "max. price"
 
Examples of utility: 

1. Rating for restaurant, Preference expressed by description for continuous property “min. rating” 
2. Language for cinema, Preference expressed by description for discreet property “language” 

### Ranking

**In:​** Set of schedules, set of schedule descriptions 

**Out:​** Set of schedules that is possible and has the highest ratio of utility divided by cost 

# Discussion

Main criticism of the current proposal is too high complexity. In our opinion this stems from 
insufficient requirements analysis. Our approach to algorithm and optimization tries to 
compensate for this by being as configurable and flexible as possible. Of course this must 
not lead to complexity on the user interface and must take into account our limited resources 
for implementation. 

Since the requirements were not perfectly clear when the responsibilities were split between 
the different groups (Modelling, User Interface, Algorithm) it happened that the respective 
solutions were not well aligned with each other. With the following proposal we do not intend 
to question the results of the other groups but to start a joint discussion that we think is 
inevitable for our common success. 

## User interface

The user interface (UI) is split into a number of views. The most important views are aligned 
in a sequence providing the user with a linear workflow. Supplementary views are added in a 
non­linear way where necessary. The user interface has two objectives: 
 
1. Collect the information that is needed as input for the algorithm 
2. Present the results of the algorithm 
 
The views of the UI are: 
 
1. Plan your day 
2. Transit and general preferences 
3. Pick your schedule 
4. Guide 
5. Activity preferences 
6. (Activity) property preferences 
 
Views 1 through 4 are aligned in a sequence. View 5 acts as a detail view for information 
that is displayed in condensed form in view 1. View 6 acts as a detail view for information 
that is displayed in condensed form in views 2 and 5. 

[[img/view1.png]]

Figure 5.1: View “Plan your day” 

[[img/view2.png]]

Figure 5.2: View “Activity preferences” 

[[img/view3.png]]

Figure 5.3: View “Activity property preferences” 

[[img/view4.png]]

Figure 5.4: View “Transport and general preferences” 

[[img/view5.png]]

Figure 5.5: View “Pick your schedule” 

## Models

In order to make our approach work it is necessary that for every type of activity a list of 
property specifications can be given. Properties should be defined from a users perspective 
instead of a data modelling perspective. For example it might make sense to store an 
activities start and end time for computation, but a meaningful property from a users 
perspective with the aim to calculate e.g. the cost of a transit activity duration might be 
better. Of course this can be implemented as a virtual property that is populated at run­time.

## Property specifications for activities from class diagram
**Cinema**: 
- name
- telephone number
- **movie:** 
- movieID
- movieName
- cast
- director
- year
- duration
- genre
- ageRestriction
- country
- releaseDate
- rating
- trailerURL
- comments
- **showing:** 
- availableSeats
- showingLanguage
- hasBreak
- ticketPrice
- ticketDiscount
- ticketClientType

**Restaurant:**
- name
- telephoneNumber
- reservationRequirement
- restaurantRating
- priceRange
- cuisine
- restaurantType
- wifiAvailable
- restaurantReviews
- **specialEvent:**
- events
- eventDescription
- active

**Museum:** 
- name 
- telephoneNumber
- type
- language
- averageVisitTime
- accessibility
- **specialEvent:**
- events
- eventDescription
- active

**Opera/Theatre:** 
- name 
- telephoneNumber
- **operaPlay:**
- composer
- director
- **theatrePlay:**
- author
- director
- intendedAudience
- **creativeWork:**
- title
- about
- aggregateRating
- genre
- **showing:**
- availableSeats
- showingLanguage
- hasBreak
- ticketPrice
- ticketDiscount
- ticketClientType


#ALGORITHM#

##Plan a schedule##

###activities###
At the beginning the user can chose properties, to set the filter possibilities for the activities. 
Every property of an activity can be used as a filter criteria.
After setting the filters the user enters 1..n activities he wants to do in his schedule. 
The activities are already in the right order and every activity has a chosen set of filter properties. 
A value can be assigned to every filter property, so only the activities with the desired criteria are shown. 
Additionally every property is weighted, which means the user can assign a number to every property value. The higher the number the higher the individual benefit for the user (group).

After all values and numbers are added the algorithm starts to search for activities. 
In the first step a list of all cinemas is scanned and cinemas that meet the applied criteria of the filters are listed. This list of cinemas that do meet the criteria is now ordered. The order depends on the individual benefit the user gets from visiting this cinema. So the cinema on position 1 has the hightest benefit for the user,...
Now the top 5 cinemas are chosen from the list. They build the foundation for the further calcutaion of the schedule to reduce the complexity of the optimization algorithm. 

Now every single one the five selected cinemas serves a start point for the further search for a suitable restaurant. 
The cinema on pistion 1 is set as a start point and the given criteria are applied to find the restaurants that meet the filter criteria. Now the restaurants are ordered, and the five with the highest individual benefit for the user are selected. Now there are five schedule possibilities which combine the first cinema choice with the five best restaurant choices for the first cinema. The same procedure is applied to filter and order the five best restaurant possibilities for cinema 2,3,4 and 5. At the end there are 25 possible schedule suggestions from which the user can chose. 

###transportation###
In the first step there is a the same starting point for every choice of activity 1. So there is a calculation of the distance,... from the starting point to the single cinemas that exist in Berlin and meet the criteria. 
In the second step different start points need to be set, because there are 5 different cinema possibilites. Now there are again 25 routes calculated that lead from 5 different start points to 25 different end points. 
Because the transportation steps are claculated independently, there is no overall route for a schedule but just the different ways from one activity to another. 

##critic##
In the first step there are also 5 certain restaurants chosen that limit the range of the possible retaurants that can be combined with the cinemas. There might be another restaurant with a very high individual benefit for the user that creates (in combination with a worse cinema) a higher overall benefit for the user. 
Facing the complexity of an algorithm that takes into account every single combination of one activties with 1..n other activities we decided to do the "cut" of the frist five choices anyway, because we do not have the capacity for such complex calculations.  

[Decision-Tree](https://www.draw.io/#G0Bzl4bpKbQuXiVl9BTXlPb096ZW8)
![decision tree](file:///C:/Users/Anne/Downloads/Unbenanntes%20Diagramm%20(2).pdf)

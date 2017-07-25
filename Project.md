# Project

My project is an app called LifeGoals.

# LifeGoals

LifeGoals helps you plan your next life change by creating job - housing scenarios.

Users begin on the maps page. To create a LifeGoal, they can click anywhere in the world (or USA if my APIs only support that). Then, a sidebar of jobs in that area pops up to help the user select an enticing job listing.

A pinpoint on the map will show their new job's location. A new sidebar appears, showing housing search results for places near the job's location.

After users select a job and an apartment, they can view details, apply to the job/apartment, or share their LifeGoal.

## Let's take the hassle out of planning your next big step.

Normally people need to use multiple services to determine where they'll go. Apartment sites, job sites - none of them do it all.

It is complicated to plan life changes, and as a result, many people don't. It's complicated because wherever people go, they'll need income, shelter, etc.

## LifeGoal's Solution

Using the Google Maps API to render maps, the Zillow API to show apartments/homes, and the Glassdoor/Monster API to show jobs, we can allow users to create scenarios to keep track of the possibilities.


## LifeGoals Domain Objects

The Domain objects used are:
* Many users
* Many user-owned GoalMap objects containing:
  * multiple LifeGoal objects which contain:
    * one Glassdoor Job opening objects
    * one Zillow Apartment listing object



## User, DOM Relationships

Each user has one GoalMap.

The GoalMap contains all of their LifeGoals.

Each LifeGoal contains one Job Listing, and one Housing Listing.


## The User Role

There is only one kind of user - a lifeGoalee. That's because the only one preventing your lifeGoals - is yourself.

Anonymous profiles can create a lifeGoal, but it cannot be saved until they log in.

## The User's Goals (Come up with 3)

The user can might expect to:
* Create a life goal to fantasize about a scenario
* Make many life goals to compare.
* Apply to the job/apartment listings.
* Track the status of their job listings and apartment listings

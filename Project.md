# Project

My project is an app called RateMyFriend. That's its name for now, because I don't want to worry too much about the name.
f
Seriously considering changing Friends to Fans, or the other way around. Or Stars.
# RateMyFriend

This is an app to meet people near you.

This app uses browser geolocation, the Facebook API, and Google Maps API to create a map of people around you, to usher in the golden age of social media.

## The Problem with Meeting People (Problem Statement)

Most modern apps to meet people are disliked:
* They focus on dating or hookups.
* They shy away from allowing users to find others in their area (sometimes understandable).

## RateMyFriend's Solution (High-level description of solution)

With RateMyFriend, users can create their own FriendProfile. A FriendProfile consists of a user's nickname, photos, bio, location, and fans (and a private list of FriendProfiles that the user's a fan of). The photos will come from the Facebook API, while the location will use device location (but very approximated - care will be taken to protect privacy).

As users connect with each other, they can become "Fans" of each other's FriendProfiles! Every Fan you gain earns you a FriendPoint. Here we come to the reason it's called RateMyFriend - it is literally a popularity contest. The more FriendPoints you have, the more instant gratification.

How do you flaunt your friend power? The main attraction will be the Friend Map - a Google Map populated with all of the FriendProfiles! Each profile is displayed on the map as a star. The more friend power, the more impressive the star.

More features that will be developed, time permitting
* Ability to Facebook message fans who have "fanned" you.
* "Coolness Radius": Perhaps you're the coolest person on the block - the coolness radius will show you how cool you are on the map.

# Note about Location Privacy

About the FriendProfile location - this is a one-shot location, so there won't be any continuous tracking of users. Locations will be altered slightly and can be deleted or modified at any time.

## RateMyFriend Domain Objects (3 Possible domain objects)

The Domain objects used are:
* The FriendProfiles
* The FriendMap
* The Facebook Photos

## User, DOM Relationships

There is only one FriendProfile per user, who is in complete control of their own profile.

Users can, through their FriendProfiles, become a Fan of other FriendProfiles.

Each FriendProfile can have many "fan" FriendProfiles, and can be a "fan" of many other FriendProfiles.

These relations sound the same, but they are not the same relations. Since each user has a one-to-one relationship with their FriendProfile, which contains information about the user, many user-domain relationship combinations are very similar (but technically different).

If I need to add another user-to-user relation, it would be to become Close Friends (in which case users can message each other on Facebook).

Each FriendProfile can have many Facebook Photos.

Each FriendProfile can have one location.

There is one FriendMap shared among all users, which displays all FriendProfiles.


## The User Role

There is only one kind of user - the basic user who can construct their own FriendProfile.

The anonymous profile cannot view FriendProfiles, but they will be able to see a confuzzled rendering of the FriendMap, given a location. This is really just to get them to join.

## The User's Goals (Come up with 3)

The user can might expect to:
* Feel good about their FriendProfile (by creating a profile for others to become Fans of!)
* Feel a sense of community by the number of FriendProfiles in their area (by seeing a rendering of the FriendMap)
* Find a friend or date (By becoming close fans with others!)
* Make other people feel good about their FriendProfile



# Completed todo list
<From Assignment >
Visit programmable web and research an API that might interest you. If you can't find an API of interest, search the web for an API for a domain of interest
In your GitHub wiki, create a web page called Project
Provide a 300 to 500 word description of your project
Include a problem statement
Include a high level description of your proposed solution
Describe at least 3 potential domain objects
Describe at least 3 potential human users for your domain
For each human user, list at least 3 goals the user could accomplish using your Website
For each human user, list at least 2 relations with other users
For each human user, list at least 2 relations with domain objects
For each domain object, list at least 2 relations with other domain objects



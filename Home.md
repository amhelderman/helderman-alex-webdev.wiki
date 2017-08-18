# Project

My project is an app called RateMyFriend.

# RateMyFriend

RateMyFriend is a social media side where its users profiles are the center of attention! We combine user geolocation maps with fun simple profiles filled with interests and photos.

**However**, the coolest part about RateMyFriend is anonymously rating your friends in certain attributes, and seeing your own coolness points increase! See how reliable, cool, fun, or good-looking you are! Watch as your coolness-radius increases on the Friendmap! Spend hours checking out other profiles from around the world, and secretly enforce your opinion of them!

## RateMyFriend Domain Objects

The domain objects are FriendProfiles, Facebook Photos, Primal Interests, and the FriendMap.

## User, DOM Relationships

Each user has one FriendProfile.

Users can follow other users.

A FriendProfile contains Photos and Interests.

The FriendMap contains FriendProfiles.

Interests can be contained by many FriendProfiles.

Please see the Design UML diagram for more description.


## The User Role

There is only one kind of user - a Friend! 

## The User's Goals (Come up with 3)

The user can might expect to:
* Rate their friends on their attributes anonymously!
* Create their own profile and be rated by friends and strangers based on your profile!
* Find other cool people near you, or people very far away!
* Find other people based on your interests!
* Find a date!
* See their coolness radius grow!
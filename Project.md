# Project

My project is an app called RateMyFriend. That's its name for now, because I don't want to worry too much about the name.

# RateMyFriend

RateMyFriend is an app that really should be called NearMe or so. Again, not changing it yet until the idea is clear.

This is an app to meet people near you. Many apps seek to accomplish something great with this, but many stay away from pure location-based interactions.

This app uses browser geolocation, the Facebook API, and Google Maps API to achieve just that - a map of people around you. It sounds full of privacy issues, but we'll discuss those details later.

## The Problem with Meeting People (Problem Statement)

## RateMyFriend's Solution (High-level description of solution)

RatemMyFriend uses two APIs, plus the W3 geolocation API. These work together to provide our domain objects, the people. Each person is made up of a name, image, and backup general location from Facebook, a specific location from geolocation API.

The main interactions will be with the map view, which uses Google Maps API to render all users locations. This will be accessible only by those users with their own locations, and locations will be approximate (no one will be able to track you down easily).

## RateMyFriend Domain Objects (3 Possible domain objects - but I'm very sure of this one)

## The User Role (Potential User Role)

There is only one kind of user (besides admin).

## The User's Goals (Come up with 3)

## User-to-User Relations (Come up with 2 but I only need 1)

Two types of relations that users can have:


## User-to-Domain Object Relations (Come up with 2 but I only need 1)

Uh oh, how can people like people?


## Domain-to-Domain Relations (Come up with 2 but I only need 1)




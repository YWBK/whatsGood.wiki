# Functionality

- Users of whatsGood can create their own lists of items and rate these items.
- Users can find, view, and follow other users or other users' lists.
- A user's home page will provide a feed of lists and user activity, sorted in descending order of last updated.
- Based on a user's followed lists, items will have aggregate ratings.

# MVP

## 1. Users and User Authentication
- Users can sign up for or login to whatsGood
- Users may also login through a demo user
- TopNavBar and root route render differently depending on whether a user is logged in

## 2. Lists
- Users can create, read, update, destroy their own lists
- Users can read others' lists

## 3.User Follows and List Follows
- Users can follow other users
- Users can follow other users' lists

## 4. List Items
- Lists Items come from 3rd Party APIs such as Google Books API, IMDb API, and Rotten Tomatoes API
- Users can search for List Items to add to their own lists
- If List Item is not found from the API's, users can choose to add a manually defined item

## 5. Item Ratings
- Users can give list items within their own lists ratings
- Users can view other users' ratings

## 6. Search, sort, filter
- Users can search for list items, users, or lists
- Users can sort lists by
    - Title (asc or desc)
    - Type (book, movie, tv)
    - Rating (asc or desc)
- Users can filter lists by
    - Title (asc or desc)
    - Type (book, movie, tv)
    - Rating (1, 2, 3, 4, 5)

## Bonus. Trending & suggested items based on User's follows and ratings